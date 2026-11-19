# Configuration

After this page you can write a `config.toml` that changes the theme, layout, resume mode, key bindings and prices, and you know what happens when it has a mistake.

## Where the file lives

```text
$XDG_CONFIG_HOME/ccdeck/config.toml
```

which is `~/.config/ccdeck/config.toml` when `XDG_CONFIG_HOME` is not set. `XDG_CONFIG_HOME` counts only when it is an absolute path. `ccdeck doctor` prints the exact path it will read, whether the file exists, and an example file. `--config FILE` reads another file instead.

## Rules

- ccdeck works without a config file. A missing default file means defaults. A file named with `--config` must exist, or ccdeck stops with an error.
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
| `theme` | string | unset | A built-in theme name (`ember`, `tidepool`, `paper`, `contrast`) or the name of a table under `[themes]`. Unset: ccdeck picks `ember` or `paper` from the terminal background. See [Themes](Themes) |
| `layout.preview_ratio` | number | `0.55` | 0.2 to 0.8: the share of the screen width given to the preview pane |
| `layout.live_panes` | integer | `4` | 1 to 16: panes in the Live grid. `+` and `-` change it while running |
| `layout.group_by_project` | boolean | `false` | `true` groups the session list by project at start; `g` toggles it |
| `resume.mode` | string | `"auto"` | `auto`, `suspend`, `tmux-window`, `tmux-split`. See [Resume, fork, new and focus](Resume-fork-new-and-focus) |
| `resume.claude` | string | `"claude"` | The claude binary: a name looked up on `PATH`, or a full path. Must not be empty |
| `keys.<action>` | list of strings | the defaults below | See [Keys](#keys) |
| `themes.<name>` | table | none | A custom theme. See [Themes](Themes) |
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
| global | `sessions` (`1`), `live` (`2`), `usage` (`3`), `open` (`o`), `help` (`?`), `theme` (`T`), `back` (`esc`), `quit` (`q`, `ctrl+c`) |
| move | `up` (`up`, `k`), `down` (`down`, `j`), `page_up` (`pgup`, `ctrl+u`), `page_down` (`pgdown`, `ctrl+d`), `top` (`home`), `bottom` (`end`) |
| sessions | `resume` (`enter`), `fork` (`f`), `new` (`n`), `filter` (`/`), `search` (`p`), `sort` (`s`), `group` (`g`), `scope` (`a`) |
| live | `next_pane` (`tab`), `prev_pane` (`shift+tab`), `zoom` (`z`), `more_panes` (`+`), `fewer_panes` (`-`), and `resume` (`enter`) |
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

## A complete example

This file sets every kind of key. It loads: it was run through ccdeck with `--config` before it was added to this page.

```toml
# ~/.config/ccdeck/config.toml

# Start on a custom theme (defined below). Unset to follow the terminal.
theme = "dusk"

[layout]
preview_ratio = 0.5
live_panes = 6
group_by_project = true

[resume]
mode = "tmux-window"
claude = "claude"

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
| `XDG_CONFIG_HOME` | Where `ccdeck/config.toml` is looked for, when absolute |
| `XDG_CACHE_HOME` | Where the index cache goes (`ccdeck/` inside it), when absolute. Default `~/.cache` |
| `XDG_STATE_HOME` | Where the meter's state goes (`ccdeck/meter/` inside it), when absolute. Default `~/.local/state` |
| `NO_COLOR` | Set to `1` to draw without colour. See [Themes](Themes) |
| `TMUX` | Set by tmux. Decides what `resume.mode = "auto"` means |

Next: [Themes](Themes) for the colour tokens, [Cost and context](Cost-and-context) for the price rules.
