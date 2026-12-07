# ccdeck

ccdeck is a terminal dashboard for Claude Code and Antigravity CLI (`agy`) sessions. It lists every session in every project, follows the running ones (status, context fill, tokens, cost), shows several live conversations side by side, and hands the terminal to `claude` or `agy` when you want to resume one. It is written in Go, built and tested on Linux (WSL2 included) and macOS in CI, and licensed under MIT. On macOS, live `agy` detection, OS process-tree resource sampling, and tmux `Focus` work via `ps` (only Claude Code `sessions/<pid>.json` staleness checks still lack `/proc`); see [Installation](Installation) for what differs there.

## What it is not

ccdeck is a read-only companion that reads the files Claude Code keeps under `~/.claude` and Antigravity CLI keeps under `~/.gemini/antigravity-cli`, merging sessions from both into one list sorted by last activity. Either default directory may be missing as long as at least one exists. It never sends prompts, never approves permission requests, and never writes to either directory. You chat and approve in Claude Code or Antigravity CLI; you use ccdeck to see what is going on and to get back into a session. Details are on [Privacy and safety](Privacy-and-safety).

## What it looks like

![ccdeck demo](https://raw.githubusercontent.com/DanielTso/ccdeck/main/docs/demo.gif)

Recorded from `ccdeck --demo` with [VHS](https://github.com/charmbracelet/vhs) (`vhs docs/demo.tape`). The plain-text capture below is the Sessions view from `ccdeck --demo`, which runs on invented data. Colours are not shown; every status also has its own glyph and word.

```text
 ccdeck  1 Sessions  2 Live  3 Usage        5h ▇ 84%! ↻1h11m  ◆ 1 waiting  ● 1 busy  ○ 2 idle  ? 1 unknown  12 sessions
 Sessions                           all · recent  12 │ Refactor the rate limiter to use a token bucket per tenant and
▌● Refactor the rate limiter t… orbit-api   63%  now │ add metrics for rejected requests
 ○ kiln-7                       kiln          —  now │ ● busy for 2m · orbit-api-3
 ? Port the config loader to T… kiln        10%   2m │
 ◆ Fix the flaky refund test i… orbit-api   29%   3m │ project  orbit-api  /home/demo/src/orbit-api
 ○ Migrate the build from Make… lattice     95%  11m │ branch   feat/tenant-rate-limit
 · 認証フローのリファクタリン…  tide-ui     35%  47m │ model    opus 5.5  v2.1.3
 · Add a dark mode toggle 🌙 t… tide-ui     16%   3h │ started  1h ago · Nov 19 04:39
 · Draft the Q3 architecture r… field-not…  88k   5h │ context  ━━━━━━━━━━━━━━────────  63%  126k / 200k · Claude Code
 · Investigate memory growth i… lattice     51%   1d │ tokens   3.42M total · 328k fresh · 26k out
 · Write an ADR comparing even… orbit-api   32%   3d │ cost     ~$2.76  Claude Code's estimate
 · Bump dependencies and fix t… ledger-sy…  22%  12d │ turns    6 prompts · 43 replies · 25 tool calls
 · Tidy shell aliases           dotfiles     4%   5w │
                                                     │ agents   3
                                                     │          Explore       Find every caller of Limite…    52k   2m
                                                     │          general-pur…  Draft metric names that fol…    52k   9m
                                                     │          code-review…  Review the tenant limiter d…    41k  16m
                                                     │
                                                     │ ───────────────────────────────────────────────────────────────
                                                     │     ↳ package ratelimit
                                                     │   ▸ Agent Find every caller of Limiter.Allow
                                                     │     ↳ 3 callers: http/middleware.go:42, admin/handler.go:88, j…
                                                     │   There are three callers. The admin handler and the worker
                                                     │   should keep a global budget, so I'll keep the old type as
                                                     │   `GlobalLimiter` and add `TenantLimiter` beside it.
                                                     │   ▸ Write internal/ratelimit/tenant.go
                                                     │     ↳ Created internal/ratelimit/tenant.go (+84 lines)
                                                     │   ▸ Bash go test ./internal/ratelimit/...
                                                     │     ✗ --- FAIL: TestTenantBurst (0.00s)
                                                     │   The burst test is off by one: the bucket starts full and
                                                     │   refills in the same tick. I'll refill before taking a token.
                                                     │   ∴ thinking: Checking how this interacts with the existing te…
 enter focus  f fork  n new  o transcript  / filter  p search  s sort  g group  a scope                  ? help  q quit
```

The list is on the left and the selected session is on the right. The top bar shows the views (and any open transcript or Markdown tabs on `4`..`9`), the tightest rate limit (only when the [status-line meter](Status-line-meter) is on), and a count of sessions by status. A live resource status bar sits above the footer (toggleable with `B`), and `,` opens the interactive Settings overlay. [Views and keys](Views-and-keys) explains how to read all of it.

## Pages

**Getting started**

| Page | Answers |
| --- | --- |
| [Installation](Installation) | How do I install, check, upgrade (`install.sh`, `ccdeck update`) and remove ccdeck? |
| [Quick start](Quick-start) | What do I do in the first five minutes? |

**Using it**

| Page | Answers |
| --- | --- |
| [Views and keys](Views-and-keys) | What do the primary views, open transcript/Markdown tabs (`4`..`9`), and live resource bar (`B`) show, and which keys do what? |
| [Resume, fork, new and focus](Resume-fork-new-and-focus) | What happens when I press `enter`, `f` or `n` (including native terminal tabs), and why can a running session not be resumed again? |
| [Status-line meter](Status-line-meter) | How do I get Claude Code's own context, cost and rate-limit figures into the dashboard? |
| [Themes](Themes) | Which 12 built-in themes, per-pane colours, typography presets and Settings overlay (`,`) options exist, and how do I make my own theme? |

**Reference**

| Page | Answers |
| --- | --- |
| [Command line](Command-line) | Which subcommands and flags exist, and how do I script against `list --json`? |
| [Configuration](Configuration) | Which settings can I put in `config.toml` (or save from the `,` Settings overlay), with what defaults? |
| [Cost and context](Cost-and-context) | How is every token, context and cost figure derived, and why is it not my bill? |
| [Troubleshooting](Troubleshooting) | What do I run when something looks wrong? |

**Project**

| Page | Answers |
| --- | --- |
| [Privacy and safety](Privacy-and-safety) | What does ccdeck read, write and never touch? |
| [Architecture](Architecture) | How is the code organised, and how do I run the checks? |
| [FAQ](FAQ) | The questions people ask first. |
