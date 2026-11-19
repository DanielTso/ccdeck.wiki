# Quick start

After this page you have seen the dashboard on invented data, run it on your own sessions, and know the dozen keys that matter, including how to resume a session.

## 1. Try it on invented data

```sh
ccdeck --demo
```

`--demo` reads nothing from your Claude directory. It shows a dozen invented sessions, some of them live and changing, so you can look around safely. Press `q` to quit. In the demo the projects do not exist on disk, so resume, fork and new fail with a message by design.

## 2. Check that ccdeck can see your sessions

```sh
ccdeck doctor
```

Look at the `Claude directory` block. It should name your Claude directory and show non-zero `projects` and `sessions` counts. If it does not, see [Troubleshooting](Troubleshooting).

## 3. Run it for real

```sh
ccdeck
```

The first start reads every transcript and may take a moment; later starts reuse a cache and are fast. The list fills in as sessions are read.

## The keys that matter

| Key | What it does |
| --- | --- |
| `up` / `down` or `k` / `j` | Move through the list |
| `enter` | Resume the selected session; for a running one, focus it (needs tmux) |
| `f` | Fork an ended session into a new session id |
| `n` | Start a new session in the selected session's project directory |
| `/` | Filter the list; `esc` clears it |
| `p` | Search your past prompts |
| `2` | Live view: one pane per running session |
| `3` | Usage view: tokens and estimated cost for today and the last week |
| `o` | Open the full transcript of the selected session |
| `T` | Switch theme |
| `?` | Show every key available in the current view |
| `q` | Quit |

The full lists are on [Views and keys](Views-and-keys). Every key can be rebound; see [Configuration](Configuration).

## Resuming a session

Select a session that has ended and press `enter`. ccdeck runs `claude --resume <session id>` in that session's project directory.

- Outside tmux, ccdeck steps aside and gives the terminal to `claude`. When you exit `claude`, the dashboard comes back and refreshes.
- Inside tmux, ccdeck opens `claude` in a new tmux window and keeps running.

If the session is still running, `enter` does not start a second copy. Inside tmux it jumps to the pane where the session runs; outside tmux it tells you which process owns it. `f` forks a session once it has ended, leaving the original untouched. More on [Resume, fork, new and focus](Resume-fork-new-and-focus).

## Where to go next

- Read [Views and keys](Views-and-keys) to understand the glyphs, the context gauge and the cost marks.
- Turn on the opt-in [status-line meter](Status-line-meter) if you want Claude Code's own context, cost and rate-limit figures.
- Change the look or the layout in [Configuration](Configuration) and [Themes](Themes).
