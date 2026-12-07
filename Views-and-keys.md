# Views and keys

After this page you can read every part of the dashboard and know which key to press in each view.

ccdeck has three primary views (`1` Sessions, `2` Live, `3` Usage) plus up to six persistent open tabs (`4`..`9`) for session transcripts (`o`), subagent transcripts (`A`), and Markdown files (`M`). The captures below come from `ccdeck --demo` and show invented data.

## The top bar and status bar

The header line shows the view tabs (`1 Sessions`, `2 Live`, `3 Usage`) and any open transcript or Markdown tabs (`4`..`9`), then, on the right:

- the tightest rate-limit window, such as `5h ▇ 84%! ↻1h11m` (window, gauge, use, time to reset). It appears only when the [status-line meter](Status-line-meter) reports rate limits;
- a count of sessions by status, such as `◆ 1 waiting  ● 1 busy  ○ 2 idle  ? 1 unknown`;
- the number of sessions.

The terminal window title becomes `ccdeck · N waiting` while any session is waiting for you, so you can notice it from another window.

A live resource status bar sits above the footer (toggleable at any time with `B`, and configured under `[status_line]` in [Configuration](Configuration)). It shows the live session count, OS process count across live session trees, combined CPU %, RSS memory, rolling 5-minute token burn rate (`tok/m`), max context %, and optionally ccdeck's own heap memory.

## Reading the figures

### Status

Every status has its own glyph and word, so colour is never the only signal.

| Glyph | Status | Meaning |
| --- | --- | --- |
| `●` | busy | Working on a turn |
| `○` | idle | Waiting for your next prompt |
| `◆` | waiting | Blocked on you, usually for an approval; the text of what it waits for is shown |
| `?` | unknown | A live process whose status ccdeck does not recognise |
| `·` | ended | No live process owns the session |

A session counts as live only while its process exists. [Troubleshooting](Troubleshooting) covers a session that shows the wrong status.

### Context gauge

The gauge shows how full the session's context window is: a bar and a percentage, such as `━━━━━━━━────  62%`. The bar changes colour at 60% and again at 85% (theme tokens `gauge_low`, `gauge_mid`, `gauge_high`), and stops at 100%.

| Shown | Meaning |
| --- | --- |
| `62%` | Context size divided by the model's context window |
| `88k` | The model's window size is unknown, so only the token count is shown |
| `—` | Unknown: nothing to show yet, or the context was just compacted and no reply has come since |

The preview adds `· Claude Code` after the context when the figure is Claude Code's own, reported through the status-line meter. How the figure is derived is on [Cost and context](Cost-and-context).

### Tokens

The preview shows `3.29M total · 325k fresh · 25k out`. Total includes cache reads. Fresh is input, output and cache writes, which is a better measure of work done. Out is output tokens, thinking included.

### Cost marks

| Mark | Meaning |
| --- | --- |
| `$3.18` | Reported: the total Claude Code recorded when the session ended |
| `~$2.69` | An estimate, either ccdeck's (tokens times prices) or Claude Code's own running figure from the meter. The preview says which: `estimate` or `Claude Code's estimate` |
| `<$0.01` | Under one cent (with a tilde when estimated) |
| `—` | Unknown: a model used in the session has no known price. `ccdeck list` prints `-` |

None of these is a bill. See [Cost and context](Cost-and-context).

### Age

The right-hand column of the list is the time since the session's last activity: `now`, `2m`, `3h`, `1d`, `5w`.

## Keys that work everywhere

| Key | Action |
| --- | --- |
| `1` `2` `3` | Sessions, Live, Usage |
| `4`..`9` | Switch to open transcript or Markdown tab |
| `o` | Open the selected session's transcript in a tab (from Sessions, Live or Usage) |
| `[` `]` | Previous or next tab across views and open tabs |
| `ctrl+w`, `X` | Close the active open tab |
| `,` | Open the interactive Theme, Typography & Pane Settings overlay |
| `B` | Toggle the live resource status bar |
| `y` | Copy the selected session's resume command, focused transcript entry, or `.md` path (OSC 52) |
| `?` | Help overlay listing the bindings active in the current view; `?` or `esc` closes it |
| `T` | Switch to the next theme (built-ins first, then your own) |
| `esc` | Back: from a tab to where you came from, from Live and Usage to Sessions |
| `q`, `ctrl+c` | Quit |
| `↑`/`k` `↓`/`j` | Move or scroll one line |
| `PgUp`/`ctrl+u` `PgDn`/`ctrl+d` | Move or scroll a page |
| `home` `end` | First or last item (in Live, top or bottom of the focused pane) |

Mouse: the wheel scrolls, a click selects a row, pane, or header tab (clicking `×` closes a tab), double-clicking a session or live pane opens its transcript tab, and clicking a tool call in the transcript folds or unfolds it. `ctrl+c` always quits, even if you rebind `quit`. Every key except `ctrl+c` and `4`..`9` tab selection can be rebound; see [Configuration](Configuration#keys).

Pressing `,` opens the **Settings** overlay where you can adjust theme, layout (`preview_ratio`, `show_preview`, `live_panes`, `live_layout`, `pane_color_mode`), typography (`glyphs`, `borders`, `density`, `tab_style`, `italic`, `markdown`), and status-line options with instant live preview, then press `s` to save atomically to `$XDG_CONFIG_HOME/ccdeck/config.toml`.

## Sessions (`1`)

Every session in every project, merging Claude Code and Antigravity CLI (`agy`) sessions by last activity. Each row shows a status glyph, the title, the project, the context gauge and the time since last activity. A wider list adds more: from 78 columns of list width the model, and from 110 a bar beside the percentage. The preview shows a source badge (`claude` / `agy`), project, branch, model, start time, context, tokens, cost, turns, subagents and the tail of the conversation. Below 100 columns of window width the preview moves under the list, and a short window hides it.

```text
 ccdeck  1 Sessions  2 Live  3 Usage    5h ▇ 84%! ↻1h11m  ◆ 1 waiting  ● 1 busy  ○ 2 idle  ? 1 unknown  12 sessions
 Sessions                         all · recent  12 │ Refactor the rate limiter to use a token bucket per tenant
▌● Refactor the rate limiter to use a t…  62%  now │ and add metrics for rejected requests
 ○ kiln-7                                   —  now │ ● busy for 1m · orbit-api-3
 ? Port the config loader to TOML         10%   2m │
 ◆ Fix the flaky refund test in payments  29%   3m │ project  orbit-api  /home/demo/src/orbit-api
 ○ Migrate the build from Make to Bazel…  95%  11m │ branch   feat/tenant-rate-limit
 · 認証フローのリファクタリングとエラー…  35%  47m │ model    opus 5.5  v2.1.3
 · Add a dark mode toggle 🌙 to the set…  16%   3h │ started  1h ago · Nov 19 02:27
 · Draft the Q3 architecture review fro…  88k   5h │ context  ━━━━━━━━━━━━────────  62%  124k / 200k · Claude Code
 · Investigate memory growth in the job…  51%   1d │ tokens   3.29M total · 325k fresh · 25k out
 · Write an ADR comparing event sourcin…  32%   3d │ cost     ~$2.69  Claude Code's estimate
 · Bump dependencies and fix the two br…  22%  12d │ turns    6 prompts · 42 replies · 25 tool calls
 · Tidy shell aliases                      4%   5w │
                                                   │ agents   3
                                                   │          Explore       Find every caller of Limi…    52k   2m
                                                   │          general-pur…  Draft metric names that f…    52k   9m
                                                   │          code-review…  Review the tenant limiter…    41k  16m
                                                   │
                                                   │ ─────────────────────────────────────────────────────────────
                                                   │   ▸ Agent Find every caller of Limiter.Allow
                                                   │     ↳ 3 callers: http/middleware.go:42, admin/handler.go:88,…
                                                   │   There are three callers. The admin handler and the worker
                                                   │   should keep a global budget, so I'll keep the old type as
                                                   │   `GlobalLimiter` and add `TenantLimiter` beside it.
                                                   │   ▸ Write internal/ratelimit/tenant.go
                                                   │     ↳ Created internal/ratelimit/tenant.go (+84 lines)
                                                   │   ▸ Bash go test ./internal/ratelimit/...
                                                   │     ✗ --- FAIL: TestTenantBurst (0.00s)
                                                   │   The burst test is off by one: the bucket starts full and
                                                   │   refills in the same tick. I'll refill before taking a
                                                   │   token.
 enter focus  f fork  n new  o transcript  / filter  p search  s sort  g group  a scope              ? help  q quit
```

| Key | Action |
| --- | --- |
| `enter` | Resume the session; for a running session, focus it (needs tmux, see [Resume, fork, new and focus](Resume-fork-new-and-focus)) |
| `f` | Fork: resume into a new session id and leave the original untouched (ended Claude Code sessions only) |
| `n` | New session in the selected session's project directory (`claude`, falling back to `agy` when `claude` is absent) |
| `o` | Open the session transcript in a tab |
| `A` | Open a subagent transcript in a tab (supported in `ccdeck --demo` as well) |
| `M` | Open a Markdown (`.md`) file referenced in the conversation in a searchable reader tab |
| `P` | Show or hide the preview pane |
| `{` `}` | Narrower or wider preview split ratio |
| `/` | Fuzzy filter on title, project and branch; `enter` keeps it, `esc` clears it |
| `p` | Search past prompts; `enter` jumps to the session that prompt belongs to, `esc` closes |
| `s` | Cycle sort: recent, project, context, cost |
| `g` | Group by project |
| `a` | Cycle scope: all, live, ended |

The list header shows the current scope and sort, for example `all · recent`. The filter is a fuzzy (subsequence) match, so short filters can match more than you expect. Prompt search is a plain case-insensitive substring search across Claude Code's `history.jsonl` and Antigravity CLI transcripts, newest first.

What `enter`, `f` and `n` run is on [Resume, fork, new and focus](Resume-fork-new-and-focus).

## Live (`2`)

A grid of panes, one per running session, each following its conversation as it grows. A pane header shows the status badge, how long the status has held, the title, project, model, context gauge, cost, and live OS CPU % / RSS memory for the session's process tree. A session that starts waiting for approval gets a pane first, with a double border, a `WAITING` badge and the text of what it is waiting for.

```text
 ccdeck  1 Sessions  2 Live  3 Usage    5h ▇ 84%! ↻1h11m  ◆ 1 waiting  ● 1 busy  ○ 2 idle  ? 1 unknown  12 sessions
╔═ ▶1  ◆ WAITING  3m ════════════════════════════════════╗╭─ 2 ○ idle 1m ──────────────────────────────────────────╮
║ Fix the flaky refund test in payments                  ║│ kiln-7                                                 │
║ orbit-api · sonnet 5 · ━───  29% · ~$0.40              ║│ kiln · — · —                                           │
║ ▶ needs you: approve Bash: go test ./internal/payment… ║│ ────────────────────────────────────────────────────── │
║ ────────────────────────────────────────────────────── ║│ Nothing said yet.                                      │
║   The test reads the ledger before the async writer    ║│                                                        │
║   flushes. I'll give the writer a Flush method and     ║│                                                        │
║   call it in the test instead of sleeping.             ║│                                                        │
║   ▸ Edit internal/payments/ledger.go                   ║│                                                        │
║     ↳ Updated internal/payments/ledger.go (+12 −3)     ║│                                                        │
║   Now I want to run it 200 times with the race         ║│                                                        │
║   detector to be sure.                                 ║│                                                        │
╚══════════════════════════════════════════ orbit-api-4 ═╝╰─────────────────────────────────────────────── kiln-7 ─╯
╭─ 3 ● busy 2m ──────────────────────────────────────────╮╭─ 4 ? unknown 2m ───────────────────────────────────────╮
│ Refactor the rate limiter to use a token bucket per t… ││ Port the config loader to TOML                         │
│ orbit-api · opus 5.5 · ━━━─  63% · ~$2.76              ││ kiln · haiku 4.5 · ━───  10% · ~$0.06                  │
│ ────────────────────────────────────────────────────── ││ ────────────────────────────────────────────────────── │
│   beside it.                                           ││ › Port the config loader from YAML to TOML and keep    │
│   ▸ Write internal/ratelimit/tenant.go                 ││   reading the old file for one release.                │
│     ↳ Created internal/ratelimit/tenant.go (+84 lines) ││   ▸ Read internal/config/load.go                       │
│   ▸ Bash go test ./internal/ratelimit/...              ││     ↳ package config … (96 lines)                      │
│     ✗ --- FAIL: TestTenantBurst (0.00s)                ││                                                        │
│   The burst test is off by one: the bucket starts full ││                                                        │
│   and refills in the same tick. I'll refill before     ││                                                        │
│   taking a token.                                      ││                                                        │
│   ∴ thinking: Checking how this interacts with the ex… ││                                                        │
╰────────────────────────────────────────── orbit-api-3 ─╯╰─────────────────────────────────────────────── kiln-6 ─╯
 4 panes · 5 live · 1 without a pane:  ○ Migrate the build from …  + adds a pane
 enter focus  tab next pane  z zoom  + more panes  - fewer panes  o transcript                       ? help  q quit
```

| Key | Action |
| --- | --- |
| `tab` `shift+tab` | Move focus to the next or previous pane |
| `z` | Zoom the focused pane to the full view; again to unzoom |
| `+` `-` | Show more or fewer panes (1 to 16, as many as fit the window) |
| `L` | Cycle grid layout: `auto`, `grid`, `columns`, `rows`, `main-side` |
| `m` | Pin or unpin the focused session in its pane |
| `<` `>` | Swap the focused pane left or right |
| `{` `}` | Narrower or wider `main-side` split ratio |
| `enter` | Focus the pane's session (or resume it, if it has ended) |
| `↑` `↓` `PgUp` `PgDn` `home` `end` | Scroll the focused pane; a scrolled pane holds still until you return to the bottom |
| `esc` | Unzoom, then back to Sessions |

Panes are filled with running sessions only. Live Antigravity CLI (`agy`) session detection tracks active `agy` sessions alongside Claude Code sessions on both Linux (`/proc`) and macOS (`ps`), reporting `busy` and `idle` transitions. A pane keeps its session even after it ends, until the room is needed for a running one (never evicting a focused or pinned pane). The grid never shows empty panes: with fewer sessions than panes it shows one pane per session, and with nothing running a single message says so. Running sessions that do not fit are listed in the strip under the grid, waiting ones first. The default pane count is 4 (`live_panes` in [Configuration](Configuration)); small windows show fewer panes, always keeping the focused session on screen, and the other panes come back where they were when the window grows again.

## Usage (`3`)

Tokens and estimated cost for today and the last seven days, the account's rate limits when the meter reports them, a bar per day, a per-model table, and a per-session table.

```text
 ccdeck  1 Sessions  2 Live  3 Usage                     5h ▇ 84%! ↻1h11m  ● 1 busy  ○ 3 idle  ? 1 unknown  12 sessions
 Today    21.5M tokens · 1.17M fresh · 159k out · ~$11.91 estimate · 8 sessions
 7 days   240.3M tokens · 13.5M fresh · 3.44M out · ~$126.15 estimate · 40 sessions

 Rate limits · from Claude Code, just now
 5 hours  ━━━━━━━━━━━━━━━━━━━━────  84%!  resets in 1h11m (07:27)
 7 days   ━━━━━━━━━━──────────────   41%  resets in 3d3h (Sun 10:00)

 Fresh tokens per day · today last
 Fri              Sat 3.04M        Sun 2.09M        Mon 2.45M        Tue 1.58M        Wed 3.19M        Thu 1.17M
 ·                ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇  ▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅  ▆▆▆▆▆▆▆▆▆▆▆▆▆▆▆  ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄  ███████████████  ▃▃▃▃▃▃▃▃▃▃▃▃▃▃▃

 Model                  fresh today  fresh 7d  output 7d  cache read 7d  share of 7d fresh
 opus 5.5                      542k     5.46M      1.01M          86.6M  ━━━━━━━━━━━━━━─────────────────────  40%
 sonnet 5                      290k     4.49M      1.11M          94.6M  ━━━━━━━━━━━━───────────────────────  33%
 haiku 4.5                     199k     3.43M      1.29M          43.8M  ━━━━━━━━━──────────────────────────  25%
 acme-research-preview         143k      143k        24k          1.76M  ━──────────────────────────────────   1%

 Sessions  live first                                                               cost: ~ estimate · — no price known
                                           model             context  last hour               tok/h     fresh      cost
▌● Refactor the rate limiter to use a to…  opus 5.5    ━━━━━───  66%  ▃ ▄▃▅▂▂▁▂▄▄▄▂▁▅▃ ▃▁▇      96k      336k    ~$2.98
 ○ Fix the flaky refund test in payments   sonnet 5    ━━━─────  31%              ▄▃▂▇▁▂▃▃      42k       96k    ~$0.45
 ○ kiln-7                                                          —  —                           —         —         —
 ? Port the config loader to TOML          haiku 4.5   ━───────  10%                ▁▇▃▅▁       30k       35k    ~$0.06
 ○ Migrate the build from Make to Bazel,…  opus 5.5    ━━━━━━━━  95%  ▁▂▂▂▂▄ █▃▄▆▃▃▄▃▃          85k      398k    ~$7.83
 · 認証フローのリファクタリングとエラー…   sonnet 5    ━━━─────  35%  —                           —      106k     $3.18
 · Add a dark mode toggle 🌙 to the sett…  haiku 4.5   ━───────  16%  —                           —       59k    ~$0.13
 · Draft the Q3 architecture review from…  acme-rese…            88k  —                           —      143k         —
 · Investigate memory growth in the job …  opus 5.5    ━━━━────  51%  —                           —      190k    ~$2.73
 · Write an ADR comparing event sourcing…  opus 5.5    ━━━─────  32%  —                           —      117k     $6.42
 · Bump dependencies and fix the two bre…  sonnet 5    ━━──────  22%  —                           —       73k    ~$0.38
 · Tidy shell aliases                      haiku 4.5   ━───────   4%  —                           —       16k    ~$0.03

 enter focus  o transcript  ↓ move                                                                       ? help  q quit
```

- The per-model table shows fresh tokens today and over seven days, output, cache reads and the share of the week. Usage billed at a model's fast-mode or long-prompt rates has a row of its own, such as `opus 5.5 fast`.
- The per-session table lists running sessions first, with the context gauge, a sparkline of the last hour, tokens per hour, fresh tokens and cost.
- Daily and seven-day cost figures are always estimates from tokens, never the reported totals, so they need not equal the sum of the session figures. A day on which a model has no known price shows `no price known`; the seven-day figure then says `partial estimate`.
- Times and "today" use your local time zone.

| Key | Action |
| --- | --- |
| `↑` `↓` `PgUp` `PgDn` `home` `end` | Select a session row |
| `enter` | Focus (running) or resume (ended) the selected session |
| `o` | Open its transcript in a tab |
| `esc` | Back to Sessions |

## Transcript (`o`, `A`) and Markdown Reader (`M`)

Press `o` (or double-click a session or live pane) to open a session's full conversation in a persistent tab without clobbering other open tabs. Up to six tabs can stay open at once (`4`..`9` in the top bar), cycled with `[` / `]`, selected by clicking the tab header, and closed with `ctrl+w`, `X`, or clicking `×`. In `1 Sessions`, `A` opens a subagent's transcript in its own tab (including in `ccdeck --demo`), and `M` opens a `.md` file referenced in the conversation (confined to the session's `projectDir`) in a scrollable, searchable Markdown reader tab.

Transcripts render Markdown by default (headings, bold, italic, inline code, blockquotes, lists, and fenced code blocks; toggleable in `[typography]` or `,` Settings). Each tool call is folded to one line with its result, and thinking blocks are folded too. When you are at the bottom it follows new entries (the header says `following`); `end` returns to the bottom.

```text
 ccdeck  1 Sessions  2 Live  3 Usage  › Transcript       5h ▇ 84%! ↻1h11m  ● 2 busy  ○ 2 idle  ? 1 unknown  12 sessions
 ● Refactor the rate limiter to use a token bucket per tenant and add metrics for rejected req…  26 entries · following
  › The rate limiter is global right now. Refactor it to use a token bucket per tenant, and add metrics for rejected
    requests so we can alert on them.
▌   ∴ thinking: The limiter lives in internal/ratelimit; tenants come from the request context.
    I'll start by reading the current limiter and where it is wired into the middleware chain.
    ▸ Grep Limiter in internal/  ↳ internal/ratelimit/limiter.go
    ▸ Read internal/ratelimit/limiter.go  ↳ package ratelimit
    ▸ Agent Find every caller of Limiter.Allow  ↳ 3 callers: http/middleware.go:42, admin/handler.go:88, jobs/worker.g…
    There are three callers. The admin handler and the worker should keep a global budget, so I'll keep the old type as
    `GlobalLimiter` and add `TenantLimiter` beside it.
    ▸ Write internal/ratelimit/tenant.go  ↳ Created internal/ratelimit/tenant.go (+84 lines)
    ▸ Bash go test ./internal/ratelimit/...  ✗ --- FAIL: TestTenantBurst (0.00s)
    The burst test is off by one: the bucket starts full and refills in the same tick. I'll refill before taking a
    token.
    ∴ thinking: Checking how this interacts with the existing tests.
    Next I'll look at the callers before changing the signature.
    ▸ Grep func New in internal/  ↳ 4 matches in 3 files
    ▸ Read internal/service/service.go  ↳ package service … (212 lines)
```

| Key | Action |
| --- | --- |
| `tab` `shift+tab` | Select the next or previous tool call or thinking block |
| `enter` `space` | Expand or fold the selected one |
| `e` | Expand all, or fold all if none is folded |
| `/` | Find in the transcript or Markdown tab; `enter` keeps the search, `esc` clears it |
| `n` `N` | Next or previous match |
| `y` | Copy the focused transcript entry (or resume command / `.md` path) via OSC 52 |
| `ctrl+w`, `X` | Close the active open tab |
| `esc` | Clear the search; if there is none, go back |
