# Architecture overview

Drake is a Wayland-native file manager for Linux, written in Rust with GTK 4.
Its GUI earns its place through preview, discovery, visual selection and undo;
shell tools stay useful partners for composition and automation. This page is
the map. The pages under **Architecture** in the sidebar go into each part.

Read this page and the protocol page of the area you work in before changing
behaviour. The rules every change keeps are on [[Code Rules|Code-Rules]].

## Stack

Drake targets Wayland only and follows the XDG conventions for configuration,
data folders, MIME types and user folders. Styling is Drake's own CSS with
themes (see [[Themes]]).

| Layer | Role |
| --- | --- |
| GTK 4 | Widget toolkit: draws the UI and handles input |
| GLib main loop | Owns the UI thread, dispatches events, brings results of background work back to GTK |
| Tokio | Background async runtime: one multi-thread runtime per process |
| GIO | File monitoring, the trash protocol, MIME resolution, opening files with their application |
| D-Bus | `org.freedesktop.FileManager1`, so other applications can ask Drake to show files |
| Wayland clipboard | Files as clipboard content, through `wl-clipboard-rs` in-process |
| SQLite (`rusqlite`, bundled) | Folder memory, remembered UI state and the Info cache. Undo history is in memory |
| External tools | Probed at runtime: `git`, `ffprobe`, `ffmpegthumbnailer`, `pandoc`, `soffice`, `zoxide` and others |

Thumbnails are decoded by Drake itself. Search and fuzzy matching run
in-process (`nucleo-matcher` and Drake's own walker), not through fzf, fd or
ripgrep. The runtime dependencies and what each one enables are listed on
[[Install]].

## Crates and binaries

The repository is a Cargo workspace. Five crates build four binaries; two more
crates hold the Wayland test suites and the build tasks.

| Crate | Binary | Responsibility |
| --- | --- | --- |
| `crates/drake-core` | — | Commands, events, state snapshots, effects, the read scheduler, the daemon protocol and its client, logging, version |
| `crates/drake-fsio` | `drake-fsio` | The file engine: transfers, mutations, undo and redo, crash recovery, and the GTK-free helper children |
| `crates/drake` | `drake` | The GUI and CLI: window dispatcher, bindings, undo history, jobs, views, focus, popups, previews, configuration, themes |
| `crates/drake-daemon` | `draked` | Optional window registry and command routing |
| `crates/drake-mcp` | `drake-mcp` | MCP server on stdio, a client of the daemon protocol |
| `crates/drake-wayland-tests` | test helpers | Real-window test suites, run in a private headless Sway |
| `crates/xtask` | `cargo xtask` | Build, test, lint and install tasks (see [[Building]]) |

```text
drake (GUI, CLI) ──▶ drake-fsio ──▶ drake-core
      └────────────────────────────▶ drake-core
draked (drake-daemon) ─────────────▶ drake-core
drake-mcp ─────────────────────────▶ drake-core
```

Dependencies point one way. Nothing below `drake` links GTK, and the build
checks it: `cargo xtask build` fails if `drake-fsio`, `draked` or `drake-mcp`
links a GUI library. The GUI code in `drake` sits behind the `gui` feature, so
the library builds GTK-free too, which is how its file-operation tests run.

- **`drake`** is the application. Each launch is its own process. It works
  without the daemon and registers with `draked` when one is running.
- **`drake-fsio`** is the slim host of the helper children that do blocking
  filesystem work. It is installed next to `drake` and locked to it by an ABI
  hash; without a matching one, `drake` runs those children from itself. See
  [[Child Processes|Child-Processes]].
- **`draked`** is optional. It knows which windows are open and routes commands
  to them. See [[Daemon Protocol|Daemon-Protocol]].
- **`drake-mcp`** is started by an MCP client and speaks MCP on stdin/stdout.
  It holds no state; each tool is a request to `draked`. Without a running
  daemon each tool reports that `draked` is not running. Its tools list, open
  and close windows, read state and undo history, navigate, switch the view,
  focus a file, list jobs, and undo or redo.

Inside `drake`, `core` holds the window dispatcher, bindings and search, and
re-exports `drake-core`; `ops` holds history, jobs and the shelf and re-exports
the engine; `model` owns directory rows, metadata and sorting; `window` and
`app` build the views and manage application and window lifetimes; `adapters`
holds the CLI parser and the FileManager1 service.

One window is composed like this:

```text
app::DrakeApp
  └── window::DrakeWindow
        ├── WindowCore (Rc<RefCell<_>>)   dispatcher state, history, jobs, event bus
        ├── model::DirModel               entries, metadata, sorting
        ├── views (detail, thumbnail), path bar, sidebar, shelf, jobs bar
        ├── preview panel and its renderers
        └── db                            folder memory and UI state
```

## Core and adapters

Drake has a small core and adapters that plug into it. The GUI, the CLI and
`draked` (with `drake-mcp` behind it) are adapters; none is privileged. The GUI
is simply the adapter a person uses directly.

The core offers three connectors, and they are the whole contract between core
and adapter:

| Connector | Direction | Meaning |
| --- | --- | --- |
| `Command` | in | "do this" |
| `Event` | out, broadcast | "this happened" |
| `StateView` | readable snapshot | "this is true now" |

**Gate and gatekeeper.** The connectors form a gate and the window dispatcher is
its gatekeeper. Every adapter hands the same `Command` to the same dispatcher,
so a behaviour such as "trash these files" is implemented once, behind the gate.
An adapter builds a command and dispatches it; it never reimplements the
behaviour. The result comes back as the same `CommandResult` whichever adapter
asked.

**What belongs in an adapter** is only what describes that adapter: how it is
invoked, how it parses its arguments, how it formats its help. `--help`,
`--version` and argument parsing print and exit without a command, so they live
in the CLI adapter. Anything that does something to a window or the filesystem
goes through the gate. An adapter may add work around a dispatch (the GUI asks
before a permanent delete) but never duplicates the gated behaviour.

**One warning, every sink.** Because there is one implementation, a warning
reads the same whoever triggered it, and reaches the log and the window's status
bar. A CLI launch and a window started by `draked` both open through the same
path, so a fallback such as "`/foo` does not exist; opened ~ instead" comes from
one shared message.

| Adapter | Commands | Events | State |
| --- | --- | --- | --- |
| GUI | keys, mouse, menus; named actions | refreshes its view | snapshot and the model |
| CLI | opens a path (`drake <path>`, `--select`) | — | — |
| `draked` / MCP | routed window commands, named actions | — | snapshots, the window list |

Details of the vocabulary are on [[Core]].

## Where things happen

| Concern | Page |
| --- | --- |
| Commands, events, snapshots, window identity | [[Core]] |
| Copy, move, trash, delete, undo, redo, recovery | [[File Operation Engine|File-Operation-Engine]] |
| Killable helper processes and external tools | [[Child Processes|Child-Processes]] |
| The automation socket | [[Daemon Protocol|Daemon-Protocol]] |
| Main loop, effects, scheduler, lifetimes | [[Threading]] |
| Input modes and their transitions | [[Mode Protocol|Mode-Protocol]] |
| Which region owns focus, clicks and keys | [[Focus Protocol|Focus-Protocol]] |
| What a key does where focus is | [[Binding Protocol|Binding-Protocol]] |
| Dialog keys | [[Dialog Keyboard Contract|Dialog-Keyboard-Contract]] |
| Menus, pickers, dialogs, forms | [[Popup Substrate|Popup-Substrate]] |

## Code constraints in brief

- **No `unsafe`** in first-party code. The workspace sets
  `unsafe_code = "forbid"` for every crate. Everything a file manager does has a
  safe path: per-widget data lives in typed fields of small GObject subclasses
  (`DrakeRow`, `DrakeSidebarRow`) rather than untyped attached data; a terminal
  detaches through `setsid(1)` rather than `pre_exec`; a blocking syscall is
  cancelled by killing a helper process rather than through `io_uring`, whose
  submission API is `unsafe`.
- **No I/O on the GTK main loop**, not even one `stat`. See [[Threading]].
- **Fail without losing data.** Bad input, full disks and unavailable mounts
  produce useful errors, never panics or silent success.

The full list is on [[Code Rules|Code-Rules]].

## User-visible strings

Drake ships in English. User-visible strings (status and error messages, dialog
labels, menu items) belong in a central catalogue rather than in business
logic, so a localisation system can later replace the catalogue alone. The GUI's
catalogue is
[`crates/drake/src/strings.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake/src/strings.rs);
the file engine's messages are in
[`crates/drake-fsio/src/ops/messages.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake-fsio/src/ops/messages.rs)
and re-exported through the GUI catalogue.

Naming: `MSG_*` for status and error messages, `LBL_*` for static labels
(buttons, dialog titles, menu items), `TTL_*` for window and panel titles;
messages with parameters are functions (`msg_*`, `ttl_*`). Protocol names, MIME
values and CSS identifiers are not user-visible strings. Not every literal has
moved into the catalogue yet, and there are no translations.
