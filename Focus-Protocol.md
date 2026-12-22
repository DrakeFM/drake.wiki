# Focus protocol

This is the contract for who owns focus, clicks and keys inside a Drake window.
How a key press becomes an action is on [[Binding Protocol|Binding-Protocol]];
this page defines the boundaries that resolution relies on. The code is in
[`crates/drake/src/window/focus.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake/src/window/focus.rs).

## The model

Without boundaries, every handler re-derives by hand whether an event belongs to
it, by geometry or by focus guards, and each re-derivation can be wrong in its
own way: a click in the preview clearing the file view's selection, or a key
meant for an open menu also moving in the file list. The protocol makes
ownership a structural fact instead.

A **region** is a container with a complete enclosing border: the header, the
sidebar, the file view, the preview, the path bar, a popup. It is a focus scope
that owns what happens inside it and what crosses its edge.

1. **A region owns focus.** It can take focus and act on gaining or losing it.
2. **Clicks do not cross a region boundary.** A click cannot pass through the
   preview or a popup into the file view behind it. Inside a region, clicks may
   pass through inner objects (cell padding to its row).
3. **Keys go to the region that has focus, and nowhere else.**
4. **Selection is not focus.** Losing focus does not clear a selection. A region
   may clear its own selection when focus leaves, but only because it chose to.
5. **Navigation homes focus to the file view.**

## A protocol, not a supervisor

There is no central gatekeeper with a stored "active region"; such a field would
be a second source of truth drifting from GTK's real focus. GTK is already the
mutex: exactly one widget holds focus. Ownership is derived, never stored: walk
up from the window's focus widget to the first ancestor carrying the region
marker (`owning_region`).

Becoming a region is a constructor obligation, like `set_focusable(false)` on a
pointer-only button: there is no registry to join and nothing to forget to
unregister.

## Walls decide click ownership

1. **The window carries no click handler for region behaviour.** Window capture
   runs before any region could claim, so a window-level handler fires on clicks
   that are not its business.
2. **Each region root handles its own unclaimed clicks in the bubble phase.** A
   bubble handler on the root runs only when no descendant claimed the press, so
   "empty space" means "nobody claimed it", not a geometry computation.
3. **Cross-region isolation needs no explicit claim.** Sibling regions are not
   in each other's ancestor chain, so a click in the preview never routes
   through the file view's root, and a hidden file view is unmapped and owns
   nothing. An explicit capture-phase claim is needed only where a region must
   swallow a click that would otherwise reach something behind it. Popovers
   have their own surface and need not even that.

A click wall is not keyboard focus. A region can own its clicks without taking
focus: read-only preview content (images, CSV) does not take focus on click.

Editors that commit on an outside click (inline rename, the path bar) install a
temporary outside-press watcher only while editing and let the click do its own
work; there is no permanent window-level commit handler.

## The focus chain decides key ownership

A region's keys apply only while focus is inside it. The key scope is derived
from the focused widget: the nearest region root above it. A popup's surface is
its own propagation root with its own route. So a key meant for an open menu
cannot reach the file view's type-ahead, and file-view keys need no "is a menu
open" or "is a text field focused" guards.

> **No handler decides region ownership by its own guards.** Only genuinely
> window-wide actions (history navigation, region movement, preview toggles) are
> window-scoped.

Drake implements this with one key route per window and per popover surface,
which derives the scope from focus and runs in capture or bubble phase per
action (see [[Binding Protocol|Binding-Protocol]]).

## What GTK provides

| GTK facility | What it gives the protocol |
| --- | --- |
| Focus-chain routing | A region's keys are not reached while it lacks focus |
| `GtkEventControllerFocus` | `enter` and `leave`, and a `contains-focus` property GTK keeps correct: that property is "owns focus" |
| `GtkPopover` popdown | Restores focus to its previous holder |
| `GtkPopover` surface | A wall for free (a separate surface) |
| `set_state(Claimed)` in the capture phase | The wall for in-window panels where one is needed |

The context menu is built without autohide, because autohide grabs input and
would take focus from a picker's filter entry. The menu still dismisses itself:
on Escape, on an outside press, and when focus has left the popover (checked
after a deferral, so moving between the menu's own pages does not dismiss it).

## Homing

Homing belongs to whoever destroys the focused widget. Navigation rebuilds the
file view's rows and destroys the row that had focus, so the file view owns the
re-home, gated on a fact captured before the rebuild:

```rust
let had_focus = self.owns_focus();   // derived from GTK, before the rebuild
// … rebuild rows …
if had_focus { self.grab_focus(); }
```

Two kinds of rebuild:

- **Navigation** (sidebar, path bar or crumb, Enter on a folder, a type-ahead
  open) homes to the file view unconditionally. Sidebar and path-bar navigation
  mark this intent explicitly.
- **Passive refresh** (the disk changed, a background reload) re-homes only if
  the file view already owned focus, and not when focus is on its column
  headers, so a reload never steals focus from an open menu.

**A closing field hands focus on before it disappears.** Hiding the focused
widget leaves focus to GTK's next candidate (the header's first button). So a
closing field gives focus to its home first, then hides: the search line gives
it to the file view. When a fold removes the focused row, the window's
`listing-cleared` handler, emitted synchronously after the model clears its
rows, takes focus back for the list if the view had it.

**Late landings.** Work that lands after its request (a listing's restore, a
fold into the search hit view, a focus retry waiting for a row, a new item's
name editor) may pull focus into the file view only while nobody took it
elsewhere. Focus counts as free when it is:

- in the file view;
- nowhere (no focus widget, or one no longer mapped);
- in the region that held it when the request was made; or
- where GTK moved it only because its previous holder left the screen.

Otherwise the work moves the cursor only. A new item's name editor does not
open while a popup is open, another field takes typing or focus moved away; the
cursor goes to the item and F2 names it. The check runs when the work lands and
on every retry.

**Home is view-agnostic.** Home is the file-view region; it lands on the active
view's (detail or thumbnail) cursor row.

## Selection on focus-out

The focus machinery never clears a selection. The file view's cursor is not a
target outside the file view: with focus elsewhere and nothing marked, a file
operation has no target. The cursor outline shows only while the file list has
focus. A menu's or picker's cursor is its private navigation state, not a
selection.

## The region contract

| Member | Contract |
| --- | --- |
| name | A stable name for logs and focus traces (`region=file-view`); never a routing key |
| root | The bordered container; carries the region marker (`mark_region`) |
| land | Enter the region on a valid inner target. The home and re-home entry point |
| owns focus | Derived from GTK's `contains-focus`; never stored |
| enter / leave | The region's own cleanup and selection policy |

There is no region enum and no trait. Ring membership is a `RegionNode` with
its landing and availability behaviour passed in as closures.

Playing by the rules:

1. **Be identifiable**: the root carries the region marker.
2. **Wall your clicks**: handle unclaimed clicks on your own root; claim at the
   root only where a click must not reach something behind.
3. **Own your focus internally**: manage focus among your widgets; be built so
   focus never wrongly leaves, rather than grabbing it back.
4. **Scope your keys**: region keys belong to your binding scope.
5. **Selection is yours**: only you clear it, and only when you decide.
6. **Home on navigation**, automatically where possible.

## Two levels of keyboard focus

- **Between regions**: `region.next` / `region.previous` cycle the ring
  **file view → preview → header → sidebar → (wrap)**, skipping regions that do
  not want focus (a closed preview, a hidden sidebar).
- **Within a region**: Tab and Shift+Tab move between controls and wrap inside
  the region. Lists, grids and column views count as one Tab stop, since arrows
  move inside them.

The path bar has region behaviour but is not in the ring; `path-bar.edit`
reaches it. New windows land in the file view.

### The ring

Each region in the ring is a node linked to its neighbours (weak links; the
window keeps the nodes alive). Cycling yields the current region, walks
neighbours until one wants focus and lands there. If focus is in no ring region,
the file view is the origin.

Landing per region:

- **Sidebar** remembers its last inner focus and restores it if still mapped and
  sensitive, otherwise its first selectable row. Tab moves between its groups.
- **File view** lands on the active view's cursor row.
- **Header** lands on its first control.
- **Preview** lands on its named control (the media play button) or its first
  focusable control.

Inside the file view, the column headers are a second Tab stop: `focus.headers`
enters them, arrows move between titles, Space or Enter sorts, Tab or Escape
returns to the list.

### Spatial movement

```text
         [ header ]
[ sidebar ][ file view ][ preview ]
```

`region.up`, `.down`, `.left` and `.right` move by layout: up from the bottom row
goes to the header; the header fans down, left and right to file view, sidebar
and preview; left and right shuttle along the bottom row. A target that does not
want focus redirects to the file view: no move reveals a hidden region. Outside
a ring region (the path bar while editing) the move does nothing and the arrow
keeps its caret meaning.

### Default keys

Every key can be rebound (see [[Key Reference|Key-Reference]]).

| Action | Default | Notes |
| --- | --- | --- |
| `region.next` | F6, Ctrl+Tab | F6 matches the GNOME pane-cycling convention |
| `region.previous` | Shift+F6, Ctrl+Shift+Tab | |
| `region.up` / `down` / `left` / `right` | Ctrl+Up / Down / Left / Right in `normal` and its deep modes | In `shallow`, Ctrl+Arrow moves the file-view cursor without selecting |
| `path-bar.edit` | Ctrl+L | |

Super+Tab belongs to the compositor and is avoided.

### Focus indication

Every region root carries the class `region-focused` while it contains focus,
kept from GTK's `contains-focus`, so it is right however focus arrived. The
class is deliberately not painted: a permanent ring around the file view would
be on almost always. The visible cue is a ring **flash**: a pass-through overlay
on each region that fades out once per landing and resets, so the next landing
replays it.

### Focusable chrome

Keyboard-driven header controls stay focusable and take part in their region's
Tab order. Pointer-only chrome opts out: window minimise/maximise/close, the
jobs-bar cancel button, sidebar row-action buttons, preview toolbar toggles and
path crumbs use `set_focusable(false)`. Read-only preview content (images, CSV)
uses `set_can_focus(false)`. The preview's text documents are the exception:
the WebView and the PDF view take focus on click and are a Tab stop of the
preview region, so a selection can be copied (Ctrl+C) and cleared (Escape), and
the WebView scrolls by key. Ctrl+C in a document copies the document selection;
it never falls through to copying files.

For paned containers, `focusable(false)` keeps descendants focusable, whereas
`can_focus(false)` disables the whole subtree.

## Known gaps

- **File-view rows do not claim clicks consistently** (name cells claim on
  release, tiles and padding not at all), so the empty-space handler still
  confirms "not a row" with a pick walk, scoped to the file-view region.
- **Ctrl+Tab steps like F6.** A held, Alt+Tab-style cycle (dim borders on every
  region while the modifier is held, release commits) is not built.
- **A passive refresh can close a just-opened context menu**: if a refresh
  captures "the file view had focus" just before the menu takes focus, its
  restore re-homes onto the view after the menu opened, and the menu closes.
- Whether a key can reach GTK's temporary focus recipient before the
  `listing-cleared` handler runs has not been established by a runtime trace.
