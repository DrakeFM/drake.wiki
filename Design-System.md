# Design System

Drake's visual identity is **dark-first, calm and information-dense**. A table of
files should read like a well-set spreadsheet, not a glossy app: nothing decorative
competes with the file list. The reference is Windows Explorer's interaction quality
(clarity, forgiveness, directness), not the GNOME/Adwaita visual language.

The values below come from the stylesheet
[`crates/drake/resources/style.css`](https://github.com/DrakeFM/drake/blob/main/crates/drake/resources/style.css)
and the theme code in
[`crates/drake/src/config.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake/src/config.rs).
How users pick and write themes is in [[Themes]].

## Typography

- **UI font:** the desktop's default sans. Drake ships no font of its own.
- **Compact scale.** Rows and body text use the base size. Secondary text steps
  down: metadata cells (size, modified, info) and path crumbs at **0.9em**, the
  bottom strips at **0.85em**.
- **Weight carries emphasis, not size.** The current path crumb and warning or error
  messages use weight 500; the mode indicator uses 600. Everything else is regular.
- **Long text is shortened in the middle** (`/very/long/.../filename`) by GTK; the
  full text lives in the tooltip and the log and is never cut in the code.

## Shape and borders

- **Radii:** 4px for interactive chips (buttons, the path entry, menu items, the
  drop highlight); 6px for thumbnail tiles, popovers and menus; 8px for centred
  dialogs. Nothing is rounder than 8px.
- **Rows** are dense: detail rows have 2px vertical padding at the default density.
- **Borders are hairlines (1px) and structural**, never decorative: under the header
  bar and the column headers, and a faint rule between table rows. Each edge between
  regions has exactly one owner.
- **Header bar:** at least 42px high, running edge to edge.
- **Resize gutters** have a wide grab zone and draw one thin line. After a short hover
  (220 ms) the line widens into an accent stripe over 160 ms; leaving resets it at
  once. Both durations are build-time values in `tuning.toml`.
- **Scrollbars** are slim (6px) with a transparent trough.

## Layout

```
┌───────────────────────────────────────────────────────────────┐
│ Header  [◀ ▶]  [ path / crumbs … ]          [view] [preview]  │  bg-raised, ≥ 42px
├───────────┬───────────────────────────────────┬───────────────┤
│ Sidebar   │ File view                         │ Preview       │
│ Places    │ Name        Size    Modified Info │  toolbar      │
│ Favorites │ folder/     —       …        …    │  body         │
│ Trash     │ file.txt    4.0 KiB …        …    │               │
│           │                    ┌──────────┐   │               │
├───────────┤                    │ job rows │   │               │
│ Shelf     │                    └──────────┘   │               │
├───────────┼───────────────────────────────────┼───────────────┤
│ shelf bar │ status · mode line                │ preview status│  bg-raised strips
└───────────┴───────────────────────────────────┴───────────────┘
```

- **Two views only:** Detail (a table of drawn rows) and Thumbnail (a grid of
  tiles). There is no third view. See [[Views]].
- **The file view is the star.** File view, column headers, preview toolbar and
  preview body share `bg`. Sidebar, shelf and header use `bg-raised`, which is
  darker than `bg` in the default theme, so they recede. The selection is a filled
  `bg-selected` bar across the whole row.
- **Bottom strips.** Shelf, file area and preview each own a raised strip at the
  bottom with a common height and typography. The preview's strip stays present when
  empty, also in theater mode; its renderer fills it with image dimensions, PDF pages,
  text lines and encoding, diff statistics or the media controls.
- **The file area's strip** is the feedback channel described in [[Philosophy]]:
  messages first, else the selection context. Job rows float above it over the end
  of the list rather than pushing the list up.

## Components

| Component | Treatment |
| --- | --- |
| Detail table | Column headers on `bg` in `fg-muted`. Rows on `bg`; hover `bg-hover`; selected `bg-selected` across the full width. Size, Modified and Info in `fg-muted` at 0.9em |
| Info column | Drake's own: one line of type-specific detail, such as `1920 × 1080 px`, a duration, a page count or an item count |
| Thumbnail tiles | Icon and label in a box with a 6px radius. The tile, not the grid slot, is the hit target and what lights up on hover and selection |
| Path bar | Crumbs in `accent`, separators in `fg-dim`, the current folder in `fg` at weight 500. Editing shows an entry with a dimmed suggestion after the text |
| Buttons | Flat by default; hover `bg-raised-hover`. The primary button fills `accent` with `fg-on-accent` text. A destructive button fills `danger` with black or white text, whichever contrasts |
| Popovers and menus | One surface colour, `bg-popover`; items hover to `bg-popover-hover`; accelerator hints in `fg-dim`; disabled items in `fg-disabled` |
| Status strip | `fg` normally; warnings in `warn` and errors in `danger`, both weight 500. The mode indicator in `accent` at weight 600 |
| Focus | The focus outline uses `accent`, never a fixed blue. Rubber band and text selection follow the theme too |
| Region flash | An inset `accent` ring above a region that fades out after focus moves into it |
| Drop target | A folder under the pointer gets a highlight and an inset `accent` ring. Files are never drop targets |

## Voice

Drake explains itself and never condescends. Messages are plain, specific and honest:
*"X is not readable; opened ~ instead."* · *"Can't undo a permanent delete — you were
warned."* A warning states what happened and what Drake did about it: never a bare
error code, never "see the log".

## Colour system

Colours have two layers: a **semantic palette** of ten roles, written in a theme file,
and a **stylesheet** that uses only CSS custom properties derived from them, never a
literal colour. Switching themes is a configuration change, not a stylesheet edit.

### The ten roles

`bg`, `bg-raised`, `bg-selected`, `fg`, `fg-dim`, `fg-on-accent`, `accent`,
`danger`, `warn`, `border`. Their meaning and the default values are listed in
[[Themes]]. Ten roles cover everything: needing more means a theme author is thinking
about widgets rather than meaning.

### Derived shades

Every further shade is mixed **in Rust** when the theme is resolved, not written in
theme files and not computed with CSS `color-mix()`. That keeps the stylesheet
portable across GTK versions and every theme at exactly ten roles. A widget that maps
to neither a role nor a shade needs a case for a new role, not an inline colour. In
the table, "A t → B" means A mixed by fraction t toward B.

| Shade | Derivation | Used for |
| --- | --- | --- |
| `line` | `border` if its contrast against both `bg` and `bg-raised` is at least 1.15; otherwise `bg-raised` 0.06 → `fg` | Structural edges of the window chrome |
| `bg-hover` | `bg` 0.75 → `bg-selected` | Row hover in the file view |
| `bg-raised-hover` | `bg-raised` 0.25 → `fg` | Hover on sidebar, header and path buttons |
| `bg-text-selection` | `bg` 0.5 → `bg-selected` | Text selection in fields |
| `bg-faint` | `bg` 0.06 → `fg` | The rule between table rows |
| `bg-popover` | `bg` 0.08 → `fg` | Popover and menu surface |
| `bg-popover-hover` | `bg-popover` 0.08 → `fg` | Menu item hover and keyboard cursor |
| `danger-hover` | `bg-popover` 0.25 → `danger` | Hovered destructive rows in lists |
| `fg-muted` | `fg` 0.4 → `fg-dim` | Column headers; size, modified and info cells |
| `fg-disabled` | `fg-dim` 0.15 → `bg` | Disabled items, scrollbar hover |
| `accent-hover` | `accent` 0.15 → `bg` | Hovered accent buttons |
| `accent-rubber` | `accent` at alpha 0.2 | Rubber-band selection |
| `on-danger` | Black or white, by the luminance of `danger` | Text on a destructive button |
| `focus-ring` | `fg` | Emitted for completeness; the stylesheet does not use it |

The two `line` thresholds are build-time values (`theme.line_contrast`,
`theme.line_mix` in `tuning.toml`). Hover is derived from the selection colour rather
than tinted with `fg`, because `fg` tints read too faintly. Raised surfaces keep an
`fg`-based hover because palettes such as Nord put `bg-raised` and `bg-selected`
almost on top of each other. Text selection sits halfway between `bg` and
`bg-selected` so it stays visible in a field on an already selected row.

### Pipeline

Loading the configuration resolves the active theme (before the window appears at
startup, in the background on a reload), fills missing roles from `dark` and derives
the shades. Applying it emits the roles and shades as a `:root { --bg: …; … }` block
in front of the stylesheet, fills the stylesheet's animation durations from
`tuning.toml`, and swaps the display's style provider. At startup this happens before
any widget is drawn, so no unstyled content flashes.

The `dark` theme is
[`crates/drake/themes/dark.toml`](https://github.com/DrakeFM/drake/blob/main/crates/drake/themes/dark.toml),
compiled into the binary as the default and the fallback for missing roles.
