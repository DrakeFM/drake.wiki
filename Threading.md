# Threading, effects and lifetimes

Drake's rule for responsiveness is simple to state: **no work that can take
time runs on the GTK main loop.** No `read_dir`, no `stat`, no decode, no
filesystem operation, not even "just this once". File managers rot through the
small `stat` done in a corner, not through the big obvious job.

## Threads and runtimes

| Where | What runs there |
| --- | --- |
| GLib main loop (the UI thread) | Widgets, input handling, command dispatch, folding results into state |
| Tokio runtime | One multi-thread runtime per process (`TOKIO` in `drake-core`): async I/O, sockets, waiting for children |
| Child processes | Hang-prone filesystem work (see [[Child Processes|Child-Processes]]) |
| Tokio's blocking pool | A few background reads (thumbnail decode, Info content) under a deadline |

GTK is single-threaded: widgets are touched only on the main thread, so the UI
cannot "get its own thread". The achievable guarantee is that the main loop does
no I/O. If no main-loop callback blocks, the user perceives no lag.

The window's `WindowCore` lives in `Rc<RefCell<_>>` on the main thread and is not
`Send`. Tokio tasks receive only `Send` data (paths, commands), never GObjects.
Results come back through `async_channel` and `glib::spawn_future_local`.

## Commands, effects and events

```text
adapter → Command → [dispatch: fast, no I/O] → start effect(s)
                                                    │ off the main loop, concurrent
                                                    ▼
                StateView ← fold ← Event ← effect ends
```

- A **command handler** validates, updates cheap in-memory state and describes
  the work. It never awaits I/O.
- An **effect** is that work, running off the main loop. It rejoins only as a
  result folded into state.
- **Folding** a result is also fast and runs on the main thread.

So the reducer is serial and the effects are concurrent. Serialising everything
would rebuild the freeze: one hung `stat` would jam the chain. What stays ordered
is the record of what happened: the recovery journals and each window's undo
history.

Effects come in two classes:

- **Reads** (list a folder, stat an entry, decode a thumbnail, load Info, resolve
  a link, load a preview) have no filesystem side effect and never touch undo
  history.
- **Mutations** (copy, move, rename, trash, delete, create, paste) change files,
  carry an inverse and live on the undo stack. Trash is the special case: a
  stopped trash keeps what it moved and records exactly that. Permanent delete
  has no inverse.

There are two independent stacks: navigation (Back/Forward) and mutation undo
(Ctrl+Z). An effect touches one of them or neither.

## Operands captured at birth

Effects run while the user keeps navigating, so no effect reads live UI state
(folder, selection) when it executes. Each captures absolute operands when it is
created. Deferred key actions capture their operands and the selection version
at the key press. Generation counters drop results of superseded loads.

Another process can still move or delete a target between capture and execution.
That is the effect's failure (for example "not found"), not a navigation problem.

## The read scheduler

All read effects go through one process-wide scheduler
([`crates/drake-core/src/scheduler.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake-core/src/scheduler.rs))
with separate lanes. Drake owns this queue on purpose: handing first-class work
to Tokio's large blocking pool would make it one task among hundreds under an
order that knows nothing of Drake's priorities, and a big pool hides hangs
instead of fixing them.

| Lane | Default slots (`tuning.toml [scheduler]`) | Work |
| --- | --- | --- |
| Navigation | 2 | Probing a folder before entering it |
| Visible | 4 | Metadata batches for rows on screen |
| Interactive | 4 | Clash checks, dialog data |
| Background | 4 | Info column, thumbnails, previews |
| Bulk | 2 | Large background reads |

- Navigation has reserved capacity, so visible metadata cannot use up that lane.
  Lanes neither impose a strict global order nor pre-empt running work.
- A shared heavy-job semaphore limits use of the blocking pool; waiters remain
  async tasks and occupy no blocking thread.
- A run deadline starts after admission to a lane; queue time is separate, so a
  slow neighbour cannot time out an effect that never ran.
- Cancellation is not bounded by a slot: a queued effect answers cancellation or
  a stale drop at once.

Visible metadata queues belong to windows and take turns, so one window's
whole-folder sort metadata cannot starve another window's visible rows.

## Terminal outcomes

Every effect has a closed lifecycle:
`Pending → Running → Done | Failed | TimedOut | Abandoned | Deferred`
([`effect.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake-core/src/effect.rs)),
matched without a wildcard, so a new state fails to compile wherever it is not
handled.

- Every submitted effect reports exactly one terminal state, with its effect id
  and optional window id. An end guard reports a failure if execution disappears
  without reporting, including a future that panicked or was never polled.
- `TimedOut` means the wait expired; `Abandoned` means the scheduler stopped
  waiting after cancellation, possibly before admission. Neither proves that a
  syscall ended or a child exited.
- A monotonic cancellation watermark supersedes older effects, and consumers
  check cancellation on buffered results before applying them.
- A completion for a window that no longer exists is logged, never silently
  dropped.

The closed lifecycle is the defence against the case nobody foresaw: novelty is
confined to what an effect does, never to how its lifetime is handled.

> **Not yet.** Nothing produces `Deferred` (a decision handed to the person)
> yet. Mutation jobs run under the job manager with their own worker slots and
> lifecycles rather than under the read scheduler. A bounded, counted
> quarantine for threads stuck past their deadline does not exist: the
> scheduler drops a timed-out future and releases its permit, and the work that
> can hang runs in killable children instead.

## Deadlines and cancel at source

Every effect is deadline-bounded. Blocking stat, probe, listing and walk work
runs in killable children, so a hung mount costs a killed process rather than a
leaked permit. The few reads on Tokio's blocking pool (thumbnail decode, Info
content) run under a deadline; a timeout there releases the permit while the
blocked thread lives on until the kernel lets it go.

Mutations follow operation-specific rules, listed on
[[File Operation Engine|File-Operation-Engine]].

## Bounded presentation

Work is bounded before presentation as well as during it:

- Flat-view and search rows publish in low-priority slices whose size adapts to
  the turn time, checking cancellation and generation before every slice.
- Recursive matching yields after a budget of comparisons.
- Walk channels are bounded, so slow presentation pushes back on the walk child.
- Large sorts snapshot keys in short main-loop slices, then compare and merge in
  a cancellable effect.
- An already-ready channel receive does not yield to GTK, so publication yields
  explicitly.

Large in-memory scans and widget creation can stall GTK without any I/O; they
are sliced, cached or moved through the same substrate.

## Window lifetime

**Closed is a state**, set when Drake accepts a window's close, before GTK hides
it.

- Nothing new starts from a closed window. Its callbacks do not regain
  permission to start work.
- Teardown supersedes the window's navigation, model, preview and git
  generations, so results in flight fold into nothing through checks they
  already make. It shuts down the window's socket, removes the socket file and
  unregisters from the daemon. It runs on accepted close, on application
  shutdown and as a dispose fallback, and it is idempotent.
- A closed window whose core still has running jobs is **parked** until they
  end, so completion, history and write-lock release still happen. The
  application stays alive meanwhile, bounded by `[jobs] shutdown_grace_secs`
  (default 30 s) plus a reap grace.

**Ownership.** A stored closure (signal or controller handler, action, timer,
callback field, a component's `Rc` closure) must not strongly retain its owner
through a cycle. Window action handlers hold no widget strongly at all, because
the window's action group outlives the window. The `components` scenario of the
window-identity Wayland suite checks that a closed window and every component it
built are freed.

## Stopping Drake

`SIGTERM`, `SIGINT` and `SIGHUP` enter a graceful stop, the only intended way to
end Drake on purpose:

- a process-wide latch prevents new windows and jobs; no queued job reaches its
  worker;
- every window closes as by "Close & cancel"; open prompts are dropped
  unanswered;
- the application quits on a later turn, once required holds are released;
- a repeated stop is logged and changes nothing.

A crash, `SIGKILL` or loss of the compositor runs no stop (GDK exits the process
when its Wayland connection breaks). Each mutating child then follows its own
parent-death path, and the rest goes to recovery at the next start.

## Late results and focus

Results carry request or generation identity and are checked again when
consumed. Navigation, a changed selection or text, a replaced preview and an
accepted close invalidate earlier work. Work that lands late may take focus only
while nobody has taken it elsewhere; see [[Focus Protocol|Focus-Protocol]].
