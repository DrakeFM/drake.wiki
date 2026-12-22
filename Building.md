# Building

Drake builds with Cargo. Repository tasks (building, testing, linting,
installing) are Rust code in
[`crates/xtask`](https://github.com/DrakeFM/drake/tree/main/crates/xtask), run
as `cargo xtask <task>`. `cargo xtask` with no task lists them. The repository
holds Rust and Markdown only, plus the TOML data Cargo and Drake read.

## Prerequisites

A Rust toolchain and GTK 4. On Arch Linux:

```sh
sudo pacman -S --needed gtk4 glib2 wayland gstreamer gst-plugins-base dav1d \
                        rust pkgconf base-devel
```

The default build also needs `webkitgtk-6.0` and `poppler-glib` for rich
previews; `cargo xtask build --lean` and `cargo xtask install --lean` build
`drake` without them (`--no-default-features --features gui,git`). Optional runtime tools (pandoc, LibreOffice, git, ffmpeg, zoxide and
others) are detected at runtime; [[Install]] lists them and what each enables.

```sh
git clone https://github.com/DrakeFM/drake.git
cd drake
cargo xtask build
```

## Tasks

| Task | What it does |
| --- | --- |
| `cargo xtask check` | Compiles every crate and target and each supported feature combination (see below) |
| `cargo xtask test` | Unit and integration tests; no compositor needed. Fixtures, journals and trash data stay under `target/` |
| `cargo xtask test-crash` | Fault-injection suites with real helper children |
| `cargo xtask test-wayland [filter]` | Real windows in a private headless Sway; an argument selects a suite or filters test names |
| `cargo xtask lint` | `cargo fmt --check`, then clippy with warnings as errors (also with the test and perf features) |
| `cargo xtask fmt` | Formats every crate |
| `cargo xtask build [--lean]` | Release build of `drake`, `drake-fsio`, `draked` and `drake-mcp`; fails if any binary but `drake` links a GUI library. `--lean` builds `drake` with the features `gui,git` only |
| `cargo xtask install [--lean]` | `build` (with `--lean` as given), then installs `drake`, `drake-fsio`, the desktop entry, icon, FileManager1 D-Bus service and themes into `~/.local` |
| `cargo xtask uninstall` | Removes what `install` put in place; configuration and themes stay |
| `cargo xtask install-daemon [--lean]` | `install`, then `draked`, `drake-mcp` and the `draked` systemd user service; restarts the daemon |
| `cargo xtask uninstall-daemon` | Stops and disables the service and removes `draked` and `drake-mcp` |
| `cargo xtask config` | Writes the documented `drake.toml` template unless a configuration exists |
| `cargo xtask deny` | `cargo deny check advisories bans licenses sources` (needs `cargo-deny`) |

Which task supports which claim is on [[Validation]].

## Features

The `drake` crate has these Cargo features:

| Feature | Default | Enables |
| --- | --- | --- |
| `gui` | yes | The GTK application: widgets, models, views, CSS theming. Without it the library builds GTK-free (the file-operation tests run that way); the `drake` binary requires it |
| `preview-rich` | yes | HTML and Markdown through WebKitGTK, PDF through poppler-glib, syntax highlighting, CSV |
| `git` | yes | Git status in the status bar and detail view, and the diff view; uses the `git` command, no extra library |
| `test-hooks` | no | Fault injection for the crash and Wayland suites. **Never install a build with it** |
| `perf-script` | no | `DRAKE_PERF_SCRIPT` scripted measurement runs (see [[Performance]]) |

Without WebKitGTK and poppler:

```sh
cargo build --release -p drake --no-default-features --features gui,git
```

A binary built with the default `preview-rich` feature links poppler, which is
licensed under the GPL, so such a binary is distributed under the GPL's terms.
The source is MIT or Apache-2.0.

`cargo xtask check` compiles: the whole workspace; `drake` with `gui`, with
`gui,git`, with `gui,preview-rich`, with `perf-script`; the GTK-free `drake`
library; and `drake-fsio` with its test features. A change that touches a
feature boundary must keep every one of these building: gate only what depends
on a feature, never general behaviour, so the lean build keeps working.

## Installing

```sh
cargo xtask install          # drake, drake-fsio, desktop file and themes into ~/.local
cargo xtask install-daemon   # optional: draked, drake-mcp and the user service
```

`install` puts:

- `drake` and `drake-fsio` into `~/.local/bin`, `drake-fsio` first and each by
  rename, because a running `drake` pins its helper by inode and a new `drake`
  must never find a half-written helper;
- the desktop entry, the icon and the `org.freedesktop.FileManager1` D-Bus
  service into `~/.local/share`, using the absolute path of the installed
  `drake` (a session's `PATH` often lacks `~/.local/bin`);
- the shipped themes into `~/.config/drake/themes`, keeping any file that
  exists, edited or not. Delete a theme and install again to restore its stock
  palette.

`install` copies; it does not link. **A rebuild is not live until you install
again**, and launchers, keybindings and D-Bus activation start the installed
copy. Check the build marker in the window title to see which binary runs.

The daemon is opt-in: a desktop user should not carry its binary size, attack
surface or background service. An installed `draked` can come from another
build than a running `drake`; the [[Daemon Protocol|Daemon-Protocol]] version
check handles that. `install` never touches a daemon it did not install.

## The build marker

Every binary carries a marker:

```text
v<version> (<short commit>[-dirty] · <build time>)
```

`-dirty` marks uncommitted changes, `nogit` replaces the commit outside a git
checkout, and the build time is local time with its zone (UTC when `date` is
unavailable). Setting `DRAKE_BUILD_TIME` overrides it and forces a re-stamp.
`drake --version` prints the marker, and the window title shows
`Drake <marker> — <path>`.

## Build-time tuning

[`tuning.toml`](https://github.com/DrakeFM/drake/blob/main/tuning.toml) holds
Drake's internal knobs: scheduler slots, job limits, listing and walk caps,
timeouts, daemon limits. Each crate's build script turns it into
`crate::tuning::<section>::<KEY>` constants and checks the couplings between
values. To change one for your machine, put just those keys into an untracked
`tuning.local.toml` beside it (same layout) and rebuild.

What a user changes at runtime lives in `drake.toml` instead (see
[[Configuration]]). Wire opcodes, framing, journal and cache format versions and
decoder safety caps are fixed constants in the code, not tuning.

## Running what you built

Always run with `--debug` when observing the app, and capture stderr for the
whole run:

```sh
DRAKE_LOG=debug target/release/drake --debug /path/to/testbench 2>drake-debug.log
```

A normal launch from a terminal detaches and discards stdout and stderr;
`--debug` stays in the foreground and mirrors the log.

`cargo xtask test-wayland` builds `target/release/drake` **with** `test-hooks`.
After it ran, the binary in `target/release` is a test build: rebuild (or
`cargo xtask build`) before launching it directly. `cargo xtask install` always
rebuilds without hooks before copying.

## Dependencies

When an external dependency changes (a native-library crate, a subprocess tool,
a runtime plugin probe, a codec, a loader for a new preview format), update the
README's install section and [[Install]] in the same change. `cargo xtask deny`
checks the dependency policy in
[`deny.toml`](https://github.com/DrakeFM/drake/blob/main/deny.toml).
