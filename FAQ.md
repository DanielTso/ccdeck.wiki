# FAQ

Short answers, each with a link to the page that covers the topic.

## Does ccdeck change my sessions?

No. It reads the files Claude Code keeps and never writes to the Claude directory. When you resume, fork or start a session, ccdeck launches `claude` and Claude Code does its own writing, exactly as if you had typed the command. See [Privacy and safety](Privacy-and-safety) and [Resume, fork, new and focus](Resume-fork-new-and-focus).

## Does it cost anything?

ccdeck is free under the MIT licence. It makes no network connections and calls no API, so running it uses no tokens. The cost figures it shows are estimates of what Claude Code's usage would cost at list price. See [Cost and context](Cost-and-context).

## Can it send prompts or approve permissions?

No. It never sends prompts and never approves permission requests. You chat and approve in Claude Code. ccdeck shows that a session is waiting (a `◆` glyph, a `WAITING` badge in the Live view, and `ccdeck · N waiting` in the terminal title) so that you know where to go. See [Views and keys](Views-and-keys).

## Does it work on macOS?

Release archives are built for macOS (amd64 and arm64), and the test suite runs on macOS in CI, but the dashboard has not been used interactively on a Mac. There is no `/proc` on macOS, so ccdeck can only check that a registered process id exists: a stale registry file can show a dead session as running, and Focus is unavailable. Linux, including WSL2, is the primary target. There are no Windows builds. See [Installation](Installation).

## Does it work without tmux?

Yes. tmux is optional. Without it, `enter` resumes a session in the same terminal: ccdeck steps aside and returns when `claude` exits. tmux adds one window per session and the Focus action that jumps to a running session. See [Resume, fork, new and focus](Resume-fork-new-and-focus).

## Why is my cost different from my bill?

An estimate is tokens multiplied by list prices. It does not model subscription plans, discounts, or anything else your provider charges differently, and Claude Code often records a cost of `0` on subscription plans, so most figures are estimates. A `~` in front of a figure marks an estimate and `—` means no price is known. See [Cost and context](Cost-and-context#what-the-figures-are-not).

## Why does ccdeck show a different context percentage than Claude Code?

ccdeck computes it from the transcript: the latest main-thread message's input and cache tokens against the model's window from Claude Code's model catalog. With the [status-line meter](Status-line-meter) on, it uses Claude Code's own figure when that report is current. Right after a compaction the context is unknown and shows as `—`. See [Cost and context](Cost-and-context#context).

## Do I need the status-line meter?

No. It is opt-in. Without it everything works from the transcripts. It adds Claude Code's own context and cost figures and your account's rate limits. See [Status-line meter](Status-line-meter).

## What happens when Claude Code changes its file formats?

The formats ccdeck reads are undocumented, so this can happen with any release. ccdeck ignores what it does not understand and counts the lines it skips; the visible symptoms are missing sessions, zero tokens or dashes. Run `ccdeck doctor` and look at `malformed and skipped`. See [Troubleshooting](Troubleshooting) and [Architecture](Architecture).

## Can I point it at another Claude directory or account?

Yes: `--claude-dir DIR`, or set `CLAUDE_CONFIG_DIR`. When ccdeck reads a directory other than `~/.claude`, it starts `claude` with `CLAUDE_CONFIG_DIR` set to it. See [Command line](Command-line) and [Resume, fork, new and focus](Resume-fork-new-and-focus).

## Can I change the keys, colours and layout?

Yes, all three, in `~/.config/ccdeck/config.toml`. `ccdeck doctor` prints an example. See [Configuration](Configuration) and [Themes](Themes).

## Where does it keep data?

Only a cache of derived numbers at `~/.cache/ccdeck/` and, if you enable the meter, numbers-only reports at `~/.local/state/ccdeck/meter/`. Neither holds conversation text. See [Privacy and safety](Privacy-and-safety).

## Why can I not resume a session that is running?

Two Claude Code processes on one session would both write to its transcript. ccdeck focuses the running session instead (inside tmux), and lets you fork it once it has ended. See [Resume, fork, new and focus](Resume-fork-new-and-focus).

## How do I try it without my own data?

`ccdeck --demo`. It runs on invented sessions and reads nothing from the Claude directory. See [Quick start](Quick-start).

## Is ccdeck an Anthropic product?

No. It is an independent project, not affiliated with or endorsed by Anthropic.

## How do I report a problem?

Open an issue on the [repository](https://github.com/DanielTso/ccdeck/issues). Include the output of `ccdeck version` and the top of `ccdeck doctor` (without the Live sessions block), and read [Troubleshooting](Troubleshooting) first.
