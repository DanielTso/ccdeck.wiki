# Command line

After this page you know every ccdeck command and flag, and can script against `ccdeck list --json`.

```text
ccdeck                                       the dashboard
ccdeck list [--json] [--live]
ccdeck show <id> [--json | --markdown] [-n N | --entries N]
ccdeck doctor
ccdeck statusline [--wrap '<command>'] [--wrap-timeout D]
ccdeck update [--check] [--version TAG]
ccdeck version                               also: ccdeck -v, ccdeck --version
ccdeck completion [bash|zsh|fish|powershell]
```

A command that fails prints `Error: ...` and exits with status 1.

## Flags every command accepts

`statusline` is the exception: it takes none of these and ignores any it is given.

| Flag | Meaning | Example |
| --- | --- | --- |
| `--claude-dir DIR` | Claude Code directory. Default: `$CLAUDE_CONFIG_DIR`, else `~/.claude`. A directory named here that does not exist or cannot be read is an error (`doctor` still reports on it) | `ccdeck list --claude-dir ~/.claude-work` |
| `--agy-dir DIR` | Antigravity CLI directory. Default: `$ANTIGRAVITY_CLI_DIR`, else `~/.gemini/antigravity-cli`. A directory named here that does not exist or cannot be read is an error (`doctor` still reports on it). When neither `--claude-dir` nor `--agy-dir` is set, either default directory may be missing as long as at least one exists | `ccdeck list --agy-dir ~/.gemini/agy-work` |
| `--config FILE` | Config file. Default: `$XDG_CONFIG_HOME/ccdeck/config.toml`. A file named here must exist | `ccdeck --config ~/ccdeck-test.toml` |
| `--theme NAME` | Colour theme, overriding the config file. Used by the dashboard only | `ccdeck --theme contrast` |
| `--demo` | Use invented data and read nothing from the Claude or Antigravity CLI directories. `doctor` ignores it and says so | `ccdeck --demo` |
| `-h`, `--help` | Help for the command | `ccdeck show --help` |

`ccdeck -v` and `ccdeck --version` are shorthand for `ccdeck version`.

## `ccdeck`

Starts the dashboard. See [Quick start](Quick-start) and [Views and keys](Views-and-keys). It takes no arguments.

```sh
ccdeck
ccdeck --claude-dir ~/.claude-work --theme tidepool
```

## `ccdeck list`

Prints sessions from both Claude Code and Antigravity CLI, most recently active first, as a table.

| Flag | Meaning |
| --- | --- |
| `--live` | Only sessions a running process owns (includes live `agy` sessions on Linux and macOS) |
| `--json` | Print the sessions as a JSON array instead of a table |

```sh
ccdeck list --live
```

```text
ID        STATUS   ACTIVE  MODEL                      CONTEXT  TOKENS  COST    PROJECT                     TITLE
5d6e7f80  idle     now     -                          -        0       -       /home/demo/src/kiln         kiln-7
5b0e2c4a  busy     now     claude-opus-5-5            62%      3.3M    ~$2.69  /home/demo/src/orbit-api    Refactor the rate limiter to use a token bucket per tenant …
18a2b3c4  unknown  2m      claude-haiku-4-5-20251001  10%      119k    ~$0.06  /home/demo/src/kiln         Port the config loader to TOML
```

- `ID` is the first 8 characters of the session id.
- `ACTIVE` is the time since last activity: `now`, `5m`, `3h`, `2d`.
- `CONTEXT` is a percentage, or a token count when the model's window size is unknown.
- `TOKENS` counts everything, cache reads included.
- `COST` is `$1.50` when Claude Code reported it, `~$0.22` when estimated (by ccdeck, or by Claude Code through the [status-line meter](Status-line-meter)), and `-` when unknown. See [Cost and context](Cost-and-context).

### `list --json`

```sh
ccdeck list --json
```

Prints a JSON array with one object per session (`core.Session`). Fields include `id`, `source` (`"claude"` or `"agy"`), `title`, `projectDir`, `path`, `gitBranch`, `model`, `lastPrompt`, `startedAt`, `lastActivity`, `turns`, `messages`, `toolCalls`, `usage` (tokens per model and price tier), `contextTokens`, `contextWindow`, `costUSD`, `costKind`, `live` (present only for a running session: `pid`, `name`, `kind`, `status`, `waitingFor`, `startedAt`, `statusSince`, and optional `resources`: `cpuPercent`, `rssBytes`, `procCount`), `meter` (what the status-line meter last reported, when there is one), `recent` and `subagents`.

`costKind` is one of:

| Value | Meaning |
| --- | --- |
| `none` | No known price: `costUSD` is not a cost |
| `estimated` | Tokens times prices, computed by ccdeck |
| `reported` | The total Claude Code recorded when the session ended |
| `claude` | Claude Code's own running figure, from the meter |

The JSON includes conversation-derived text such as `title` and `lastPrompt`. Look at it before pasting it into an issue or a chat.

Piping it into another tool, here Python's standard library, to print the source, process id, status and title of each running session:

```sh
ccdeck list --json --live | python3 -c '
import json, sys
for s in json.load(sys.stdin):
    print(s.get("source", ""), s["live"]["pid"], s["live"]["status"], s["title"][:40])
'
```

Any JSON tool works the same way. To try it on invented data, add `--demo`.

## `ccdeck show <id>`

Prints one session's summary followed by its most recent conversation entries.

| Flag | Meaning |
| --- | --- |
| `-n`, `--entries N` | How many recent entries to show. Default 20; `0` for all |
| `--json` | Print `{"session": ..., "entries": [...]}` |
| `--markdown` | Print the session summary and entries as Markdown (`--json` and `--markdown` cannot be used together) |

`<id>` may be any prefix that matches only one session; an ambiguous or unknown prefix is an error that says so.

```sh
ccdeck show 8c71 -n 2
```

```text
session    8c71f0d2-3a4b-4c5d-9e6f-1a2b3c4d5e62
source     claude
title      Fix the flaky refund test in payments
status     waiting: approve Bash: go test ./internal/payments/... -run TestRefund -count=200 -race
process    pid 41388 orbit-api-4, waiting since 3m
project    /home/demo/src/orbit-api
branch     fix/flaky-refund
model      claude-sonnet-5
started    2026-11-19 05:55
active     2026-11-19 06:17 (3m)
activity   2 turns, 16 messages, 9 tool calls
context    58.9k of 200k (29%)
cost       ~$0.40 estimate by Claude Code
meter      Claude Code reported context 29% of 200k, ~$0.40, +63 -18 lines 3m ago
tokens     claude-sonnet-5: 561k total, 90k fresh (in 624, out 10.9k, cache read 471k, write 78.5k)

06:14   ↳  Updated internal/payments/ledger.go (+12 −3)
06:17 claude  Now I want to run it 200 times with the race detector to be sure.
```

The summary covers `source`, status, process, project, branch, model, start and last activity, turns, context, cost, the meter's last report, tokens per model and price tier (such as `claude-opus-5-5 (fast)`) and subagents. In plain text, `agy` sessions label assistant messages with `agy` instead of `claude`. The output above is from `--demo`.

## `ccdeck doctor`

Reports what ccdeck finds, then prints an example config file. Run it first when something looks wrong. It takes no flags of its own.

```sh
ccdeck doctor
```

It shows:

- the Claude directory and what is in it: project directories and transcripts, registry files and how many have a live process, prompts in `history.jsonl`, models with a known context window, and models with a known price (from Claude Code's price cache, with how many have fast-mode and long-prompt rates, and from your config);
- the result of one Claude index scan: files read, how many were continued from the cache, lines read, malformed lines skipped, scan time, how many directories are watched (or "polling only"), the cache file, the price tiers in use, and any warnings;
- the live sessions, with pid, status, model and context;
- the [status-line meter](Status-line-meter): its state directory, whether it is feeding, the rate limits last reported, and the setting that enables it when it is not;
- the Antigravity CLI directory and what is in it: `brain/` transcripts, sessions and files read, lines read and malformed lines skipped, scan time, directory watches (or "polling only"), and any warnings;
- `tmux` (version, and whether you are inside it), the `claude` and `agy` binaries, the effective resume mode, the detected `tab launcher`, the config file and whether it exists, and the terminal's colour profile.

[Troubleshooting](Troubleshooting) explains how to read it. The Live sessions block contains project paths and session ids, so scrub it before sharing the output.

## `ccdeck statusline`

The status-line helper that Claude Code runs on every refresh. Opt-in; see [Status-line meter](Status-line-meter) for how to enable it.

| Flag | Meaning |
| --- | --- |
| `--wrap '<command>'` | Run your existing status-line command (with `sh -c` and the same stdin) and print its output instead of ccdeck's. ccdeck's own line is printed when the command fails, prints nothing or runs too long |
| `--wrap-timeout <duration>` | How long the wrapped command may run. Default `2s` |

```sh
echo '{}' | ccdeck statusline
```

It always exits 0 and always prints a line, whatever the input.

## `ccdeck update`

Self-updates `ccdeck` from GitHub Releases over HTTPS with SHA-256 verification against `checksums.txt` and atomic binary replacement.

| Flag | Meaning |
| --- | --- |
| `--check` | Check whether a newer release is available without downloading or replacing the binary |
| `--version TAG` | Install a specific release tag (for example `v0.4.1`) |

```sh
ccdeck update --check
ccdeck update
ccdeck update --version v0.4.1
```

Requests and redirects are restricted to HTTPS. Newer SemVer or `git describe` ahead-of-tag builds are not downgraded unless `--version` is passed explicitly.

## `ccdeck version`

```sh
ccdeck version
```

```text
ccdeck v0.4.1 (e4cb885)
```

The version and commit come from the build flags of `make install` and of the release archives. A plain `go install` takes them from the build information Go records in the binary; a build from a checkout with uncommitted changes is marked `-dirty`.

## `ccdeck completion [bash|zsh|fish|powershell]`

Prints a completion script for `bash`, `zsh`, `fish` or `powershell`, generated by the command-line library ccdeck uses. `ccdeck completion --help` shows how to load each shell's script.

```sh
source <(ccdeck completion bash)
ccdeck completion fish | source
```
