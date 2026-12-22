# Performance

Drake's responsiveness rests on the rules on [[Threading]]: no I/O on the main
loop, bounded work, killable children. This page is about measuring it.

## What to measure

For a change to a hot path, measure before and after, in a release build, on a
stated fixture. Keep apart:

- **command-handler time**: how long the dispatch itself takes;
- **worst main-loop turn**: the longest stretch GTK could not draw or take input;
- **completion time**: until the work is done;
- **presentation latency**: from input to the frame showing its result.

16 ms is the perception threshold, not a gate. A turn between 16 and about 32 ms
does not block a change; it becomes a follow-up. Functional success is not a
latency measurement, and a missing measurement is unknown, not fine.

Record with the numbers: the build and features, hardware and graphics backend,
cache state (cold or warm), sample count and statistic, and the file, folder or
record counts. Three medians do not establish a p99. Do not mix a warm synthetic
probe with a cold real-file run without labelling the difference.

## Instrumentation

Performance tracing is part of every build and costs only a cheap check while it
is off. It is on when the log filter enables `drake::perf` at debug level:

```sh
DRAKE_LOG=info,drake::perf=debug target/release/drake --debug ~/fixture 2>perf.log
```

| Variable | Effect |
| --- | --- |
| `DRAKE_PERF_MIN_MS` | Log spans and effects at least this long (default 1 ms, from `tuning.toml [perf]`) |
| `DRAKE_PERF_JSON=<file>` | Also append events as JSON lines with `t_wall_ns`, subject to the `DRAKE_LOG` filter |
| `DRAKE_PERF_T0_WALL=<ns>` | The launcher's wall-clock time in nanoseconds, so start-up is measured from the launch, not from `main` |
| `DRAKE_PERF_EXIT=<mark>` | Quit when the named mark is reached, for repeated start-up runs |

What it reports:

- **Marks** time since process start (`mark_once` once per thread); delayed
  frame-clock reports can be back-dated.
- **Spans** time a scope and keep a short per-thread history (256 by default),
  so a stall report can name what ran.
- **Per-frame accumulations** combine many short scopes (such as row binds) and
  flush after paint.
- **Scheduler measurements** separate queue wait, run time and outcome.
- **The main-loop watchdog** ticks every 2 ms while perf is on and logs any gap of
  16 ms or more with the spans that ran in it.
- **Input tracing** follows handler, frame wait, layout, paint and compositor
  presentation. The alignment of input and presentation clocks is established
  for Sway; on other compositors treat it as unverified. Physical scanout comes
  later still and cannot be measured in software.

The code is
[`crates/drake-core/src/perf.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake-core/src/perf.rs).

## Scripted runs

The script runner exists only in builds with the `perf-script` feature:

```sh
cargo build --release -p drake --features perf-script
DRAKE_LOG=info,drake::perf=debug \
DRAKE_PERF_SCRIPT='flat,refresh:3000,hidden,up,back' \
  target/release/drake --debug ~/fixture 2>perf.log
```

- With instrumentation on, the script starts after the first window shows,
  after `DRAKE_PERF_SCRIPT_DELAY_MS` (default 1500 ms, at most 60 s).
- Steps are separated by commas; `step:ms` sets the wait after a step (default
  1500 ms).
- Steps include view and navigation changes (`flat`, `hidden`, `refresh`, `up`,
  `back`, `forward`, `preview`, `cancel-load`), selection and focus probes
  (`select-all`, `log-selection-count`, `log-focus`), recursive search
  (`recursive=<term>`, `recursive-confirm`, `recursive-escape`), and `undo`,
  `trash`, `wait`. The full list is in
  [`window/perf_script.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake/src/window/perf_script.rs).
- Steps that change files (`touch`, `edit`, `replace`, `rm`, `mv`) refuse to run
  unless the folder contains a `.drake-perf-fixture` marker file.
- `fold-leave-all` and `fold-restore-all` change a search hit view through
  history without touching the filesystem.

Scripts exercise window helpers and watchers. They do not prove physical key
hold and release, focus routing or a person's acceptance; those need the
Wayland suites and a hand test (see [[Validation]]).

## Mechanisms worth knowing

- Large hit scans, removals, renames and restores yield in bounded main-loop
  steps; their cost includes sorted-list shifts and the work for rows hidden
  below others.
- Precomputed sort keys let a byte-wise sorter avoid repeated callbacks only when
  every sorter in the chain supports keys.
- Listing publishes names and entry types before any metadata, so a folder's
  rows appear at once and sorting by size or date re-sorts as values arrive.
