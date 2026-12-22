# Core: commands, events and snapshots

The core is the shared language of every adapter (see
[[Architecture overview|Architecture]]). It lives in `drake-core` and is
GTK-free, `serde`-encoded data:

- [`command.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake-core/src/command.rs):
  `Command` and `CommandResult`
- [`event.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake-core/src/event.rs):
  `Event`, `FileOp`, `PathChange`, `JobResult`
- [`state.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake-core/src/state.rs):
  `StateView`

The window dispatcher that executes commands is
[`crates/drake/src/core/window_core.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake/src/core/window_core.rs).

## Commands

A `Command` asks for work. The variants cover:

| Group | Commands |
| --- | --- |
| File operations | `Trash`, `TrashExpecting`, `Delete` (permanent), `Copy`, `Move`, `Rename`, `Mkdir`, `Touch`, `Symlink`, `Hardlink`, `CreateUnique`, `EditLink` |
| Clipboard (per window) | `ClipCut`, `ClipCopy`, `Paste`, `ClearClipboard`, `PasteBytes` |
| Staging shelf | `ShelfAdd`, `ShelfRemove`, `ShelfClear`, `ShelfSync` |
| Navigation and view | `Navigate`, `Refresh`, `SetView`, `SetFlatView`, `FocusFile`, `SetSelection` |
| Window lifetime | `OpenWindow`, `CloseWindow` |
| Input | `Action` (a named action), `ModeTransition` |
| Jobs | `ListJobs`, `CancelJob` |
| History | `Undo`, `Redo`, `UndoHistory` |
| State | `Snapshot` |

Every operand is absolute. `Rename { path, new_name }` derives everything from
`path`; no command reads the current folder or selection when it executes.

**Window identity.** Every command that acts on a window carries a mandatory
`window_id`; there is no `Option` meaning "the active window", and a new command
that acts on a window takes a mandatory id too. Commands that address no window
(the file operations and `OpenWindow`) have none. `Command::window_id` and
`set_window_id` match every variant without a wildcard, so a new variant does
not compile until it decides its target.

`OpenWindow` and `CloseWindow` belong to the application or the daemon; the
window dispatcher answers them with an error, because reaching it is a routing
bug. `Navigate` and `Action` are asynchronous and handled by the window itself
(`DrakeWindow`), which replies when they finish.

## Results

`CommandResult` is the answer, the same for every adapter:

| Variant | Meaning |
| --- | --- |
| `Ok` | Done |
| `JobStarted { id }` | A job was accepted; its outcome arrives later |
| `WindowId { id }` | A window was opened |
| `State { snapshot }` | A `StateView` |
| `Text { text }` | A readable answer |
| `Cancelled` | Cancelled |
| `Error { message }` | Refused or failed, with a message meant for a person |

`JobStarted` is reported after the job is created. It is not a timestamp proving
that no filesystem change happened before it, and it says nothing about the
outcome. Permanent delete has no undo; the GUI asks before it.

## Events

An `Event` reports a change that has been committed. Every event carries a
concrete window id.

| Event | Reports |
| --- | --- |
| `FolderChanged`, `FolderRefreshed` | Navigation and reloads |
| `SelectionChanged` | The marked paths |
| `ModeChanged { from, to }` | The window's input mode |
| `FileOpDone { op, paths, edit, changes }` | A finished file operation, its history entry and typed path changes |
| `ViewChanged`, `FlatViewChanged` | The view |
| `ClipboardChanged` | The window's clipboard |
| `ShelfChanged`, `ShelfRestore` | The staging shelf |
| `UndoMoved { depth }` | The undo cursor |
| `WindowOpened`, `WindowClosed` | Window lifetime |
| `JobStarted`, `JobProgress`, `JobFinished` | Jobs and their outcome (`JobResult`) |

Rules:

- An event fires after the state change is committed, never before.
- The event bus is a broadcast channel holding 64 messages; a slow subscriber
  can miss events. It is a notification stream, not an authority: committing
  history or releasing a write lock uses a separate terminal channel of the job.
- For a finished operation, `FileOpDone` is emitted before `JobFinished`.
- `ModeChanged` reports the core's mode change. The window's entry and exit work
  for that mode runs synchronously after it and does not depend on the event.

**Path changes.** `FileOpDone.changes` is a list of `PathChange`:

| Change | Meaning |
| --- | --- |
| `Created` | A new entry |
| `Renamed` | An entry under a new name |
| `Left` | Deleted, trashed, or the source of a move |
| `Restored` | Brought back by undoing a removal, with `subtree_complete` saying whether the whole subtree returned |

Only a reversal that succeeded as a whole reports `Restored`. Consumers such as
the staging shelf and the recursive search's hit view keep these distinctions:
a new file under an old name revives nothing.

Events are not sent over the daemon protocol; adapters outside the process read
state with `Snapshot`.

## State snapshot

`StateView` is a readable snapshot of one window: id, folder (`cwd`), view kind,
flat view on or off, selection, undo depth, clipboard, shelf entries and the
input mode's name. The truth lives in the window's `WindowCore`; `draked` caches
none of it, and every snapshot is read fresh.

## The dispatcher

Each window owns a `WindowCore`: its folder, view, selection, clipboard, shelf
view, input mode, undo history, jobs and event bus. It sits in `Rc<RefCell<_>>`
on the GLib main thread and is not `Send`. Adapters on other threads (the
window's socket handler runs on Tokio) hand commands to the main thread through
a channel and wait for the reply. See [[Threading]].

A command handler validates, updates the cheap in-memory state and starts the
work it describes. It never performs I/O itself.

**Fences.**

- A closed window accepts no new work: every command answers
  `window closed`.
- While an undo or redo runs in a window, commands that change files or history
  are refused in that window. A reversal that failed and is waiting for retry or
  recovery keeps that fence until it is resolved. Navigation, selection,
  clipboard marking and queries stay available.
- Mode transitions are synchronous and refused while a dialog or menu is open.
- Adapters cannot reach the window's internal "already validated" navigation
  commit; a `Navigate` from outside is always probed first.

## Window ids

There are two id spaces:

- **Local id**: assigned by the process when it builds the window and final
  from then on. Status routing, models and effects carry it.
- **Public id**: a random nonzero number `draked` assigns at registration.

The daemon rewrites a routed command from public to local id and a returned
snapshot from local to public, so a client only sees ids the daemon accepts. A
window's socket refuses a command naming another window.

## A closed vocabulary

`Command` and `Event` are closed enums: every built-in operation is a known
variant and every match over them is exhaustive. This gives static argument
types instead of runtime-parsed JSON, and a missing handler is a compile error,
not a runtime one. A file manager's operation set is small and bounded.

`Command` is internally tagged in JSON (`"op"`), so the wire format follows from
the variants. The MCP tools declare their own parameter types and build
commands from them.

## Named actions are commands

Every action a key can trigger is reachable from the core by name:
`Command::Action { window_id, action, character }` runs exactly that action in
that window, under the same scope, popup boundary and availability as its keys.
A behaviour that exists only behind a key would otherwise have to be rebuilt by
every adapter. See [[Binding Protocol|Binding-Protocol]].
