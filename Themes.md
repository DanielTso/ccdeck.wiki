# Themes

After this page you can pick from 12 built-in themes, use the Settings overlay (`,`), configure per-pane colours and typography presets, define your own theme, and run without colour.

## Built-in themes

| Name | Mode | Style |
| --- | --- | --- |
| `ember` | dark | Warm; the default on a dark terminal |
| `tidepool` | dark | Cool teal and slate |
| `paper` | light | Warm light; the default on a light terminal |
| `contrast` | dark | Black and white with saturated status colours |
| `tokyo-night` | dark | Deep indigo with cool blue accents |
| `catppuccin-mocha` | dark | Soft pastel tones on dark base |
| `catppuccin-latte` | light | Soft pastel tones on light base |
| `gruvbox-dark` | dark | Retro warm earth tones |
| `dracula` | dark | Purple and cyan on dark charcoal |
| `nord` | dark | Arctic blue-grey palette |
| `rose-pine` | dark | Muted rose and pine on deep plum |
| `solarized-light` | light | Classic warm cream light palette |

The exact colours are in [`internal/tui/theme.go`](https://github.com/DanielTso/ccdeck/blob/main/internal/tui/theme.go).

Pick a theme in any of four ways:

- press `T` to cycle through them (the status line names the theme);
- press `,` to open the Settings overlay and step through themes with live preview;
- set `theme = "paper"` in the [config file](Configuration);
- run `ccdeck --theme contrast`. `--theme` overrides the config file.

An unknown name is an error that lists the valid ones:

```text
Error: --theme: unknown theme "nosuch" (have ember, tidepool, paper, contrast, tokyo-night, catppuccin-mocha, gruvbox-dark, dracula, nord, rose-pine, catppuccin-latte, solarized-light)
```

## Light or dark

With no theme set (neither `theme` in the config nor `--theme`), ccdeck asks the terminal for its background colour at start-up and uses `ember` on a dark background and `paper` on a light one. Until the terminal answers, and when it does not answer, `ember` is used. If your terminal does not report its background, set `theme = "paper"` yourself.

Pressing `T` or picking a theme in `,` Settings stops ccdeck following the terminal. `T` cycles through the built-ins first and then your own themes, in name order.

While colour is on, ccdeck also asks the terminal to use the theme's background and text colours for as long as it runs.

## Settings overlay (`,`)

Press `,` anywhere in the dashboard to open the interactive **Settings** overlay. When ccdeck is following your terminal background automatically, the `Theme` row displays `auto (<theme>)` (for example `auto (ember)` or `auto (paper)`). Stepping `Theme` left or right (`←`/`→`) pins the chosen theme and previews every change live across the dashboard.

You can also adjust `Pane Color Mode`, `Live Layout`, `Live Panes`, `Preview Ratio`, `Show Preview`, and all `[typography]` and `[status_line]` options from the same overlay. Press `s` to save your preferences atomically to `$XDG_CONFIG_HOME/ccdeck/config.toml` (mode `0600`), or `esc` / `,` to close without writing to disk.

## Per-pane colours

Live panes and dashboard panels can be coloured individually under `[layout]` in `config.toml`:

- `pane_color_mode`: `"palette"` (default; cycles `pane_1`..`pane_8` or custom `pane_colors`), `"by-source"` (distinguishes `claude` vs `agy`), `"by-project"` (hashes each project path), or `"uniform"`.
- `pane_colors`: optional custom palette list for `pane_color_mode = "palette"`, using `#rgb`, `#rrggbb`, or ANSI numbers `0`..`255` (for example `pane_colors = ["#ff8800", "#00aaff"]`).
- `[layout.panes.<slot>]`: per-slot overrides for `border`, `title`, and `badge`. Valid slots are `list`, `preview`, `usage_summary`, `usage_models`, and `live_1`..`live_16`.

```toml
[layout]
pane_color_mode = "palette"
pane_colors = ["#ff8800", "#00aaff"]

[layout.panes.live_1]
border = "#ff8800"
title = "#ffffff"
badge = "240"
```

## Typography

Visual structure, glyphs, and transcript rendering are configured under `[typography]` (or toggled live in the `,` Settings overlay):

```toml
[typography]
glyphs = "unicode"     # unicode, nerd, or ascii
borders = "rounded"    # rounded, sharp, thick, or minimal
density = "compact"    # compact or comfortable
tab_style = "pill"     # pill, underline, or bracket
italic = true          # allow italic text where the theme uses it
markdown = true        # render Markdown in session transcripts
```

## Defining a custom theme

Add a `[themes.<name>]` table to the config file. `base` names the theme to start from, a built-in or another of your own; it defaults to `ember`. Every other key overrides one colour token. Your theme appears after the built-ins in the `T` cycle and can be selected with `theme = "<name>"` or `--theme <name>`.

```toml
theme = "dusk"

[themes.dusk]
base = "paper"
accent = "#b0520e"       # "#rgb" or "#rrggbb"
waiting = 208            # or an ANSI colour number, 0 to 255 (bare or quoted)
gauge_high = "#c23a12"
```

### Colour formats

| Format | Example |
| --- | --- |
| `#rrggbb` | `"#b0520e"` |
| `#rgb` | `"#fa0"` |
| ANSI colour number, 0 to 255 | `208` or `"208"` |

Anything else is an error that names the key, for example `key themes.dusk.accent`.

### Tokens

| Token | Used for |
| --- | --- |
| `background`, `text`, `muted` | The page, normal text, secondary text |
| `surface` | Background of the selected row |
| `border` | Rules, separators and empty gauge cells |
| `border_focused` | The focused pane's border and the help box |
| `accent` | The app name, key hints, the selection bar, the `›` before your prompts, highlights |
| `busy`, `idle`, `waiting`, `ended`, `unknown` | One colour per session status |
| `error` | Errors and failed tool results |
| `gauge_low`, `gauge_mid`, `gauge_high` | The three steps of the context gauge (under 60%, 60% to 84%, 85% and over) |
| `pane_1`..`pane_8` | The 8-colour pane palette used by `pane_color_mode = "palette"` |

An unknown token is an error that lists the valid ones.

### Basing one theme on another

A custom theme may be based on another custom theme, which may have a base of its own. A theme takes the colours of its base and its base's bases, and its own keys win.

```toml
[themes.dusk-wide]       # dusk, with a different accent
base = "dusk"
accent = "#3f7442"
```

A chain may hold up to five custom themes, the theme itself included. These are errors that name the key (for example `key themes.dusk-wide.base`):

- a base that does not exist;
- a cycle (`a` based on `b` based on `a`);
- a chain deeper than five custom themes;
- a custom theme with the name of a built-in;
- an unknown token or a bad colour.

## NO_COLOR

Status is never carried by colour alone: each status has its own glyph and word. With `NO_COLOR=1` set, ccdeck draws without colour, keeps bold text and glyphs, and leaves the terminal's own default colours alone.

```sh
NO_COLOR=1 ccdeck
```

The [status-line helper](Status-line-meter) also turns its colour off when `NO_COLOR` is set to anything, or when `TERM` is `dumb`.

If colours look wrong, see [Troubleshooting](Troubleshooting).
