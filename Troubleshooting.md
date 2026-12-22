# Troubleshooting

Drake reports what goes wrong in the status bar, in plain words, and writes the same
to its log. This page lists where to look and the usual causes.

## Logs and debug mode

| File | Written by |
| --- | --- |
| `$XDG_STATE_HOME/drake/drake.log` (normally `~/.local/state/drake/drake.log`) | `drake` |
| `$XDG_STATE_HOME/drake/draked.log` | `draked` |

Normal launches detach and discard terminal output. To watch Drake while you
reproduce a problem, run it in the foreground:

```sh
drake --debug ~/some/folder
```

`--debug` mirrors the log to the terminal. `DRAKE_LOG` sets the detail, with the
usual `tracing` filter syntax; the default is `info`:

```sh
DRAKE_LOG=debug drake --debug ~/some/folder 2> /tmp/drake-debug.log
```

Every message the status bar shows is in the log too, under the target
`drake::status` at the level of its tone (`ERROR`, `WARN` or `INFO`) with the
window's `window_id`.

When you report a bug, include the build marker from `drake --version` or the window
title (`v0.1.0 (<commit> · <time>)`). Rebuilding does not replace the installed
binary: `cargo xtask install` does, so check which `drake` you are running.

## A preview says something is missing

Each format names what it needs:

| Message | Fix |
| --- | --- |
| "This preview needs Drake built with preview-rich (WebKitGTK and poppler)." | Install `webkitgtk-6.0` and `poppler-glib` and build with the default features |
| "Rich preview needs pandoc …" | Install `pandoc` |
| "LibreOffice isn't installed …" | Install `libreoffice-fresh` |
| A missing GStreamer plugin is named | Install `gst-plugins-good`, `gst-plugins-bad`, `gst-plugins-ugly` or `gst-libav` |
| "Git LFS pointer — the content isn't downloaded." | Run `git lfs pull` in the repository |
| "Image too large to preview (over 100 megapixels)." | The image is refused on purpose to protect memory |

No video thumbnails: install `ffmpegthumbnailer`. Empty Info cells for media or
PDFs: install `ffmpeg` (for `ffprobe`) and `poppler` (for `pdfinfo`). See
[[Install]].

## Slow or unreachable network mounts

Drake never waits on the disk in the window itself, so a hung mount does not freeze
it. Instead, an item or folder gives up after a deadline and the status bar says so,
for example "… timed out (unreachable mount?)". On a mount that is merely slow,
raise the deadlines in `drake.toml`:

```toml
[timeouts]
probe_ms = 15000      # opening a folder
stat_ms = 8000        # sizes and dates
```

All timeouts are listed in [[Configuration]].

## Drake opened Home instead of my folder

When the path you started Drake with cannot be used, Drake opens Home and says why
in the status bar ("… does not exist; opened ~ instead", "… is not readable; …").
It never guesses a nearby folder. See [[Navigating]].

## "Checking for interrupted operations…" at start

Drake was stopped in the middle of a copy, move or trash operation. For each
interrupted operation it offers **Keep** (accept the files as they are) or
**Revert** (restore the state before the operation where ownership is clear).
Escape postpones the decision to the next start. If a path needed for reverting is
occupied, Drake keeps the journal and backup so you can sort it out by hand. See
[[File Operations|File-Operations]].

## The trash does not work on a drive

Some filesystems have no trash, and a disk can stop responding. Drake never turns a
move to the trash into permanent deletion on its own: it stops and offers **Retry**,
**Delete** permanently or **Leave them**.

## The daemon or MCP server does not answer

- `drake-mcp` says "draked is not running": start it with
  `systemctl --user start draked.service`, or install it with
  `cargo xtask install-daemon`.
- The log says "daemon speaks another protocol — running standalone": the running
  `draked` is from another build. Run `cargo xtask install-daemon` to install and
  restart the matching one.
- Without `XDG_RUNTIME_DIR`, the sockets go under `/tmp/drake/`, and Drake refuses
  that folder if it does not belong to you.
- The status bar says "draked cannot reach this window: its socket path is N bytes":
  a Unix socket path holds at most 107 bytes, and the window's socket
  `$XDG_RUNTIME_DIR/drake/window-<pid>-<token>-<id>.sock` adds about 55 to
  `XDG_RUNTIME_DIR`. The window works, but `draked` and `drake-mcp` cannot drive
  it; start Drake with a shorter `XDG_RUNTIME_DIR`.

See [[Adapters]].

## Rendering problems

Drake leaves the choice of GTK renderer to GTK by default. To try another one, set
`GSK_RENDERER` for a single run:

```sh
GSK_RENDERER=cairo drake --debug
```

`cairo` draws on the CPU only; `gl`, `ngl` and `vulkan` use the GPU.

## Configuration changes do nothing

- Drake reads `~/.config/drake/drake.toml` (or `$XDG_CONFIG_HOME/drake/`). Problems
  in it show in the status bar when you save.
- `[drake] mode` applies to new windows only.
- A `[keys]` section is not read; bindings live under `[bindings]`. Run
  `cargo xtask config` for an annotated template (only if you have no
  `drake.toml` yet), or compare with
  [the template in the repository](https://github.com/DrakeFM/drake/blob/main/crates/drake/resources/drake.toml).
- External links in previews are off by default: set `external_links = true` under
  `[preview]`.
