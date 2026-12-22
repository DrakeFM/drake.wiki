# Pillars

The pillars are the capabilities Drake is built around. **Primary pillars** shape the
core architecture; **secondary pillars** are the everyday surfaces a file manager is
judged by. Each section states the intent and where Drake stands. The principles
behind them are in [[Philosophy]].

## Primary pillars

### Undo

Undo is designed into the core rather than added later. File operations record what
they changed so it can be reversed: copies, moves, renames, new files and folders,
symbolic and hard links, link edits, image pastes and moves to the trash. Permanent
deletion is the exception and asks first.

The history is a branching tree with a movable cursor. On the surface Drake presents
ordinary linear undo and redo (Ctrl+Z, Ctrl+Shift+Z or Ctrl+Y); recording a new
operation after an undo starts a new branch without destroying the old one. History
lasts for the session.

Undo is one command for every adapter: Ctrl+Z in the window and the `undo` tool of
the MCP server walk the same history of the same window.

Not yet:

- A timeline view (the "noodle view"): a panel that draws the whole history tree and
  lets you move to any point in it.
- Undo for selection changes and configuration changes.

### Automation and the MCP server

Drake's internals are meant to be legible to programs as well as to people. The
`draked` daemon exposes every window through one command protocol, and `drake-mcp`
makes Drake usable by AI assistants: the Pioneer Plaque principle (see
[[Philosophy]]) made literal, Drake explained to something that has never met a file
manager.

The MCP server's scope is deliberate: an assistant can list and open windows, read
their state and undo history, navigate, switch the view, put the cursor on a file,
list running jobs, and undo or redo. It does not change files; file operations stay
with the user, in the window or the shell the assistant already has. See
[[Adapters]] for the tool list.

The control surfaces form a hierarchy:

| Surface | Reach |
| --- | --- |
| Command line | The minimum: what a shell script needs to open Drake |
| Daemon protocol and MCP | Live windows: navigate, change the view, focus a file, read state, undo and redo |
| Lua (planned) | The ceiling: everything the others can do, plus hooks, events, configuration and extensions |

### Lua scripting (planned)

Not yet: Drake contains no Lua runtime. This section describes the intended surface.

Lua is meant to be the extension and configuration layer and the ceiling of Drake's
control surface. Scripts would live in `~/.config/drake/bundle/`, fully trusted,
without a sandbox: power over safety, for the audience Drake is built for. A bundled
`fzf.lua` would demonstrate the surface and provide interactive search out of the
box.

The intended API, under a `drake.*` namespace:

- **Functions** to navigate, list folders, read and set the selection (including by
  regex or glob), run file operations, undo and redo, switch the view, show status
  messages, bind keys, and add context menu entries, detail columns and previewers.
- **State** as table fields: `drake.cwd`, `drake.view`, `drake.window_id`.
- **Configuration** through `drake.config.get` / `set`, with a script's own settings
  under `ext.<script>.*`.
- **SQL** access to Drake's database, with scripts writing to their own tables.
- **Events** after an operation (`folder_changed`, `selection_changed`,
  `file_op_done`, `view_changed`, `window_opened`, `window_closed`, `startup`,
  `shutdown`).
- **Hooks** before an operation (`before_trash`, `before_move`, `before_copy`,
  `before_rename`, `before_open`) that can cancel it or change its arguments, for
  every adapter: a hook could refuse to trash `*.important` no matter who asked.
- **Timers** (`drake.after`, `drake.every`) and a threading model in which callbacks
  run on the main thread and slow work is handed to `drake.async`.

## Secondary pillars

### Clipboard and drag and drop

Files and images are first-class clipboard citizens. Clipboard and drag and drop are
two transports for the same data and share one encoding layer, so a new format is a
change in one place:

| Format | Purpose |
| --- | --- |
| `text/uri-list` | File paths: the common format between file managers and shells |
| `x-special/gnome-copied-files` | Cut or copy plus the file list; understood by Nautilus, Nemo, Dolphin and Thunar |
| `image/png`, `image/jpeg`, … | Image contents, to paste into an editor or a browser |

Drake writes the system clipboard directly through the Wayland protocol, so its
offers are visible to `wl-paste` and clipboard managers and survive focus changes.
A drag out of Drake offers the same formats; a foreign image drag without a file
becomes a new file in the open folder.

Ctrl+C on an image file copies the file; its pixels go to the clipboard through the
separate **Copy Contents** action. A drop moves unless Ctrl is held or the source
offers only copying, also between filesystems.

### Smart tree

The sidebar is meant to be location-aware: places, network storage, removable
devices, favorites, and Trash as a folder. It shows Home, the XDG user folders, your
favorites and Trash.

Not yet: network storage and removable devices.

### Selection

Selection is forgiving: a wrong key press never loses a previous selection. The
**cursor** (the file being looked at) and the **marks** (the files chosen for an
operation) are separate, and operations act on the marks, or with nothing marked on
the cursor's file. Shallow mode lets the selection follow the cursor like other file
managers; deep mode moves the cursor alone and builds ranges with an additive edge
model. Whenever marks exist, the status bar says so and names a cursor outside them,
so an operation's target is never a surprise. See
[[Selection and Marks|Selection-and-Marks]].

### Select and filter by expression

Not yet: one expression engine is meant to drive both selection and filtering. A
regex would match names, and an SQL-like expression would match metadata, such as
`(type = 'audio' OR type = 'video') AND length >= '20m'`, with the choice to select
the matches or hide the rest. Today, search matches file names ([[Search]]).

### Context menu

Deep but not overwhelming, with the right items always present. A menu acts on what
it was opened for, captured when it opens. A file's menu ends with **Current Folder
›**, so the open folder's own actions stay reachable from the keyboard.

### Path and command bar

One bar serves as address bar and command input, with power users in mind. The path
bar switches between breadcrumbs and an editable entry with fuzzy completion
([[Navigating]]); the search line is a separate row below the file view.

Not yet: a combined bar for paths, commands and expressions.

### Preview

Broad file-type support, aiming beyond Windows Explorer: images, audio, video, PDF,
Markdown, HTML, CSV, office documents and highlighted source code, each with an
explanation when a tool is missing. See [[Preview]].

### Table view

Rich metadata, with per-folder memory of your choices. Drake remembers the sort
column and direction per folder; column widths are shared by all folders. The **Info
column** shows one line of type-specific metadata per row (line counts, image
dimensions, media duration, PDF pages, item counts of folders), computed in the
background and cached. See [[Views]].

### Focus model

Keyboard focus has two levels. **Regions** are the window's bordered areas (header,
sidebar, file view, preview), each its own focus scope; F6 and Ctrl+Tab move between
them, and the region entered flashes an accent ring that fades. Within a region, Tab
and Shift+Tab cycle its controls and wrap at the edges instead of escaping into the
next region: Ctrl+Tab to the region, Tab to the control.

Because Tab cannot escape a region, buttons can be ordinary focus targets: a focused
header button can only Tab to its siblings and never strands you outside the file
view. The test for focusability is "does it ever need the keyboard", not "is it a
button". Navigation and view buttons, activated with Space or Enter, are focusable;
pure pointer shortcuts, such as the shelf's buttons, are not. Selectable text in a
document preview needs the keyboard for copying, so it is focusable; a read-only
image or table is not. Dialogs and menus keep their own focus scopes.
