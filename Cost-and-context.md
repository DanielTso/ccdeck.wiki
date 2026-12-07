# Cost and context

After this page you can say where every token, context and cost figure in ccdeck comes from, which of three kinds of cost you are looking at, and why none of them is a bill.

Figures are derived from Claude Code transcripts under `~/.claude/projects` and Antigravity CLI (`agy`) transcripts under `~/.gemini/antigravity-cli/brain`. Both formats are observed, not documented, and may change with any CLI release; the Claude layout was observed with Claude Code 2.1.328. If numbers look wrong, run `ccdeck doctor` first: a changed format usually shows up as many skipped lines, zero tokens, missing sessions, or dashes where figures used to be. See [Troubleshooting](Troubleshooting).

## Tokens

For Claude Code, one API response is written to the transcript as up to three lines (thinking, text, tool call) that repeat the same usage. ccdeck counts each response once, by its message id, and adds usage from subagents to the parent session's tokens and cost.

For Antigravity CLI (`agy`), tokens come from `PLANNER_RESPONSE` records (`input_tokens`, `cache_read_tokens`, `output_tokens`), and child subagent conversations under `.system_generated/subagents/*.json` are folded into the parent session's tokens and cost.

| Figure | What it counts |
| --- | --- |
| Total | Input, output, cache reads and cache writes |
| Fresh | Input, output and cache writes: tokens that were not served from the prompt cache. The better measure of work done |
| Out | Output tokens. Thinking tokens are part of output |

Cache reads dominate long sessions, which is why total is usually much larger than fresh.

## Context

For Claude Code, context size is the input plus cache-read plus cache-creation tokens of the latest main-thread message (subagents do not count). When the [status-line meter](Status-line-meter) has reported a figure since that message, Claude Code's own figure is used instead. The percentage is against the model's context window from Claude Code's model catalog (`cache/model-catalog/*.json` under the Claude directory), matched by exact model id, then by prefix.

For Antigravity CLI (`agy`), context size is `input_tokens + cache_read_tokens` of the latest `PLANNER_RESPONSE` record (folded subagents do not inflate context). The percentage is against ccdeck's built-in context-window prefix catalog (`internal/agy/models.go`: `1,048,576` tokens for Gemini models and `200,000` tokens for Claude models). Note that the opt-in status-line meter applies to Claude Code sessions only.

In both cases, the gauge stops at 100%.

| Shown | Why |
| --- | --- |
| `62%` | Context and window are both known |
| `88k` | The model is not in the catalog, so there is no window to divide by: only the token count is shown |
| `—` | Nothing to show yet, or the Claude Code session was just compacted |

After `/compact` or an automatic compaction in Claude Code the context is unknown until the next reply. The figure from before the compaction is gone, and Claude Code itself reports none until its next request.

## Cost

Three kinds of cost exist. For each session ccdeck uses the first that applies:

1. **Reported.** The total Claude Code recorded when the session ended (`cost-state`). It is shown plainly (`$1.50`), and `costKind` is `reported`. It is used only while nothing has been added since: once you resume the session and a new response arrives, ccdeck goes back to estimating. Claude Code often records `0` on subscription plans, which is why most figures are estimates.
2. **Claude Code's own estimate.** With the [status-line meter](Status-line-meter) on (Claude Code sessions only), Claude Code's own running figure from a report at least as new as the latest reply. Shown with a tilde (`~$0.22`, "Claude Code's estimate"), `costKind` `claude`. It is still an estimate at list price.
3. **ccdeck's estimate.** Tokens multiplied by prices. Shown with a tilde (`~$0.22`, "estimate"), `costKind` `estimated`. Antigravity CLI (`agy`) sessions always use this path when `[prices]` entries match their models.

If any model used in the session, subagents included, has no price, there is no cost at all: a dash (`-` on the command line, `—` in the dashboard), `costKind` `none`, and tokens only.

| Mark | Meaning |
| --- | --- |
| `$1.50` | Reported |
| `~$0.22` | Estimate, by ccdeck or by Claude Code |
| `<$0.01` | Under one cent |
| `—` / `-` | No known price |

## Where prices come from

ccdeck contains no price list of its own, because prices go stale. In order:

1. `[prices]` tables in your [config file](Configuration#prices) (used for both Claude Code and Antigravity CLI sessions).
2. For Claude Code sessions, the price cache Claude Code keeps in `~/.claude.json` (the `additionalModelCostsCache` key). If `--claude-dir` or `CLAUDE_CONFIG_DIR` is set and that directory has its own `.claude.json`, that file is used instead.

Model ids match exactly, then by prefix, so a price for `claude-x-1` prices `claude-x-1-20260101` (and a `[prices."gemini-2.5-pro"]` table prices matching `agy` models). Cache writes with no 5-minute/1-hour split count as 5-minute writes. Web searches are priced only when Claude Code's cache has a per-request price. `ccdeck doctor` shows how many models have a price and from which file:

```text
  prices         3 models priced (0 with fast rates, 0 with long-prompt rates) in ~/.claude.json, 0 in the config file
```

To set or override a price (including prices for Antigravity CLI models), add a table to the config file, in dollars per million tokens:

```toml
[prices."example-model"]
input = 3.0
output = 15.0
cache_read = 0.3
cache_write_5m = 3.75
cache_write_1h = 6.0
```

A table replaces the model's whole price, and fields you leave out count as `0`, so give all five. The same goes for Claude Code's own price cache: an entry with no 1-hour cache-write rate prices 1-hour cache writes at `0` (Claude Code uses the 5-minute rate for them).

## Price tiers

Claude Code's price cache gives some models higher rates for responses served in fast mode and for long prompts. ccdeck prices each response the way Claude Code does:

- **Fast mode.** The transcript records the speed of every response (`standard` or `fast`). A fast response is priced at the model's fast rates. A speed ccdeck does not know is counted apart (shown as `speed?`) and has no price, so a session with one shows tokens only instead of a guess.
- **Long prompts.** A model's long-prompt rates apply to a response whose prompt (input, cache reads and cache writes together) is above the model's threshold (`abovePromptTokens` in Claude Code's price cache); at exactly the threshold the base rates apply. Every token of that response, output included, is then priced at the long-prompt rates; web searches stay at the base rate. When a response lists the requests it took, each request is judged on its own, as Claude Code does.
- **Both.** A response that is both fast and long is counted as `+fast+long`. Claude Code's cache has no rates for that combination, so it has no price unless your config gives one.

Usage is kept per tier: the Usage view's model table, `ccdeck show` and `ccdeck doctor` list `opus 5.5 fast` apart from `opus 5.5`. A tier with no rates of its own has no price rather than falling back to the base rate. To override a tier, name it in the config: `[prices."claude-opus-5-5+fast"]`. A `[prices."claude-opus-5-5"]` table does not change the fast rates.

Which responses were long is decided when a transcript is read, with the thresholds in Claude Code's price cache at that time. When a threshold changes, ccdeck reads every transcript again, at its next full rescan (within half a minute) or its next start.

## What the figures are not

- **Not your bill.** An estimate is tokens at list price. Subscription plans, discounts and anything a provider charges differently are not modelled.
- **Not modelled: the US-only surcharge.** Claude Code charges 10% more for responses it records as served in the US only. ccdeck does not model that; such responses are estimated at the global rate.
- **Slightly low for some Claude Code sessions.** Claude Code's own total also includes requests the transcript does not record, such as title generation and the compaction summary, so an estimate from the transcript can be a little lower than Claude Code's figure.
- **The Usage view's daily figures are always estimates from tokens**, never the reported totals, so they need not equal the sum of the session figures. A day on which any model has no price shows `no price known`; the seven-day figure then leaves that day out and says so, as `≥ ~$X partial estimate`. The seven-day session count counts each session once, however many days it was active.
- **Local time.** "Today" and the day boundaries use your local time zone.

For the question of why a figure differs from what your provider shows, see the [FAQ](FAQ#why-is-my-cost-different-from-my-bill).
