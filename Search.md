# Search

Drake has three ways to find things:

- **Type-ahead** in shallow mode: type a name in the file view to jump to it.
- **The search line** in deep mode: `/` searches file names in the current folder,
  `//` searches the whole tree below it.
- **Find in preview:** Ctrl+F searches the text of the previewed document; see
  [[Preview]].

All keys below are the shipped defaults; every one can be rebound
([[Key Reference|Key-Reference]]).

## Type-ahead (shallow mode)

In shallow mode, typing in the file view jumps to the first name that matches and
selects it. Keep typing to refine. After a pause of `[typing] type_ahead_ms`
(800 ms by default) the next key starts a new search; after a key that matched
nothing, the pause is `type_ahead_miss_ms` (300 ms). Escape clears it.

## The search line (deep mode)

In deep mode, press `/` in the file view. A search line opens at the bottom of the
window and the status indicator shows **SEARCH**. As you type, the cursor jumps to
the best fuzzy match among the names in the folder, and matching characters are
highlighted.

| Key | In the search line |
| --- | --- |
| Down, Tab | Next match |
| Up, Shift+Tab | Previous match |
| Enter | On a folder: enter it; the line stays open and empty for the next step. On a file: confirm (the cursor stays on it and you are back in normal mode) |
| Shift+Enter | Always confirm, also on a folder (the cursor lands on it without entering) |
| BackSpace on the empty line | Go back to the folder the line entered last |
| `/` on the empty line | Switch to recursive search below this folder |
| Escape | Cancel: drop the term and return to where the search started |

Matches wrap around at the end of the list. After you confirm, the term stays
highlighted, and in the file view `n` and Shift+N jump to the next and previous
match.

Enter on a file deliberately confirms instead of opening it. To open file matches
directly, bind `mode.search-open.file` (open and close the line) or
`search.open.file` (open and keep the line); both are unbound by default. For
example, to open files with Enter and keep Shift+Enter for confirming:

```toml
[bindings.search.search-line]
"mode.search-open.file" = "Return"
"mode.search-confirm.file" = "Shift+Return"
```

A step into a folder counts only once the folder has opened. If it fails, the line
and your earlier steps stay as they were.

By default the line closes when focus leaves it (`[search] end_on_focus_leave`).
Switching to another window alone does not close it.

## Recursive search

Press `//` in the file view (or `/` on an empty search line). The indicator shows
**RECURSIVE** and the line waits for a term; nothing is walked until you type.
Results stream in as Drake walks the tree, in the order it finds them, nearer
entries first: the walk is breadth-first, so a folder's entries come before those
of its subfolders.

| Key | In the recursive line |
| --- | --- |
| Down, Tab / Up, Shift+Tab | Next / previous hit |
| Enter | On a folder hit: make it the new root, the line staying open and empty. On the empty line: show the flat view of this folder. On a file hit: confirm, keeping the hit list |
| Shift+Enter | Always confirm, keeping the hit list |
| BackSpace on the empty line | Back to the previous root; at the first root, back to the plain search line |
| Escape | Cancel |

After you confirm, the hit list stays in the file view in normal mode, so you can
mark hits and run operations on them. `//` reopens the line over it. F5 does not
reload a hit list (it would mean searching again); Escape returns to the folder.
File operations you run on hits update the list, and undoing them restores the
rows.

### Term syntax

A recursive term matches paths below the current folder:

| Term | Matches |
| --- | --- |
| `report` | Any entry whose name matches `report` |
| `/src` | `src` directly below the search root |
| `src/main` | `main` somewhere below a folder matching `src` |
| `src//main` | `main` directly inside a folder matching `src` |
| `build/` | Folders only |
| `a\|b` | Either `a` or `b` |

Use `\|` for a literal bar and `\\` for a literal backslash. Apostrophes, carets,
exclamation marks and spaces have no special meaning. Malformed terms such as
`src//` or `a||b` are reported in the status bar rather than guessed at.

`[recursive] match` chooses how one segment is compared:

| Value | Meaning |
| --- | --- |
| `"mixed"` (default) | Fuzzy for an alternative without `/`, substring for one with `/` |
| `"fuzzy"` | The characters in order, gaps allowed |
| `"substring"` | One contiguous piece of the name |

### Limits and the status bar

The walk keeps at most `[recursive] max_entries` entries (200 000 by default).
When it stops there, the status bar says so, and what was collected stays
searchable. Folders that could not be read, invalid terms and an interrupted match
are reported too.

Links inside the tree are listed but not followed. If the search root itself is a
link, Drake searches the folder it points to. The walk crosses into other mounted
filesystems but skips pseudo-filesystems such as `/proc`.

### Marks in a hit list

Marks you set in recursive search belong to the search and survive a changed term
that hides the marked hits. Hidden marks still count for operations, and the status
bar mentions them. Escape first clears the marks, then leaves the hit list.

### zoxide

If [zoxide](https://github.com/ajeetdsouza/zoxide) is installed and
`[zoxide] query` is on (the default), a recursive search first shows the folders
zoxide knows below the current folder, in zoxide's order, then the walk's hits.
If zoxide fails or is slow, the walk alone continues.

`[zoxide] add = true` (off by default) tells zoxide every folder you enter in Drake
(`zoxide add`), so zoxide learns from Drake as it does from your shell. This is the
one place Drake writes outside its own files, and it does so only through zoxide's
own command.

## Letter case

`[search] case` applies to the search line and recursive search:

| Value | Meaning |
| --- | --- |
| `"smart"` (default) | All lowercase ignores case; one uppercase letter makes the whole term case-sensitive (like Vim's smartcase) |
| `"insensitive"` | Always ignore case |
| `"sensitive"` | Always match case |
