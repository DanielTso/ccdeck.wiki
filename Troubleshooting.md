# Troubleshooting

After this page you can find out why something looks wrong, starting from the one command that answers most questions. Find your symptom below; each section says what to run and what the output means.

Always start with:

```sh
ccdeck doctor
```

## Reading `ccdeck doctor`

This is the top of its output, run against a small synthetic Claude directory:

```text
ccdeck v0.1.1 (e4cb885)

Claude directory  ~/.claude
  projects       2 directories, 2 session transcripts
  sessions       5 registry files, 0 with a live process
  history        3 prompts
  model catalog  2 models with a context-window size
  prices         3 models priced (0 with fast rates, 0 with long-prompt rates) in ~/.claude.json, 0 in the config file

Index
  sessions       2, 0 live
  transcripts    4 files read (main and subagent), 0 continued from the cache
  lines          35 read, 1 malformed and skipped
  scan time      2ms
  watching       9 directories
  cache          ~/.cache/ccdeck/index-0cd25e4b068edfb2.json
  price tiers    none used (no fast-mode or long-prompt usage)
  warnings       none
```

| Line | What it tells you |
| --- | --- |
| `Claude directory` | The directory ccdeck is reading. Wrong directory is the most common cause of an empty list |
| `projects`, `sessions`, `history` | What is in it. `unreadable: ...` means a path is missing or not readable |
| `sessions ... with a live process` | Registry files Claude Code wrote, and how many belong to a process that still runs |
| `model catalog` | How many models have a known context-window size. A model missing here shows a token count with no percentage |
| `prices` | How many models have a price, and in which file. A model without a price shows no cost |
| `transcripts` | Files read, and how many were continued from the cache instead of re-read. A second run should show most of them continued |
| `lines ... malformed and skipped` | Lines ccdeck could not parse. A few are normal; many mean a format changed |
| `scan time` | How long the scan took |
| `watching` | Directories watched for changes, or `unavailable: polling only` |
| `warnings` | Anything the index logged. `none` is good |

Further down are the live sessions, the [status-line meter](Status-line-meter) block, `tmux`, `claude`, `resume mode`, `config` and `colour profile` lines. The Live sessions block lists project paths and session ids, so scrub it before you paste doctor output into an issue.

## No sessions shown

**Run** `ccdeck doctor` and read the `Claude directory` block.

- `projects  0 directories`, or `unreadable`: ccdeck is looking in the wrong place. The first line names the directory. ccdeck reads `--claude-dir`, else `$CLAUDE_CONFIG_DIR`, else `~/.claude`. If Claude Code runs with a different `CLAUDE_CONFIG_DIR`, give ccdeck the same: `ccdeck --claude-dir /path/to/dir`.
- `Error: index: cannot read the Claude directory ...`: the directory does not exist or cannot be read. ccdeck reports an error rather than an empty list.
- `projects` shows transcripts but the list is empty: look at the header of the Sessions view. It shows the scope and sort, such as `all · recent`. If it says `live` or `ended`, press `a` to cycle back to `all`. A filter you typed with `/` also hides rows; `esc` clears it.
- You have never used Claude Code in that directory: there is nothing to show. `ccdeck --demo` shows the dashboard on invented data.

## Numbers look wrong after a Claude Code update

**Run** `ccdeck doctor` and read `Index` and the `prices` and `model catalog` lines.

- `lines ... N malformed and skipped` with a large N, `tokens` of zero, sessions missing, or dashes where figures used to be: Claude Code probably changed a file format. ccdeck decodes tolerantly (unknown line types and fields are ignored, a malformed line is skipped and counted), so it degrades instead of failing. The formats were observed with Claude Code 2.1.328; see [Architecture](Architecture).
- Context shows a token count but no percentage: the model is not in the `model catalog` count. Claude Code's catalog has no entry for it.
- Cost shows `—`: a model used in the session has no price (`prices` line), or the session used a fast or long-prompt tier with no rates. Add a price under `[prices]`; see [Cost and context](Cost-and-context).
- Figures are stale or inconsistent after an upgrade of ccdeck: the cache may be from another version. ccdeck ignores a cache whose format differs, so this is rare. You can force a full re-read by removing it: `rm -r ~/.cache/ccdeck`. It holds derived numbers only.

If a new Claude Code release broke something, open an issue on the [repository](https://github.com/DanielTso/ccdeck/issues) with the `Claude directory` and `Index` blocks of `ccdeck doctor` (not the Live sessions block) and the Claude Code version.

## Colours look wrong

**Run** `ccdeck doctor` and read the `colour profile` line, which ends with the variables it looked at:

```text
colour profile    TrueColor (TERM=xterm-256color COLORTERM=truecolor NO_COLOR=-)
```

- `NoTTY` means doctor's own output was not a terminal, for example when you piped it. That says nothing about the dashboard; run doctor without a pipe.
- `Ascii` means no colour. `NO_COLOR` is set, or the terminal reports no colour. With `NO_COLOR=1` ccdeck draws without colour on purpose. Unset it to get colour back.
- A lower profile than your terminal supports (`ANSI` or `ANSI256` instead of `TrueColor`): set `COLORTERM=truecolor` if your terminal supports it, and check that `TERM` is right inside tmux or over SSH.
- A dark theme on a light terminal, or the reverse: ccdeck picks `ember` or `paper` from the terminal's background when no theme is set. A terminal that does not answer the background query gets `ember`. Set `theme = "paper"` in the [config file](Configuration), or run `ccdeck --theme paper`, or press `T` to cycle.
- Status is still readable without colour: every status has its own glyph and word. See [Themes](Themes).

## A session shows the wrong status

**Run** `ccdeck doctor` and read `sessions` (registry files and how many have a live process) and the `Live sessions` block.

Status comes from the registry file Claude Code writes for each running process, `sessions/<pid>.json`. ccdeck treats a session as live only if that process exists and, on Linux, its start time matches the one recorded in the file. A registry file can outlive its process; the start-time check is what stops a stale file from showing a dead session as running.

- `ended` is shown when no live process owns the session. A session running under a different Claude directory than the one ccdeck reads appears as ended.
- `unknown` means a live process whose registry status is not `busy`, `idle` or `waiting`. Claude Code may have added a status ccdeck does not know.
- On macOS there is no `/proc`: ccdeck can only check that the recorded pid exists, so a stale registry file can show a dead session as running.
- A status looks a moment behind: ccdeck watches the directory and also polls every 2 seconds; the status changes when Claude Code rewrites the file.

## Resume does nothing or opens in the wrong place

**Run** `ccdeck doctor` and read the `tmux`, `claude` and `resume mode` lines:

(Paths and versions will differ on your machine.)

```text
tmux              tmux 3.4 (/usr/bin/tmux); inside tmux: no
claude            /usr/local/bin/claude
resume mode       auto, which means suspend here
```

A failed launch puts a message in the status line at the bottom of the dashboard and starts nothing. The messages are listed on [Resume, fork, new and focus](Resume-fork-new-and-focus#when-a-launch-fails).

- `claude binary not found`: `claude` is not on the `PATH` ccdeck runs with. Fix the `PATH`, or set `resume.claude` to a full path.
- `project directory unavailable`: the session's directory was moved or deleted.
- `tmux not available: mode "..." only works inside tmux`: `resume.mode` is `tmux-window` or `tmux-split` and you are not inside tmux. Start ccdeck inside tmux or change the mode.
- Nothing visible happens inside tmux: with `auto` the session opens in a new tmux window, and the dashboard stays where it is. Look at the tmux status bar for the new window, or use `tmux-split` to see it beside the dashboard.
- It took over the whole terminal: that is `suspend`, which is what `auto` means outside tmux. When `claude` exits, the dashboard comes back.
- `enter` on a running session does not resume it: by design. It focuses the session instead. `f` is refused until the session has ended.
- The wrong account or sessions in the resumed `claude`: ccdeck passes `CLAUDE_CONFIG_DIR` to `claude` when it reads a directory other than `~/.claude`. Check which directory ccdeck is reading.

### Focus says "no current client"

Focus switches your tmux client to the pane where a session runs. If tmux has no client to switch, it answers `no current client`, and ccdeck shows tmux's own message after its error. That is tmux's wording, not ccdeck's. It typically means the tmux session ccdeck runs in is not attached to a terminal, for example one started with `tmux new-session -d` and never attached. Attach to it (`tmux attach`) and run ccdeck in the attached window.

When there is no tmux message and the status line instead says the session `is already running ... it cannot be reached from here`, ccdeck found no pane for it: you are not inside tmux, or `claude` runs in a terminal that this tmux server does not know. Focus needs ccdeck inside tmux, `tmux` on `PATH`, Linux (it reads `/proc`), and the session in a pane of the same tmux server.

## The meter is not feeding

**Run** `ccdeck doctor` and read the `Status-line meter` block.

| `state` or `feeding` line | Meaning and fix |
| --- | --- |
| `state ... (not created: the helper has never run)` | Claude Code has never run `ccdeck statusline`. The setting is missing, wrong, or Claude Code has not refreshed its status line since |
| `feeding  no: none of the N live sessions has reported` | Reports may exist, but none is newer than the start of any live session |
| `feeding  unknown: no live session to check` | Nothing is running to test against. Start Claude Code and run doctor again |
| `state ... unreadable` | The state directory cannot be read: check its permissions |
| `state  unavailable: no home directory` | ccdeck cannot work out where to put its state; set `XDG_STATE_HOME` to an absolute path |

Things to check:

1. The setting is in the `settings.json` Claude Code actually uses, with `"type": "command"`. `doctor` prints the exact snippet when the meter is not feeding.
2. `ccdeck` is on the `PATH` Claude Code runs with. If not, use the full path in `command`.
3. The helper itself works: `echo '{}' | ccdeck statusline` should print a line (`ccdeck`) and exit 0.
4. A different settings file (a project's or a local one) does not set its own `statusLine`. Claude Code's documentation says which settings file wins.
5. If you changed the setting while a session was running, Claude Code decides when it re-reads its settings and refreshes its status line. Wait for a refresh, or start a new session.
6. You are reading the same Claude directory that the sessions use. Reports only count for sessions in the directory ccdeck reads.

If rate limits are missing but context and cost are fed, the account may not report any: see the limits in [Status-line meter](Status-line-meter#limits). If context shows `—` right after a compaction, that is expected.

## Slow start

**Run** `ccdeck doctor` and read `transcripts` and `scan time`.

- The first start, and the first start after an upgrade that changes the cache format, reads every transcript. Later starts continue from the cache: run `ccdeck doctor` twice and the second `transcripts` line should show most files `continued from the cache`. The dashboard does not wait for the full read; sessions appear as they are parsed.
- `0 continued from the cache` on every run: the cache is not being kept. Check the `cache` line for the path and that ccdeck can write there; `$XDG_CACHE_HOME` must be an absolute path to be used.
- `watching  unavailable: polling only`: file watching is not available (for example, a limit on watched directories), so ccdeck falls back to a periodic sweep. Changes show up later, but startup is unaffected.
- A very large `~/.claude/projects` makes the first read longer. It reads transcripts incrementally afterwards: only what was appended.

Still stuck? Read [Privacy and safety](Privacy-and-safety) before attaching any files to an issue, and see the [FAQ](FAQ).
