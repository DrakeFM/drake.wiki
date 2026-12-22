# Roadmap

This page describes where Drake is heading. Nothing here exists yet unless it
says so; the current behaviour is described on the other pages. Plans carry no
dates. Concrete open items are on [[Open Tasks|Open-Tasks]].

## Layout

- **Tabs.** Several locations in one window. Each pane has its own tabs, so the
  later split view gives two tab bars side by side. A tab owns its location,
  history, cursor, marks, scroll, view settings, search and preview; the undo
  history and the staging shelf stay shared by the whole window. Ctrl+Tab and
  Ctrl+Shift+Tab switch tabs (F6 keeps cycling regions), Ctrl+T opens a tab in
  the current folder, Ctrl+W closes it, Alt+1…9 jump to a tab; all keys can be
  rebound. The tab bar appears once a second tab is open.
- **Split view (dual pane).** Two file views side by side in one window, for
  copying and comparing between folders.
- **Multi-folder view.** One view for every listing that shows entries from
  several folders (the trash, the flat view, the recursive search), switchable
  between ungrouped and grouped by folder, with header rows and folding. The
  trash is grouped by default, one group per trash, so files trashed on other
  disks (which the freedesktop specification puts into that disk's own trash)
  show in the sidebar's Trash too.

## Previews

- **Markdown link hover** in the rendered preview: show where a link leads
  before it is followed.
- **Back and Forward inside the preview**, for links followed in a rendered
  document.

## Staging shelf

Next steps for the [[Staging Shelf|Staging-Shelf]]:

- folders on the shelf, with their own review of undo and redo for folder
  transfers that carry nested entries;
- more ways in: a key, an "Add to shelf" menu item, adapters;
- dragging entries out of the shelf;
- a third action next to Copy here and Move here;
- marking entries whose file has gone;
- keyboard access, with a place in the [[Focus Protocol|Focus-Protocol]].

## Adapters and automation

- **A more complete MCP server**, reaching what the GUI can do through the shared
  commands and the visible window's history, never around them.
- **A command line that drives a running Drake**: opening a path in a running
  window, bringing it to the front, and picking a folder or file with the
  result printed on exit, so `cd "$(drake --pick-dir)"` works.
- **A scripting adapter (Lua)** using the same commands, events and snapshots as
  every other adapter, with event subscriptions and pre-dispatch hooks
  (`before_trash`, `before_move`) that see commands from every adapter. Script
  commands would travel through one reserved extension command, keeping the
  built-in vocabulary closed and type-checked. Whether extensions run fully
  trusted or sandboxed is open.
- **A file chooser** built on Drake's views.

## Execution model

- **Deferred decisions**: effects that hand a question to the person (for
  example a name clash) without blocking the transfer, through the existing
  `Deferred` lifecycle state.
- **A bounded quarantine** for work stuck past its deadline where no killable
  child is possible, so a lane keeps its capacity and an overloaded system says
  so.
- **Isolation of risky decoders** in child processes across all preview formats.

## Testing and platforms

- **Wayland suites on more compositors than Sway**: GNOME, Hyprland, niri and
  others. A Wayland client cannot size or place its own floating window, so each
  compositor needs its own way to do that.
- **A test matrix in virtual machines** across distributions, compositors and
  filesystems. Drake is developed and tested on Arch Linux under Wayland; other
  distributions and compositors are untested so far.

## Documentation

- **The [[Key Reference|Key-Reference]] page generated from the binding
  catalogue**, so it can never disagree with the shipped defaults.

## Open design questions

- **Visual identity.** The reference bar is set (Windows Explorer's interaction
  quality; dark-first, calm, information-dense); a visual reference beyond it is
  not chosen.
- **Start-up state.** Whether to remember the last location, layout and window
  size. Today per-folder sort, column widths, shelf height and preview width are
  remembered; the start-up location is not.
- **Scripting sandbox.** Fully trusted extensions, or a sandbox per extension.
