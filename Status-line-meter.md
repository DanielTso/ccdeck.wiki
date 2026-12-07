# Status-line meter

After this page you can turn on Claude Code's opt-in meter, keep your existing status line while doing so, tell whether it is feeding, and turn it off again.

> **Two different status lines:** This page covers `ccdeck statusline`, the opt-in helper that runs *inside Claude Code* to feed Claude Code's own context, cost, and rate-limit figures to the dashboard. It applies to Claude Code sessions only. For the dashboard's own bottom OS/burn-rate resource bar (which tracks live session count, process count, CPU %, RSS memory, 5-minute token burn rate, and max context % across both Claude Code and Antigravity CLI sessions), toggle `B` in the dashboard or configure `[status_line]` in [Configuration](Configuration).

## What it adds

Claude Code's files do not hold three things Claude Code itself knows:

- its own context-window figure,
- its own running cost,
- your account's rate limits: the 5-hour and 7-day windows of a subscription, or a gateway's spend limit.

Claude Code hands all three to a status-line command on every refresh. `ccdeck statusline` is such a command: it records them for the dashboard and prints a status line. With it on:

- the context and cost of a Claude Code session are Claude Code's own, when its report is current (the preview says `Claude Code`, and the cost is `Claude Code's estimate`);
- the top bar shows the tightest rate-limit window, such as `5h ▇ 84%! ↻1h12m` (window, gauge, use, time to reset);
- the [Usage view](Views-and-keys#usage-3) lists every window.

Without reports none of this is drawn, and nothing else changes. The meter is opt-in and ccdeck never edits Claude Code's settings for you.

## Enable it

Add this to Claude Code's `settings.json` (`~/.claude/settings.json`, or a project's `.claude/settings.json`):

```json
{ "statusLine": { "type": "command", "command": "ccdeck statusline", "refreshInterval": 30 } }
```

If `statusLine` is already in that file, replace it, or use `--wrap` below. Use the full path to `ccdeck` if it is not on the `PATH` Claude Code runs with. `refreshInterval` (seconds) keeps the figures current while a session is idle; without it Claude Code runs the command only when something happens.

The line it prints looks like this:

```text
Opus · ctx 42% · $1.23 · 5h 84%! resets in 1h11m
```

It shows the model, context, cost and the tightest rate-limit window. It is fitted to the width Claude Code gives it (`COLUMNS - 4`, leaving room for the two cells of padding Claude Code draws on each side) by dropping the reset time, then the cost, then the model. When a narrow width leaves only a long model name (with no context, cost, or rate-limit segments), it is truncated with `…` (for example `claude-op…`) rather than dropped to an empty line. A window or context at 80% or more is marked with `!`, and coloured red unless `NO_COLOR` is set or `TERM` is `dumb`.

## Keep your own status line

If you already have a status-line command, wrap it. Its output is printed instead of ccdeck's, and ccdeck still records the figures:

```json
{ "statusLine": { "type": "command", "command": "ccdeck statusline --wrap '~/.claude/statusline.sh'" } }
```

The wrapped command runs with `sh -c`, with the same JSON on stdin and the same environment. If it fails, prints nothing, prints more than 64 KB, or runs longer than `--wrap-timeout` (default `2s`), it is stopped with everything it started and ccdeck's own line is printed instead. Its stderr is discarded. A wrapped command that succeeds may leave a background job running, such as a cache refresh; ccdeck leaves it alone and does not wait for it beyond a tenth of a second, so output such a job prints later is not shown.

## What it records and where

One file per session:

```text
$XDG_STATE_HOME/ccdeck/meter/<session id>.json
```

The default is `~/.local/state/ccdeck/meter/`. Files are mode `0600` in a `0700` directory and are replaced whole on every refresh. A file holds the time, the context percentage, window size and tokens, the cost and the lines added and removed, and the rate-limit windows (use, reset time, and for a spend limit the dollar figures and period). Here is a file written from invented input:

```json
{"v":1,"session":"demo-1","at":"2026-11-19T13:16:48Z","context":{"has":true,"percent":42,"window":200000,"tokens":84000},"cost":{"usd":1.234,"linesAdded":10,"linesRemoved":2},"limits":[{"window":"5h","used":84,"resetsAt":"2026-11-19T14:28:28Z"}]}
```

Nothing else from Claude Code's input is kept: no prompt, title, path, model name or session name. A session id that is not a plain id (letters, digits, `-`, `_`) is never used as a file name; nothing is written for it. The helper reads nothing but its stdin, never touches the Claude directory, always exits 0 with a line whatever the input, and takes a few milliseconds. Reports of sessions that are no longer running are deleted after 30 days. See [Privacy and safety](Privacy-and-safety).

## How to tell it is feeding

Run:

```sh
ccdeck doctor
```

and read the `Status-line meter` block (here from a throwaway test directory with one live session):

```text
Status-line meter
  state          ~/.local/state/ccdeck/meter (1 report, newest just now)
  feeding        yes: 1 of 1 live session reported since it started
  rate limits    5h 84% (resets in 1h11m), 7d 41% (resets in 3d2h), reported just now
```

The `feeding` line says `yes` when a live session has a report written since its process started. `no: none of the N live sessions has reported` means the setting is not taking effect for them; when it is not feeding, `doctor` prints the setting to add. `unknown: no live session to check` means there is nothing live to test against. [Troubleshooting](Troubleshooting#the-meter-is-not-feeding) lists what to check.

You can also see it in the dashboard: a rate-limit badge in the top bar, `· Claude Code` after the context in the Sessions preview, and `ccdeck show <id>` prints a `meter` line.

## What the dashboard does with a report

When a session's report is at least as new as its latest reply, its context and cost are Claude Code's own. An older report is shown by `ccdeck show` but does not override the transcript, which has moved on. A cost Claude Code recorded at the end of the session still wins over both. [Cost and context](Cost-and-context) has the full order.

The rate limits come only from the reports of sessions in the Claude directory ccdeck is reading. All Claude directories on a machine share the one state directory, and another one may belong to another account, so ccdeck ignores reports from sessions it does not know. Claude Code learns the limits from its API responses, and an idle session reports the figures it last saw on every refresh, so the newest report is not always the freshest figure. ccdeck shows the windows of the newest report that has any, each with the highest use any report gives for that window (a later reset time is a later window and wins; for a spend limit, the most dollars spent). The age shown is that of the newest report those figures came from.

## Limits

- Right after a compaction (`/compact` or an automatic one) the context shows as `—`. Claude Code reports a used percentage of 0 with no tokens until its next request, and the figure from before the compaction is gone, so ccdeck shows it as unknown until the next reply.
- Rate-limit windows depend on the account. A subscription reports 5-hour and 7-day windows; a gateway may report a spend limit; an account with neither reports nothing, and no badge is drawn.
- A session's first report, written before its first API response, has no rate limits and does not blank the ones already known.
- Cost from the meter is still an estimate at list price, not a bill.

## Turn it off

Remove the `statusLine` setting from `settings.json`, or just the `ccdeck statusline` part of it, keeping your wrapped command. Then delete the state if you like:

```sh
rm -r "${XDG_STATE_HOME:-$HOME/.local/state}/ccdeck/meter"
```
