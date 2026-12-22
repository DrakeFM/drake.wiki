# Binding protocol

This protocol decides **what a key does where focus is**. Which region owns
focus is decided by the [[Focus Protocol|Focus-Protocol]]; this protocol builds
on its regions and never moves focus by itself. How users write bindings is on
[[Configuration]], and every action with its default keys is on
[[Key Reference|Key-Reference]].

The resolver is GTK-free and lives in
[`crates/drake/src/core/binding/`](https://github.com/DrakeFM/drake/tree/main/crates/drake/src/core/binding):
the catalogue (`catalogue.rs`), chord parsing (`chord.rs`), settings and
warnings (`settings.rs`), lookup (`lookup.rs`), press/hold/release gestures
(`gesture.rs`, `resolve.rs`) and asynchronous continuation (`continuation.rs`).
The built-in keymap is `defaults.toml` plus one file per mode under `modes/`.
The window's key route is `crates/drake/src/window/key_router.rs` with
`region_actions.rs`.

**The catalogue is the single source of truth** for action names and default
keys.

## Why

Drake is for keyboard users: tiling window managers, vim muscle memory, the
mouse for odd jobs. They need what a fixed shortcut list cannot give:

- **Every Drake action can carry a user binding**: Escape, Enter, Tab, the
  arrows, Home/End/Page, the preview chord and every popup key included.
- **One chord can serve several actions.** Ctrl+Arrow can be region movement in
  one place and "move the cursor, keep the marks" in another.
- **Fallback chains are explicit.** Escape in the preview clears a document
  selection, then leaves theater, then returns focus. The chain is a property of
  the keymap and catalogue, not of one hand-written handler.

A full keymap must still stay short, and nobody must need to know about modes to
use Drake.

## Principles

1. **Everything Drake does is an action, and every action is bindable**,
   including what Drake does inside fields (path-bar completion, rename
   stepping, a field's Escape and Enter). **What GTK does in a field is a GTK
   default and not an action**: caret motion, BackSpace/Delete, word-wise
   editing, text selection, the clipboard inside the text.
2. **No leader key and no user-visible modes.** Internal states are fine where
   they make behaviour provable, as long as users can operate Drake without
   knowing them. A held key is a gesture, not a mode.
3. **Region navigation is a core feature**, not an extra.
4. **Inheritance keeps keymaps short**: what is not bound inherits from action
   families and enclosing scopes.
5. **Later settings win** for the same action in the same scope across
   configuration layers. Different actions sharing a chord coexist.
6. **Handlers ask for actions, never for chords.** The keymap owns the chords.
   Library code that shows a hint or matches a key by action name uses a
   catalogue action.
7. **Safety boundaries never depend on configurable bindings.** Modal focus
   containment holds even when every binding is cleared.

## Scope by section, identity by key

Two separate axes. A section says **where focus is**; a quoted key says **what
the action does**:

```toml
[bindings]
"cancel" = "Escape"
"media.play-pause" = "space"

[bindings.preview]
"cancel.selection" = "Ctrl+F9"

[bindings.file-view]
"cursor.down" = "Ctrl+Down"
```

Action names form families (`cancel` → `cancel.selection`). Scope sections form
a separate tree (window → preview → the preview's find field). An action's
identity does not change with the scope that offers it.

**Lookup.** Start in the focused scope, checking the exact action, then its
family parents. If nothing is assigned there, repeat in the enclosing scope, up
to `[bindings]`. For clearing a preview selection:

1. `[bindings.preview] "cancel.selection"`
2. `[bindings.preview] "cancel"`
3. `[bindings] "cancel.selection"`
4. `[bindings] "cancel"`

**Local beats specific.** A family binding in the focused scope wins over a more
specific action bound only in an enclosing scope:

```toml
[bindings]
"cancel.selection" = "Ctrl+G"   # window-wide

[bindings.preview]
"cancel" = "Escape"             # in the preview, every cancel is Escape
```

In the preview, `cancel.selection` resolves to Escape (step 2 beats step 3).

**Families are polymorphic.** A family names an intent; each scope implements it
for what is innermost there. `cancel` clears the marks in the file view, returns
focus from the preview, closes a dialog, pops a menu page. Every handler that
implements a family member carries a comment naming it, so all members can be
found by searching for `binding: <action>`:

```rust
// binding: cancel (path-bar) — back to the crumbs, focus to the file view
```

**User settings before built-in defaults.** The lookup runs over the user's
settings (`drake.toml` and its includes) first, and over Drake's built-in
defaults only if the user assigns nothing anywhere along the lookup. There is no
fallback to a default once the user has set the family:

```toml
[bindings]
"cancel" = []          # no cancel anywhere, the path bar's built-in Escape included
```

**Unbinding.** `[]` is an explicit empty assignment, so lookup stops there. A
setting met earlier in the lookup can make an exception:

```toml
[bindings]
"cancel" = []

[bindings.preview]
"cancel.selection" = "Escape"
```

Actions without a binding still exist and stay reachable
[by name](#actions-are-core-commands).

**Offering is not inheritance.** Each action declares the scopes that offer it.
An inherited binding does not make an action available elsewhere: media playback
is offered in the file view and the preview, not in a text field merely because
its binding sits in `[bindings]`.

**Adding actions.** The catalogue is independent of the default keymap: a new
action can be added without a default chord. Mind inherited family bindings: "no
default chord" does not prevent inheritance. Use an explicit empty default where
an action must start unbound, as `find.type-ahead` does so that it does not
inherit `find`'s Ctrl+F.

## Modes

Above scopes sits the window's mode (`shallow`, `normal`, `search`,
`recursive`; see [[Mode Protocol|Mode-Protocol]]). In `drake.toml` a mode's
bindings are a table named after it: `[bindings.normal]`,
`[bindings.normal.file-view]`. The full lookup order is: user mode chain, user
shared, built-in mode chain, built-in shared. Mode transitions are actions, one
per edge, each available only from its source mode.

## Syntax

- A value is one chord, a list of chords, `[]` (unbound), or a gesture table
  with `keys` and optional timing fields.
- A chord is zero or more of `Ctrl`, `Shift`, `Alt`, `Super`, then a GDK key
  name, joined by `+`: `Ctrl+Shift+Tab`, `Escape`, `Page_Up`. Letters are
  normalised; lock and pointer state do not count.
- Quote action names: TOML reads an unquoted dot as table nesting.
- Nested fields use nested sections: `[bindings.preview.find]`.
- Unknown scopes or actions and bad chords produce warnings; valid settings
  still apply. A `[keys]` section is not read; its presence warns that
  `[bindings]` replaces it.

## Scopes

A scope says **where focus must be**, not what an action acts on.

| Scope | Parent | Kind | Applies when |
| --- | --- | --- | --- |
| (root) `[bindings]` | — | | window shortcuts are permitted |
| `file-view` | root | | the file list has focus |
| `file-view.headers` | `file-view` | | a column title has focus |
| `file-view.rename` | `file-view` | field | inline or popover rename |
| `preview` | root | | the preview has focus |
| `preview.find` | `preview` | field | the preview's find field |
| `sidebar` | root | | the sidebar has focus |
| `header` | root | | the header toolbar has focus |
| `path-bar` | root | field | the path-bar editor |
| `search-line` | root | field | the search line |
| `popup` | root | modal | a centred dialog |
| `popup.field` | `popup` | field | a dialog's text field |
| `popup.link` | `popup` | | the link form |
| `popup.link.target` | `popup.link` | field | the link form's Target (with completion) |
| `menu` | root | modal | an anchored menu |
| `menu.picker` | `menu` | | a picker page in a menu |
| `menu.picker.filter` | `menu.picker` | field | that picker's filter |
| `picker` | root | modal | a standalone picker |
| `picker.filter` | `picker` | field | its filter |

Modal scopes inherit *bindings* from the root like any scope, but inside a modal
scope window-wide actions are not offered.

## Fields: Drake's work is an action, GTK's is not

- **What Drake does in a field is an action** with a default binding in that
  field's section, unbindable with `[]` and rebindable. In the path bar:
  `completion.accept` (Tab), `completion.accept-at-end` (Right),
  `completion.next` (Down, Shift+Tab), `completion.previous` (Up),
  `delete.segment` (Ctrl+BackSpace), `cancel` (Escape), `confirm` (Enter).
- **GTK's own field keys are exactly GtkText's bindings**: caret and selection
  motion, character and word deletion, Ctrl+U, Insert variants, Ctrl+C/X/V,
  select all and unselect, **text undo and redo (Ctrl+Z, Ctrl+Shift+Z,
  Ctrl+Y)**, emoji, and the text's context menu. In a field Ctrl+Z is text undo,
  never file undo: typing in the path bar must not undo a file operation. A
  window chord GTK does not bind still reaches the window from a field (Alt+Left
  goes back).
- **GTK's field keys are not overridable.** A binding on one of them in a field
  scope is ignored with a warning (`GtkOwned`).
- **The boundary is key plus situation.** Right mid-text moves the caret (GTK);
  Right at the end of the text with a completion showing accepts it (Drake). A
  fixed inventory per field in the catalogue lists, for each key and situation,
  whether it is a Drake action or a GTK default.
- **The condition belongs to the action, not to the key.** Rebinding
  `completion.accept-at-end` to F9 keeps its conditions: no selection, caret at
  the end, a completion shown.
- **Unbinding removes the action; it never falls back to GTK.** With
  `delete.segment` unbound, Ctrl+BackSpace in the path bar does nothing; it does
  not become GTK's delete-word. `[]` means "this does nothing here".

| Inventory kind | The chord in that field | Example |
| --- | --- | --- |
| GTK | GTK's; bindings on it are ignored | BackSpace, Left, Ctrl+Left |
| Drake | the Drake action's; unavailable or unbound means nothing happens | Ctrl+BackSpace (`delete.segment`) |
| shared | the Drake action if its situation holds, otherwise GTK | Right (`completion.accept-at-end`) |

A field the catalogue does not know keeps typing: its keys stay with GTK. A
*confined* field offers only its own scope's actions and mode transitions, never
ordinary window actions.

## Modal boundaries

Dialogs, menus and pickers are isolated. Unmatched keys do not trigger actions
in the window behind them. A window binding pressed behind the boundary is
consumed, not handed to GTK, whose own meaning (Ctrl+Tab moves focus) would
otherwise leave the dialog. Explicitly permitted shortcuts (a menu row's hotkey)
remain, using the operands captured when the menu opened. See
[[Dialog Keyboard Contract|Dialog-Keyboard-Contract]].

## Resolving a key press

1. A repeat of a key armed by a gesture, or any press of a spent key, is
   swallowed. Modal boundaries restrict which actions take part below.
2. A secondary of a held key is matched next, before the field check, so
   F3 + Left/Right resizes the preview from the path bar too.
3. In a field, the field inventory decides for this key in this situation: a GTK
   default goes to GTK untouched; a Drake entry is resolved below and never falls
   through to GTK.
4. Collect the actions offered here whose effective bindings contain the chord:
   explicitly permitted ones first (a menu row's hotkey), then those of the
   focused scope, then window-wide ones (not inside a popup, menu or picker).
   Within a group, longer action paths come first; ties use catalogue order,
   never the order of a settings file.
5. Run the first available action and consume the key. A press resolves to at
   most one action. GTK must not perform an explicitly unbound Drake action
   through a built-in activation route of its own: the catalogue lists GTK's key
   bindings per widget class, and a native chord its Drake action no longer owns
   is consumed, after all bindings and fallbacks, so a freed chord can still
   serve another action.

Escape in the preview follows this chain:

```text
cancel.selection   (available: a text selection exists)
cancel.theater     (available: theater is on)
cancel             (always: focus back to the file view)
```

**Asynchronous availability.** Whether a preview selection exists needs an
answer from the WebView, so "first available" cannot block GTK. The window
claims the key while a candidate is pending and continues the same chain only
after that candidate reports no effect. Every attempt carries a fresh request id
and the keymap generation; a stale reply never runs a later candidate. A newer
key press supersedes a pending chain; focus, content, visibility or theater
changes, popups, configuration reloads and window deactivation invalidate it.

**Event phases.** Window capture resolves keys before region and widget handling
where an action declares it; bubble lets focused widgets or regions act first.

## Press, hold and release

The resolver handles press, repeat, release and cancellation, not only
independent presses. The catalogue supplies each action's default timing; a
binding can state it:

```toml
[bindings]
"view.mode" = { keys = "F4", trigger = "press", repeat = false }
"preview.toggle" = { keys = "F3", trigger = "release", repeat = false }
"preview.width.wider" = { keys = "Left", while-held = "preview.toggle", repeat = true }
"preview.width.narrower" = { keys = "Right", while-held = "preview.toggle", repeat = true }
```

- `trigger` is `press` or `release`; `repeat` governs repeated presses. Ordinary
  actions default to press with repeat; `view.mode` to press once;
  `preview.toggle` to release once.
- `while-held` names a release-triggered action in the same scope, not a key, so
  rebinding the preview toggle moves the whole held-key gesture.
  `while-held = false` removes a default hold requirement.
- Nested holds, unknown holders, a holder that is not release-triggered and
  release with repeat are invalid (`BadGesture`); they are never armed.
- No timed double taps and no key sequences.
- A release completes the press it belongs to, even if modifiers changed since;
  an unmatched release does nothing. A matching held secondary uses up the
  holder's tap, so F3 released after F3+Left does not also toggle the preview.
- Armed gestures are cancelled on window deactivation, popup opening, losing the
  owning scope, mode change or configuration reload. Cancellation never runs a
  release action. A key whose gesture was cancelled is *spent* until its
  physical release. Window deactivation forgets held keys instead, because their
  release may never arrive.

## Printable input

File-view type-ahead and menu first-letter navigation are fallbacks after
explicit bindings. A printable is a Unicode character that is not a control
character or whitespace, with no Ctrl held; Alt or Super alone does not
disqualify it. In the file view the mode must permit type-ahead (`shallow` does,
`normal` does not). There is no background type-ahead behind popups.

## Pointer input

Mouse buttons, wheel and pointer gestures are outside `[bindings]`. Their
operations still go through the same actions and commands where applicable.

## Arrow aliases

The aliases `arrow.down`, `arrow.up`, `arrow.left` and `arrow.right` translate a
chord into an arrow. An alias consumes only its own modifiers; every other held
modifier passes through:

| Press | Becomes (with `arrow.*` on Alt+H/J/K/L) |
| --- | --- |
| Alt+J | Down |
| Alt+Shift+J | Shift+Down |
| Alt+Ctrl+J | Ctrl+Down |

The built-in aliases exist in `normal` and its deep modes only: `arrow.down` =
Ctrl+J, `arrow.up` = Ctrl+K, left and right unbound (h and l are Left and Right
there). An alias matches when its modifiers are a subset of those held; the
alias needing the most modifiers wins. When an alias matches only with extra
modifiers passed on and the original chord is bound where focus is, the original
chord wins; that is how Ctrl+Shift+J/K reach `select.shrink.*` in `normal`. A
binding on exactly an alias's own chord warns (`ShadowedByAlias`). The original
chord's field ownership is checked before translation, so an alias on Ctrl+Z
cannot take text undo.

## Includes

`drake.toml`, and any included file, may include others:

```toml
include = ["bindings/mine.toml", "themes/extra.toml"]
```

- Paths are relative to the configuration folder, even in nested includes;
  absolute paths work. `include` goes before the first section header.
- Files apply in the order listed, then the including file's own settings;
  later overrides earlier. Tables merge by key; scalars and arrays replace.
- A cycle is broken with a warning; a missing file is a warning, never a crash.
- Every included file is watched; a save reloads the whole chain.
- Loading is bounded: 16 include levels, 128 file visits, 128 entries per list,
  1 MiB per file and 8 MiB per pass, 64 table levels, paths of at most 4096
  bytes and 128 components, 512 watched folders.

No keymap presets ship. The configuration template,
[`crates/drake/resources/drake.toml`](https://github.com/DrakeFM/drake/blob/main/crates/drake/resources/drake.toml),
lists the built-in bindings as commented entries; a test keeps them equal to
`defaults.toml` and `modes/*.toml`.

## Actions are core commands

**Every action a binding can trigger is reachable from the core by name**, so any
adapter can trigger it, pure interaction included (moving the cursor, clearing a
preview selection, accepting a completion).

`Command::Action { window_id, action, character }` runs exactly the named action
in that window, under the same scope, popup boundary and availability as its
keys. Bindings and gesture timing do not apply, and nothing runs in its place.
`find.type-ahead` takes one printable character; every other action takes none.
Aliases are refused; an unknown name is refused. An action whose availability
needs an asynchronous check answers when the check does; newer input, a focus,
content or window change, or a 5 s deadline end it with an error.

Adapters *set* context rather than read it: to start a video, focus the preview
with a region action first, then trigger `media.play-pause`.

The command is part of the [[Daemon Protocol|Daemon-Protocol]], so any daemon
client can send it.

## Keyboard activation goes only through the resolver

GTK actions may remain as effect entry points, never as parallel keyboard
accelerators: a second activation route would bypass unbinding, scopes and modal
boundaries. The resolver stays GTK-free so lookup, gestures and fallback chains
are testable without a display; the window supplies field facts, widget classes
and asynchronous outcomes.

## Open questions

- **Hints.** Menus and tooltips show the first chord of the effective keymap for
  the window's current mode in the scope the hint names. Open: whether a menu row
  should show the chord that applies where the menu was opened.
- **Availability feedback.** A key that resolves to nothing available passes
  silently. Open: whether it should say so in the status bar.
