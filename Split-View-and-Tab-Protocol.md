# Split view and tab protocol

**Status: agreed, not implemented yet.** This page is the contract the
implementation follows. Until it lands, Drake has one pane and no tabs, and
`Ctrl+Tab` still cycles regions as the [[Focus Protocol|Focus-Protocol]] says.

## The model

A window holds one or two **panes**, side by side. Each pane holds one or more
**tabs** and shows exactly one of them, its active tab.

Each pane is its own region in the sense of the [[Focus Protocol|Focus-Protocol]]:
its tab strip, column header and file list sit inside one border, clicks do not
cross from one pane into the other, and each pane is one node in the `F6` ring.

A window always has exactly one **focused pane**, and that pane always has an
active tab. The focused pane is the pane keyboard focus entered last: any click
into a pane (its strip, header or list, middle clicks included), `F6`, a tab
move or a reopen into a pane makes it the focused pane. It stays focused while
keyboard focus visits the header, the sidebar, the shelf, the preview or a
popup. When the focused pane closes, the other pane becomes the focused pane and
keyboard focus lands in its file list. Dragging files over a pane changes
nothing.

Region focus and the focused pane are two different things: region focus says
which region gets a key, the focused pane says which pane the window's shared
parts work for. The header shows the focused pane's path, the sidebar and the
crumbs navigate it, and the 2 px accent line marks it.

Keys go only to the region that has focus. A pane's marks and cursor are a
target only while that pane's file list has focus; from any other region, a key
acts on what that region owns, never on a pane behind it:

| Focus in | `Ctrl+C` | `Ctrl+X` | `Ctrl+V` | `Ctrl+T` |
|---|---|---|---|---|
| a pane's file list | the marks, else the cursor row | the same | into the pane's folder | the pane's folder in a new tab |
| a pane's tab strip or column header | nothing | nothing | nothing | the pane's folder in a new tab |
| the sidebar, on a folder place | that folder | nothing | into that folder | that folder in a new tab |
| the sidebar, on another place (trash, an unmounted drive) | nothing | nothing | nothing | nothing |
| the header's path field | text | text | text | nothing |
| the preview | the selected text | nothing | nothing | nothing |

Crumbs take no keyboard focus, so they have no row; a middle click on a crumb
opens its folder in a new tab. A tab opened from the sidebar, the shelf or a
crumb opens in the focused pane, right of its active tab.

Tab and pane actions (new, close, reopen, switch, split, move) are not region
keys: they always act on the focused pane, from any region, except while a
popup or a text field has focus (see Focus and keys). This table decides only
what `Ctrl+T` opens.

What belongs where:

| Owner | Holds |
|---|---|
| Window | undo and redo history, the shelf, running file operations, the stack of closed tabs |
| Pane | its ordered list of tabs, which tab is active |
| Tab | location and its back and forward history, cursor, marks, scroll position, view settings, search, preview state |

Undo belongs to the window because an operation is about files, not about the
tab it was started from: `Ctrl+Z` undoes the last operation of this window
whichever tab is active. Closing a tab never cancels or detaches a running
operation.

## The tab strip

- A pane with one tab shows no strip; the window looks exactly as it does
  without tabs. The strip appears when the pane gets its second tab. The
  configuration key `tabs.always_show_strip` keeps it visible with one tab.
- The strip sits directly above the pane's column header, joined to the file
  list. Each pane has its own strip.
- The **+** button comes first in the strip, before the tabs.
- Tabs share the width equally, up to 180 px each, and shrink when space runs
  out. A narrow tab first loses its close button; the active tab keeps it.
- A tab shows its folder name and nothing else: no icon. Its tooltip shows the
  full path.
- The active tab takes the file list's background. The active tab of the
  focused pane also gets a 2 px accent line along its top edge, so the focused
  pane stays visible at a glance.

## Opening tabs

| Way | Opens | Placed | Becomes active |
|---|---|---|---|
| `Ctrl+T`, the + button | the active tab's folder | right of the active tab | yes |
| Middle click on a folder, "Open in new tab" | that folder | right of the active tab | no, it opens in the background |

With one tab the + button is not shown; `Ctrl+T`, a middle click and the
context menu are the ways to a second tab.

- A middle click in a pane's file list opens the tab in that pane and makes it
  the focused pane. A middle click in the sidebar or the shelf opens it in the
  focused pane.
- A new tab starts with its folder only: fresh back and forward history, no
  marks, no search. Duplicate is the way to copy a tab with its whole state; the
  copy opens right of the original and becomes active.

## Switching tabs

- `Ctrl+Tab` and `Ctrl+Shift+Tab` go to the next and previous tab of the
  focused pane, and wrap around.
- `Alt+1` to `Alt+8` go to that tab; `Alt+9` goes to the last tab.
- Switching keeps keyboard focus where it was in the pane: in the file list it
  lands on the new tab's cursor row, in the strip it stays on the strip. Focus a
  previous tab had asked for and not yet received is dropped.
- An open rename field commits when its tab is switched away or closed by
  pointer, as on any click outside it.
- Region cycling keeps `F6` and `Shift+F6` only. `Ctrl+Tab` stops cycling
  regions once tabs exist.

## Which tab is shown when one leaves

When the active tab leaves its pane, by closing or by moving to the other pane,
the pane shows the tab to its right, or the tab to its left when it was the
last one. Background tabs that leave change nothing. One rule for both cases,
so the strip never jumps somewhere unexpected.

## Closing and reopening

- `Ctrl+W`, the tab's close button, and a middle click on the tab close it.
- Closing the last tab of a pane closes that pane: a split window becomes a
  single pane. Closing the last tab of a single pane closes the window.
- Every closed tab goes onto the window's stack of closed tabs, with its whole
  state. `Ctrl+Shift+T` takes the newest one back: into the pane it came from at
  its old position (or at the end, when the pane has fewer tabs now), or at the
  end of the focused pane when that pane is gone. It becomes active, and focus
  follows it.
- Close others closes every other tab of the clicked tab's pane; they go onto
  the stack from left to right, so `Ctrl+Shift+T` brings back the rightmost
  first. Moved tabs never go onto the stack.
- The stack lives as long as the window. Tabs are not restored at startup.

## Splitting and unsplitting

- `Ctrl+P`, or the split button in the header, splits the window. The new pane
  opens on the right with one tab showing the active tab's folder, and takes
  focus.
- `Ctrl+P` on a split window unsplits it. The focused pane stays; the other
  pane's tabs are appended behind its own, in their order. No tab is lost, and
  the active tab does not change. Popups that belong to the removed pane close
  as on `Escape`; running file operations go on, they belong to the window.
  Keyboard focus stays where it was, or lands in the remaining file list when
  it was in the removed pane.
- The split button and the preview button need clearly different icons: the
  split button shows two panes, the preview button a display.

## Moving tabs between panes

- `Alt+Shift+Left` and `Alt+Shift+Right` move the active tab to the pane on that
  side. In a single pane they split the window first and put the tab into the
  new pane on that side; the new pane gets no tab of its own. The only tab of a
  single pane does not move, and a move towards a side without a pane (Right in
  the right pane) does nothing.
- Keyboard and context-menu moves insert the tab right of the target pane's
  active tab.
- Dragging a tab onto the other pane's strip moves it there at the drop
  position; dropping it on the other pane's file list puts it at the end.
  Dragging within a strip reorders it. Dropping a tab on its own pane's file
  list does nothing.
- A moved tab becomes the target pane's active tab, and focus follows it.
- The source pane shows a neighbour by the rule above. Moving its last tab away
  closes it, and the window becomes a single pane.

## Dragging files over tabs

While files are dragged, holding them over a background tab switches to it after
a short delay, so they can be dropped into that tab's folder list. Dropping files
on the tab itself does nothing for now.

## Focus and keys

- With two panes, the `F6` ring becomes left pane → right pane → preview →
  header → sidebar: the existing ring with the second pane after the first.
  Landing in a pane lands in its file list. Spatial movement treats the two
  panes as neighbours: right from the left pane is the right pane.
- The tab and pane actions are window actions. They are not offered while a
  popup or a text field (rename, path field, search) has focus; the
  [[Binding Protocol|Binding-Protocol]]'s modal and field rules apply unchanged.
- The tab strip is a second stop inside the pane, built like the column
  headers, and it is not part of their `Tab` cycle. Its entry keys in the file
  list (see Default keys) land on the active tab. In the strip, `Left`/`Right`,
  `H`/`L` and `Alt+Left`/`Alt+Right` move between tabs, Space or Enter shows
  the focused tab, and `Tab`, `Shift+Tab`, `Escape` or `Alt+J` return to the
  file list. The entry keys do nothing inside the strip. When the strip goes
  away while it has focus (its pane is down to one tab), focus lands in the
  file list. With `tabs.always_show_strip` the strip can be entered with one
  tab too.
- Close, reopen, split and move fire once per press; holding the key does not
  repeat them. Switching tabs repeats.

## The tab context menu

Move to other pane (Move to new pane when the window is not split), Duplicate,
Close, Close others, Reopen closed tab.

## Default keys

All of them can be rebound like every other action (see
[[Binding Protocol|Binding-Protocol]]). Both modes reach every action: Shallow
uses the keys people know from other programs, Deep Drake frees the Alt arrows
for tabs and keeps navigation on BackSpace.

| Action | Shallow | Deep Drake |
|---|---|---|
| New tab | `Ctrl+T` | `Ctrl+T` |
| Close tab | `Ctrl+W` | `Ctrl+W` |
| Reopen closed tab | `Ctrl+Shift+T` | `Ctrl+Shift+T` |
| Next, previous tab | `Ctrl+Tab`, `Ctrl+Shift+Tab` | `Alt+Right`, `Alt+Left`, `Ctrl+Tab`, `Ctrl+Shift+Tab` |
| Go to tab 1–8, last tab | `Alt+1` … `Alt+8`, `Alt+9` | `Alt+1` … `Alt+8`, `Alt+9` |
| Into the tab strip | `Alt+K` | `Alt+Up`, `Alt+K` |
| Split or unsplit | `Ctrl+P` | `Ctrl+P` |
| Move tab to the left or right pane | `Alt+Shift+Left`, `Alt+Shift+Right` | `Alt+Shift+Left`, `Alt+Shift+Right` |
| Back | `BackSpace`, `Alt+Left` | `BackSpace` |
| Forward | `Alt+Right` | `Ctrl+BackSpace` |
| Parent folder | `Alt+Up` | `Ctrl+Shift+BackSpace` |

Deep Drake takes `Alt+Left`, `Alt+Right` and `Alt+Up` away from back, forward
and parent folder. Its navigation keys are text-editing keys inside text fields,
so in Deep Drake a text field has no back, forward or parent key: `Escape`
leaves the field first.

Reordering tabs by keyboard has no default yet: the browser keys
`Ctrl+Shift+Page_Up` and `Ctrl+Shift+Page_Down` shrink the selection by a page
in Deep Drake and sit next to `Ctrl+Page_Up` and `Ctrl+Page_Down`.

## Addressing from outside

Every tab has an id of its own. It stays with the tab through moves, merges and
a reopen, and is never given to another tab. Commands over the
[[Daemon Protocol|Daemon-Protocol]] and through MCP act on the focused pane's
active tab unless they name a tab. A command naming a closed tab fails with an
error saying the tab is closed. The wire changes this needs come with a
protocol version bump.

The actions, for the catalogue: `tab.new`, `tab.close`, `tab.reopen`,
`tab.next`, `tab.previous`, `tab.go-1` … `tab.go-8`, `tab.go-last`,
`tab.duplicate`, `tab.close-others`, `tab.move-left`, `tab.move-right`,
`pane.split`, `focus.tabs`.
