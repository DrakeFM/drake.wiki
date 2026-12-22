# Views

Drake shows a folder in one of two views: the **detail view**, a table of rows, and
the **thumbnail view**, a grid of tiles. **F4** switches between them (once per key
press; holding F4 does not flicker back and forth). Both share the same listing,
marks, cursor and sort order, so switching keeps your place.

## Detail view

### Columns

| Column | Shows |
| --- | --- |
| Name | The file name |
| Size | Binary units with one decimal (`4.0 KiB`); an em dash for zero |
| Modified | `YYYY-MM-DD HH:MM` in the system time zone (`TZ`, else `/etc/localtime`, read once at start), with daylight saving time as it was on that date; an em dash when unknown |
| Type | A friendly name (`PNG image`), or the raw content type (`image/png`) with `[columns] raw_types = true` |
| Info | One line of type-specific detail: item count of a folder, line count of a text file, image dimensions (`1920 × 1080 px`), media duration, PDF page count |
| Git | The file's Git status in a repository (see below) |
| ACL | Owner, group and mode (`owner:group rwxr-xr-x 755`); `+` marks an extended or default ACL, `?` that it could not be read |
| Folder | In the flat view only: where the entry lives |

`[columns] order` sets which columns appear and in which order; a column not listed
is hidden. The default is `["name", "size", "mtime", "type", "info", "git"]`; ACL
is opt-in.

Size, Modified and Info fill in as Drake reads them, without blocking the list.
Info uses `ffprobe` for media durations and `pdfinfo` for PDF pages when they are
installed; a missing or slow tool leaves the cell empty. Info values are cached.

For a link to a file, Size and Type describe the target while Modified belongs to
the link itself. A broken link shows as **Broken link**.

### Sorting

Click a column header to sort by it; click it again to reverse. From the keyboard,
Tab moves from the list into the headers, Left and Right move between them, and
Space or Enter sorts by the focused one; Tab returns to the list.

- Names sort case-insensitively in natural order: `storm_2` comes before
  `storm_10`.
- Folders come first in either direction (`[view] folders_first`, on by default).
- Equal values keep the folder's listing order.
- Drake remembers the sort per folder. A folder with no saved sort uses Name,
  ascending.
- Sorting by Size or Modified reads those values for every row first, in the
  background.
- A flat view's sort is not saved as the folder's preference, and search results
  stay in the order they were found.

### Column widths

Columns fit their content when a folder opens. Drag a separator in the header to
resize; double-click it to fit that column again. Drake stores only widths you set
by hand; they apply to every folder and every open window, and survive restarts.
When the window is narrow, columns shrink evenly down to a minimum, and columns
after Name may then scroll horizontally.

### Row spacing

`[view] density` sets the padding above and below each row: `"compact"`,
`"normal"` (default) or `"wide"`.

## Thumbnail view

The grid fits as many columns as the width allows and never scrolls sideways.
Names wrap over at most two centred lines. **Ctrl+scroll** makes the tiles larger
or smaller; `[thumbnails] cell_px` (64 by default) is the starting size.

Images get thumbnails; videos too, when `ffmpegthumbnailer` is installed.
Thumbnails are shared with other applications through the freedesktop thumbnail
cache in `~/.cache/thumbnails/`. Decoded thumbnails stay in memory up to
`[thumbnails] cache_entries` (128, about 1 MB each).

## Hidden files and the flat view

**Ctrl+H** shows or hides dot files. **Ctrl+B** shows the flat view: every entry
below the current folder in one list; see [[Navigating]].

## Refresh

Drake watches the open folder and updates rows as files appear, change and
disappear. **F5** reloads the folder by hand. A reload keeps your marks, cursor
and focus; an open rename editor delays it until you finish renaming. If reading
the folder fails, the rows already shown stay and the status bar says why.

## Window layout

The file area takes the window's extra width. The sidebar keeps a width fitted to
its content and slides away when the file list would get narrower than
`[sidebar] min_file_view_px` (250 px by default, from a narrow window or a wide
preview alike; 0 disables this). It comes back when there is room again. While you
drag the sidebar's divider yourself, it does not hide.

The preview panel's width, column widths and the shelf height are remembered across
windows and restarts. See [[Preview]] for the preview's width steps and theater
mode.

## Status bar

The status bar below the file view shows, in this order of priority:

1. **Messages:** warnings and errors from what you just did. A message stays
   `[status] message_secs` (6 s by default), longer while the pointer is on it.
   Long messages are shortened in the middle, with the full text in the tooltip;
   clicking copies it. Some messages carry one action button.
2. **Context:** the cursor's file with nothing marked; otherwise the marks and a
   cursor outside them; in a flat view, counts and why a list is incomplete.

The item count reads like `45 items (6 visible, 39 hidden)`; `[status]
visible_symbol` and `hidden_symbol` replace the words, for example with Nerd Font
glyphs.

Job rows float above the status bar over the end of the list instead of pushing it
up. The mode indicator (NORMAL, SEARCH, RECURSIVE) and the search line have their
own row.

## Git

In a Git repository, the status bar shows the branch as `[main]`, or `[!main]` when
the working tree has changes, and the Git column shows a marker per file:

| Status | Default marker |
| --- | --- |
| staged | `*` |
| modified | `!` |
| deleted | `x` |
| untracked | `?` |
| renamed | `>` |
| conflict | `≠` |
| clean | (none) |

Set your own markers under `[git.symbols]`. Staged status wins over worktree
status. Drake runs the `git` command in the background and never writes to the
repository: every call uses `--no-optional-locks`, so even status queries leave the
index untouched. Without `git`, or outside a repository, the column and branch are
empty.
