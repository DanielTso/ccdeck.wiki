# Resume, fork, new and focus

After this page you know exactly what ccdeck runs when you press `enter`, `f` or `n`, where it runs it, and what it needs.

## What each action runs

| Key | Action | Command run in the session's project directory |
| --- | --- | --- |
| `enter` on an ended session | Resume | `claude --resume <session id>` (or `agy --resume <session id>` for Antigravity CLI sessions) |
| `f` on an ended session | Fork | `claude --resume <session id> --fork-session` (Claude Code sessions only) |
| `n` | New session in the selected session's project | `claude`, falling back to `agy` when `claude` is not found on `PATH` |
| `enter` on a running session | Focus | A tmux command that switches to the pane that runs it. See [Focus](#focus) |

ccdeck passes no other flags. The `claude` and `agy` binaries are looked up on `PATH`; set `resume.claude` or `resume.agy` in the [config file](Configuration) for another name or a full path.

Forking leaves the original session untouched and resumes into a new session id. Claude Code writes the fork's transcript only when you send its first prompt, so the new session appears in ccdeck after that. Antigravity CLI (`agy`) does not support `--fork-session`, so pressing `f` on an `agy` session returns an error (`forking is not supported for this session: agy does not support --fork-session`).

When ccdeck reads a non-default directory:

- `--claude-dir` or `CLAUDE_CONFIG_DIR` causes `claude` to start with `CLAUDE_CONFIG_DIR` set to that directory in every mode, so `claude` finds the same sessions and account.
- `--agy-dir` or `ANTIGRAVITY_CLI_DIR` causes `agy` to start with `ANTIGRAVITY_CLI_DIR` set to that directory in every mode, so `agy` finds the same sessions.

One launch runs at a time: a second `enter`, `f` or `n` while a session is starting is ignored.

## Resume modes

Where the command runs is `resume.mode` in the config file:

| Mode | Behaviour |
| --- | --- |
| `auto` (default) | `tmux-window` when ccdeck runs inside tmux (`$TMUX` is set), else a native terminal tab when detected, otherwise `suspend` |
| `tab` | Opens a detached tmux window (`tmux new-window`) inside tmux, or a native terminal tab (`Windows Terminal`/WSL via `wt.exe` + `wsl.exe`, `WezTerm`, `Kitty`, `gnome-terminal`, `konsole`, `xfce4-terminal`) using direct argument vectors without shell interpolation; fails when none is available |
| `suspend` | ccdeck steps aside and gives its terminal to `claude` or `agy`. When it exits, the dashboard returns and refreshes |
| `tmux-window` | Opens `claude` or `agy` in a new tmux window with `tmux new-window`; ccdeck keeps running. Needs tmux; outside tmux this is an error |
| `tmux-split` | Splits the current tmux window with `tmux split-window` and runs `claude` or `agy` in the new pane. Same requirements |

```toml
[resume]
mode = "tab"
```

### Inside and outside tmux or supported terminals

- Inside tmux (`$TMUX` set), `auto` and `tab` both use `tmux-window`, giving you one window per session while keeping the dashboard on screen. `tmux-split` puts the session beside the dashboard instead.
- Outside tmux, `tab` and `auto` detect supported terminal tab launchers via environment variables (`WT_SESSION` with `wt.exe` + `wsl.exe` on Windows Terminal/WSL, `WEZTERM_PANE`, `KITTY_LISTEN_ON`, or `DISPLAY`/`WAYLAND_DISPLAY` with `gnome-terminal`, `konsole`, or `xfce4-terminal`) and invoke them with direct argument vectors without shell interpolation.
- Without tmux or a supported native tab launcher, `auto` falls back to `suspend`, while `tab`, `tmux-window`, and `tmux-split` fail with a message in the status line and start nothing.

`ccdeck doctor` prints the effective resume mode (for example `auto, which means tmux-window here`) and the detected `tab launcher`.

## A running session is never resumed twice

If the selected session has a live process, ccdeck does not start `claude --resume` or `agy --resume` for it: it refuses rather than start a second process for a session that is already running.

- `enter` focuses the running session instead.
- `f` tells you the session is already running (`... is running as pid ...; focus it instead of resuming it`). Let the session end first, then fork it.

## Focus

Focus jumps to the tmux pane where a running session lives. ccdeck asks tmux for its panes (`tmux list-panes -a`), walks parent PIDs from the session's `claude` or `agy` process up to find the pane whose process tree contains it, and switches the client to that session, window and pane. It works whatever the resume mode is.

Focus needs all of these:

- ccdeck runs inside tmux (`$TMUX` is set) and `tmux` is on `PATH`;
- the session's `claude` or `agy` process runs inside a pane of that same tmux server;
- Linux (reads `/proc`) or macOS (runs direct-argv `ps`).

When ccdeck cannot find the pane (you are not in tmux, or the session runs in a terminal tmux does not know), the status line says the session is already running, as which process, and that it cannot be reached from here:

```text
“Fix the flaky refund test in payments” is already running as orbit-api-4 (pid 41388); it cannot be reached from here
```

If tmux itself refuses the switch, its own message is shown after the error. See [Troubleshooting](Troubleshooting#focus-says-no-current-client).

## When a launch fails

Resume, fork and new fail with a message in the status line, and nothing is started, when:

- the session's project directory no longer exists: `project directory unavailable: ... no longer exists or cannot be read`;
- `claude` is not found on `PATH`: `claude binary not found: "claude" is not on PATH; install Claude Code or set [resume] claude in the config file` (for `n`, if `agy` is also missing, it reports the `claude` error);
- `agy` is not found on `PATH`: `agy binary not found: "agy" is not on PATH; install agy or set [resume] agy in the config file`;
- `f` is pressed on an Antigravity CLI session: `forking is not supported for this session: agy does not support --fork-session`;
- a tmux mode is configured outside tmux, or `tmux` is not on `PATH`: `tmux not available: mode "tmux-window" only works inside tmux ($TMUX is not set); change [resume] mode in the config file`;
- `mode = "tab"` is configured without tmux or a supported terminal tab launcher: `terminal tab launch not supported here: not inside tmux, Windows Terminal, WezTerm, Kitty or a supported GUI terminal; use auto or suspend`.

In `--demo` the projects do not exist, so resume, fork and new fail by design.
