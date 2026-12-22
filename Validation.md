# Validation

Choose the checks that fit the change, report what actually ran and its limits,
and never claim a gate passes because it is documented. Building and the task
list are on [[Building]].

## Which check supports which claim

| Change | Run |
| --- | --- |
| Anything | `cargo xtask check`, `cargo xtask test`, `cargo xtask lint` |
| File operations, undo, recovery | also `cargo xtask test-crash` |
| GUI behaviour, focus, keys, windows | also `cargo xtask test-wayland` (or the suites it touches) |
| Dependencies | also `cargo xtask deny` |
| A hot path | a before/after measurement (see [[Performance]]) |

A plan's verification section lists one `cargo test` command per name filter,
for example:

```sh
cargo test -p drake --no-default-features --lib core::binding
cargo test -p drake --lib window::keys
```

### `cargo xtask test`

Unit and integration tests without a compositor or FUSE: the GTK-free crates,
the GTK-free `drake` library with the `review` suites, the GUI crate's own unit
tests (they link GTK but need no display; the few that do are ignored and belong
to the Wayland suites), a check that a default build contains none of the test
aids switched on by environment variables (`DRAKE_POPUP_DEMO`,
`DRAKE_PERF_SCRIPT`), and
the Wayland suites' own unit tests. Test fixtures, journals and trash data are
kept under `target/tmp/test-runtime` (`TMPDIR` and `XDG_DATA_HOME` point there).

### `cargo xtask test-crash`

Builds `drake-fsio` and `drake` with `test-hooks` and runs the fault-injection
suites against real helper children: `review_followup`, `reversal_shutdown`,
`reversal_abandon`, `trash_batch`, `queued_cancel`, `child_signals`,
`shutdown_mark`, `helper_parity`, `trash_undo_timing`, and `drake-fsio`'s
`helper_requests`.

Crash hooks need a `test-hooks` build and the real executable's helper modes,
not substitute workers. Checkpoints can deliberately wait for the harness, which
then kills the child; such holds are test controls, never production timing
assumptions.

### `cargo xtask test-wayland`

Runs the ignored tests of `drake-wayland-tests`
([`crates/drake-wayland-tests/tests/`](https://github.com/DrakeFM/drake/tree/main/crates/drake-wayland-tests/tests))
one at a time, each suite in its own private headless Sway. No window appears on
your screen, synthetic input never reaches your session, and Sway need not be
your desktop.

It needs on `PATH`: `sway`, `swaymsg`, `wtype`, `wlrctl`, `grim`, `gdbus`
(glib2), `fusermount3` (fuse3) and `wl-paste` (wl-clipboard), and `/dev/fuse`
for its hung-mount scenarios. It refuses to start without them.

```sh
cargo xtask test-wayland                    # every suite
cargo xtask test-wayland bindings_regions   # one suite (a file name in tests/)
cargo xtask test-wayland recursive_marks    # tests whose name matches
```

The suites: `bindings_marks`, `bindings_recursive`, `bindings_regions` (real key
input per mode, region and field), `case_fold`, `config_includes`, `followup`,
`graceful_stop`, `live_window_cycles`, `reversal`, `window_identity` (window and
daemon identity, closing with jobs, the `components` scenario that checks a
closed window and everything it built are freed) and `window_sockets`.

The task builds `target/release/drake` with `test-hooks`; launch nothing from
`target/release` afterwards without rebuilding.

Each drake under test runs with `XDG_RUNTIME_DIR`, `XDG_CONFIG_HOME` and the other
base folders inside its evidence folder. It inherits `DBUS_SESSION_BUS_ADDRESS`,
but a test window cannot end up in a running Drake: Drake registers as a
`NON_UNIQUE` GApplication, so no instance claims the application id on the bus
or hands its command line to another. The scenarios that own
`org.freedesktop.FileManager1` (`window_identity`, `live_window_cycles`,
`graceful_stop`) start a private `dbus-daemon` first.

When a window's socket cannot be bound (for example because the evidence path
makes `$XDG_RUNTIME_DIR/drake/window-….sock` longer than the 107 bytes a Unix
socket takes), the harness stops waiting and reports the log line instead of
timing out on "real window sockets"; the window says so in its status bar.

A step that clicks at coordinates derived from widget geometry first sets the
window to a fixed floating size (`Run::set_window_size`, as the screenshot steps
do), so its clicks do not depend on how large Sway tiles the window.

## Evidence

Source inspection, an automated assertion, a screenshot and a person's
acceptance each establish different facts. Record which were checked.

- Claims about runtime behaviour that come from reading code are unverified until
  a trace run confirms them. GTK event delivery routinely defeats conclusions
  drawn from the source.
- A new test that passes on the fixed build is a behaviour test. It becomes a
  regression test only after a run on the unfixed state fails for the original
  cause.
- Every crash or data-loss fix needs a focused regression reproducing its cause.
- Report skips as skips, never as passes. Re-running until green does not explain
  an intermittent failure.

## GUI changes

GUI regression tests exercise the real entry point and lifecycle, not an
isolated helper: first entry, repeated switches, and the relevant resize, focus,
zoom, cancellation or navigation transitions. Inspect the rendered result with
realistic file names in narrow and wide layouts.

Before a user-facing change goes to a hand test, walk every state of the widget:
empty, valid, each invalid input, edited back, an asynchronous result pending or
failed. What the UI shows must be what the action then does. Put the decision
logic in a pure function with a unit test per state.

## Hand tests

Hand-test steps must be doable by one person with one keyboard and the Drake
window focused:

- replace harness-only actions (socket commands, file writes while a key is
  held) with a delayed shell command;
- name the visible confirmation to watch for;
- include a baseline step showing the old behaviour;
- for steps racing a timer, raise the timer in the test configuration first.

## Fixtures

Generate small synthetic fixtures in disposable locations, with isolated data,
cache and state folders. Include what the change can meet: non-UTF-8 names,
links, permission failures, deep trees, very large counts, truncated media,
interrupted operations. For external corpora record provenance and licence, pin
a version and verify checksums; keep large files out of git.

## Logs

Observe the app in debug foreground mode and capture the whole run:

```sh
DRAKE_LOG=debug target/release/drake --debug /path/to/fixture 2>drake-debug.log
```

- `DRAKE_LOG` takes a `tracing` filter (default `info`), for example
  `DRAKE_LOG=info,drake::perf=debug`.
- Logs are written to `$XDG_STATE_HOME/drake/` (default
  `~/.local/state/drake/`): `drake.log` for the app, `draked.log` for the
  daemon. The app mirrors to stderr only with `--debug`; the daemon always
  writes to stderr too.
- A normal launch from a terminal detaches into a new session and discards its
  output. A failed detach continues in the foreground.
- Warnings that belong to a window appear in its status bar; start-up warnings
  wait until the first window can show them.
- Effect failures, timeouts and abandonments log at `debug`; successful
  completions at `trace`, so normal reloads do not flood the log.

## Test-only controls

The Wayland suites drive Drake through a test-only control socket and hooks
available in `test-hooks` builds: holding listings by sequence to inspect
intermediate states, counting window construction and disposal, background
surface and focus-ring probes. They are test controls, not user features, and
never present in an installed build.
