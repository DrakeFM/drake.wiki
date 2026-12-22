# Install

Drake is built from source with Cargo. It is developed and tested on Arch Linux
under Wayland; other distributions and compositors are untested. Drake is at
version 0.1: configuration, keymaps and the automation protocol may still change
between releases.

## Requirements

You need a Rust toolchain and GTK 4. The default build also links WebKitGTK and
poppler-glib (the `preview-rich` feature); see
[Building without WebKitGTK and poppler](#building-without-webkitgtk-and-poppler)
for a build without them. On Arch Linux:

```sh
sudo pacman -S --needed gtk4 glib2 wayland gstreamer gst-plugins-base dav1d \
                        webkitgtk-6.0 poppler-glib rust pkgconf base-devel
```

## Build and install

```sh
git clone https://github.com/DrakeFM/drake
cd drake
cargo xtask install          # drake, drake-fsio, desktop file and themes into ~/.local
cargo xtask install-daemon   # optional: draked, drake-mcp and the user service
```

`cargo xtask install` builds the release binaries and then installs:

| What | Where |
| --- | --- |
| `drake` (the file manager) and `drake-fsio` (its file-operation helper) | `~/.local/bin/` |
| The desktop entry `org.drake.Drake.desktop` | `~/.local/share/applications/` |
| The application icon | `~/.local/share/icons/hicolor/scalable/apps/` |
| A D-Bus service that makes Drake the `org.freedesktop.FileManager1` provider ("Show in folder" from browsers and file choosers) | `~/.local/share/dbus-1/services/` |
| The shipped colour themes | `~/.config/drake/themes/` |

Themes that already exist there are kept, edited or not. To restore a shipped
theme, delete its file and run `cargo xtask install` again.

`cargo xtask install-daemon` runs the same install, then adds `draked` and
`drake-mcp` to `~/.local/bin/`, installs the user service `draked.service`,
enables it and restarts it. You only need it if you want the coordinating daemon
or the MCP server for AI assistants; see [[Adapters]].

Make sure `~/.local/bin` is on your `PATH`.

## Optional runtime tools

The rest of the previews and integrations use these. Each is detected when it
is needed; a missing one is named in the preview or status bar instead of silently
dropping the feature.

```sh
sudo pacman -S --needed gst-plugins-good gst-plugins-bad gst-plugins-ugly gst-libav \
                        pandoc libreoffice-fresh git ffmpeg ffmpegthumbnailer poppler \
                        xdg-utils zoxide adwaita-icon-theme
```

| Package | What it gives you |
| --- | --- |
| `gst-plugins-good`, `-bad`, `-ugly`, `gst-libav` | Codecs for audio and video previews |
| `pandoc` | Previews of DOCX, ODT, EPUB, RTF, FB2 and text markup formats (reStructuredText, Org, LaTeX, …) |
| `libreoffice-fresh` | Previews of spreadsheets and presentations (XLSX, XLS, ODS, PPTX, PPT, ODP) |
| `git` | Git status in the status bar, the Git column and the diff view of the preview |
| `ffmpeg` | `ffprobe`, for media durations in the Info column |
| `ffmpegthumbnailer` | Video thumbnails |
| `poppler` | `pdfinfo`, for PDF page counts in the Info column |
| `xdg-utils` | `xdg-open`, which opens files in their default application and, when enabled, external links from previews |
| `zoxide` | Frequently used folders first in recursive search; see [[Search]] |
| `adwaita-icon-theme` | File and folder icons |

### Building without WebKitGTK and poppler

Without `webkitgtk-6.0` and `poppler-glib` (leave them out of the requirements
above), install the lean build:

```sh
cargo xtask install --lean          # drake with the features gui,git, plus drake-fsio
cargo xtask install-daemon --lean   # the same, then the daemon
```

`--lean` builds `drake` with `--no-default-features --features gui,git`;
`cargo xtask build --lean` builds it without installing. Such a build still
previews images, SVG, audio and video. Formats that need the rich renderers
(HTML, Markdown, text, CSV, PDF and the pandoc and LibreOffice conversions) say
so in the preview panel.

## Licence note

Drake is licensed under either the MIT license or the Apache License 2.0, at your
option. A binary built with the default `preview-rich` feature links poppler, which
is licensed under the GPL, so such a binary is distributed under the GPL's terms.

## First start

```sh
drake                       # opens your home folder
drake ~/Documents           # opens a folder
drake ~/Documents/notes.md  # opens its folder with the file selected
```

`drake --help` lists all options. `drake --debug` stays in the foreground and
mirrors the log to the terminal.

Drake starts in **shallow** mode, which works like other file managers. Read
[[Concepts]] next for the cursor, marks and the keyboard-first **deep** mode.

To get a configuration file that lists every option with its default, run:

```sh
cargo xtask config
```

It writes `~/.config/drake/drake.toml` only if no configuration exists yet. See
[[Configuration]].

## Uninstall

```sh
cargo xtask uninstall          # drake, drake-fsio, desktop file, icon, D-Bus service
cargo xtask uninstall-daemon   # stops the user service, removes draked and drake-mcp
```

Your configuration and themes in `~/.config/drake/` stay.

## All repository tasks

`cargo xtask` without a task lists them:

| Task | What it does |
| --- | --- |
| `check` | Compile every crate, target and supported feature boundary |
| `test` | Unit and integration tests; file fixtures stay under `target/` |
| `test-crash` | Fault-injection suites with real helper children |
| `test-wayland` | Real windows in a private headless Sway; an argument filters the tests |
| `lint` | rustfmt check, then clippy with warnings as errors |
| `fmt` | Format every crate |
| `build` | Release binaries; fails if `drake-fsio`, `draked` or `drake-mcp` links a GUI library |
| `install` | Build, then install `drake`, `drake-fsio`, desktop files and themes into `~/.local` |
| `uninstall` | Remove what install put in place; configuration and themes stay |
| `install-daemon` | Install, then `draked`, `drake-mcp` and the user service; restarts `draked` |
| `uninstall-daemon` | Stop the user service and remove `draked` and `drake-mcp` |
| `config` | Write the documented `drake.toml` template unless a configuration exists |
| `deny` | Advisories, licenses, bans and sources (needs `cargo-deny`) |

`cargo xtask test-wayland` starts its own headless Sway, so no window appears on
your screen and Sway need not be your desktop. It needs `sway`, `wtype`, `wlrctl`,
`grim`, `gdbus` (glib2) and `fusermount3` (fuse3) on `PATH`, and `/dev/fuse` for
its hung-mount scenarios. Contributors find more in the Contributing pages.
