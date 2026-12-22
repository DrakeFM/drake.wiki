# File Operations

Every operation captures its targets when you start it (see
[[Selection and Marks|Selection-and-Marks]]); changing folders while it runs does
not change what it acts on.

| Key | Action |
| --- | --- |
| Ctrl+C / Ctrl+X / Ctrl+V | Copy, cut, paste files |
| F2 | Rename |
| Delete | Move to the trash |
| Ctrl+Delete | Delete permanently (asks first; no undo) |
| Ctrl+Z | Undo |
| Ctrl+Shift+Z, Ctrl+Y | Redo |
| Menu, Shift+F10 | Context menu |

## The context menu

Right-click a file or folder, or press Menu or Shift+F10 in the file view. Menus
open on what they were opened for and act on it. Depending on the item:

- **Open**, **Open with ›**
- **Rename**, **Edit link…** (on a symbolic link)
- **Show in Folder** (in a flat view or search results)
- **Open in Terminal** (on a folder)
- **Cut**, **Copy**, **Copy Contents** (on a file), **Paste** (into a folder)
- **New ›** Directory, File, Symlink…, Hardlink… (on a folder)
- **Move to Trash**
- **Pin to Favorites** (on a folder)
- **Current Folder ›**: the same actions for the open folder, so they stay
  reachable from the keyboard while a file is selected

Right-clicking empty space opens the folder's own menu. In menus, Up and Down move,
Right opens a submenu, Left goes back, Enter chooses, Escape closes a submenu or
the menu, and typing a letter jumps to the next row starting with it.

## Copy, move and conflicts

Paste copies or moves the clipboard's files into the open folder (or into the
folder whose menu you used). Before anything starts, Drake checks for name clashes
and asks once for all clashing items:

| Choice | Effect |
| --- | --- |
| Skip | Leave the clashing items out |
| Keep both | Give each incoming item a numbered name |
| Replace / Merge | Replace clashing files (the old ones are kept for undo) and merge clashing folders, keeping the destination's other entries. The button reads **Replace** when only files clash, **Merge** when only folders clash, and **Replace and merge** when both do |

Cancelling the dialog starts nothing. Pasting into the same folder makes a copy
under a new name. Moving an item to the folder it is already in does nothing. A
folder cannot be copied or moved into itself or one of its subfolders.

Moves on the same filesystem are renames; across filesystems Drake copies, then
removes the source. Symbolic links are copied as links; Drake never follows a link
inside a folder it copies.

Cancelling a running copy or move rolls back what it had done so far.

## The clipboard

Copy and cut put the files on the system clipboard as a file list
(`text/uri-list` and `x-special/gnome-copied-files`), which other file managers
and many applications understand. Paste reads the system clipboard, so files
copied in another application paste in Drake too. An image on the clipboard (for
example a screenshot) pastes as a new file: Drake asks for a name (default
`pasted-image`) and never overwrites an existing file. Paste is undoable.

**Copy Contents** puts a file's bytes on the clipboard instead of its path, for
pasting an image into an editor or a text into a browser. It works for files up to
16 MiB and does not change Drake's file clipboard.

In text fields (rename, path bar, search line), Ctrl+C, Ctrl+X and Ctrl+V edit
text as usual.

## Drag and drop

Dragging files inside Drake moves them; hold Ctrl to copy. Other applications may
offer copying only. You can drop:

- on a folder in the file view (it is highlighted while the pointer is over it),
- on empty space in the file view (into the open folder),
- on a crumb of the path bar (into that folder),
- on a folder in the sidebar, or on Trash to move the files to the trash,
- between favorites in the sidebar, to pin a folder without moving anything,
- on the [[Staging Shelf|Staging-Shelf]], to collect paths.

An image dragged from a browser without a file behind it is saved into the open
folder as a new file, as with pasting an image.

## Creating files, folders and links

**New › Directory** and **New › File** create `new-folder` or `new-file.txt` (or a
numbered name if that exists) and open the rename editor on it: the whole name for
a folder, the part before the extension for a file.

**New › Symlink…** and **New › Hardlink…** open a form:

- **Target:** the file the link points to, with the same completion as the path
  bar. A relative target is resolved from the link's folder. A symbolic link stores
  the target exactly as you typed it.
- **Name:** filled from the target's name until you edit it; if that name exists,
  Drake numbers it and says so.

Create stays disabled while the name is invalid or taken. A missing target is only
a note for a symbolic link ("the link will be broken") but blocks a hard link, and
folders cannot be hard-linked.

**Edit link…** on a symbolic link opens the same form for the existing link:
change where it points, its name, or both. The edit is undoable.

## Rename

F2 renames the cursor's file (or the row whose menu you used), whatever else is
marked. The detail view edits the name in place; the thumbnail view uses a small
popover. In the detail view, clicking the name of the only selected item again
starts renaming too.

| Key | While renaming |
| --- | --- |
| Enter | Keep the new name |
| Up / Down | Keep the new name and move to the previous / next row |
| Escape | Cancel |

An empty or unchanged name cancels. On a case-insensitive filesystem a rename that
only changes letter case (`photo.jpg` → `Photo.JPG`) works too.

## Trash and permanent delete

**Delete** moves the targets to the trash as one undoable step. It never silently
turns into permanent deletion. If the trash cannot take some items (no trash on
that filesystem, a disk that stopped responding), Drake stops and offers:

- **Retry** the remaining items,
- **Delete** them permanently,
- **Leave them**.

What was already trashed stays one undo entry. Undo puts the files back where they
were.

**Ctrl+Delete** deletes permanently. The confirmation lists every target ("This
cannot be undone.") and names marked files away from the cursor. There is no undo:
pressing Ctrl+Z right afterwards says "Can't undo a permanent delete — you were
warned." rather than undoing an older action. Cancelling a running delete cannot
bring back what is already gone.

## Jobs and progress

An operation that takes longer than `[jobs_bar] job_grace_ms` (250 ms) gets a row
floating over the bottom of the file view, with the current file, progress and a
cancel button. Every running job stays visible; the list is not truncated.
Cancel is a request: the job stops and rolls back as far as it can, which may take
a moment.

Closing a window with running jobs asks first. **Close & cancel jobs** closes the
window at once while the jobs finish rolling back in the background. Once no window
is left, cancelled jobs get `[jobs] shutdown_grace_secs` (30 s) to finish; whatever
is still unfinished is offered for recovery at the next start.

## Errors

Error messages name the operation and the paths involved, in plain language where
the cause is known. When a helper times out in the middle of a change, Drake says
that the outcome is unknown instead of claiming success or failure.

## Recovery after a crash

Copies, moves and trash operations keep a journal while they run. If Drake stops
in the middle of one, the next start shows "Checking for interrupted
operations…" and offers, per operation:

- **Keep:** accept the files as they are and discard the recovery backups.
- **Revert:** restore the state before the operation where it is clear which files
  belong to it. If a path is occupied, Drake keeps the journal and backup so you can
  resolve it by hand.

Escape decides later; Drake asks again at the next start. Permanent deletion has no
journal and no recovery.

## Undo and redo

Ctrl+Z undoes the last file operation and Ctrl+Shift+Z or Ctrl+Y redoes it.
Undoable: copy, move, rename, new file or folder, symbolic and hard links, link
edits, image paste and trash. Not undoable: permanent delete. History is kept for
the session only. A new operation after an undo starts a new branch of the history
without destroying the old one; on the surface, undo and redo stay linear.

Not yet: a timeline view that draws the whole history tree and lets you jump to
any point in it.
