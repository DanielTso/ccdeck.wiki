# Themes

After this page you can pick a built-in theme, understand how ccdeck chooses between light and dark, define your own theme, and run without colour.

## Built-in themes

| Name | Style |
| --- | --- |
| `ember` | Dark, warm. The default on a dark terminal |
| `tidepool` | Dark, cool |
| `paper` | Light. The default on a light terminal |
| `contrast` | Black and white with saturated status colours |

The exact colours are in [`internal/tui/theme.go`](https://github.com/DanielTso/ccdeck/blob/main/internal/tui/theme.go).

Pick one in any of three ways:

- press `T` to cycle through them (the status line names the theme);
- set `theme = "paper"` in the [config file](Configuration);
- run `ccdeck --theme contrast`. `--theme` overrides the config file.

An unknown name is an error that lists the valid ones:

```text
Error: --theme: unknown theme "nosuch" (have ember, tidepool, paper, contrast)
```

## Light or dark

With no theme set (neither `theme` in the config nor `--theme`), ccdeck asks the terminal for its background colour at start-up and uses `ember` on a dark background and `paper` on a light one. Until the terminal answers, and when it does not answer, `ember` is used. If your terminal does not report its background, set `theme = "paper"` yourself.

Pressing `T` stops ccdeck following the terminal. `T` cycles through the built-ins first and then your own themes, in name order.

While colour is on, ccdeck also asks the terminal to use the theme's background and text colours for as long as it runs.

## Defining a custom theme

Add a `[themes.<name>]` table to the config file. `base` names the theme to start from, a built-in or another of your own; it defaults to `ember`. Every other key overrides one colour token.

```toml
theme = "dusk"

[themes.dusk]
base = "paper"
accent = "#b0520e"       # "#rgb" or "#rrggbb"
waiting = 208            # or an ANSI colour number, 0 to 255 (bare or quoted)
gauge_high = "#c23a12"
```

Your theme appears after the built-ins in the `T` cycle and can be selected with `theme = "<name>"` or `--theme <name>`.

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
