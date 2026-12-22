# Gate Principle

Drake has a small **core** and several **adapters** that plug into it: the GUI, the
command line, the D-Bus "show in folder" service, the daemon and the MCP server
(see [[Adapters]]). None of them is privileged; the GUI is simply the adapter a
person uses directly.

The core is a **gate**, and its dispatcher is the **gatekeeper**. Every adapter hands
the same kind of command to the same dispatcher, so a behaviour such as "open a
window" or "trash a file" is implemented **exactly once**, behind the gate. An adapter
only builds a command and dispatches it; it never reimplements what lies behind the
gate.

```
   GUI     CLI    D-Bus   daemon / MCP
    │       │       │          │
    └───────┴───┬───┴──────────┘
                ▼
   ╔══════════════════════════╗
   ║  dispatcher (gatekeeper) ║
   ║  ──→ commands  ──→       ║  inbound:   "do this"
   ║  ←──  events   ←──       ║  outbound:  "this happened"
   ║  ←──  state    ←──       ║  readable:  "this is true now"
   ╚══════════════════════════╝
```

## The three connectors

- **Commands** go in: navigate, copy, move, trash, rename, create, set the view,
  focus a file, open or close a window, undo, redo, and so on. They are plain data
  that can be serialised; the daemon protocol carries exactly these commands. Each
  command that concerns a window names that window by id.
- **Events** come out: a folder changed, the selection changed, a file operation
  finished, the mode changed. Adapters that care subscribe to them; the GUI
  refreshes on them.
- **State** can be read: the current folder, selection, view, clipboard and undo
  depth of a window. The MCP tool `get_state` returns exactly this snapshot.

The command and event types live in
[`crates/drake-core/src/command.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake-core/src/command.rs)
and
[`crates/drake-core/src/event.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake-core/src/event.rs);
the dispatcher is the window core in
[`crates/drake/src/core/window_core.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake/src/core/window_core.rs).

## One implementation, one outcome

Because there is one implementation, the outcome is the same no matter who called:

- The result goes back to the calling adapter as a command result (`Ok`, a window
  id, a started job, a state snapshot, text, `Cancelled` or an error with a message),
  the same value whether the caller was a key press or an MCP tool.
- A warning is the **same warning** for every adapter. It is written to the log and
  shown in the status bar of the window it concerns; an error also comes back to the
  caller in the result. "`/foo` does not exist; opened ~ instead" reads the same
  whether someone typed `drake /foo` or an automated client asked the daemon to open
  `/foo`.
- Undo is one command: Ctrl+Z in the window and the MCP `undo` tool walk the same
  history of the same window.

Key bindings follow the same rule. A named action dispatched from outside a window
goes through the same scope, availability and dialog checks as a key press; there is
no side entrance around them.

## What belongs in an adapter

Only what describes that adapter. `--help`, `--version` and parsing the command line
are command-line concerns: they print and exit, never produce a command, and so live
in the command-line adapter alone. How the MCP server names and documents its tools
is the MCP adapter's business.

Anything that **does something** to a window or the filesystem goes through the gate.
An adapter may do extra work around a dispatch (the GUI asks for confirmation before
a permanent delete), but the gated behaviour itself is never duplicated.

## A closed set of commands

The command and event types are deliberately **closed**: every built-in operation is
a known variant.

- **Exhaustiveness:** every dispatcher must handle every command. Adding a command
  makes the compiler point at each place that has not dealt with it yet; with an
  open, string-keyed registry an unknown command would only fail at run time.
- **One schema, many consumers:** the same typed fields serve the daemon protocol,
  the MCP tool definitions and the documentation.
- **Static argument types:** a trash command carries a list of paths, checked at
  compile time, instead of loosely typed JSON that every handler re-parses.
- **Bounded scope:** a file manager has a few dozen operations, ever. Registries pay
  off for genuinely open-ended sets; Drake's built-in commands are not one.

Not yet: extensions such as Lua scripts are meant to get an open side door within the
same gate: one reserved extension command and one extension event, carrying a name and
a payload and resolved through a registry inside the core. Built-in commands keep
their exhaustiveness; extension commands travel the same connectors. Planned hooks
would sit in front of the dispatcher and could cancel or change any command, from any
adapter.
