# Quick start

After this page you have seen the dashboard on invented data, checked your Claude Code and Antigravity CLI directories, and know the keys that matter — including opening tabs, tweaking Settings, and resuming sessions.

## 1. Try it on invented data

```sh
ccdeck --demo
```

`--demo` reads nothing from your Claude or Antigravity CLI directories. It shows a dozen invented sessions — some of them live and changing, with realistic subagent transcripts (`A`) — so you can look around safely. Press `q` to quit. In the demo the projects do not exist on disk, so resume, fork and new fail with a message by design.

## 2. Check that ccdeck can see your sessions

```sh
ccdeck doctor
```

Look at the `Claude directory` and `Antigravity CLI directory` blocks (either default directory may be missing as long as at least one exists). Also check the `claude`, `agy`, `tmux`, and `tab launcher` lines. If counts look wrong, see [Troubleshooting](Troubleshooting).

## 3. Run it for real

```sh
ccdeck
```

The first start reads every transcript and may take a moment; later starts reuse a cache and are fast. Sessions from Claude Code (`~/.claude`) and Antigravity CLI (`~/.gemini/antigravity-cli`) are merged into one list sorted by last activity.

## The keys that matter

| Key | What it does |
| --- | --- |
| `up` / `down` or `k` / `j` | Move through the list |
| `enter` | Resume the selected session; for a running one, focus it (needs tmux) |
| `f` | Fork an ended Claude Code session into a new session id |
| `n` | Start a new session in the selected session's project directory (`claude`, falling back to `agy`) |
| `/` | Filter the list (or search inside an open transcript or Markdown tab); `esc` clears it |
| `p` | Search your past prompts across Claude Code and Antigravity CLI |
| `2` | Live view: one pane per running session |
| `3` | Usage view: tokens and estimated cost for today and the last week |
| `o` | Open the selected session's transcript in a persistent tab |
| `A` / `M` | Open a subagent transcript (`A`) or a referenced `.md` file (`M`) in a tab (from `1 Sessions`) |
| `4`..`9`, `[` `]` | Jump to or cycle through open transcript and Markdown tabs |
| `ctrl+w`, `X` | Close the active open tab |
| `,` | Open the interactive Settings overlay (`s` saves to `config.toml`) |
| `B` | Toggle the live resource status bar (live count, processes, CPU %, RSS, 5-minute burn rate) |
| `y` | Copy the selected session's resume command, focused transcript entry, or `.md` path (OSC 52) |
| `T` | Switch theme (across 12 built-ins and your custom themes) |
| `?` | Show every key available in the current view |
| `q` | Quit |

The full lists are on [Views and keys](Views-and-keys). Every key can be rebound; see [Configuration](Configuration).

## Opening tabs and tweaking settings

Press `o` (or double-click a session or live pane) to open a transcript in a persistent tab without losing your place in Sessions or Live. In `1 Sessions`, `A` opens a subagent transcript and `M` opens a `.md` file referenced in the conversation. Up to 6 tabs can stay open at once (`4`..`9` to jump, `[`/`]` to cycle, `ctrl+w` or `X` or clicking `×` to close).

Press `,` anywhere to open the Settings overlay. Adjust Theme, Pane Color Mode, Live Layout, Live Panes, Preview Ratio, Glyphs, Borders, Density, Tab Style, Markdown, Italics, and the Resource Status Bar with instant live preview (`↑`/`↓` to select, `←`/`→` to adjust). Press `s` to save atomically to `~/.config/ccdeck/config.toml` (`$XDG_CONFIG_HOME/ccdeck/config.toml`), or `esc` / `,` to close without saving.

## Resuming a session

Select an ended session and press `enter`. ccdeck runs `claude --resume <session id>` or `agy --resume <session id>` in that session's project directory. Under the default `[resume] mode = "auto"`:

- Inside tmux (`$TMUX`), ccdeck opens `claude` or `agy` in a new tmux window and keeps running.
- In a supported native terminal (`Windows Terminal`/WSL, `WezTerm`, `Kitty`, `gnome-terminal`, `konsole`, `xfce4-terminal`), ccdeck opens a new native terminal tab and keeps running.
- Otherwise, ccdeck steps aside (`suspend`) and gives the terminal to `claude` or `agy`. When it exits, the dashboard comes back and refreshes.

If the session is still running, `enter` does not start a second copy. Inside tmux it jumps to the pane where the session runs (on both Linux and macOS); outside tmux it tells you which process owns it. `f` forks a Claude Code session once it has ended, leaving the original untouched (`agy` does not support `--fork-session`). More on [Resume, fork, new and focus](Resume-fork-new-and-focus).

## Where to go next

- Read [Views and keys](Views-and-keys) to understand the glyphs, the context gauge, open tabs, and the resource bar.
- Turn on the opt-in [status-line meter](Status-line-meter) if you want Claude Code's own context, cost and rate-limit figures.
- Change the look or the layout in [Configuration](Configuration) and [Themes](Themes).
