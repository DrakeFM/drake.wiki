# Key Reference

This page lists every action Drake binds and its default keys, as shipped in
**Drake v0.1.0**. It is built from the binding catalogue in the code
([`catalogue.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake/src/core/binding/catalogue.rs),
[`defaults.toml`](https://github.com/DrakeFM/drake/blob/main/crates/drake/src/core/binding/defaults.toml)
and [`modes/*.toml`](https://github.com/DrakeFM/drake/tree/main/crates/drake/src/core/binding/modes)),
which is the source of truth; the commented template `drake.toml` lists the same
defaults.

**Every key can be rebound**, per mode and per region; see
[[Configuration]].

Keys are written as in the catalogue: modifiers, then a GDK key name. `Return` is
Enter, `KP_Enter` the keypad Enter, `space` and `KP_Space` the Space bar and keypad
Space, `slash` and `backslash` the `/` and `\` keys. `Shift+slash` is there because
`/` is Shift+7 on German keyboards.

## Modes and scopes

- **Modes:** `shallow` (the default), `normal` (deep Drake), and its two children
  `search` and `recursive`, which inherit normal's keys. See [[Concepts]].
- **Scopes:** the region or field that has focus. A scope inherits the keys it does
  not set from the scope around it; the window-wide scope is the outermost.
- **Families:** an action without keys of its own inherits its family's keys, for
  example `cancel.theater` from `cancel` or `copy.selection` from `copy`.

## Window-wide

These work wherever focus is, unless a region or field below uses the key for
something else.

| Action | Default keys | What it does |
| --- | --- | --- |
| `history.undo` | `Ctrl+Z` | Undo the last file operation |
| `history.redo` | `Ctrl+Shift+Z`, `Ctrl+Y` | Redo |
| `path-bar.edit` | `Ctrl+L` | Edit the location in the path bar |
| `view.hidden` | `Ctrl+H` | Show or hide dot files |
| `view.flat` | `Ctrl+B` | Flat view of the folder's tree |
| `nav.back` | `BackSpace`, `Alt+Left` | Back |
| `nav.forward` | `Alt+Right` | Forward |
| `nav.up` | `Alt+Up` | Parent folder |
| `file.rename` | `F2` | Rename the item under the cursor |
| `view.refresh` | `F5` | Reload the folder |
| `file.trash` | `Delete` | Move to the trash |
| `copy` | `Ctrl+C` | Copy files (in text fields: text) |
| `cut` | `Ctrl+X` | Cut files |
| `paste` | `Ctrl+V` | Paste files |
| `view.mode` | `F4` | Detail ⇄ thumbnail view, once per press |
| `preview.toggle` | `F3` | Open or close the preview, on release of a tap |
| `preview.width.wider` | `Left` while `F3` is held | Widen the preview one step |
| `preview.width.narrower` | `Right` while `F3` is held | Narrow the preview one step |
| `preview.theater` | `Shift+F3` | Theater mode |
| `find` | `Ctrl+F` | Find in the previewed document |
| `region.next` | `F6`, `Ctrl+Tab` | Next region |
| `region.previous` | `Shift+F6`, `Ctrl+Shift+Tab` | Previous region |
| `cancel` | `Escape` | Cancel or close, depending on focus |
| `confirm` | `Return`, `KP_Enter` | Confirm or open, depending on focus |
| `confirm.control` | `space` | Activate the focused button |

Deep mode (`normal`, `search`, `recursive`) adds:

| Action | Default keys | What it does |
| --- | --- | --- |
| `region.up`, `region.down`, `region.left`, `region.right` | `Ctrl+Up`, `Ctrl+Down`, `Ctrl+Left`, `Ctrl+Right` | Move to the region in that direction |
| `arrow.down`, `arrow.up` | `Ctrl+J`, `Ctrl+K` | Act as Down / Up wherever focus is |

## File view

| Action | Shallow | Deep (normal) | What it does |
| --- | --- | --- | --- |
| `move.up`, `.down`, `.left`, `.right` | `Up`, `Down`, `Left`, `Right` | — | Move the cursor; the selection follows |
| `move.first`, `.last`, `.page-up`, `.page-down` | `Home`, `End`, `Page_Up`, `Page_Down` | — | The same, by edge or page |
| `cursor.up`, `.down`, `.left`, `.right` | `Ctrl+Up`, `Ctrl+Down`, `Ctrl+Left`, `Ctrl+Right` | `Up`/`k`, `Down`/`j`, `Left`/`h`, `Right`/`l` | Move the cursor only; marks stay |
| `cursor.first`, `.last` | `Ctrl+Home`, `Ctrl+End` | `Home`/`Ctrl+Home`, `End`/`Ctrl+End` | Cursor to the first / last item |
| `cursor.page-up`, `.page-down` | `Ctrl+Page_Up`, `Ctrl+Page_Down` | `Page_Up`/`Ctrl+Page_Up`, `Page_Down`/`Ctrl+Page_Down` | Cursor one page up / down |
| `select.extend.up`, `.down`, `.left`, `.right` | `Shift+Up`, `Shift+Down`, `Shift+Left`, `Shift+Right` | — | Select from the anchor to the new cursor |
| `select.extend.first`, `.last`, `.page-up`, `.page-down` | `Shift+Home`, `Shift+End`, `Shift+Page_Up`, `Shift+Page_Down` | — | The same, by edge or page |
| `select.grow.up`, `.down`, `.left`, `.right` | — | `Shift+Up`/`Shift+k`, `Shift+Down`/`Shift+j`, `Shift+Left`/`Shift+h`, `Shift+Right`/`Shift+l` | Grow the bulk range |
| `select.grow.first`, `.last`, `.page-up`, `.page-down` | — | `Shift+Home`, `Shift+End`, `Shift+Page_Up`, `Shift+Page_Down` | The same, by edge or page |
| `select.shrink.up`, `.down`, `.left`, `.right` | — | `Ctrl+Shift+Up`/`Ctrl+Shift+k`, `Ctrl+Shift+Down`/`Ctrl+Shift+j`, `Ctrl+Shift+Left`/`Ctrl+Shift+h`, `Ctrl+Shift+Right`/`Ctrl+Shift+l` | Shrink the bulk range from the opposite edge |
| `select.shrink.first`, `.last`, `.page-up`, `.page-down` | — | `Ctrl+Shift+Home`, `Ctrl+Shift+End`, `Ctrl+Shift+Page_Up`, `Ctrl+Shift+Page_Down` | The same, by edge or page |
| `select.toggle` | `space`, `Ctrl+space`, `Shift+space`, `Ctrl+Shift+space` and the same with `KP_Space` | same | Toggle the mark of the cursor's file |
| `select.all` | `Ctrl+A`, `Ctrl+slash` | same | Select all |
| `select.none` | `Ctrl+Shift+A`, `Ctrl+backslash` | same | Select none |
| `find.type-ahead` | typed characters | — (letters are commands) | Jump to a matching name |
| `mode.normal-search` | — | `slash`, `Shift+slash` | Open the search line ([[Search]]) |
| `search.next`, `search.previous` | — | `n`, `Shift+n` | Next / previous match of the confirmed search term |
| `nav.forward` | `Alt+Right` | `Alt+Right`, `Ctrl+BackSpace` | Forward |
| `confirm` | `Return`, `KP_Enter` | same | Open the item under the cursor |
| `cancel` | `Escape` | same | Clear type-ahead, a pending cut and the selection |
| `file.delete` | `Ctrl+Delete` | same | Delete permanently, after confirmation |
| `menu.context` | `Menu`, `Shift+F10` | same | Context menu of the focused row |
| `media.play-pause` | `space` | same | Play / pause a media preview (before the list's own Space) |
| `focus.headers` | `Tab`, `Shift+Tab` | same | Move into the column headers |

### Column headers

| Action | Default keys | What it does |
| --- | --- | --- |
| `focus.next`, `focus.previous` | `Right`, `Left` | Next / previous header, wrapping |
| `confirm` | `space`, `Return`, `KP_Enter` | Sort by the focused column |
| `focus.body` | `Tab`, `Shift+Tab` | Back to the list |
| `cancel` | `Escape` | Back to the list |

### Rename field

| Action | Default keys | What it does |
| --- | --- | --- |
| `confirm` | `Return`, `KP_Enter` | Keep the typed name |
| `confirm.step-up`, `confirm.step-down` | `Up`, `Down` | Keep the name and move to the previous / next row |
| `cancel` | `Escape` | Revert and return to the row |

## Search line

In the `search` mode (after `/` in deep mode):

| Action | Default keys | What it does |
| --- | --- | --- |
| `search.enter` | `Return`, `KP_Enter` | Into a folder match; the line stays open and empty |
| `mode.search-confirm` | `Return`, `KP_Enter`, `Shift+Return`, `Shift+KP_Enter` | Confirm: on a file with Enter, on anything with Shift+Enter (the cursor lands on a folder without entering it) |
| `search.back` | `BackSpace` (empty line) | Back to the folder the line entered last |
| `mode.search-recursive` | `slash`, `Shift+slash` (empty line) | Switch to recursive search |
| `search.next` | `Down`, `Tab` | Next match |
| `search.previous` | `Up`, `Shift+Tab` | Previous match |
| `mode.search-cancel` | `Escape` | Close the line and return to where the search started |

In the `recursive` mode (after `//`):

| Action | Default keys | What it does |
| --- | --- | --- |
| `recursive.enter` | `Return`, `KP_Enter` | Into a folder hit as the new root; the line stays open and empty |
| `mode.recursive-flat` | `Return`, `KP_Enter` (empty line) | Flat view of this folder |
| `mode.recursive-confirm` | `Return`, `KP_Enter`, `Shift+Return`, `Shift+KP_Enter` | Confirm: on a file hit with Enter, on anything with Shift+Enter; the hit list stays |
| `recursive.back` | `BackSpace` (empty line) | Back to the previous root |
| `mode.recursive-search` | `BackSpace` (empty line, first root) | Back to the plain search line |
| `search.next` | `Down`, `Tab` | Next hit |
| `search.previous` | `Up`, `Shift+Tab` | Previous hit |
| `mode.recursive-cancel` | `Escape` | Cancel |

Every other key in the search line edits the text, `/` included once the line has
text.

## Preview

| Action | Default keys | What it does |
| --- | --- | --- |
| `focus.next` | `Tab`, `Right`, `Down` | Next toolbar control, wrapping |
| `focus.previous` | `Shift+Tab`, `Left`, `Up` | Previous toolbar control |
| `confirm.control` | `space`, `Return`, `KP_Enter` | Activate the focused control |
| `scroll.up`, `.down`, `.left`, `.right` | `Up`, `Down`, `Left`, `Right` | Scroll a focused document |
| `media.seek.forward` | `Right`, `Up` | Seek forward on the focused seek bar |
| `media.seek.backward` | `Left`, `Down` | Seek backward |
| `media.play-pause` | `space` | Play / pause |
| `copy.selection` | `Ctrl+C` (from `copy`) | Copy the document's selected text |
| `cancel.selection` | `Escape` (from `cancel`) | Clear the document's text selection |
| `cancel.theater` | `Escape` (from `cancel`) | Leave theater mode |
| `cancel` | `Escape` | Close an open find bar first |

### Find bar

| Action | Default keys | What it does |
| --- | --- | --- |
| `find.next` | `Return`, `KP_Enter` | Next match |
| `find.previous` | `Shift+Return`, `Shift+KP_Enter` | Previous match |
| `cancel` | `Escape` | Close the bar; focus returns where it was |

## Sidebar

| Action | Default keys | What it does |
| --- | --- | --- |
| `move.up`, `move.down` | `Up`, `Down` | Move, wrapping at the ends |
| `move.left`, `move.right` | `Left`, `Right` | Kept inside the sidebar |
| `confirm` | `Return`, `KP_Enter`, `space`, `KP_Space` | Open the focused entry |
| `select.toggle` | `Ctrl+space` | Toggle the row's selection |
| `focus.next-group`, `focus.previous-group` | `Tab`, `Shift+Tab` | Jump between the sidebar's groups |
| `menu.context` | `Menu`, `Shift+F10` | Context menu of a favorite |

## Header bar

| Action | Default keys | What it does |
| --- | --- | --- |
| `focus.next` | `Tab`, `Right`, `Down` | Next control, wrapping |
| `focus.previous` | `Shift+Tab`, `Left`, `Up` | Previous control |
| `confirm.control` | `space`, `Return`, `KP_Enter` | Activate the focused control |

## Path bar

| Action | Default keys | What it does |
| --- | --- | --- |
| `completion.accept` | `Tab` | Take the suggestion, keep editing |
| `completion.accept-at-end` | `Right` | The same, only with the caret at the end, nothing selected and a suggestion shown |
| `completion.next` | `Shift+Tab`, `Down` | Next suggestion |
| `completion.previous` | `Up` | Previous suggestion |
| `delete.segment` | `Ctrl+BackSpace` | Remove the trailing path segment (with no text selected) |
| `confirm` | `Return`, `KP_Enter` | Go to the highlighted suggestion or the typed path |
| `cancel` | `Escape` | Back to the crumbs; focus to the file view |

## Dialogs and menus

Dialogs (the scope `popup`):

| Action | Default keys | What it does |
| --- | --- | --- |
| `focus.next`, `focus.previous` | `Tab`, `Shift+Tab` | Move between the dialog's controls, wrapping |
| `confirm.control` | `space`, `Return`, `KP_Enter` | Activate the focused button |
| `confirm` | `Return`, `KP_Enter` | Run the dialog's default action |
| `cancel` | `Escape` | Cancel and close |

The **Target** field of the link form (`popup.link.target`) has the same
completion keys as the path bar: `completion.accept` `Tab`,
`completion.accept-at-end` `Right`, `completion.next` `Shift+Tab`/`Down`,
`completion.previous` `Up`, `delete.segment` `Ctrl+BackSpace`.

Menus (`menu`):

| Action | Default keys | What it does |
| --- | --- | --- |
| `move.up`, `move.down` | `Up`, `Down` | Move, wrapping at the ends |
| `menu.drill` | `Right` | Open the row's submenu |
| `menu.back` | `Left` | Back to the parent menu |
| `menu.close` | `Menu` | Close the menu |
| `confirm` | `Return`, `KP_Enter` | Choose the row |
| `cancel` | `Escape` | Back one page, or close at the top |
| `find.type-ahead` | typed characters | Next row starting with that character |

In filterable pickers (Open with, the crumb sibling picker), `Up` and `Down` move,
`Return` chooses and `Escape` closes.

## Unbound by default

These actions exist but have no default key. Bind them under `[bindings]` (or a mode
or scope section) to use them:

| Action | What it does |
| --- | --- |
| `mode.shallow-normal` | Switch from shallow to deep (normal) |
| `mode.normal-shallow` | Switch from deep (normal) to shallow |
| `link.edit` | Edit the symbolic link under the cursor (file view) |
| `mode.search-open.file` | Open a file match and close the search line |
| `search.open.file` | Open a file match and keep the search line open |
| `mode.recursive-open.file` | Open a file hit and end the recursive line |
| `recursive.open.file` | Open a file hit and keep the recursive line open |
| `arrow.left`, `arrow.right` | Act as Left / Right wherever focus is |

`mode.search-confirm.folder`, `mode.search-confirm.file`,
`mode.recursive-confirm.folder` and `mode.recursive-confirm.file` have no keys of
their own and use their family's (`mode.search-confirm`, `mode.recursive-confirm`).
Bind one of them to separate confirming a folder from confirming a file.

## Text fields

While a text field has focus (rename, path bar, search line, find bar, dialog
fields, picker filters), the usual editing keys stay with the field and are not
looked up as actions: `Left`, `Right`, `Home`, `End` (alone or with Ctrl, Shift or
both), `BackSpace`, `Delete`, `Insert`, `Ctrl+U`, `Ctrl+C`, `Ctrl+X`, `Ctrl+V`,
`Ctrl+A`, `Ctrl+slash`, `Ctrl+Shift+A`, `Ctrl+backslash`, `Ctrl+Z`, `Ctrl+Shift+Z`,
`Ctrl+Y`, `Ctrl+period`, `Ctrl+semicolon`, `Ctrl+Shift+T`, `Menu` and `Shift+F10`.
Window-wide chords that a field does not use, such as `F3` or `Ctrl+L`, still work.
