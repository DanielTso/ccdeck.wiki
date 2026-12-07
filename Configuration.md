# Configuration

After this page you can write or save a `config.toml` that changes the theme, layout, typography, status line, resume mode, key bindings and prices, and you know what happens when it has a mistake.

## Where the file lives

```text
$XDG_CONFIG_HOME/ccdeck/config.toml
```

which is `~/.config/ccdeck/config.toml` when `XDG_CONFIG_HOME` is not set. `XDG_CONFIG_HOME` counts only when it is an absolute path. `ccdeck doctor` prints the exact path it will read, whether the file exists, and an example file. `--config FILE` reads another file instead.

You can also edit theme, layout, typography, and status-line settings interactively from the `,` **Settings** overlay in the dashboard with instant live preview, and press `s` to save atomically (`0600`) to `$XDG_CONFIG_HOME/ccdeck/config.toml` (or the `--config` path when set).

## Rules

- ccdeck works without a config file. A missing default file means defaults. A file named with `--config` must exist, or ccdeck stops with an error.
- Config loading enforces regular-file and size checks (`1 MiB` max): symlinked dotfiles pointing to regular files are allowed, while FIFOs and special files are rejected.
- Every setting is optional.
- Unknown keys, bad values and out-of-range numbers are errors that name the key, so typos are caught instead of ignored:

  ```text
  Error: config: config.toml: unknown key layout.live_pane
  Error: config: config.toml: key layout.live_panes: 20 is outside 1 to 16
  Error: config: config.toml: key keys.new: key "q" is bound to both "quit" and "new"
  ```

- `--theme NAME` overrides `theme` in the file.
- ccdeck reads the file when it starts.

## Settings

| Key | Type | Default | Allowed values |
| --- | --- | --- | --- |
| `theme` | string | unset | One of the 12 built-in themes (`ember`, `tidepool`, `paper`, `contrast`, `tokyo-night`, `catppuccin-mocha`, `catppuccin-latte`, `gruvbox-dark`, `dracula`, `nord`, `rose-pine`, `solarized-light`) or the name of a table under `[themes]`. Unset: ccdeck picks `ember` or `paper` from the terminal background. See [Themes](Themes) |
| `layout.preview_ratio` | number | `0.55` | 0.2 to 0.8: the share of the screen width given to the preview pane |
| `layout.show_preview` | boolean | `true` | `true` shows the preview pane in Sessions; `P` toggles it |
| `layout.live_panes` | integer | `4` | 1 to 16: panes in the Live grid. `+` and `-` change it while running |
| `layout.live_layout` | string | `"auto"` | `auto`, `grid`, `columns`, `rows`, `main-side`. `L` cycles it |
| `layout.group_by_project` | boolean | `false` | `true` groups the session list by project at start; `g` toggles it |
| `layout.pane_color_mode` | string | `"palette"` | `palette`, `by-source`, `by-project`, `uniform` |
| `layout.pane_colors` | list of strings | unset | Optional custom palette colours (`#rgb`, `#rrggbb`, or ANSI `0`..`255`) used when `pane_color_mode = "palette"` |
| `layout.panes.<slot>` | table | none | Per-pane colour overrides (`border`, `title`, `badge`). Valid slots: `list`, `preview`, `usage_summary`, `usage_models`, `live_1`..`live_16` |
| `typography.glyphs` | string | `"unicode"` | `unicode`, `nerd`, `ascii` |
| `typography.borders` | string | `"rounded"` | `rounded`, `sharp`, `thick`, `minimal` |
| `typography.density` | string | `"compact"` | `compact`, `comfortable` |
| `typography.tab_style` | string | `"pill"` | `pill`, `underline`, `bracket` |
| `typography.italic` | boolean | `true` | Allow italic text where the theme uses it |
| `typography.markdown` | boolean | `true` | Render Markdown formatting in session transcripts |
| `status_line.enabled` | boolean | `true` | Show the live resource status bar above the footer (`B` toggles it) |
| `status_line.show_resources` | boolean | `true` | Show OS process count, CPU %, and RSS memory indicators |
| `status_line.show_burn_rate` | boolean | `true` | Show 5-minute token burn rate (`tok/m`) |
| `status_line.show_self_mem` | boolean | `false` | Show ccdeck's own heap memory usage |
| `resume.mode` | string | `"auto"` | `auto`, `tab`, `suspend`, `tmux-window`, `tmux-split`. See [Resume, fork, new and focus](Resume-fork-new-and-focus) |
| `resume.claude` | string | `"claude"` | The claude binary: a name looked up on `PATH`, or a full path. Must not be empty |
| `resume.agy` | string | `"agy"` | The agy binary: a name looked up on `PATH`, or a full path. Must not be empty |
| `keys.<action>` | list of strings | the defaults below | See [Keys](#keys) |
| `themes.<name>` | table | none | A custom theme (supports `pane_1`..`pane_8` tokens). See [Themes](Themes) |
| `prices."<model id>"` | table | none | A price override. See [Prices](#prices) |

## Keys

`[keys]` maps an action to a list of keys, spelled as Bubble Tea (the terminal UI library) spells them: `q`, `T`, `ctrl+c`, `enter`, `space`, `tab`, `shift+tab`, `esc`, `up`, `down`, `pgup`, `pgdown`, `home`, `end`. Listing an action replaces its keys; actions you leave out keep their defaults. The footer and the `?` overlay show your bindings.

```toml
[keys]
fork = ["F"]
next_pane = ["tab", "l"]
```

| Group | Action (default keys) |
| --- | --- |
| global | `sessions` (`1`), `live` (`2`), `usage` (`3`), `open` (`o`), `yank` (`y`), `settings` (`,`), `status_bar` (`B`), `close_tab` (`ctrl+w`, `X`), `next_tab` (`]`), `prev_tab` (`[`), `help` (`?`), `theme` (`T`), `back` (`esc`), `quit` (`q`, `ctrl+c`) |
| move | `up` (`up`, `k`), `down` (`down`, `j`), `page_up` (`pgup`, `ctrl+u`), `page_down` (`pgdown`, `ctrl+d`), `top` (`home`), `bottom` (`end`) |
| sessions | `resume` (`enter`), `fork` (`f`), `new` (`n`), `filter` (`/`), `search` (`p`), `sort` (`s`), `group` (`g`), `scope` (`a`), `toggle_preview` (`P`), `shrink_split` (`{`), `grow_split` (`}`), `subagent` (`A`), `markdown_doc` (`M`) |
| live | `next_pane` (`tab`), `prev_pane` (`shift+tab`), `zoom` (`z`), `more_panes` (`+`), `fewer_panes` (`-`), `live_layout` (`L`), `pin_pane` (`m`), `swap_left` (`<`), `swap_right` (`>`), `shrink_split` (`{`), `grow_split` (`}`), and `resume` (`enter`) |
| usage | `resume` (`enter`) |
| transcript | `next_fold` (`tab`), `prev_fold` (`shift+tab`), `expand` (`enter`, `space`), `expand_all` (`e`), `find` (`/`), `next_match` (`n`), `prev_match` (`N`) |

An unknown action, an empty key list, or one key bound to two actions that are active in the same view is an error at start-up that names the keys involved. The same key may be used for different actions in different views (`n` is both `new` in Sessions and `next_match` in the Transcript). `ctrl+c` always quits, even if you rebind `quit`.

## Prices

Price overrides are in dollars per million tokens. ccdeck uses them to estimate cost when Claude Code did not record one. Add one table per model id:

```toml
[prices."example-model"]
input = 3.0
output = 15.0
cache_read = 0.3
cache_write_5m = 3.75
cache_write_1h = 6.0
```

| Field | Meaning |
| --- | --- |
| `input` | Input tokens |
| `output` | Output tokens, thinking included |
| `cache_read` | Tokens read from the prompt cache |
| `cache_write_5m` | Tokens written to the 5-minute cache |
| `cache_write_1h` | Tokens written to the 1-hour cache |

- A table replaces that model's whole price, and the fields you leave out count as `0`. Give all five.
- Values must be zero or more.
- A model id may end in `+fast`, `+long` or `+fast+long` to price that model's fast-mode or long-prompt usage. A `[prices."claude-opus-5-5"]` table does not change the fast rates; `[prices."claude-opus-5-5+fast"]` does. Any other `+` suffix is an error.
- Your tables take precedence over Claude Code's own price cache. Model ids match exactly, then by prefix.

Where prices otherwise come from, and how tiers work, is on [Cost and context](Cost-and-context).

## Default reference (`ccdeck doctor` example)

The commented example below matches `internal/config/example.go`; every active setting shows its default value.

```toml
# ccdeck configuration.
# Every setting is optional. Unknown keys are an error, so typos are caught.

# Colour theme: a built-in name, or the name of a table under [themes].
# Unset, ccdeck picks a light or dark theme from your terminal background.
# theme = "ember"

[layout]
# Share of the screen width given to the preview pane, from 0.2 to 0.8.
preview_ratio = 0.55
# Show the preview pane in the list view.
show_preview = true
# Panes in the live grid, from 1 to 16.
live_panes = 4
# Live grid arrangement: auto, grid, columns, rows or main-side.
live_layout = "auto"
# Group the session list by project.
group_by_project = false
# How live panes pick colours: palette, by-source, by-project or uniform.
pane_color_mode = "palette"
# Optional custom palette colours for pane_color_mode "palette" (#rgb, #rrggbb or ANSI 0..255).
# pane_colors = ["#ff8800", "#00aaff"]

# Optional per-pane colour overrides (border, title, badge).
# Valid pane slots: list, preview, usage_summary, usage_models, live_1..live_16.
# [layout.panes.live_1]
# border = "#ff8800"
# title = "#ffffff"
# badge = "240"

[typography]
# Icon set: unicode, nerd or ascii.
glyphs = "unicode"
# Border style: rounded, sharp, thick or minimal.
borders = "rounded"
# Spacing density: compact or comfortable.
density = "compact"
# Tab header style: underline, pill or bracket.
tab_style = "pill"
# Allow italic text where the theme uses it.
italic = true
# Render markdown in session transcripts.
markdown = true

[status_line]
# Enable the status line section.
enabled = true
# Show CPU and memory resource indicators.
show_resources = true
# Show token and cost burn rate.
show_burn_rate = true
# Show ccdeck's own memory usage.
show_self_mem = false

[resume]
# How a session is opened: auto, tab, suspend, tmux-window or tmux-split.
# auto uses a new tmux window inside tmux, a native terminal tab when detected, and suspends ccdeck otherwise.
mode = "auto"
# The claude binary: a name looked up on PATH, or a full path.
claude = "claude"
# The agy binary: a name looked up on PATH, or a full path.
agy = "agy"

# Key bindings. Each action takes a list of keys; actions you leave out keep
# their defaults. Press ? in ccdeck to see the actions.
# [keys]
# quit = ["q", "ctrl+c"]

# A custom theme starts from a built-in or custom theme and overrides colour
# tokens. Colours are "#rgb", "#rrggbb" or an ANSI number from 0 to 255.
# [themes.mine]
# base = "ember"
# accent = "#ff8800"

# Price overrides in dollars per million tokens, used to estimate cost when
# Claude Code did not record one. Add one table per model id; a model id
# ending in +fast, +long or +fast+long prices that model's fast-mode or
# long-prompt usage, which otherwise has the rates in Claude Code's cache.
# [prices."example-model"]
# input = 3.0
# output = 15.0
# cache_read = 0.3
# cache_write_5m = 3.75
# cache_write_1h = 6.0
```

## A complete example

This file sets every kind of key, including custom themes with `pane_1`..`pane_8` tokens, typography, status line, per-pane colours, key overrides, and price overrides.

```toml
# ~/.config/ccdeck/config.toml

# Start on a custom theme (defined below). Unset to follow the terminal.
theme = "dusk"

[layout]
preview_ratio = 0.5
show_preview = true
live_panes = 6
live_layout = "main-side"
group_by_project = true
pane_color_mode = "palette"
pane_colors = ["#ff8800", "#00aaff"]

[layout.panes.live_1]
border = "#ff8800"
title = "#ffffff"
badge = "240"

[typography]
glyphs = "unicode"
borders = "rounded"
density = "compact"
tab_style = "pill"
italic = true
markdown = true

[status_line]
enabled = true
show_resources = true
show_burn_rate = true
show_self_mem = false

[resume]
mode = "tab"
claude = "claude"
agy = "agy"

# Listing an action replaces its default keys.
[keys]
quit = ["q", "ctrl+c"]
fork = ["F"]
next_pane = ["tab", "l"]
prev_pane = ["shift+tab", "h"]

# A custom theme starts from a built-in and overrides colour tokens.
[themes.dusk]
base = "paper"
accent = "#b0520e"
waiting = 208
gauge_high = "#c23a12"
pane_1 = "#b0520e"
pane_2 = "#3f7442"

# A theme may be based on another custom theme.
[themes.dusk-wide]
base = "dusk"
accent = "#3f7442"

# Dollars per million tokens. Give all five fields.
[prices."example-model"]
input = 3.0
output = 15.0
cache_read = 0.3
cache_write_5m = 3.75
cache_write_1h = 6.0

[prices."example-model+fast"]
input = 6.0
output = 30.0
cache_read = 0.6
cache_write_5m = 7.5
cache_write_1h = 12.0
```

## Environment variables

| Variable | Effect |
| --- | --- |
| `CLAUDE_CONFIG_DIR` | The Claude directory to read, unless `--claude-dir` is given. When it is set, `claude` is started with it too |
| `ANTIGRAVITY_CLI_DIR` | The Antigravity CLI directory to read, unless `--agy-dir` is given. When it is set, `agy` is started with it too |
| `XDG_CONFIG_HOME` | Where `ccdeck/config.toml` is looked for, when absolute |
| `XDG_CACHE_HOME` | Where the index cache goes (`ccdeck/` inside it), when absolute. Default `~/.cache` |
| `XDG_STATE_HOME` | Where the meter's state goes (`ccdeck/meter/` inside it), when absolute. Default `~/.local/state` |
| `NO_COLOR` | Set to `1` to draw without colour. See [Themes](Themes) |
| `TMUX` | Set by tmux. Decides what `resume.mode = "auto"` and `"tab"` mean |

Next: [Themes](Themes) for the colour tokens, [Cost and context](Cost-and-context) for the price rules.
