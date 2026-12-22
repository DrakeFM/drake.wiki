# Staging Shelf

The shelf collects files and folders from different places so you can copy or move
them somewhere together later. Adding something to the shelf does not copy or move
it; the shelf only remembers the path.

## Using the shelf

The shelf sits at the bottom of the sidebar. When it is empty it shows "Drop files
here".

1. Drag files or folders from the file view (or another application) onto the
   shelf. Each path appears once, in the order you added it.
2. Go to the destination folder.
3. Press **Copy here** or **Move here** on the shelf to transfer everything, or use
   the same buttons on a single entry to transfer just that one.

A transfer goes through the normal paste flow, including the conflict dialog (see
[[File Operations|File-Operations]]), and it is undoable.

Each entry also has a **Remove from shelf** button. **Clear** empties the whole
shelf after asking; the files stay where they are. Hovering an entry shows its full
path.

The shelf's controls are for the mouse; they are not part of the keyboard focus
order.

## After a transfer

`[shelf] after` decides what happens to the transferred entries:

| Value | Effect |
| --- | --- |
| `"clear"` (default) | The entries leave the shelf |
| `"keep"` | The entries stay; moved entries follow the files to their new place |

`after_copy` and `after_move` override `after` for copies or moves alone. The
setting in force when the transfer starts applies, even if you change it while the
transfer runs.

When files on the shelf are moved, renamed or deleted by other operations, the shelf
follows them: moved paths are updated, deleted ones removed.

## Undo

Undoing a shelf transfer can bring the entries it took off back onto the shelf.
`[shelf] undo_restore` decides:

| Value | Effect |
| --- | --- |
| `"add"` (default) | Put them back, with a status message whose **Remove** button takes them off again |
| `"ask"` | Ask (**Add them back** or **Leave shelf as is**) when the shelf already holds other entries |
| `"leave"` | Leave the shelf alone |

Redo takes the entries off again.

## Storage

The shelf is shared by all Drake windows and survives restarts. It is stored in
`$XDG_STATE_HOME/drake/shelf` (normally `~/.local/state/drake/shelf`); a change in
one window shows up in the others. Drag the divider above the shelf to change its
height; the height is remembered too.
