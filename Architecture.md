# Architecture

After this page you can find your way around the code, know which packages may import which, know where ccdeck's data comes from and why that is fragile, and run the checks before sending a change.

This is a short overview. The full design, the on-disk formats and the hard rules are in [docs/ARCHITECTURE.md](https://github.com/DanielTso/ccdeck/blob/main/docs/ARCHITECTURE.md) in the repository.

## Packages

The module is `github.com/DanielTso/ccdeck` and the binary is `ccdeck`. The code is Go 1.27.4 or newer.

| Path | Role |
| --- | --- |
| `main.go` | Thin: calls `cmd.Execute` |
| `cmd/` | The command-line commands: the dashboard, `list`, `show` (`--json` / `--markdown`), `doctor`, `statusline`, `update`, `version`, and `completion` |
| `internal/core/` | The contract: `Session` (with `Source`, `Meter`, `Live.Resources`), `Entry`, `Store` and `Launcher`, the types every other package agrees on. Standard library only |
| `internal/procres/` | Shared read-only OS process-tree resource sampler (`sampler.go`, `sampler_linux.go`, `sampler_darwin.go`, `sampler_other.go`). Imports stdlib and `core` only |
| `internal/claude/` | Parsers and resource adapter (`resources.go`, delegating to `procres`) for everything under the Claude directory. No UI imports |
| `internal/agy/` | Independent read-only parser, watcher, context-window catalog (`models.go`), OS process detector (`proc_*.go`), resource adapter (`resources.go`, delegating to `procres`), and `core.Store` over `~/.gemini/antigravity-cli` |
| `internal/meter/` | The status-line meter: input decoding and state files. Imports `core` only |
| `internal/index/` | Claude Code `core.Store` (scanning, cache, file watching, live updates) plus `ReadyStore` and `MultiStore` (`multi.go`) |
| `internal/demo/` | A `core.Store` of invented, moving data, for `ccdeck --demo` and for tests |
| `internal/config/` | The config file: theme, layout, typography, status-line toggles, keys, resume mode/binaries, prices, and atomic `Save` (`save.go`). Imports nothing internal |
| `internal/launch/` | The implementation of `core.Launcher`: suspend-and-exec, tmux, native terminal tab spawners (`tab`), and Linux/macOS parent-PID focus (`proc_linux.go`, `proc_darwin.go`, `proc_other.go`) |
| `internal/tui/` | The Bubble Tea v2 application (`app.go`, `doc_tab.go`, `markdown.go`, `typography.go`, `statusline_bar.go`, `settings_overlay.go`, …) |
| `arch_test.go` | Automated package-boundary test run by `go test ./...`; rejects forbidden internal/external imports and unregistered `internal/` packages |

### Dependency direction

```text
core <- procres
core, procres <- claude <- index
core, procres <- agy
core <- meter  <- index
core <- demo
core <- launch
core <- tui
config imports nothing internal
cmd wires them together (imports meter to write reports, and combines index + agy via index.NewMulti)
```

`claude` and `agy` never import each other, and `tui` must not import `claude`, `agy`, `index`, `procres`, `config`, `launch` or `meter`. `tui` receives a `core.Store`, a `core.Launcher` and a plain `tui.Options` value from `cmd`. These boundaries are enforced automatically by `arch_test.go` during `go test ./...` and let the packages be built in parallel and tested with fakes.

`internal/core` is the shared contract; the design document treats it as frozen and says changes to it should be deliberate and rare.

## Data sources

ccdeck reads files kept by Claude Code (`~/.claude`, `--claude-dir`, or `$CLAUDE_CONFIG_DIR`) and Antigravity CLI (`~/.gemini/antigravity-cli`, `--agy-dir`, or `$ANTIGRAVITY_CLI_DIR`), merging sessions from both through `index.MultiStore` when both directories exist.

### Claude Code

Paths are relative to the Claude directory unless noted:

| Source | Gives |
| --- | --- |
| `projects/<slug>/<session id>.jsonl` | Transcripts: usage per response, title, branch, conversation, the cost Claude Code recorded when a session ended |
| `projects/<slug>/<session id>/subagents/agent-<id>.jsonl` and `.meta.json` | Subagent usage and descriptions |
| `sessions/<pid>.json` | Which sessions are running, their status and what they wait for |
| `history.jsonl` | Prompt search |
| `cache/model-catalog/*.json` | Context-window sizes per model |
| `~/.claude.json` (price cache key only) | Model prices, including fast-mode and long-prompt rates |
| `$XDG_STATE_HOME/ccdeck/meter/` (ccdeck's own) | Status-line meter reports |

### Antigravity CLI (`agy`)

Paths are relative to the Antigravity CLI directory unless noted:

| Source | Gives |
| --- | --- |
| `brain/<id>/.system_generated/logs/transcript.jsonl` | Conversation steps (`USER_INPUT`, `PLANNER_RESPONSE`, `GENERIC`): prompts, models, token usage, context tokens, tool calls/results, burn-rate samples, and 15-minute daily buckets |
| `brain/<id>/.system_generated/subagents/*.json` | Subagent metadata (`conversationId`, `workspaceUris`, descriptor/state), folded into parent sessions and used to derive `ProjectDir` |
| `internal/agy/models.go` (built-in catalog) | Context-window sizes matched by model prefix (1,048,576 for Gemini models; 200,000 for Claude models) |
| `/proc` (Linux) and `ps` (macOS) | Live non-zombie `agy` process detection (`proc_linux.go`, `proc_darwin.go`) and shared OS process-tree CPU/RSS sampling (`internal/procres/`) |

These on-disk formats are observed, not documented, and may change with any Claude Code or Antigravity CLI release; the Claude layout was observed with Claude Code 2.1.328. The code therefore decodes tolerantly: unknown line types and unknown fields are ignored, a malformed line is skipped and counted (`ccdeck doctor` shows the count for both directories), and nothing panics on surprising input. When a format does change, numbers go missing or turn into dashes rather than the program failing. See [Troubleshooting](Troubleshooting).

## Hard rules

These come from the design document and are worth knowing before a change:

- **Read-only under both agent directories (`~/.claude` and `~/.gemini/antigravity-cli`).** Never create, modify or delete anything there.
- **Regular-file and bounded-read discipline.** Check regular-file status (`os.Lstat` and post-open `f.Stat` / `os.SameFile`) before opening untrusted paths to prevent FIFO open hangs and symlink escapes, and bound file and line reads.
- **Direct-argv launching with zero shell interpolation.** Commands in `internal/launch` (for `claude`, `agy`, tmux 3.0+, and native terminal tab launchers) use direct argument vectors (`exec.Command`), never `sh -c`.
- **Never open `sessions/*.key`**, never touch `/run/user/*/cc-socks`, and never surface the transcript line types that carry prompt plumbing (`attachment`, `api-request`, `api-request-blob`, `api-request-shape`, `session-owner`).
- **No background network calls.** `ccdeck`, `list`, `show`, `doctor`, and `statusline` make zero network requests, send no telemetry, and fetch no prices. Only the explicit `ccdeck update` subcommand contacts GitHub Releases over HTTPS (with HTTPS-only redirects and SHA-256 verification against `checksums.txt`).
- **Strictly scoped writes.** The index cache holds derived numbers only (`0600` in `0700` `$XDG_CACHE_HOME/ccdeck`); the status-line meter writes numbers only (`0600` in `0700` `$XDG_STATE_HOME/ccdeck/meter`); and config writes happen only when you explicitly press `s` in the `,` Settings overlay (`config.Save` to `$XDG_CONFIG_HOME/ccdeck/config.toml`, mode `0600`, atomic temp-file rename).
- **No hardcoded prices.** Model prices come from `[prices]` in `config.toml` or Claude Code's price cache.

See [Privacy and safety](Privacy-and-safety) for what this means for users.

## Running the checks

From a checkout:

```sh
make check        # fmt, vet, lint (golangci-lint), test
make build        # ./bin/ccdeck
make help         # all targets
```

| Target | Does |
| --- | --- |
| `build` | Build the binary into `./bin` |
| `install` | Install into `$GOBIN` / `$GOPATH/bin` |
| `test` | Run `go test -count=1 -race -cover ./...` (including `arch_test.go`) |
| `test-short` | Fast tests only |
| `fmt`, `vet`, `lint` | `gofmt -s -w .`, `go vet ./...`, `golangci-lint run ./...` |
| `check` | `fmt`, `vet`, `lint`, `test` |
| `snapshot` | Build release archives locally with GoReleaser; nothing is published |
| `clean` | Remove `bin` and `dist` |

The CI workflow runs `go vet ./...`, `go test -count=1 -race -cover ./...`, `go build ./...`, and `golangci-lint` on Ubuntu and macOS on every push to `main` and every pull request, plus cross-compiles for `GOOS=darwin` and `GOOS=freebsd`. Tests use only synthetic fixtures and never read your real `~/.claude` or `~/.gemini/antigravity-cli`.

To look at the running UI without a terminal of your own, start it in tmux and read the screen back, using `--demo` so that no real data is shown:

```sh
tmux new-session -d -s ccdeck-test -x 140 -y 40 'ccdeck --demo'
tmux send-keys -t ccdeck-test 2
tmux capture-pane -t ccdeck-test -p
tmux kill-session -t ccdeck-test
```

Tagged releases (`vX.Y.Z`) are built by GoReleaser from the release workflow. Changes are recorded in [CHANGELOG.md](https://github.com/DanielTso/ccdeck/blob/main/CHANGELOG.md).
