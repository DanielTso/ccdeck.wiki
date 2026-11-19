# Resume, fork, new and focus

After this page you know exactly what ccdeck runs when you press `enter`, `f` or `n`, where it runs it, and what it needs.

## What each action runs

| Key | Action | Command run in the session's project directory |
| --- | --- | --- |
| `enter` on an ended session | Resume | `claude --resume <session id>` |
| `f` on an ended session | Fork | `claude --resume <session id> --fork-session` |
| `n` | New session in the selected session's project | `claude` |
| `enter` on a running session | Focus | A tmux command that switches to the pane that runs it. See [Focus](#focus) |

ccdeck passes no other flags. The `claude` binary is looked up on `PATH`; set `resume.claude` in the [config file](Configuration) for another name or a full path.

Forking leaves the original session untouched and resumes into a new session id. Claude Code writes the fork's transcript only when you send its first prompt, so the new session appears in ccdeck after that.

When ccdeck reads a Claude directory other than the default `~/.claude` (through `--claude-dir` or `CLAUDE_CONFIG_DIR`), it starts `claude` with `CLAUDE_CONFIG_DIR` set to that directory, in every mode, so `claude` finds the same sessions and account.

One launch runs at a time: a second `enter`, `f` or `n` while `claude` is starting is ignored.

## Resume modes

Where the command runs is `resume.mode` in the config file:

| Mode | Behaviour |
| --- | --- |
| `auto` (default) | `tmux-window` when ccdeck runs inside tmux (`$TMUX` is set), otherwise `suspend` |
| `suspend` | ccdeck steps aside and gives its terminal to `claude`. When `claude` exits, the dashboard returns and refreshes |
| `tmux-window` | Opens `claude` in a new tmux window with `tmux new-window`; ccdeck keeps running. Needs tmux; outside tmux this is an error |
| `tmux-split` | Splits the current tmux window with `tmux split-window` and runs `claude` in the new pane. Same requirements |

```toml
[resume]
mode = "tmux-split"
```

### Inside and outside tmux

- Without tmux, only `suspend` works, and `auto` means `suspend`.
- With tmux, `auto` gives you one window per session and keeps the dashboard on screen. `tmux-split` puts the session beside the dashboard instead.
- `tmux-window` and `tmux-split` outside tmux fail with a message in the status line and start nothing.

`ccdeck doctor` prints the effective mode, for example `auto, which means suspend here`.

## A running session is never resumed twice

If the selected session has a live process, ccdeck does not start `claude --resume` for it: it refuses rather than start a second process for a session that is already running.

- `enter` focuses the running session instead.
- `f` shows `... is running ...; fork it once it has ended`. Let the session end first, then fork it.

## Focus

Focus jumps to the tmux pane where a running session lives. ccdeck asks tmux for its panes (`tmux list-panes -a`), finds the pane whose process tree contains the session's process, and switches the client to that session, window and pane. It works whatever the resume mode is.

Focus needs all of these:

- ccdeck runs inside tmux (`$TMUX` is set) and `tmux` is on `PATH`;
- the session's `claude` process runs inside a pane of that same tmux server;
- Linux, because ccdeck reads `/proc` to walk the process tree. On macOS Focus is unavailable.

When ccdeck cannot find the pane (you are not in tmux, or the session runs in a terminal tmux does not know), the status line says the session is already running, as which process, and that it cannot be reached from here:

```text
“Fix the flaky refund test in payments” is already running as orbit-api-4 (pid 41388); it cannot be reached from here
```

If tmux itself refuses the switch, its own message is shown after the error. See [Troubleshooting](Troubleshooting#focus-says-no-current-client).

## When a launch fails

Resume, fork and new fail with a message in the status line, and nothing is started, when:

- the session's project directory no longer exists: `project directory unavailable: ... no longer exists or cannot be read`;
- `claude` is not found on `PATH`: `claude binary not found: "claude" is not on PATH; install Claude Code or set [resume] claude in the config file`;
- a tmux mode is configured outside tmux, or `tmux` is not on `PATH`: `tmux not available: mode "tmux-window" only works inside tmux ($TMUX is not set); change [resume] mode in the config file`.

In `--demo` the projects do not exist, so resume, fork and new fail by design.
