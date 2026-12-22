# Mode protocol

This is the contract for Drake's input modes and the state machine between
them. Users meet the modes as shallow and deep Drake (see [[Concepts]] and
[[Search]]); this page states the rules a change must keep. How a key is routed
below the mode is on [[Binding Protocol|Binding-Protocol]].

A **mode** is the top level of the input model: it decides which key does what
everywhere in the window, plus a few behaviours that are not keys. Below it the
binding scopes apply unchanged: a key resolves mode → scope (from focus) →
action.

## Concepts

- **Mode**: one state of the window's input machine. A mode is data (`ModeDef`
  in [`catalogue.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake/src/core/binding/catalogue.rs)):
  a built-in keymap, a policy for what is not a key, an optional parent and an
  indicator text.
- **Exclusive**: a window is in exactly one mode at a time. There are no
  parallel modes and no mode stack beyond the parent chain.
- **Parent**: a mode may have a parent. It then inherits the parent's
  *bindings* and usually its policy. Inheritance is of keys, never of
  transition edges.
- **Base modes**: `shallow` and `normal` have no parent and inherit nothing from
  each other. Every other mode is a deep mode whose parent chain ends in
  `normal`.
- **Window state beside the mode**: what must survive a mode change is not a
  mode but window state with its own lifetime: marks, the cursor, the bulk
  range, an active search term, the flat view, a search hit view.

Rule for new features: if it changes **which key does what**, it is a mode; if
it is **something the user built up** (marks, a term, a hit list), it is window
state. Leaving a mode does not by itself discard that state. Modes do not
compose: two features whose keys must be active together need an explicit
design.

## One source of truth

The mode is part of the window's core state (`WindowCore.mode`) and visible to
every adapter in the state snapshot (`StateView.mode`). The key resolver, the
status-bar indicator, the window's presentation classes and the test hooks read
it from there. Nothing keeps a second copy.

## The modes

| Mode | Parent | Indicator | Purpose |
| --- | --- | --- | --- |
| `shallow` | — | `SHALLOW` (see [Indicator](#indicator)) | The default: selection and keys as in other file managers |
| `normal` | — | `NORMAL` | Deep Drake: cursor and marks apart, bulk ranges, letters free for keys |
| `search` | `normal` | `SEARCH` | The search line over the current folder |
| `recursive` | `normal` | `RECURSIVE` | Recursive search below the current folder, as a filtered hit list |

```text
  [shallow] <──> [normal] ── / ──> [search] ── / (empty line) ──> [recursive]
                  ^  ^                │  ^                            │  │
                  │  └── confirm,     │  └── BackSpace (empty line) ──┘  │
                  │      open, cancel ┘                                  │
                  └──────────── confirm, open, cancel, flat ─────────────┘
```

## Transitions

A fixed table, `TRANSITIONS` in `catalogue.rs`, names every allowed edge and
gives each its own action. Default keys come from
[`crates/drake/src/core/binding/modes/`](https://github.com/DrakeFM/drake/tree/main/crates/drake/src/core/binding/modes).
Every key can be rebound.

| From | To | Action | Default key |
| --- | --- | --- | --- |
| shallow | normal | `mode.shallow-normal` | none |
| normal | shallow | `mode.normal-shallow` | none |
| normal | search | `mode.normal-search` | `/` (`slash`, `Shift+slash`) |
| search | normal | `mode.search-confirm.folder` | Shift+Enter on a folder match |
| search | normal | `mode.search-confirm.file` | Enter or Shift+Enter on a file match |
| search | normal | `mode.search-confirm` | Enter or Shift+Enter with no match |
| search | normal | `mode.search-open.file` | none (lands on a file match and opens it) |
| search | normal | `mode.search-cancel` | Escape |
| search | recursive | `mode.search-recursive` | `/` on the empty line |
| recursive | search | `mode.recursive-search` | BackSpace on the empty line, when `//` was the line's last step |
| recursive | normal | `mode.recursive-flat` | Enter on the empty line (turns on the flat view) |
| recursive | normal | `mode.recursive-confirm.folder` | Shift+Enter on a folder hit |
| recursive | normal | `mode.recursive-confirm.file` | Enter or Shift+Enter on a file hit |
| recursive | normal | `mode.recursive-confirm` | none: the edge of an implicit end |
| recursive | normal | `mode.recursive-open.file` | none (opens a file hit; the hit view stays) |
| recursive | normal | `mode.recursive-cancel` | Escape |

`Shift+slash` is there because on some layouts (German: Shift+7) `/` arrives as
`slash` with Shift held.

Rules:

- **One action per edge.** `shallow ↔ normal` is two edges, never a toggle; both
  are unbound by default and each can take any chord. One edge may have several
  actions when they mean different things (confirm, cancel).
- **Edges are not inherited.** A deep mode inherits its parent's bindings, so
  Escape bound to `mode.search-cancel` also resolves in `recursive`; but the
  table has no `recursive` row for that action, so it is unavailable there and
  the key falls through. Every deep mode binds its own exits. Base modes have no
  built-in exit by decision.
- **Every deep mode has an exit edge reachable by a built-in key.**
- **The only way to change the mode** is `Command::ModeTransition { action }`
  through the window's dispatcher on the main thread. A key, an action invoked
  by name and an adapter (over the daemon) all send this command.
- The command is accepted only when the table has an edge for `action` from the
  current mode and the context allows a change (see
  [The modal boundary](#the-modal-boundary)). Otherwise it is refused with a
  message and nothing changes. A binding cannot make a forbidden edge
  available: the resolver's availability asks the same table.
- Some edges are offered only in a situation: on the empty line, on a folder or
  a file under the current match. The window decides this per action, so one
  key reaches the right member of a family.
- `[drake] mode` in `drake.toml` sets the mode a new window **starts** in
  (default `shallow`). A configuration reload does not change the mode of an
  open window.

## Implicit transitions

Some edges are taken by an event, not a key: the line losing focus, a folder
change. They follow the same contract:

- They dispatch the same `Command::ModeTransition` with an existing action from
  the table, never a direct write of the mode.
- A flag set right before the dispatch can change the exit work: an implicit
  end leaves the cursor where it is instead of returning it to the start row.
  The flag is cleared whether the dispatch succeeds or not.
- A refused implicit transition must not leave a mode without a way out. Behind
  a popup the refusal keeps the line open; when the last surface closes, the
  line has focus again with its term intact.

| Mode | Event | Edge |
| --- | --- | --- |
| `search` | focus leaves the line within the window (`[search] end_on_focus_leave`, default on) | `mode.search-cancel`, cursor stays |
| `search` | a folder change not opened by the line itself | `mode.search-cancel`, cursor stays |
| `recursive` | focus leaves the line, a search hit view exists | `mode.recursive-confirm`, cursor stays |
| `recursive` | focus leaves the line, no hit view (empty line) | `mode.recursive-cancel`, cursor stays |
| `recursive` | a folder change not opened by the line itself | `mode.recursive-cancel`, cursor stays |

Another window taking focus is not a focus leave: the line keeps its state and
has focus again when the window returns.

**An implicit end never changes the list on screen.** The user acts on what they
see. In `recursive`, an implicit end (a right-click on a hit, focus moving to a
hit) keeps the hit view; only an explicit cancel restores the folder. A click on
a file in the list ends the search before Drake's context menu opens, so the
menu acts on the list as it was. GTK's own text menu in the line borrows the
line's focus; the search stays.

## Atomic change

A transition is complete before the next input is handled. Inside the one
dispatch that accepts it, Drake:

1. sets `WindowCore.mode`;
2. closes the open bulk range (marks and cursor stay);
3. drops the line's steps when the new mode has no line;
4. interrupts key gestures: armed gestures and pending availability replies of
   the old keymap lapse, the release of a key pressed before the change does
   nothing, and that key is spent until its release;
5. applies the new mode's presentation classes and indicator;
6. runs the transition's own work, keyed by its action: `mode.normal-search`
   opens the line and remembers the start row, `mode.search-cancel` closes it
   and returns the cursor.

The core emits `Event::ModeChanged { from, to }` right after step 1. It reports
the core state change, not the completion of steps 2–6, which run synchronously
before the dispatcher returns and never depend on the event.

Work is keyed by action, not by target mode, on purpose: two edges into the same
mode (confirm and cancel) do different things.

## The modal boundary

While a dialog or menu is open, every transition is refused, whether by key, by
name, by command or implicitly, with a message to close the dialog or menu
first. The table decides which edges exist; this separate check, made in the
window dispatcher before the table is consulted, decides whether the context
allows a change. Targets a menu or dialog already captured are never touched by
a mode change.

## Lifetimes

| Mode | Ends besides its keyed exits |
| --- | --- |
| `shallow`, `normal` | never by itself |
| `search` | focus leaving the line (configurable); a folder change not opened by the line |
| `recursive` | as `search`; a failed walk does **not** end it |

The lifetimes are implemented in window handlers
([`search.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake/src/window/search.rs),
[`recursive.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake/src/window/recursive.rs)),
independent of particular keys.

## Key lookup

For a key in mode M the effective binding of an action is found in this order:

1. the **user** layer, then the **built-in** layer;
2. within a layer, M's mode chain (M, its parent, …), then the part shared by
   all modes;
3. within that, the scope chain (focused scope → parents → window), then the
   action family (`select.grow.up` → `select.grow` → `select`).

The first assignment found wins, an explicit `[]` included, so a user's
assignment anywhere beats every built-in one. Which actions a scope *offers*
does not depend on the mode.

Text fields arbitrate first: a field decides per situation (selection, caret,
completion, **empty**) whether GTK or Drake owns a key. That is how BackSpace
deletes text but belongs to Drake on the empty search line, and how `/` on the
empty search line opens `recursive` while any later `/` is text.

Built-in bindings: `defaults.toml` holds the shared part, one file per mode in
`modes/` its differences. In `drake.toml`, mode names are reserved tables inside
`[bindings]`:

```toml
[bindings]
"mode.shallow-normal" = "F12"      # shared part

[bindings.normal.file-view]        # normal mode only
"select.toggle" = "Insert"
```

## Mode policy

Behaviour that differs between modes becomes a separate action, bound
differently per mode. The few behaviours no key triggers are named fields of the
mode's policy (`ModePolicy`). `search` and `recursive` use `normal`'s.

| Behaviour | shallow | normal (and its deep modes) |
| --- | --- | --- |
| First arrow after entering a folder (`first_arrow`) | marks item 1 | cursor to item 2, no mark |
| Printable keys in the file view (`printables`) | type-ahead | none: letters are free for bindings |
| A type-ahead jump (`type_ahead_selects`) | replaces the selection with the match | — |
| Refresh | keeps the selection | keeps the selection; never brings back marks the user changed meanwhile |
| A file vanishes | cursor to the next remaining row (else the one before), no new mark | same |
| Rename, new item, paste, reveal, play-next (`target_marks`) | marks the target as the cursor's file | moves only the cursor; explicit marks stay (a renamed mark follows its new name) |
| Cursor frame (`cursor_frame`) | no | yes |
| Shift+click (`shift_click_bulk`) | range from the anchor, replacing the marks | edits the bulk range from the cursor, additively; Ctrl+Shift+click unmarks cursor..click |
| Indicator (`indicate_always`) | only when an exit is bound | always |

Presentation is semantic: the policy sets classes such as `cursor-frame`, never
`mode-<name>`, so a new deep mode keeps the frame through its policy without a
stylesheet change. The user-facing consequences are on
[[Selection and Marks|Selection-and-Marks]].

## Indicator

The indicator is its own field in the status bar, left of the message, so a
status message never hides it. It uses the accent role. In `shallow` it is empty
unless a transition out of `shallow` is bound; then it shows `SHALLOW`, so a
stray key cannot change the rules unseen.

## The search modes in brief

The behaviour users see is on [[Search]]. The contract points:

- **The line** is a text field (scope `search-line`). GTK owns its editing;
  Drake owns Enter, Escape, Up, Down, Tab, Shift+Tab and BackSpace on the empty
  line. Tab never leaves the line, since leaving would end the search.
- **Line steps.** The line keeps a stack of its steps while it is open: each
  folder entered from the line and the `//` edge into `recursive`. BackSpace on
  the empty line pops the top step; with the stack empty, it does nothing and
  never falls through to the file view's Back. It does not repeat when held: a
  fresh press is needed to cross from erasing text to taking back a step.
- **Line navigation.** A step is recorded only after its navigation succeeds.
  The line's navigation carries its generation, so a superseded one is never
  honoured; closing the line drops it.
- **An active term** is window state: live in `search`, kept after confirm,
  highlighting matched characters. In `normal`, `n` / `Shift+n` step through
  matches. A new search, Escape in the line, a folder change or Escape in
  `normal` drops it.
- **Recursive sessions** walk once per session in the killable walk child and
  match off the main loop. Term edits reuse the stored candidates; a new root or
  traversal setting starts a new session and cancels the old work. Hits append
  in discovery order within one query; editing the term starts a new query
  generation, and stale results are discarded by session and query identity.
- **Marks belong to the chain** from `//` to its end. They survive query changes,
  also when the new query hides them, and the status line says so (for example
  "5 marked, 2 hidden"). An operation acts on all marks, shown or hidden.
- **Folding operations into a hit view** follows confirmed outcomes only, in
  order, in bounded main-loop turns (at most 4,096 rows scanned, 2,048 removed
  and 128 restored per turn).
- **Limits.** Term length, alternatives, segments, candidate bytes and the
  zoxide phase are bounded in `tuning.toml` (`[recursive]`, `[zoxide]`). A capped
  walk says so; a failed walk shows its error and leaves the mode and line as
  they are.

## Validation

- Resolver unit tests: the mode chain, user before built-in across modes,
  warning-free built-in keymaps for every mode, field ownership per situation.
- Core tests: each transition accepted from its source mode only; a refused
  transition changes nothing.
- Real-input Wayland suites (`bindings_marks`, `bindings_recursive`,
  `bindings_regions`): transitions refused from the wrong mode, by key and by
  name; refused while a dialog is open; a change during a held key; a
  configuration reload leaving open windows' modes alone; each mode from both
  start modes. `search_behind_popup` covers the implicit end behind centred
  dialogs, the line's text menu and Drake's context menu.

How to run them is on [[Validation]].

## Known gaps

- Configuration validation rejects only unknown mode names, so a deep mode such
  as `search` is accepted as a start mode.
- No unit test asserts that every deep mode has an exit reachable by a built-in
  key.
- The search lifecycle handlers still check the mode by name instead of
  branching on actions and policy fields alone.
