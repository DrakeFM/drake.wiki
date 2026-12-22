# Selection and Marks

The **cursor** is the file you are looking at; **marks** are the files you have
chosen for an operation. In shallow mode they usually move together, as in other
file managers. In deep mode the cursor moves alone and marks stay where you put
them, so you can look at other files without losing a collected selection.

## What an operation acts on

- File operations (copy, cut, trash, delete, …) act on the marks, or on the
  cursor's file when nothing is marked.
- Open (Enter) and Rename (F2) act on the cursor's file, even when it lies outside
  the marks. The status bar names a cursor outside the marks, so you can see this
  before you press the key.
- A context menu acts on what it was opened for: right-clicking inside the marks
  keeps them and acts on all of them; right-clicking outside selects the clicked
  row and acts on it.
- Outside the file view there is no cursor fallback: with focus in the sidebar,
  Delete does not trash the file under the file view's cursor.

Targets are captured the moment you start an action. Navigating, moving focus or
changing marks afterwards does not redirect it.

## Keyboard

| Key | Shallow | Deep (normal) |
| --- | --- | --- |
| Arrows, Home, End, Page Up/Down | Move the cursor and select the file | Move the cursor only (`h` `j` `k` `l` too) |
| Ctrl+Arrow, Ctrl+Home/End/Page Up/Down | Move the cursor only | Ctrl+Arrow moves between regions; Ctrl+Home/End/Page keys move the cursor |
| Shift+Arrow, Shift+Home/End/Page Up/Down | Select a range from the anchor to the cursor, replacing the selection | Grow a bulk range (also Shift+H/J/K/L) |
| Ctrl+Shift+Arrow, … | — | Shrink the bulk range (also Ctrl+Shift+H/J/K/L) |
| Space (with or without Ctrl/Shift) | Toggle the mark of the cursor's file | Toggle the mark of the cursor's file |
| Ctrl+A, Ctrl+/ | Select all | Select all |
| Ctrl+Shift+A, Ctrl+\\ | Select none | Select none |
| Escape | Clears type-ahead, a pending cut and the selection | The same |

### Bulk ranges (deep mode)

Shift+movement in deep mode builds a **bulk range** with two edges:

- The first Shift+step marks the cursor's file and the next one.
- Each further Shift+step moves the outer edge in that direction.
- Ctrl+Shift+step removes from the opposite edge, one row at a time. It only
  removes marks this range added, and it always leaves at least one row; Space can
  unmark that one.
- Growing into a block of already marked files absorbs the whole block up to its
  far edge; merely touching it does not.

By default a bulk range adds to the marks you already have.
`[selection] additive_bulk = false` makes it replace them instead.

Releasing Shift keeps the range open, so you can continue growing it later.
Reloading, sorting, filtering or another cursor or mark action closes it; the next
Shift+step then starts a new range.

## Mouse

| Gesture | Effect |
| --- | --- |
| Click | Select the item; the cursor follows |
| Ctrl+click | Toggle the item's mark |
| Shift+click | Shallow: select the range from the anchor. Deep: edit the bulk range, keeping its other edge |
| Ctrl+Shift+click | Deep: unmark toward the clicked row |
| Click on empty space | Clear the marks (a column header is not empty space) |
| Drag from a marked item | Drag all marked items |
| Drag from an unmarked item | Drag that item only |
| Rubber band on empty space | Select the items it covers |

Pressing an already selected item without modifiers keeps the selection until you
release the button, so you can drag the whole marked set.

## When files change

Drake keeps the cursor on its file across reloads, sorting and renames. When the
file disappears, the cursor moves to the nearest surviving unmarked neighbour. If
the file is still there but hidden by the current filter (for example a dot file
with hidden files off), Drake tells you where it went instead of jumping to a
neighbour.

Marks you change after a reload began are never overwritten by the reload. A
rename keeps the renamed file marked and under the cursor.

After a move to the trash, files that could not be trashed stay marked, so you can
see what is left and act on it.

## Marks in search results

In a recursive search, marks belong to the search: a changed term can hide a marked
hit without unmarking it. Hidden marks still count for operations, and the status
bar mentions them. See [[Search]].

## Status bar

With nothing marked, the status bar names the cursor's file. With marks, it shows
how many are marked and names a cursor that lies outside them. In a recursive
search it also counts marked hits the current term hides.

Not yet: selection changes cannot be undone; undo covers file operations only.
