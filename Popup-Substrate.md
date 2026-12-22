# Popup substrate

Menus, pickers, dialogs, forms and panels in Drake are built from one shell and
a few content primitives, in
[`crates/drake/src/window/popup/`](https://github.com/DrakeFM/drake/tree/main/crates/drake/src/window/popup).
Every popup therefore shares one key contract
([[Dialog Keyboard Contract|Dialog-Keyboard-Contract]]) and one look, instead
of each call site disagreeing in its own way.

## Three axes

A menu and a picker are the same **List**, with the filter row off or on. A
dialog, a form and a panel are the same **Stack** with different children. What
actually differs is three axes:

| Axis | Values |
| --- | --- |
| Presentation | anchored (points at a widget) or centred (owns the window) |
| Content | List or Stack (or a bespoke child) |
| Commitment | whether a committing action exists |

Not primitives: a **submenu** is a property of a list row; a **toast** belongs to
the status bar, not to popups; **bespoke** content takes the shell (theme,
radius, Escape, focus capture) and supplies its own child. Bespoke is an escape
hatch with a floor: if a second bespoke surface wants the same part, that part
becomes a Stack slot.

## The shell

The shell (`Surface`) owns the panel paint, the presentation, focus capture and
the Enter/Escape contract; nothing inside it re-implements dismissal. Its slots,
in order:

1. an optional header: a title and one right-aligned status item, such as a step
   counter or a result count (menus have none);
2. the body: a List, a Stack or a bespoke child;
3. a fixed note line;
4. changeable note lines;
5. the action row, ordered by role.

The surface caps its own height and scrolls; children never cap.

In a build with the `test-hooks` feature, `DRAKE_POPUP_DEMO=1` shows the
maximal centred surface once when the first window maps (header and status, every Stack slot, a danger note, roled actions,
the scrim); its actions only log. It is a smoke test for the substrate.

## Presentations

**Anchored** popups point at a widget: the context menu, Open with, path
pickers. They dismiss when focus leaves and do not trap focus, but they still
have modal key scopes. They are built by `Menu::present` as GTK popovers
carrying the surface classes. Anchored menus drill into prebuilt menu or fuzzy
picker pages; Open with and New are drill-in pages (Open with as a fuzzy
picker), never cascading flyouts.

- Register all pages before opening: rebuilding a popover's child tree while it
  is shown can recreate its surface. Pages have their own natural sizes; a
  switch is immediate and re-presents the open popover.
- Back or Escape pops the page path before dismissing at the root. Each visible
  menu page grabs focus; picker pages focus their filter.
- Row clicks claim their release, so mounting another page does not count as an
  outside click. An unclaimed press anywhere else dismisses the popover after
  that press has reached its target, so the click can still change the file
  selection.

**Centred** popups own the window: dialogs and forms. They do not dismiss on
their own, and focus is contained.

- A centred surface is a layer on the window's popup overlay, never a toplevel
  of its own. A separate modal toplevel would make GTK drop every event for the
  Drake window, its close button included, and let a tiling compositor tile it
  as another window.
- While it is up, the window content is dimmed and a transparent scrim claims
  every click. The window's close button stays usable.
- Centred surfaces can stack, and block background accelerators while open. The
  panel requests a width of 480 pixels.
- Closing restores the previously focused widget; a text field gets focus back
  without selecting all.

Forms that must survive focus loss are centred, not popover pages: a popover page
closes with the popover when the window loses focus. The link form is centred for
that reason.

## Lists

A List is rows plus an optional filter entry on top. A row has an icon, a label,
an optional key hint, optional trailing metadata and one state: normal, current,
disabled, dangerous, or carrying a submenu.

- Cursor and hover paint the same: mouse and keyboard are one state.
- Disabled rows stay visible with metadata explaining why, and are skipped by
  the cursor.
- Static menus start on the current row or the first enabled row and wrap.
  Unhandled printable keys cycle through matching initials.
- Fuzzy pickers rank through Drake's shared matcher and stop at the ends. An
  empty query can start at the current row; a non-empty query starts at its top
  match. The filter keeps focus while arrows move the cursor.
- The list's height comes from the initial row count, so filtering does not make
  it jump.
- A row's hotkey uses the current keymap and chooses that row directly, under the
  popup's explicit permission.

## Stacks

A Stack is a vertical run of typed slots: prose, field, choice, key-value, path
list and rule (a separator). A dialog is prose, a form is fields, a panel is
read-only key-values.

- Fields, choices and key-values share one label column, so every form lines up
  without anyone measuring; prose does not widen it.
- The segmented choice suits up to about eight options; a longer list becomes an
  anchored fuzzy picker inside the surface.
- Path lists are monospace, scroll at a 240-pixel maximum and can collapse
  extra rows into an "and N more" entry.
- `FieldRef` reads and watches a built field.

## Notes

The fixed note line sits above the actions and speaks in Drake's voice: what
happened and what Drake did about it. Its tones are `info` (something Drake does
unasked, never blocking), `warn` and `danger` (an error or an irreversible step).

A `NoteLine` is a changeable note for a form that judges its input while it is
open: the form keeps the handle and sets a tone and text, or nothing. The line is
always present and is cut at the end rather than wrapped, so the panel keeps its
height and the action row stays put. A danger note explains invalid input and
goes with a gated action.

**Drake Dim**: a left click on a label in a centred surface copies its text, and
the label confirms by dimming out and back. The title, prose, key-value values
and note lines do it: a message one can read should be one one can copy.

## Handlers dispatch, they do not do work

Each action carries its handler. A handler hands a `Command` to the window's
dispatcher or changes window state; it never does I/O. The substrate therefore
cannot block, and every confirmed popup stays undo-legible, because the job and
effect machinery owns execution.

| Builder | Handler runs |
| --- | --- |
| `.action(role, label, f)` | after the surface closes |
| `.action_check(role, label, f)` | before closing; returning `false` keeps the form open |
| `.action_close(role, label)` | no handler; just closes |
| `.default()` | marks the last declared action as the default |
| `.gate(&gate)` | ties the last declared action to an `ActionGate` |

The staging shelf's Clear confirmation, from
[`window/shelf.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake/src/window/shelf.rs):

```rust
Surface::centred(strings::msg_shelf_clear(n))
    .body(Body::Stack(
        Stack::new().prose(strings::MSG_SHELF_CLEAR_DETAIL),
    ))
    .action_close(Role::Cancel, strings::LBL_CANCEL)
    .default()                                   // Enter keeps the shelf
    .action(Role::Destructive, strings::LBL_SHELF_CLEAR, move || {
        let Some(win) = win.upgrade() else { return };
        win.dispatch(Command::ShelfClear { window_id: win.window_id() });
    })
    .present(self);
```

The closure holds the window weakly: a stored closure must not keep its owner
alive (see [[Code Rules|Code-Rules]]).

## Custom dialogs instead of GTK alerts

Drake owns its dialogs: every modal confirmation is a centred surface.
`GtkAlertDialog` and `GtkMessageDialog` cannot match the design: their buttons
are a flat full-width row, they carry a system title bar with fixed light
chrome, the theme's gradient paints over a recoloured background, and they have
no place for per-button key hints. Delete confirmation, name clash
(Skip / Keep both / Replace), crash recovery (Revert / Keep), close with running
jobs, image-paste naming and the link form are all centred surfaces.

## Look

All colours are theme variables: `--bg-popover` (panel), `--bg-selected` (the
1-pixel panel border and the fill of a disabled button), `--bg-hover` (cursor
and hover), `--bg-raised` (neutral buttons), `--accent` with `--fg-on-accent`
(primary), `--danger`, `--warn`, `--fg`, `--fg-dim`, `--fg-muted`, `--border`.
No hex values.

Metrics: 8-pixel panel radius, 4- and 6-pixel inner radii, 4-pixel panel padding,
2-pixel row padding, 1-pixel rules. The header title is `--fg` at weight 500.
Menus have an icon column on the left, key hints on the right and tinted danger
rows. Buttons are individually rounded: filled primary, flat cancel, filled
destructive, a 2-pixel accent focus ring on the focused button.

CSS classes are namespaced: `.drake-surface` (with `.anchored` / `.centred`),
`.drake-surface-header`, `.drake-surface-note`, `.drake-list`,
`.drake-list-row`, `.drake-stack`, `.drake-actions` with the role classes
`.primary`, `.destructive`, `.neutral`, `.cancel`, and `.drake-hint`,
`.drake-secure-badge`, `.drake-scrim`. The broader visual rules are on
[[Design System|Design-System]].

## Variants

Plain, Secure, Wizard, Unavailable and Pending are declared variants. Each
non-plain variant exists to buy behaviour, not paint, and waits for a first real
user before it is built.

> **Not yet.** Only the Secure variant's `SECURE` header badge exists. The
> intended behaviour:
>
> - **Secure** (encrypted volumes and archives, privileged prompts): a masked
>   field, no clipboard or drag and drop on it, the value wiped on close and
>   kept out of logs, no undo entry.
> - **Wizard** (create an archive, format a device): step state, a Back role,
>   per-step validation gating Next; Escape abandons the whole wizard.
> - **Unavailable** (a required tool is missing): what is missing, the install
>   command for the distribution, and a re-probe on reopen; the menu item shows
>   the same reason.
> - **Pending** (form to job): a confirmed surface closes into a status-bar job
>   at once, or shows a brief pending state and then becomes one.
>
> `Surface::anchored().present()` is not built either and only logs a warning;
> anchored popups go through `Menu::present`.
