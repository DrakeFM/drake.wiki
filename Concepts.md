# Concepts

A few ideas run through every part of Drake. Knowing them makes the rest of the
wiki easier to read.

## The window

```
┌───────────────────────────────────────────────────────────────┐
│ Header  [◀ ▶]  [ path / crumbs … ]          [view] [preview]  │
├───────────┬───────────────────────────────────┬───────────────┤
│ Sidebar   │ File view                         │ Preview       │
│ Places    │ Name        Size    Modified Info │  toolbar      │
│ Favorites │ folder/     —       …        …    │  body         │
│ Trash     │ file.txt    4.0 KiB …        …    │               │
│           │                    ┌──────────┐   │               │
├───────────┤                    │ job rows │   │               │
│ Shelf     │                    └──────────┘   │               │
├───────────┼───────────────────────────────────┼───────────────┤
│ shelf bar │ status · mode line                │ preview status│
└───────────┴───────────────────────────────────┴───────────────┘
```

- **Header:** Back and Forward, the path bar (see [[Navigating]]) and buttons for
  the view and the preview.
- **Sidebar:** Home, the XDG user folders, your favorites and Trash. The
  [[Staging Shelf|Staging-Shelf]] sits at its bottom.
- **File view:** the folder's contents, as a detail table or a thumbnail grid
  ([[Views]]).
- **Preview:** the file under the cursor ([[Preview]]).
- **Status bar:** what you are looking at, what is marked, and messages.

## Regions

The header, sidebar, file view and preview are **regions**. Each region is its own
keyboard area: F6 or Ctrl+Tab moves to the next region (Shift+F6 or Ctrl+Shift+Tab
to the previous one), and the region you enter flashes an accent ring. Inside a
region, Tab and Shift+Tab cycle its controls and wrap at the edges instead of
escaping into the next region. In deep mode, Ctrl+Arrow moves to the region in that
direction.

## Cursor and marks

Drake keeps two things apart:

- The **cursor** is the file you are looking at. The preview follows it.
- **Marks** are the files you have chosen for an operation.

File operations act on the marks, or on the cursor's file when nothing is marked.
Whenever marks exist, the status bar says so and names a cursor that lies outside
them, so the target of an operation is never a surprise. Details are in
[[Selection and Marks|Selection-and-Marks]].

## Shallow and deep

Drake has two interaction styles, called **modes**:

- **Shallow** (the default) works like other file managers. Arrow keys move and
  select together; typing a name jumps to it.
- **Deep** is built for working from the keyboard. Its base mode is named
  **normal** in settings and in the status bar. Arrow keys (or `h` `j` `k` `l`)
  move only the cursor and leave marks alone; Space marks; letters are commands,
  and `/` opens a search line. The search line has two further modes, **search**
  and **recursive**, described in [[Search]].

| In the file view | Shallow | Deep (normal) |
| --- | --- | --- |
| Arrows | Move and select | Move the cursor, keep the marks |
| Typing letters | Jump to a matching name | Run commands, such as `j` for Down |
| Ctrl+Arrow | Move the cursor without changing the selection | Move to the region in that direction |
| Shift+Arrow | Select a range from an anchor | Grow a range over the existing marks |
| Ctrl+Shift+Arrow | Nothing | Shrink that range |
| Space | Toggle the mark | Toggle the mark |

Both modes accept the mouse. To start new windows in deep mode, set

```toml
[drake]
mode = "normal"
```

in `drake.toml`. Switching modes inside an open window has no default key; you can
bind the actions `mode.shallow-normal` and `mode.normal-shallow` yourself (see
[[Configuration]]). A dialog or menu must be closed before the mode changes.

Not yet: both modes are meant to reach the same tasks. Shallow has no search line
of its own; filename search is part of deep mode.

## Actions and bindings

Every key Drake reacts to runs a named **action**, such as `file.rename` or
`preview.toggle`. Every key can be rebound, per mode and per region, in
`drake.toml`. The [[Key Reference|Key-Reference]] lists all actions with their
default keys.

## Operations, jobs and undo

Copy, move, rename, create, link and trash are **file operations**. Each one
captures its targets when you start it, so changing folders while it runs does not
change what it acts on. A long operation becomes a **job** with a progress row
floating over the bottom of the file view; it can be cancelled.

Copies, moves, renames, new files and folders, links, link edits, image pastes and
moves to the trash can be undone (Ctrl+Z) and redone (Ctrl+Shift+Z or Ctrl+Y).
Permanent deletion asks first and cannot be undone. Undo history lives for the
session; it is not kept across restarts.

If Drake stops in the middle of an operation (a crash, a power cut), it finds the
interrupted operation on the next start and offers to **Keep** the files as they are
or **Revert** to the state before the operation. See [[File Operations|File-Operations]].

## Helpers

Drake never lets the window wait on the disk. Reading folders, checking paths and
changing files run in a separate helper program, `drake-fsio`, under deadlines.
A folder on a hung network mount therefore cannot freeze the window: Drake reports
that the mount did not answer and stays usable. The deadlines are configurable
under `[timeouts]` ([[Configuration]]).

## The daemon and automation

Each `drake` launch is its own process. The optional `draked` service coordinates
windows and lets other programs drive them, and `drake-mcp` lets an AI assistant
move around in Drake. Both are described in [[Adapters]].
