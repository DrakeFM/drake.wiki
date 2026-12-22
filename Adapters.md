# Adapters

Drake has a small core and several **adapters** that drive it: the window you use
(the GUI), the command line, the desktop's "show in folder" service, the `draked`
daemon and the `drake-mcp` server for AI assistants. Every adapter hands the same
commands to the same core, so an action behaves the same and reports the same
message whoever triggered it (see [[Gate Principle|Gate-Principle]]).

## Command line

```
Usage: drake [OPTIONS] [PATH]

Options:
  -h, --help     Print this help message and exit
      --version  Print version information and exit
  -d, --debug    Run in the foreground and mirror the log to the terminal
                 (default: detach into the background, no terminal output)
      --select FILE
                 Open FILE's folder with FILE selected (a file PATH does the same)
      --file-manager1
                 Serve org.freedesktop.FileManager1 on the session bus
                 (started by D-Bus activation, not by hand)
  --             Treat remaining arguments as paths (for paths starting with -)

If PATH is omitted, opens the home directory.
For a path starting with "-", use:  drake -- -weird-name
```

- `drake --version` prints the version, the Git commit and the build time, for
  example `v0.1.0 (<commit> · <time>)`. The window title carries the same build
  marker.
- Started from a terminal, `drake` detaches and returns at once. `--debug` keeps it
  in the foreground; see [[Troubleshooting]].
- Each launch is its own process; `drake` does not hand a path to an already running
  instance. To drive running windows, use the daemon below.
- Extra path arguments are ignored and logged, which helps to spot an unquoted path
  with spaces. An unknown option prints the usage and fails.

What happens when the path cannot be opened is described in [[Navigating]].

Not yet: options that talk to a running Drake (for example a directory picker that
prints the chosen folder on exit, or `--explain`, which narrates what Drake does).

## "Show in folder" from other applications

`cargo xtask install` registers Drake as the session's
`org.freedesktop.FileManager1` service through D-Bus activation. Browsers, file
choosers and other applications that offer "Show in folder" or "Open containing
folder" then open Drake:

- **ShowItems** opens each item's folder with the item selected.
- **ShowFolders** opens the folders.
- **ShowItemProperties** reveals the item (Drake has no properties dialog).

Absolute paths and local `file://` URIs are accepted; other URIs are skipped and
logged. After its last window closes, the activated process waits 10 seconds for
further requests before it exits. If another file manager already owns the name,
Drake leaves it alone.

## The daemon: draked

`draked` is an optional per-session service that knows every open Drake window and
lets other programs drive them. Install and start it with
`cargo xtask install-daemon`; it runs as the systemd user service `draked.service`
for the graphical session.

- Each window registers with the daemon when it opens, if the daemon is running.
  Without the daemon, windows work exactly the same; they just cannot be driven
  from outside.
- The daemon listens on `$XDG_RUNTIME_DIR/drake/daemon.sock`; each window has its
  own socket in the same folder. Drake creates that folder private to your user
  (mode 0700) and refuses to use one that belongs to someone else.
- Requests are JSON lines in the **daemon protocol**, currently version 3. Every
  command that concerns a window carries that window's id. The daemon refuses
  requests of another protocol version, and a window that finds a daemon speaking
  another version runs on its own and logs a hint to run
  `cargo xtask install-daemon`.
- Window ids identify windows; they are not secrets.

The protocol itself is described in [[Daemon Protocol|Daemon-Protocol]].

Anything that can connect to the socket can send every command, including
permanent deletion. The only protection is that the socket folder belongs to you
alone; do not run untrusted programs as your user.

## The MCP server: drake-mcp

`drake-mcp` is a [Model Context Protocol](https://modelcontextprotocol.io) server
for AI assistants. An MCP client starts it and talks to it over standard input and
output. It needs `draked` running and never starts it; without the daemon every tool
answers "draked is not running".

Its purpose is to let an assistant move around in Drake and find and highlight
files for you. It does not change files: file operations stay with you, in the
window or your shell. The only tools that change anything are `undo` and `redo`,
which walk the window's existing history.

| Tool | Parameters | What it does |
| --- | --- | --- |
| `list_windows` | — | Open windows with their ids and folders |
| `open_window` | `path` (optional) | Open a new window, at Home by default |
| `close_window` | `window_id` | Close a window |
| `get_state` | `window_id` (optional) | Folder, view, selection, clipboard and undo depth of a window |
| `undo_history` | `window_id` (optional) | The window's undo history |
| `navigate` | `path`, `window_id` (optional) | Go to a folder |
| `set_view` | `kind` (`detail` or `thumb`), `window_id` (optional) | Switch the view |
| `focus_file` | `path`, `window_id` (optional) | Put the cursor on a file and scroll to it |
| `undo`, `redo` | `window_id` (optional) | Undo or redo in that window |
| `list_jobs` | `window_id` (optional) | Running jobs with item and byte progress |

When `window_id` is left out and exactly one window is open, the tool uses that
window. With no window it asks to open one first; with several it lists their ids
and asks which one, rather than guessing. A relative `path` is resolved against
the window's current folder.

To use it, register `drake-mcp` as a stdio server in your MCP client, for example:

```json
{
  "mcpServers": {
    "drake": { "command": "drake-mcp" }
  }
}
```

Use the full path (`~/.local/bin/drake-mcp`) if the client does not search your
`PATH`.

## Lua (planned)

Not yet: a Lua scripting layer is planned as the most powerful adapter, with access
to everything the other adapters can do plus hooks before operations, events after
them, custom columns, previewers and menu entries. Drake contains no Lua runtime
today. See [[Pillars]].
