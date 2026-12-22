# Code rules

These are the rules every change to Drake keeps. The canonical text is the
repository's
[`AGENTS.md`](https://github.com/DrakeFM/drake/blob/main/AGENTS.md), the
contributor contract for people and coding agents alike; this page follows it.
If the two ever disagree, `AGENTS.md` wins and this page is corrected.

Documentation sometimes lags the code. Check the actual code and Cargo features
before claiming a feature is built or missing, and correct the page that is
wrong.

## Safe Rust

No `unsafe` in first-party code. A safety comment is not an exception. Use safe
crate APIs, GObject subclass fields, or helper processes as appropriate. Cargo
enforces this with `unsafe_code = "forbid"` for every crate.

## Fail without losing data

Malformed files, invalid CLI or MCP parameters, corrupt configuration,
unavailable mounts, permission errors and full disks must produce actionable
errors, not panics or silent success. Data integrity and recovery come before
feature completion. Use `Result` with useful context at fallible boundaries;
unfinished operations report unsupported behaviour explicitly.

- Do not add `unwrap`, `expect`, `panic!`, `unreachable!`, `todo!` or
  `unimplemented!` for input-dependent failures. A local invariant must be
  demonstrable from the code, not assumed from a file name, a widget lifecycle or
  an external response. Failing tests may still assert and panic.
- Validate input-derived indices, lengths, offsets and counts. Use checked
  arithmetic when overflow means invalid input; saturate only when saturation is
  semantically correct.
- Preserve non-UTF-8 paths, respect string boundaries, reject invalid numeric
  values, and bound allocation, recursion and traversal.
- Worker failure must reach a terminal job state and a useful error. Do not
  blindly recover poisoned locks or wrap mutations in `catch_unwind` and
  continue: first establish which invariants remain valid and how partial work is
  recovered.
- Every crash or data-loss fix needs a focused regression test reproducing its
  cause.

## Responsive main loop

No I/O on the GTK main loop, including a single `stat` or `read_dir`. Command
handlers declare work and return promptly. Slow work belongs in the existing
effect and job infrastructure, with results folded back into state on the main
thread. Do not add a parallel ad-hoc worker mechanism. See [[Threading]].

- Preserve scheduler priorities, deadlines, cancellation and stale-result
  handling.
- Capture absolute operands when work is created; later navigation must not
  change what an operation acts on.
- Preserve undo and recovery semantics when changing mutations.
- Bound queued work and realised widgets as well as concurrent workers. Request
  viewport work on demand, cancel it when no longer relevant, and release
  retained resources.
- Large in-memory scans and widget creation can stall GTK without any I/O:
  slice, cache or move that work through the existing substrate.

## Window lifetime

Closed is a state, set when Drake accepts a window's close. Nothing new starts
from a closed window; late results are dropped by generation; running jobs
finish on the window's parked core.

A stored closure (a signal or controller handler, an action, a timer, a callback
field, an `Rc` closure a component keeps) must not strongly retain its owner,
directly or through its component graph. Use `downgrade()` or
`glib::clone!(#[weak] …)` where a path closes a cycle. Trace the ownership path
before weakening: a capture that forms no cycle may stay strong. Window action
handlers hold no widget strongly at all, because the window's action group
outlives the window. The window-identity Wayland test (scenario `components`)
checks that a closed window and every component it built are freed.

## Keyboard, focus and bindings

Focus has two levels: Ctrl+Tab and F6 cycle regions; Tab cycles and wraps
within the current region. Read the [[Focus Protocol|Focus-Protocol]] before
changing input handling, including capture and bubble propagation phases.

Keyboard-driven header controls remain focusable and take part in their region's
Tab order. Pointer-only chrome opts out with `set_focusable(false)`: window
minimise/maximise/close, the jobs-bar cancel button, sidebar row-action popover
buttons, preview toolbar toggles and path crumbs. Read-only preview content
(images, CSV) uses `set_can_focus(false)`. The preview's text documents are the
exception: the WebView and the PDF view take focus on click and are a Tab stop
of the preview region, so a selection can be copied (Ctrl+C) and cleared
(Escape); the WebView also scrolls by key. Modal dialogs and transient popovers
have their own focus scopes.

Bindings (see [[Binding Protocol|Binding-Protocol]]):

- Everything Drake does is an action, and every action is bindable, including
  what Drake does inside fields (completion, rename stepping, a field's Escape
  and Enter). What GTK does in a field (caret motion, BackSpace/Delete, text
  selection, the clipboard inside the text) is a GTK default and not an action.
- The action catalogue (`catalogue.rs` and `defaults.toml` in the bindings
  module) is the single source of truth for action names and default keys.
- Handlers ask for actions, never for chords; the keymap owns the chords. Library
  code that shows a hint or matches a key by action name uses a catalogue action.
- No leader key and no user-visible modes. Internal states are fine where they
  make behaviour provable, as long as users can operate Drake without knowing
  them. A held key is a gesture, not a mode.
- Every action is reachable from the core by name (`Command::Action`), under the
  same scope, popup boundary and availability as its keys, so any adapter can
  trigger it without rebuilding the behaviour.
- Safety boundaries such as modal focus containment never depend on
  user-configurable bindings.

## Dependencies and visuals

Update the dependency list ([[Install]]) and the README's install section in the
same change whenever external dependencies change: native-library crates,
subprocess tools, runtime plugin probes, codecs, and loaders required by newly
registered preview formats.

Use the existing semantic theme roles and shared popup components. Consult the
[[Design System|Design-System]] before introducing colours, widgets or
interaction conventions.

## Comments

A comment explains why the code is the way it is now. Never narrate development
history in code: no "renamed from", "used to", "after the refactor". History
belongs in commit messages.

Handlers that implement a binding family member carry a `binding: <action>`
comment naming it (see [[Binding Protocol|Binding-Protocol]]).

## Architecture boundaries

- Dependencies point one way: `drake-core` ← `drake-fsio` ← `drake`, and
  `drake-core` ← `drake-daemon`, `drake-mcp`. Nothing below `drake` links GTK.
- Adapters express actions as `Command`s through the shared dispatcher. Keep
  shared behaviour behind this contract rather than reimplementing it separately
  in GUI, CLI or MCP handlers. See [[Core]].

## Plans and reviews

A plan is reviewed before code is written. Check it against these points:

- A change that breaks a written contract (`AGENTS.md`, a design or protocol
  page) updates that contract in the same change.
- Gate only what depends on a feature, never general behaviour; the lean build
  keeps working.
- Asynchronous results carry a unique request id bound to one pending chain.
  Navigation, focus, mode and repeated keys make a result stale, and a stale
  result changes nothing.
- Deferred operations fix their absolute targets and selection version when the
  key is pressed; later navigation never redirects them.
- Every effect has exactly one terminal outcome, including timeout, cancellation
  and never-started.
- State event priority concretely: window capture, region capture, bubble.
- New core commands take a mandatory window id; no `Option` means "the active
  window".
- Security claims match the API's actual guarantee word for word.
- Name exact cost formulas for budgets and limits; counters backing an invariant
  use checked arithmetic and fail explicitly.
- Define the no-op cases (for example Ctrl+C with nothing selected).
- Verification sections list one `cargo test` command per name filter.

Safety-critical file code (reversal, journals, transfers, recovery) needs every
contradiction in its plan resolved as an explicit guarantee before
implementation: process death, blocked I/O, aborted compensation, unknown
outcome, ownership hand-over. Verify each claim against the code by symbol or
line, keep states distinguishable ("filesystem committed" is not "result
applied" is not "cleanup allowed"), and never promise what the code does not
give, such as `SIGKILL` timing or power-loss behaviour.

Extend proven machinery before writing a new state machine. If review rounds
keep adding states, stop and re-check the goal against what the existing engine
already guarantees. Never simplify a protocol by making the user's case slower or
less capable.

A question whose wrong answer makes an operation hit the wrong target (close,
delete, routing) is a safety question, never a lookup.

## Keep changes focused

Update the relevant wiki page when behaviour changes. In a hand-off, distinguish
source inspection, automated checks and manual verification. How to validate is
on [[Validation]]; what may go public is on
[[Publication Rules|Publication-Rules]].
