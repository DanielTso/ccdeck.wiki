# FAQ

Short answers, each with a link to the page that covers the topic.

## Does ccdeck support Antigravity CLI (`agy`) as well as Claude Code?

Yes. ccdeck reads both Claude Code (`~/.claude`) and Antigravity CLI (`~/.gemini/antigravity-cli`) and merges sessions from both into one list sorted by last activity. Either default directory may be missing as long as at least one exists. It detects live `agy` sessions on both Linux and macOS, launches `agy --resume <id>`, and falls back to `agy` for `n` (new session) when `claude` is absent (`f` forking remains Claude Code–only). See [Command line](Command-line) and [Resume, fork, new and focus](Resume-fork-new-and-focus).

## Does ccdeck change my sessions?

No. It is strictly read-only on agent directories: it never writes to `~/.claude`, `~/.gemini/antigravity-cli`, or any user settings or transcripts. When you resume, fork or start a session, ccdeck launches `claude` or `agy` and the CLI does its own writing, exactly as if you had typed the command. See [Privacy and safety](Privacy-and-safety) and [Resume, fork, new and focus](Resume-fork-new-and-focus).

## Does it cost anything or make network calls?

ccdeck is free under the MIT licence. Running the dashboard, `list`, `show`, `doctor`, and `statusline` makes zero network calls, sends no telemetry, and calls no API, so running it uses no tokens. The only command that touches the network is an explicit `ccdeck update` (or `ccdeck update --check`), which contacts GitHub Releases over HTTPS and verifies the archive's SHA-256 checksum. The cost figures shown are estimates of usage at list price. See [Cost and context](Cost-and-context) and [Privacy and safety](Privacy-and-safety).

## Can it send prompts or approve permissions?

No. It never sends prompts and never approves permission requests. You chat and approve in Claude Code or Antigravity CLI. ccdeck shows that a session is waiting (a `◆` glyph, a `WAITING` badge in the Live view, and `ccdeck · N waiting` in the terminal title) so that you know where to go. See [Views and keys](Views-and-keys).

## Does it work on macOS?

Yes, with one caveat for Claude Code registry staleness. Release archives are built for macOS (amd64 and arm64), and the test suite runs on macOS in CI (though interactive testing has focused on Linux/WSL2). On macOS, live `agy` session detection, OS process-tree CPU/RSS resource sampling, and tmux `Focus` parent-PID lookup all work via direct-argv `ps`. Because macOS has no `/proc`, Claude Code `sessions/<pid>.json` checks can only verify that a registered PID exists, so a stale registry file can still show a dead Claude session as running. Linux (WSL2 included) remains the primary target; there are no Windows builds, though WSL2 in Windows Terminal supports native tab launching via `wt.exe` + `wsl.exe`. See [Installation](Installation).

## Does it work without tmux?

Yes. tmux is optional. Under the default `[resume] mode = "auto"`, if you are not in tmux, ccdeck opens a native terminal tab when running inside a supported terminal (`Windows Terminal`/WSL, `WezTerm`, `Kitty`, `gnome-terminal`, `konsole`, or `xfce4-terminal`), and otherwise steps aside (`suspend`) and returns when `claude` or `agy` exits. tmux adds `tmux-window`/`tmux-split` resume modes and the `Focus` action that jumps to a running session. Inside ccdeck itself, you can also open up to 6 persistent transcript and Markdown tabs (`4`..`9`) with `o`, `A`, and `M` without needing tmux. See [Resume, fork, new and focus](Resume-fork-new-and-focus) and [Views and keys](Views-and-keys).

## Why is my cost different from my bill?

An estimate is tokens multiplied by list prices. It does not model subscription plans, discounts, or anything else your provider charges differently, and Claude Code often records a cost of `0` on subscription plans, so most figures are estimates. A `~` in front of a figure marks an estimate and `—` means no price is known. See [Cost and context](Cost-and-context#what-the-figures-are-not).

## Why does ccdeck show a different context percentage than Claude Code?

ccdeck computes it from the transcript: the latest main-thread message's input and cache tokens against the model's window from Claude Code's model catalog (or Antigravity CLI's built-in model prefix table). With the [status-line meter](Status-line-meter) on, it uses Claude Code's own figure when that report is current. Right after a compaction the context is unknown and shows as `—`. See [Cost and context](Cost-and-context#context).

## Do I need the status-line meter?

No. It is opt-in. Without it everything works from the transcripts. It adds Claude Code's own context and cost figures and your account's rate limits. See [Status-line meter](Status-line-meter).

## What happens when Claude Code or Antigravity CLI changes its file formats?

The formats ccdeck reads are undocumented, so this can happen with any release. ccdeck ignores what it does not understand and counts the lines it skips; the visible symptoms are missing sessions, zero tokens or dashes. Run `ccdeck doctor` and look at `malformed and skipped` in both the Claude and Antigravity CLI sections. See [Troubleshooting](Troubleshooting) and [Architecture](Architecture).

## Can I point it at another directory or account?

Yes: `--claude-dir DIR` (or `CLAUDE_CONFIG_DIR`) for Claude Code, and `--agy-dir DIR` (or `ANTIGRAVITY_CLI_DIR`) for Antigravity CLI. When ccdeck reads a non-default directory, it starts `claude` or `agy` with `CLAUDE_CONFIG_DIR` or `ANTIGRAVITY_CLI_DIR` set to it. See [Command line](Command-line) and [Resume, fork, new and focus](Resume-fork-new-and-focus).

## Can I change the keys, colours and layout?

Yes, in `$XDG_CONFIG_HOME/ccdeck/config.toml` (`~/.config/ccdeck/config.toml`), or interactively by pressing `,` to open the Settings overlay (with live preview for theme, layout, per-pane colour mode, typography, and resource status bar). Pressing `s` in Settings is the only config write ccdeck ever performs, saving atomically with mode `0600`. `ccdeck doctor` prints an example config. See [Configuration](Configuration) and [Themes](Themes).

## Where does it keep data?

Only a cache of derived numbers at `~/.cache/ccdeck/`, numbers-only meter reports at `~/.local/state/ccdeck/meter/` if you enable the meter, and `~/.config/ccdeck/config.toml` if you write one (or press `s` in `,` Settings). Neither the cache nor the meter holds conversation text. See [Privacy and safety](Privacy-and-safety).

## Why can I not resume a session that is running?

Two CLI processes on one session would both write to its transcript. ccdeck focuses the running session instead (inside tmux), and lets you fork Claude Code sessions once they have ended. See [Resume, fork, new and focus](Resume-fork-new-and-focus).

## How do I try it without my own data?

`ccdeck --demo`. It runs on invented sessions (including live sessions and subagents) and reads nothing from your Claude or Antigravity CLI directories. See [Quick start](Quick-start).

## Is ccdeck an Anthropic product?

No. It is an independent project, not affiliated with or endorsed by Anthropic.

## How do I report a problem?

Open an issue on the [repository](https://github.com/DanielTso/ccdeck/issues). Include the output of `ccdeck version` and the top of `ccdeck doctor` (without the Live sessions block), and read [Troubleshooting](Troubleshooting) first.
