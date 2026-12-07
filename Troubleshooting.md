# Troubleshooting

After this page you can find out why something looks wrong, starting from the one command that answers most questions. Find your symptom below; each section says what to run and what the output means.

Always start with:

```sh
ccdeck doctor
```

## Reading `ccdeck doctor`

This is the Claude Code and Antigravity CLI sections from `ccdeck doctor` run against small synthetic directories:

```text
ccdeck v0.4.1 (e4cb885)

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

And below the Live sessions and Status-line meter blocks, the Antigravity CLI block:

```text
Antigravity CLI directory  ~/.gemini/antigravity-cli
  brain          2 session transcripts
  sessions       2
  transcripts    2 files read
  lines          18 read, 0 malformed and skipped
  scan time      1ms
  watching       5 directories
  warnings       none
```

| Line | What it tells you |
| --- | --- |
| `Claude directory` / `Antigravity CLI directory` | The directories ccdeck is reading. Wrong directory is the most common cause of an empty list |
| `projects`, `sessions`, `history`, `brain` | What is in them. `unreadable: ...` means a path is missing or not readable; `brain  not found` means the Antigravity CLI directory has no `brain/` conversations yet |
| `sessions ... with a live process` | Registry files Claude Code wrote, and how many belong to a process that still runs |
| `model catalog` | How many Claude Code models have a known context-window size. Missing models show a token count with no percentage |
| `prices` | How many models have a price, and in which file. A model without a price shows no cost |
| `transcripts` | Files read, and (for Claude Code) how many were continued from the cache instead of re-read. A second run should show most of them continued |
| `lines ... malformed and skipped` | Lines ccdeck could not parse. A few are normal; many mean a format changed |
| `scan time` | How long the scan took |
| `watching` | Directories watched for changes, or `unavailable: polling only` |
| `warnings` | Anything the store logged. `none` is good |

Further down are `tmux`, `claude`, `agy`, `resume mode`, `tab launcher`, `config` and `colour profile` lines. The Live sessions block lists project paths and session ids, so scrub it before you paste doctor output into an issue.

If `HOME` is unset, `ccdeck doctor` still completes both the Claude and Antigravity CLI sections—reporting `not run` for whichever directory needs `$HOME` unless `--claude-dir`/`CLAUDE_CONFIG_DIR` or `--agy-dir`/`ANTIGRAVITY_CLI_DIR` is set, and reporting `state  unavailable: no home directory` for the meter unless `XDG_STATE_HOME` is an absolute path.

## No sessions shown

**Run** `ccdeck doctor` and read both the `Claude directory` and `Antigravity CLI directory` blocks.

- `projects  0 directories`, `brain  not found`, or `unreadable`: ccdeck is looking in the wrong place. ccdeck reads `--claude-dir`, else `$CLAUDE_CONFIG_DIR`, else `~/.claude` for Claude Code, and `--agy-dir`, else `$ANTIGRAVITY_CLI_DIR`, else `~/.gemini/antigravity-cli` for Antigravity CLI. Pass `--claude-dir /path/to/dir` or `--agy-dir /path/to/dir` if yours live elsewhere.
- When neither `--claude-dir` nor `--agy-dir` is passed, either default directory may be missing as long as at least one exists. Passing an explicit `--claude-dir` or `--agy-dir` that does not exist or cannot be read (or having neither default directory) is an error rather than an empty list.
- `projects` or `brain` shows transcripts but the list is empty: look at the header of the Sessions view. It shows the scope and sort, such as `all · recent`. If it says `live` or `ended`, press `a` to cycle back to `all`. A filter you typed with `/` also hides rows; `esc` clears it.
- You have never run Claude Code or Antigravity CLI in that directory: there is nothing to show. `ccdeck --demo` shows the dashboard on invented data.

## Numbers look wrong after a CLI update

**Run** `ccdeck doctor` and read `Index`, the `Antigravity CLI directory` block, and the `prices` and `model catalog` lines.

- `lines ... N malformed and skipped` with a large N, `tokens` of zero, sessions missing, or dashes where figures used to be: Claude Code or Antigravity CLI probably changed a file format. ccdeck decodes tolerantly (unknown line types and fields are ignored, a malformed line is skipped and counted), so it degrades instead of failing. The Claude formats were observed with Claude Code 2.1.328; see [Architecture](Architecture).
- Context shows a token count but no percentage: for Claude Code, the model is not in `cache/model-catalog/*.json`; for `agy`, the model prefix is not in `internal/agy/models.go`.
- Cost shows `—`: a model used in the session has no price (`prices` line, or `[prices]` in `config.toml` for `agy` sessions), or a Claude Code session used a fast or long-prompt tier with no rates. Add a price under `[prices]`; see [Cost and context](Cost-and-context).
- Figures are stale or inconsistent after an upgrade of ccdeck: the Claude index cache may be from another version. ccdeck ignores a cache whose format differs, so this is rare. You can force a full re-read by removing it: `rm -r ~/.cache/ccdeck`. It holds derived numbers only.

If a new Claude Code or Antigravity CLI release broke something, open an issue on the [repository](https://github.com/DanielTso/ccdeck/issues) with the `Claude directory`, `Index`, and `Antigravity CLI directory` blocks of `ccdeck doctor` (not the Live sessions block) and the CLI version.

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

- **Claude Code:** status comes from `sessions/<pid>.json`. ccdeck treats a session as live only if that process exists and, on Linux, its start time matches the one recorded in `/proc/<pid>/stat` (stopping stale files from showing dead sessions as running). On macOS there is no `/proc`, so ccdeck can only check that the recorded pid exists and a stale registry file can show a dead session as running. `unknown` means a live process whose registry status is not `busy`, `idle` or `waiting`.
- **Antigravity CLI (`agy`):** on Linux (`/proc`) and macOS (`ps`), ccdeck checks for a live, non-zombie `agy` process. When one is running, sessions with trailing `RUNNING` status (within 30 minutes) or recent activity show as `busy` (running or active within 15 seconds) or `idle` (active within 5 minutes). On other OSes (such as FreeBSD), `agy` live process detection is inactive, so `agy` sessions appear as `ended`.
- `ended` is shown when no live process owns the session. A session running under a different Claude or Antigravity directory than the ones ccdeck reads appears as ended.
- A status looks a moment behind: ccdeck watches the directories and also polls every 2 seconds.

## Resume does nothing or opens in the wrong place

**Run** `ccdeck doctor` and read the `tmux`, `claude`, `agy`, `resume mode`, and `tab launcher` lines:

(Paths and versions will differ on your machine.)

```text
tmux              tmux 3.4 (/usr/bin/tmux); inside tmux: no
claude            /usr/local/bin/claude
agy               /usr/local/bin/agy
resume mode       auto, which means suspend here
tab launcher      none detected (set TMUX, WT_SESSION, WEZTERM_PANE or KITTY_LISTEN_ON for detached tabs)
```

A failed launch puts a message in the status line at the bottom of the dashboard and starts nothing. The messages are listed on [Resume, fork, new and focus](Resume-fork-new-and-focus#when-a-launch-fails).

- `claude binary not found` or `agy binary not found`: the binary is not on the `PATH` ccdeck runs with. Fix `PATH`, or set `[resume] claude` or `[resume] agy` to a full path.
- `project directory unavailable`: the session's directory was moved or deleted.
- `f` (fork) fails on an `agy` session: `--fork-session` is supported for ended Claude Code sessions only.
- `tab launcher  none detected` (or `mode = "tab"` fails): native tab launching checks for `$TMUX`, Windows Terminal/WSL (`$WT_SESSION` via `wt.exe` + `wsl.exe`), WezTerm (`$WEZTERM_PANE`), Kitty (`$KITTY_LISTEN_ON`), or GUI terminals (`gnome-terminal`, `konsole`, `xfce4-terminal`) when `DISPLAY` or `WAYLAND_DISPLAY` is set. Without one of those, `auto` falls back to `suspend` and `tab` returns an error.
- `tmux not available: mode "..." only works inside tmux`: `resume.mode` is `tmux-window` or `tmux-split` and you are not inside tmux. Start ccdeck inside tmux or change the mode.
- Nothing visible happens inside tmux: with `auto` or `tab` inside tmux, the session opens in a new tmux window while the dashboard stays where it is. Look at the tmux status bar for the new window, or use `tmux-split` to see it beside the dashboard.
- It took over the whole terminal: that is `suspend`, which is what `auto` falls back to outside tmux and supported tab terminals. When `claude` or `agy` exits, the dashboard comes back.
- `enter` on a running session does not resume it: by design. It focuses the session instead. `f` is refused until the session has ended.
- The wrong account or sessions in the resumed CLI: ccdeck passes `CLAUDE_CONFIG_DIR` or `ANTIGRAVITY_CLI_DIR` when reading a non-default directory. Check which directories `ccdeck doctor` reports.

### Focus says "no current client"

Focus switches your tmux client to the pane where a session runs. If tmux has no client to switch, it answers `no current client`, and ccdeck shows tmux's own message after its error. That is tmux's wording, not ccdeck's. It typically means the tmux session ccdeck runs in is not attached to a terminal, for example one started with `tmux new-session -d` and never attached. Attach to it (`tmux attach`) and run ccdeck in the attached window.

When there is no tmux message and the status line instead says the session `is already running ... it cannot be reached from here`, ccdeck found no pane for it: you are not inside tmux, or the session runs in a terminal that this tmux server does not know. Focus works inside tmux on both Linux (`/proc`) and macOS (`ps`) when the session runs in a pane of the same tmux server.

## The meter is not feeding

**Run** `ccdeck doctor` and read the `Status-line meter` block.

| `state` or `feeding` line | Meaning and fix |
| --- | --- |
| `state ... (not created: the helper has never run)` | Claude Code has never run `ccdeck statusline`. The setting is missing, wrong, or Claude Code has not refreshed its status line since |
| `feeding  no: none of the N live sessions has reported` | Reports may exist, but none is newer than the start of any live session |
| `feeding  unknown: no live session to check` | Nothing is running to test against. Start Claude Code and run doctor again |
| `state ... unreadable` | The state directory cannot be read: check its permissions |
| `state  unavailable: no home directory` | ccdeck cannot work out where to put its state (`HOME` is unset); set `XDG_STATE_HOME` to an absolute path |

Things to check:

1. The setting is in the `settings.json` Claude Code actually uses, with `"type": "command"`. `doctor` prints the exact snippet when the meter is not feeding. (The meter applies to Claude Code sessions only, not `agy`.)
2. `ccdeck` is on the `PATH` Claude Code runs with. If not, use the full path in `command`.
3. The helper itself works: `echo '{}' | ccdeck statusline` should print a line (`ccdeck`) and exit 0.
4. A different settings file (a project's or a local one) does not set its own `statusLine`. Claude Code's documentation says which settings file wins.
5. If you changed the setting while a session was running, Claude Code decides when it re-reads its settings and refreshes its status line. Wait for a refresh, or start a new session.
6. You are reading the same Claude directory that the sessions use. Reports only count for sessions in the directory ccdeck reads.

If rate limits are missing but context and cost are fed, the account may not report any: see the limits in [Status-line meter](Status-line-meter#limits). If context shows `—` right after a compaction, that is expected.

## Markdown reader (`M`) does not list or open a file

Pressing `M` in `1 Sessions` extracts existing regular `.md` files referenced in the selected session's conversation:

- **Relative path confinement:** relative `.md` paths are resolved relative to the session's `projectDir` and must stay inside `projectDir` after resolving symlinks. Paths that escape via `..` or through intermediate directory symlinks are ignored.
- **Regular-file and `2 MiB` limit:** symlinks, FIFOs, directories, and special files are rejected via pre- and post-open regular-file checks, and files larger than `2 MiB` (`2,097,152` bytes) cannot be opened in the Markdown tab.

## Self-update (`ccdeck update`)

- **`ccdeck is already up to date` on a newer local build:** `ccdeck update` refuses to downgrade when the running binary has a newer SemVer or `git describe` ahead-of-tag version (such as `v0.4.1-3-g...`) than the latest GitHub release. Pass `--version vX.Y.Z` to install a specific release tag explicitly.
- **Permission denied replacing the binary:** if `ccdeck` is installed in a system directory such as `/usr/local/bin`, run `sudo ccdeck update` or reinstall into `~/.local/bin` via `install.sh`.
- **HTTPS or checksum errors:** `ccdeck update` rejects non-HTTPS URLs/redirects and aborts without touching the binary if `checksums.txt` does not match.

## Slow start

**Run** `ccdeck doctor` and read `transcripts` and `scan time`.

- The first start, and the first start after an upgrade that changes the cache format, reads every transcript. Later starts continue from the cache: run `ccdeck doctor` twice and the second `transcripts` line should show most files `continued from the cache`. The dashboard does not wait for the full read; sessions appear as they are parsed.
- `0 continued from the cache` on every run: the cache is not being kept. Check the `cache` line for the path and that ccdeck can write there; `$XDG_CACHE_HOME` must be an absolute path to be used.
- `watching  unavailable: polling only`: file watching is not available (for example, a limit on watched directories), so ccdeck falls back to a periodic sweep. Changes show up later, but startup is unaffected.
- A very large `~/.claude/projects` makes the first read longer. It reads transcripts incrementally afterwards: only what was appended.

Still stuck? Read [Privacy and safety](Privacy-and-safety) before attaching any files to an issue, and see the [FAQ](FAQ).
