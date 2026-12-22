# Navigating

## Opening Drake

```sh
drake                       # your home folder
drake ~/Documents           # a folder
drake ~/Documents/notes.md  # the file's folder, with the file selected
drake --select ~/notes.md   # the same, stated explicitly (for scripts)
drake -- -weird-name        # a path that starts with "-"
```

A new window always opens on a usable folder. If the path you give cannot be used,
Drake opens your home folder instead and says why in the status bar:

| You asked for | Drake opens | Status bar |
| --- | --- | --- |
| An existing folder | That folder | — |
| A file | Its folder, with the file selected | — |
| A path that does not exist | Home | "… does not exist; opened ~ instead" |
| A folder you may not read | Home | "… is not readable; opened ~ instead" |
| Something that is neither a folder nor a file | Home | "… is not a directory; opened ~ instead" |
| A folder on a mount that does not answer | Home | "… timed out (unreachable mount?); opened ~ instead" |
| A path Drake could not check | Home | "Couldn't check … (Drake couldn't start a helper); opened ~ instead" |

If Home itself is unusable, Drake opens `/`.

Drake does not walk up to the nearest existing parent of a missing path. It opens
exactly what you asked for, the folder of a file you asked for, or Home, so you
never land in a folder you did not choose without being told.

This fallback applies only when a window opens. Inside an open window, a failed
navigation reports the error and leaves you where you were.

## Moving between folders

| Key | Action |
| --- | --- |
| Enter | Open the item under the cursor: enter a folder, open a file in its default application |
| BackSpace, Alt+Left, mouse button 8 | Back |
| Alt+Right, mouse button 9 | Forward (in deep mode also Ctrl+BackSpace in the file view) |
| Alt+Up | Up to the parent folder |
| F5 | Reload the folder |
| Ctrl+H | Show or hide dot files |

Opening checks the item first: a folder, or a link to one, is entered; a file goes
to its default application through `xdg-open`. If the check fails, Drake reports
why and does neither.

Back and Forward only move once the folder they lead to has been checked. A folder
in the history that has disappeared is reported, and you stay where you are.

When `[view] collapse_link_loops` is on (the default), entering a folder link that
points back to one of its own ancestors opens that real folder instead of growing
the path `dir/link/link/…` without end.

## The path bar

The path bar shows the current folder as clickable **breadcrumbs**. When the
window is too narrow, the leading folders move into an overflow button. Right-click
a crumb to pick one of its sibling folders. After the last crumb, a dimmed
suggestion offers a subfolder: scroll over it to cycle through the subfolders and
click it to enter one.

Press **Ctrl+L** (or click the empty part of the bar) to edit the path. Editing
starts with the current folder and a trailing slash, ready to suggest its
children. The suggestion appears as dimmed text after what you typed; it does not
replace your text until you accept it.

| Key | In the path entry |
| --- | --- |
| Tab | Accept the suggestion and keep editing; a folder gets a trailing slash so its children are suggested next |
| Right | Accept the suggestion when the caret is at the end and nothing is selected |
| Down, Shift+Tab | Next suggestion |
| Up | Previous suggestion |
| Ctrl+BackSpace | Remove the last path segment |
| Enter | Go to the highlighted suggestion or the typed path |
| Escape | Stop editing and return to the file view |

Suggestions are fuzzy: typing `dwn` after `~/` can suggest `Downloads/`. A typed
path to a file opens its folder with the file selected. `~` expands to your home
folder, and local `file://` URIs are accepted. Empty input does nothing.

## The sidebar

The sidebar lists:

- **Home** and the XDG user folders: Desktop, Downloads, Documents, Music,
  Pictures and Videos.
- **Favorites:** folders you pinned. Pin a folder with **Pin to Favorites** in its
  context menu, or **Pin This Folder to Favorites** from the open folder's menu, or
  drag a folder into the gap between favorites. Drag favorites to reorder them;
  remove one with **Remove from Favorites** in its context menu. Favorites are
  stored in `$XDG_CONFIG_HOME/drake/bookmarks` (normally
  `~/.config/drake/bookmarks`), beside `drake.toml`.
- **Trash.** Dropping files on Trash moves them to the trash.

A favorite whose folder has gone missing is hidden only once Drake has confirmed
that it is gone; a slow or unanswering mount keeps it visible.

In the sidebar, Up and Down move (wrapping at the ends), Tab and Shift+Tab jump
between the groups, and Enter or Space opens the focused entry.

When the window gets narrow, the sidebar slides away so the file list keeps at
least `[sidebar] min_file_view_px` (250 px by default; 0 keeps the sidebar always
shown). See [[Views]].

## Open in Terminal and Open with

**Open in Terminal** (on a folder's context menu) starts a terminal in that folder.
Drake uses `$TERMINAL` if it is set, otherwise the first of `foot`, `kitty`,
`alacritty`, `wezterm`, `ghostty`, `gnome-terminal`, `konsole` and `xterm` found on
`PATH`, otherwise `$TERM` if that names a program on `PATH`. For the terminals it
knows, Drake passes the folder with the terminal's own working-directory option.

**Open with** lists the installed applications in a filterable picker. For a single
file type, the recommended applications come first, with the default one marked
and preselected; otherwise the list is alphabetical.

## Flat view

**Ctrl+B** shows every file and folder below the current folder in one list, with
a **Folder** column after Name that shows where each entry lives. The status bar
counts entries as they arrive and says when the list is complete, cut off at
`[flat] max_entries` (50 000 by default), or incomplete because a folder could not
be read. Entering another folder ends the flat view.

**Show in Folder** on an entry in a flat view or a search result opens the entry's
own folder with the entry selected.
