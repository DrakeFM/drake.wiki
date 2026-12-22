# Daemon protocol

`draked` is Drake's optional window coordinator. It keeps a registry of open
Drake windows and routes commands to them, so other programs can drive the
windows a person is looking at. `drake-mcp` is one such program; this page
describes the protocol precisely enough to write another.

This page describes **protocol version 3**, the version spoken by Drake v0.1.0.
Drake is at version 0.1: the protocol may change between releases, and the
version number changes with it.

The definitions live in
[`crates/drake-core/src/ipc.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake-core/src/ipc.rs)
(envelope, daemon replies),
[`command.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake-core/src/command.rs)
(commands and results),
[`state.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake-core/src/state.rs)
(the state snapshot) and
[`protocol.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake-core/src/protocol.rs)
(the version). The daemon itself is
[`crates/drake-daemon/src/lib.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake-daemon/src/lib.rs).

## Overview

```text
your tool ──JSON line──▶ draked ──JSON line──▶ the window's own socket
          ◀──JSON line──        ◀──JSON line──  (inside the drake process)
```

- The desktop app works without `draked`. A window registers with the daemon
  only when one is running and speaks the same protocol version.
- `draked` holds no window state of its own: it knows each window's id, process
  and socket. Everything else (folder, selection, mode) is asked from the
  window when you ask for it.
- `draked` never starts by itself through this protocol; install it with
  `cargo xtask install-daemon` (a systemd user service, see [[Building]]).

## Transport

| Item | Value |
| --- | --- |
| Socket | `$XDG_RUNTIME_DIR/drake/daemon.sock`, a Unix stream socket. Without `XDG_RUNTIME_DIR`: `/tmp/drake/daemon.sock` |
| Socket folder | Must be a real directory (not a link) owned by the user, with no access for group or others. Drake sets it to `0700` when the user owns it and refuses to bind a socket in any other state |
| Exchange | One request per connection: connect, write one request line, read one reply line. The daemon closes the connection after replying |
| Encoding | One JSON object per line, UTF-8, terminated by `\n` |
| Request size | At most 65,536 bytes, the newline included |
| Request time | The whole line must arrive within 10 s of connecting |

Limits on the daemon's side:

- A request line longer than the limit is answered with
  `{"kind":"error","message":"request too long"}`.
- A request that is not sent in time, is not UTF-8, or whose connection closes
  early gets no reply: the daemon closes the connection.
- Malformed JSON or an unknown command is answered with
  `{"kind":"error","message":"parse error: …"}`.

Limits Drake's own clients apply, which a third-party client should match or
exceed:

| Wait | Drake's value |
| --- | --- |
| Connect and send | 2 s |
| Reply line | 30 s (routed commands can take up to 25 s on the daemon's side, see [Routing](#routing)) |
| Reply size | 16 MiB; a snapshot with a large selection fits |

## Request envelope

Every request is a JSON object with two fixed members and the command's own
fields beside them:

```json
{"protocol":3,"cmd":"ListWindows"}
```

| Member | Meaning |
| --- | --- |
| `protocol` | The protocol version the client speaks. A missing value counts as `0` |
| `cmd` | The request type: `Hello`, `ListWindows` or `Cmd` (case as written) |

The daemon refuses every request whose `protocol` differs from its own, with

```json
{"kind":"error","message":"protocol mismatch: client speaks 2, draked speaks 3; install matching builds (`cargo xtask install-daemon`)"}
```

`Hello` is the exception: it is answered whatever `protocol` says, so any client
can learn the daemon's version first.

## Replies

Every reply is one JSON object tagged by `kind`:

| `kind` | Members | Sent for |
| --- | --- | --- |
| `hello` | `git_sha`, `semver`, `protocol` | `Hello` |
| `windows` | `windows`: list of `{"id": <u32>}` | `ListWindows` |
| `cmd` | `result`: a [command result](#command-results) | `Cmd` |
| `ack` | — | Drake's own registration requests |
| `error` | `message` | Requests the daemon refuses |

A refused request (`kind: error`) differs from a command that ran and failed
(`kind: cmd` with `result: error`). Both carry a readable message.

## The three requests for tools

### `Hello`

```json
{"cmd":"Hello"}
```
```json
{"kind":"hello","git_sha":"8e2762b","semver":"0.1.0","protocol":3}
```

`git_sha` is the short commit the daemon was built from, with `-dirty` when it
was built from uncommitted changes. Compare `protocol` with the version your
client speaks before sending anything else.

### `ListWindows`

```json
{"protocol":3,"cmd":"ListWindows"}
```
```json
{"kind":"windows","windows":[{"id":2914417903},{"id":71530512}]}
```

The list holds the public ids of the registered windows, in registration order.
It holds nothing else: ask a window for its folder with a `snapshot` command.

### `Cmd`

```json
{"protocol":3,"cmd":"Cmd","command":{"op":"snapshot","window_id":2914417903}}
```
```json
{"kind":"cmd","result":{"result":"state","snapshot":{"window_id":2914417903,"cwd":"/home/user/Documents","view":"detail","flat":false,"selection":[],"undo_depth":0,"clipboard":null,"shelf":[],"mode":"shallow"}}}
```

`command` is a Drake core command, tagged by `op`. Its forms are listed under
[Commands](#commands).

## Window ids

- A window's id is a random nonzero 32-bit number the daemon assigns when the
  window registers. It identifies the window; it is not a secret.
- A window that registers again (the same socket) gets a new id; the old one is
  gone. Do not cache ids across a window's life without checking `ListWindows`.
- **Every window command carries a mandatory `window_id`.** A command without
  one fails to parse. There is no "active window" default: the daemon never
  guesses which window a caller meant.
- An unknown id is an error (`no drake window with id …`), never a fallback to
  another window.
- The daemon rewrites the id to the window's process-local id on the way in,
  and a returned snapshot's `window_id` back to the public id on the way out. A
  client only ever sees public ids.

`drake-mcp` lets its tools omit `window_id` when exactly one window is open, and
refuses with the list of ids when several are. That is a convenience of the MCP
server, built on `ListWindows`; the wire itself has no such default.

## Routing

| Command | What the daemon does |
| --- | --- |
| `open_window` | Starts a new `drake` process (see below) and waits for it to register |
| `close_window` | Routes the request to that window, which closes |
| Any other command with a `window_id` | Routes it to that window's socket and relays the reply |
| A command without a window | Refuses it: `this command names no window; draked routes only window commands` |

Routing a command to a window:

1. The daemon looks up the id. Unknown: `no drake window with id N`.
2. It connects to the window's socket and sends the command within 2 s.
3. It waits up to 25 s for the window's reply line, at most 16 MiB. A window
   that does not answer in time, or answers with something unreadable, gives
   `window did not reply`.
4. A window whose socket cannot be reached is removed from the registry and
   gives `window not reachable`.

Opening a window:

1. The daemon looks for `drake` in its own folder (for an installation by
   `cargo xtask install-daemon`, `~/.local/bin`). Missing:
   `drake binary not found`.
2. It runs `drake --daemon-protocol` (2 s limit) and compares the printed
   version with its own. A different or missing version is an error that names
   the mismatch; no window starts.
3. It starts `drake --open-token <token> -- <path>` and waits up to 3 s for the
   window carrying that token to register. Success returns
   `{"result":"window_id","id":…}`; otherwise
   `timeout: window did not register`.

Pass an absolute `path`: a relative one is resolved against the daemon's working
directory, not yours. Without `path` the window opens your home folder.

## Commands

Commands are JSON objects tagged by `op`. Paths are JSON strings holding
absolute paths. Because JSON strings are Unicode, **only paths that are valid
UTF-8 can cross this protocol**; a reply that would contain another path cannot
be encoded.

### Commands the daemon routes

| `op` | Fields | Result |
| --- | --- | --- |
| `open_window` | `path` (optional) | `window_id` |
| `close_window` | `window_id` | `ok` |
| `snapshot` | `window_id` | `state` |
| `undo_history` | `window_id` | `text`: the window's undo tree, readable |
| `list_jobs` | `window_id` | `text`: running jobs with item and byte progress |
| `cancel_job` | `window_id`, `id` (job UUID) | `text` (`cancelling job …`) or `error` (`no such job: …`) |
| `navigate` | `window_id`, `path`, `already_resolved` (optional) | `ok` once the folder is open, or `error` (refused, superseded, cancelled or timed out) |
| `refresh` | `window_id` | `ok` |
| `set_view` | `window_id`, `kind`: `"detail"` or `"thumb"` | `ok` |
| `set_flat_view` | `window_id`, `on`: boolean | `ok` |
| `focus_file` | `window_id`, `path` | `ok` |
| `set_selection` | `window_id`, `paths` | `ok` |
| `mode_transition` | `window_id`, `action` (a `mode.*` action) | `ok`, or `error` when the edge does not exist from the current mode or a dialog is open |
| `action` | `window_id`, `action`, `character` (optional) | the action's outcome; see [Named actions](#named-actions) |
| `undo` / `redo` | `window_id` | `job_started`, or `text` when there is nothing to undo or redo |
| `clip_copy` / `clip_cut` | `window_id`, `paths` | `ok`: marks the paths for a later paste in that window |
| `clear_clipboard` | `window_id` | `ok` |
| `paste` | `window_id`, `destination` | `job_started`, or `error` (`clipboard is empty`) |
| `paste_bytes` | `window_id`, `path`, `bytes` (array of numbers 0–255) | `job_started`: writes the bytes into a new file `path` |
| `shelf_add` / `shelf_remove` | `window_id`, `paths` | `ok` |
| `shelf_clear` | `window_id` | `ok` |
| `shelf_sync` | `window_id`, `paths` | `ok` |
| `edit_link` | `window_id`, `link_path`, `old_target`, `new_link_path`, `new_target` | `job_started`, or `error` |

Notes:

- `navigate` replies only when the window has probed the folder, so it can take
  as long as the folder takes to open (bounded by Drake's probe deadline).
  `already_resolved` is ignored on this path; omit it or send `false`.
- `edit_link` changes the symbolic link `link_path`, which must currently point
  to `old_target`, into `new_link_path` pointing to `new_target`, in the same
  folder, as one undoable step. A link that changed since the request was
  formed is refused.
- `undo`, `redo`, `paste`, `paste_bytes` and `edit_link` change files. They act
  through the window's own job and undo machinery, exactly as the same action
  from the keyboard does, and they are refused while an undo or redo is still
  running in that window.
- `mode_transition` names an edge such as `mode.shallow-normal`; the edges are
  listed on [[Mode Protocol|Mode-Protocol]].

### Commands the daemon refuses

These commands name no window and are part of the core vocabulary for use
inside the Drake process. Sent through `draked`, each is refused with
`this command names no window; draked routes only window commands`:

`trash`, `trash_expecting`, `delete`, `copy`, `move`, `rename`, `mkdir`, `touch`,
`symlink`, `hardlink`, `create_unique`.

Use [named actions](#named-actions) to start such operations in a window the
person can see.

## Named actions

`action` runs one action from Drake's binding catalogue by name, in that window,
under the same scope, popup boundary and availability as its keys. It is how
any adapter reaches anything the keyboard can do.

```json
{"protocol":3,"cmd":"Cmd","command":{"op":"action","window_id":2914417903,"action":"view.hidden"}}
```

- Bindings and gesture timing do not apply, and no fallback runs in its place:
  exactly the named action runs or the command fails.
- The action takes effect where focus is in that window. To act in a region,
  first move focus there with a region action (for example `region.next`), then
  send the action.
- `character` is accepted only by `find.type-ahead`: one printable, non-space
  character, as a one-character string. Every other action takes none.
- Arrow aliases (`arrow.*`) are refused: they configure key translation and do
  nothing by themselves. An unknown name is refused.
- An action whose availability needs an asynchronous check (such as clearing a
  preview text selection) replies when the check answers. Newer input, a focus,
  content or window change, or a 5 s deadline ends it with an error.

Action names and their default keys are on [[Key Reference|Key-Reference]] and
in [`catalogue.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake/src/core/binding/catalogue.rs).

## Command results

`result` is tagged by `result`:

| `result` | Members | Meaning |
| --- | --- | --- |
| `ok` | — | Done |
| `job_started` | `id`: UUID | A file job started; its outcome comes later (see `list_jobs`) |
| `window_id` | `id`: u32 | The public id of a newly opened window |
| `state` | `snapshot` | The window's state, below |
| `text` | `text` | A readable answer (job list, undo tree, notices) |
| `cancelled` | — | Cancelled |
| `error` | `message` | The command was refused or failed; the message is meant for a person |

`job_started` means the job was accepted, not that it finished or succeeded.

### The state snapshot

| Field | Type | Meaning |
| --- | --- | --- |
| `window_id` | u32 | The window's public id |
| `cwd` | path | The folder the window shows |
| `view` | `"detail"` \| `"thumb"` | The file view |
| `flat` | boolean | Whether the flat view (recursive listing) is on |
| `selection` | list of paths | The marked entries |
| `undo_depth` | number | How many steps can be undone |
| `clipboard` | `null` or `{"kind": "copy" \| "cut", "paths": [...]}` | Paths marked for paste in this window |
| `shelf` | list of paths | The staging shelf's entries |
| `mode` | string | The window's input mode: `shallow`, `normal`, `search` or `recursive` |

## Drake's own requests

The window processes use three more request types on the same socket:

| `cmd` | Fields | Purpose |
| --- | --- | --- |
| `RegisterWindow` | `pid`, `local_id`, `sock`, `open_token` (optional) | A window announces its socket |
| `UnregisterWindow` | `sock` | A closing window withdraws |
| `Mutating`, `Done` | `paths` | Reserved; acknowledged and ignored |

They are answered with `{"kind":"ack"}`. A tool has no reason to send them; a
registration would add a window entry that leads to whatever socket it names.

A window registers in this order: it sends `Hello` on one connection; if the
daemon speaks its protocol, it binds its own socket, then registers on a second
connection. Registration carries the version too, so a daemon replaced in
between by one speaking another protocol refuses the window. When `Hello` fails
or reports another version, the window runs standalone and logs why.

Each window's socket is
`$XDG_RUNTIME_DIR/drake/window-<pid>-<process token>-<local id>.sock`. It reads
one bare command (no envelope) per connection with the same size and time limits
and refuses commands that name another window. It is an internal interface
between `draked` and the window; tools use `draked`.

## Security

- The protection is the socket folder: only the user's own processes can
  connect. There is no per-message authentication.
- Any process of that user can therefore send any routed command, including the
  file-changing ones (`paste`, `undo`, `edit_link`, named actions such as
  `file.trash`). Confirmations Drake shows for an action (a permanent delete
  asks first) still appear in the window.
- A second `draked` refuses to start while the socket accepts connections.

## A minimal client

Any language with Unix sockets and JSON works. With `socat`:

```sh
sock="$XDG_RUNTIME_DIR/drake/daemon.sock"
echo '{"cmd":"Hello"}' | socat - UNIX-CONNECT:"$sock"
echo '{"protocol":3,"cmd":"ListWindows"}' | socat - UNIX-CONNECT:"$sock"
echo '{"protocol":3,"cmd":"Cmd","command":{"op":"navigate","window_id":2914417903,"path":"/home/user/Downloads"}}' \
  | socat - UNIX-CONNECT:"$sock"
```

A robust client:

1. sends `Hello` and stops with a clear message when `protocol` is not the one
   it was written for;
2. lists windows and, when several are open and the user named none, asks
   rather than picking one;
3. passes absolute paths;
4. waits at least 30 s for a reply, and treats a closed connection without a
   reply as a refused request.

## Versioning

`DAEMON_PROTOCOL` in `protocol.rs` is the version. A test fingerprints the
protocol sources (`ipc.rs`, `command.rs`, `state.rs`, `event.rs`) and fails when
they change, so every change to them is checked for whether the wire changed
and the version must move.
