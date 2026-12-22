# Themes

A theme is a small TOML file that assigns ten colour **roles**. Drake derives every
other shade (hover, selection, separators, disabled text, …) from those ten, so a
theme stays short and every theme covers the whole interface.

## Choosing a theme

```toml
[theme]
preset = "nord"          # loads ~/.config/drake/themes/nord.toml
# accent = "#ff79c6"     # any role can be overridden on top of the preset
```

The change applies as soon as you save `drake.toml`. Without a preset, Drake uses
`dark`.

`cargo xtask install` puts the shipped themes into `~/.config/drake/themes/`:

`dark` (the default), `light`, `catppuccin-mocha`, `solarized-dark`,
`solarized-light`, `dracula`, `nord`, `tokyo-night`, `gruvbox-dark`,
`gruvbox-light`, `one-dark`, `everforest-dark`, `rose-pine`, `kanagawa`,
`monokai-pro`, `ayu-mirage`, `github-dark`.

The available themes are simply the `.toml` files in that folder, by file name,
plus the built-in `dark`. Install never overwrites a theme file that exists, so your
edits survive an upgrade; to restore a shipped theme, delete its file and install
again.

## Writing a theme

Create `~/.config/drake/themes/<name>.toml` with the ten roles:

```toml
bg           = "#1e1e2e"
bg-raised    = "#181825"
bg-selected  = "#45475a"
fg           = "#cdd6f4"
fg-dim       = "#6c7086"
fg-on-accent = "#1e1e2e"
accent       = "#89b4fa"
danger       = "#f38ba8"
warn         = "#f9e2af"
border       = "#313244"
```

| Role | Used for |
| --- | --- |
| `bg` | The file view and window background |
| `bg-raised` | Sidebar, shelf, header bar and the bottom strips: one step away from `bg` |
| `bg-selected` | Selected rows and cells |
| `fg` | Primary text |
| `fg-dim` | Secondary text: separators, accelerator hints, placeholders |
| `fg-on-accent` | Text on an accent-coloured surface |
| `accent` | Focus, active and selected indicators, links, path crumbs, progress |
| `danger` | Destructive buttons, errors, permanent-delete warnings |
| `warn` | Warning messages |
| `border` | Dividers and popup outlines |

The values above are `dark`, derived from Catppuccin Mocha. Its `bg-raised` is
darker than `bg`, so sidebar and header recede and the file list sits forward;
other themes (Nord, for example) make it lighter.

Then select it with `preset = "<name>"`.

## When something is missing

- A preset with no file, or an unreadable one, falls back to `dark` with a warning
  that lists the known themes.
- A role missing from a theme is taken from `dark`, with a warning.
- Unknown keys and non-string values are reported and ignored.

`dark` is compiled into Drake, so a broken theme folder can never leave the window
unstyled.

## Syntax highlighting and documents

Source code in the preview uses a light or dark highlighting palette chosen from the
brightness of your `bg`. Rendered Markdown and Pandoc documents take their colours
from the active theme.

How the roles become the full palette is described in
[[Design System|Design-System]].
