# Configuration

Drake reads its settings from `drake.toml` in its configuration directory,
normally `~/.config/drake/drake.toml` (`$XDG_CONFIG_HOME/drake/drake.toml`). The
file is optional: every setting has a default.

**Drake never writes `drake.toml`.** To get a file that lists every option with its
default, commented out, run in the repository:

```sh
cargo xtask config
```

It copies the documented template only if no configuration exists yet. The
template is
[`crates/drake/resources/drake.toml`](https://github.com/DrakeFM/drake/blob/main/crates/drake/resources/drake.toml);
tests keep it equal to the defaults in the code. Remove the `# ` in front of a key
to change it.

## Live reload

Drake reloads the file the moment you save it, including every included file and
files created after startup. Problems show in the status bar. Each section falls
back to its defaults on its own: a mistake in `[preview]` does not undo your
`[theme]`. Numbers outside their supported range are clamped, with the key named in
the warning. A key written twice keeps the later value, with a warning.

A reload applies the theme, density, columns, sort preferences, Git markers, key
bindings and preview settings to open windows at once; other values apply from
their next use. An open window keeps its mode; `[drake] mode` only chooses the mode
of new windows.

## Includes

```toml
include = ["bindings/personal.toml", "themes/overrides.toml"]
```

`include` goes at the top level, before any `[section]`. The listed files are read
in order (each may include more) and then the including file is applied on top.
Tables merge key by key; lists, including `[]`, replace earlier lists. Relative
paths, also in nested includes, resolve from the configuration directory; absolute
paths work too. A missing included file, a cycle or an invalid value gives a
warning. Includes are limited to 16 levels and 128 files.

## Settings

| Section | Key | Default | Meaning |
| --- | --- | --- | --- |
| `[theme]` | `preset` | `"dark"` | A theme file name from `~/.config/drake/themes/` without `.toml`; see [[Themes]] |
| | any of the ten colour roles | — | Overrides that role of the preset |
| `[view]` | `folders_first` | `true` | Folders above files in every view and sort column |
| | `collapse_link_loops` | `true` | A folder link back to an ancestor opens the real folder |
| | `density` | `"normal"` | Row padding: `"compact"`, `"normal"` or `"wide"` |
| `[columns]` | `order` | `["name", "size", "mtime", "type", "info", "git"]` | Detail columns in order; also `acl`. Unlisted columns are hidden |
| | `raw_types` | `false` | Type column shows `image/png` instead of `PNG image` |
| `[preview]` | `line_numbers` | `false` | Line numbers in the text preview |
| | `external_links` | `false` | Open non-local links from Markdown/HTML previews with the system handler |
| | `max_text_lines` | `2000` | Most lines a text preview shows |
| | `max_text_kib` | `2048` | Most of a text file a preview reads, in KiB |
| `[typing]` | `type_ahead_ms` | `800` | Pause after which type-ahead starts a new search |
| | `type_ahead_miss_ms` | `300` | The same after a key that matched nothing |
| `[status]` | `message_secs` | `6` | How long a status message stays (longer while hovered) |
| | `visible_symbol`, `hidden_symbol` | `"visible"`, `"hidden"` | Labels in the item count |
| `[jobs_bar]` | `job_grace_ms` | `250` | How long a file operation runs before it gets a progress row |
| | `effect_grace_ms` | `600` | The same for background reads |
| | `hide` | `[]` | Background reads that never get a row: `navigating`, `listing`, `details`, `thumbnails`, `preview`, `walking` |
| `[jobs]` | `shutdown_grace_secs` | `30` | Once no window is left, how long cancelled jobs may finish undoing their work (0 to 3600) |
| `[timeouts]` | `stat_ms` | `2000` | File sizes and dates; folder listings in the path bar |
| | `probe_ms` | `4000` | Opening or entering a folder |
| | `mutate_ms` | `4000` | Rename, new folder, new file, links |
| | `content_io_ms` | `2000` | Info column reads |
| | `tool_ms` | `5000` | Info column tools (`pdfinfo`, `ffprobe`) |
| | `thumbnail_ms` | `5000` | One image thumbnail |
| | `video_thumbnail_ms` | `10000` | One video thumbnail |
| | `preview_ms` | `10000` | Rendering one preview |
| `[flat]` | `max_entries` | `50000` | Most entries the flat view lists |
| `[sidebar]` | `min_file_view_px` | `250` | The sidebar hides while the file list is narrower (0: never) |
| `[selection]` | `additive_bulk` | `true` | A deep-mode Shift range adds to the marks; `false` replaces them |
| `[drake]` | `mode` | `"shallow"` | Mode of new windows: `"shallow"` or `"normal"` (deep) |
| `[search]` | `end_on_focus_leave` | `true` | The search line closes when focus leaves it |
| | `case` | `"smart"` | `"smart"`, `"insensitive"` or `"sensitive"` |
| `[recursive]` | `match` | `"mixed"` | `"substring"`, `"fuzzy"` or `"mixed"`; see [[Search]] |
| | `max_entries` | `200000` | Most entries one recursive search walks and keeps |
| `[zoxide]` | `query` | `true` | Recursive search shows zoxide's folders first |
| | `add` | `false` | Tell zoxide every folder Drake enters |
| `[thumbnails]` | `cell_px` | `64` | Starting tile size of the thumbnail view |
| | `cache_entries` | `128` | Decoded thumbnails kept in memory |
| `[shelf]` | `after`, `after_copy`, `after_move` | `"clear"` | Shelf entries after a transfer: `"clear"` or `"keep"` |
| | `undo_restore` | `"add"` | `"add"`, `"ask"` or `"leave"`; see [[Staging Shelf|Staging-Shelf]] |
| `[git.symbols]` | `staged`, `modified`, `deleted`, `untracked`, `renamed`, `conflict`, `clean` | `*` `!` `x` `?` `>` `≠` (empty) | Markers in the Git column |

Raise the `[timeouts]` for slow network mounts. They bound how long Drake waits for
an answer, not how long the system may take.

## Key bindings

Every key Drake reacts to runs an action, and every action can be rebound under
`[bindings]`. The [[Key Reference|Key-Reference]] lists them all with their default
keys.

```toml
[bindings]
"view.hidden" = "Ctrl+period"          # one key
"history.redo" = ["Ctrl+Shift+Z"]      # a list replaces all default keys
"view.flat" = []                       # [] unbinds

# Optional: keys to switch between shallow and deep in an open window
"mode.shallow-normal" = "Ctrl+Alt+D"
"mode.normal-shallow" = "Ctrl+Alt+S"

[bindings.normal.file-view]            # deep mode, file view only
"search.next" = "Ctrl+N"
```

- **Keys** are modifiers (`Ctrl`, `Shift`, `Alt`, `Super`) and a GDK key name:
  `Z`, `F5`, `Delete`, `BackSpace`, `Left`, `space`, `Menu`, `Tab`, `slash`, …
- **Quote action names:** an unquoted dot would nest TOML tables.
- **Scopes:** `[bindings.preview]` applies only while the preview has focus. A scope
  inherits what it does not set from the enclosing one (`[bindings.preview.find]`
  from `[bindings.preview]`, that from `[bindings]`).
- **Modes:** `[bindings.shallow]`, `[bindings.normal]`, `[bindings.search]` and
  `[bindings.recursive]` hold one mode's own keys and are looked up before the
  shared ones; scopes nest inside them (`[bindings.normal.file-view]`). Search and
  recursive inherit from normal.
- **Families:** an action inherits from its family when it has no keys of its own,
  for example `cancel.selection` from `cancel`.
- **Your settings come first** along the whole lookup; the built-in defaults are used
  only where you set nothing.
- **Timing:** a binding can be a table, such as
  `{ keys = "F4", trigger = "press", repeat = false }`, with an optional
  `while-held` (an action name, or `false`).

Invalid entries are reported in the status bar while the rest of your bindings stay
in effect.

## Files Drake uses

| Location | Contents |
| --- | --- |
| `~/.config/drake/drake.toml` | Your settings (never written by Drake) |
| `~/.config/drake/themes/*.toml` | Colour themes; `cargo xtask install` adds the shipped ones without overwriting yours |
| `$XDG_CONFIG_HOME/drake/bookmarks` (`~/.config/drake/`) | Your sidebar favorites, beside `drake.toml` |
| `$XDG_DATA_HOME/drake/drake.db` (`~/.local/share/drake/`) | Remembered state: sort order per folder, column widths, preview width, shelf height, cached Info values |
| `$XDG_DATA_HOME/drake/jobs/` | Journals of running operations, for recovery after a crash |
| `$XDG_STATE_HOME/drake/shelf` (`~/.local/state/drake/`) | The staging shelf |
| `$XDG_STATE_HOME/drake/drake.log`, `draked.log` | Logs; see [[Troubleshooting]] |
| `$XDG_CACHE_HOME/drake/preview/` (`~/.cache/drake/`) | Converted previews (LibreOffice output, images extracted by Pandoc) |
| `~/.cache/thumbnails/` | The freedesktop thumbnail cache, shared with other applications |

Drake does not change other programs' configuration as a side effect of an
ordinary action. It opens files through `xdg-open` and reads, but never writes,
MIME associations such as `mimeapps.list`. Git integration is read-only. The one
exception is `[zoxide] add`, off by default, which reports folders to zoxide through
zoxide's own command.

## Build-time tuning

Internal values such as worker counts, debounce times, preview limits and animation
durations are not settings. They live in
[`tuning.toml`](https://github.com/DrakeFM/drake/blob/main/tuning.toml) in the
repository and are compiled into the build. One of them may interest users:
`[display] renderer` picks GTK's renderer (`"auto"`, `"vulkan"`, `"ngl"`, `"gl"` or
`"cairo"`). A `GSK_RENDERER` environment variable always wins over it.
