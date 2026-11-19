# Architecture

After this page you can find your way around the code, know which packages may import which, know where ccdeck's data comes from and why that is fragile, and run the checks before sending a change.

This is a short overview. The full design, the on-disk formats and the hard rules are in [docs/ARCHITECTURE.md](https://github.com/DanielTso/ccdeck/blob/main/docs/ARCHITECTURE.md) in the repository.

## Packages

The module is `github.com/DanielTso/ccdeck` and the binary is `ccdeck`. The code is Go 1.27.4 or newer.

| Path | Role |
| --- | --- |
| `main.go` | Thin: calls `cmd.Execute` |
| `cmd/` | The command-line commands: the dashboard, `list`, `show`, `doctor`, `statusline`, `version`. `completion` is the command-line library's own |
| `internal/core/` | The contract: `Session`, `Entry`, `Store` and `Launcher`, the types every other package agrees on. Standard library only |
| `internal/claude/` | Parsers for everything under the Claude directory. No UI imports |
| `internal/meter/` | The status-line meter: input decoding and state files. Imports `core` only |
| `internal/index/` | The implementation of `core.Store`: scanning, the cache, file watching, live updates |
| `internal/demo/` | A `core.Store` of invented, moving data, for `ccdeck --demo` and for tests |
| `internal/config/` | The config file: theme, layout, keys, resume mode, prices. Imports nothing internal |
| `internal/launch/` | The implementation of `core.Launcher`: suspend-and-exec, tmux, focus |
| `internal/tui/` | The Bubble Tea v2 application |

### Dependency direction

```text
core <- claude <- index
core <- meter  <- index
core <- demo
core <- launch
core <- tui
config imports nothing internal
cmd wires them together (and imports meter itself, to write reports)
```

`tui` must not import `claude`, `index`, `config` or `launch`. It receives a `core.Store`, a `core.Launcher` and a plain `tui.Options` value from `cmd`. That is what lets the packages be built separately and tested with fakes.

`internal/core` is the shared contract; the design document treats it as frozen and says changes to it should be deliberate and rare.

## Data sources

ccdeck derives everything from files Claude Code keeps. All paths are relative to the Claude directory unless noted.

| Source | Gives |
| --- | --- |
| `projects/<slug>/<session id>.jsonl` | Transcripts: usage per response, title, branch, conversation, the cost Claude Code recorded when a session ended |
| `projects/<slug>/<session id>/subagents/agent-<id>.jsonl` and `.meta.json` | Subagent usage and descriptions |
| `sessions/<pid>.json` | Which sessions are running, their status and what they wait for |
| `history.jsonl` | Prompt search |
| `cache/model-catalog/*.json` | Context-window sizes per model |
| `~/.claude.json` (price cache key only) | Model prices, including fast-mode and long-prompt rates |
| `$XDG_STATE_HOME/ccdeck/meter/` (ccdeck's own) | Status-line meter reports |

These formats are observed, not documented, and may change with any Claude Code release; the design document records the layout seen with Claude Code 2.1.328. The code therefore decodes tolerantly: unknown line types and unknown fields are ignored, a malformed line is skipped and counted (`ccdeck doctor` shows the count), and nothing panics on surprising input. When a format does change, numbers go missing or turn into dashes rather than the program failing. See [Troubleshooting](Troubleshooting).

## Hard rules

These come from the design document and are worth knowing before a change:

- Read-only under the Claude directory.
- Never open `sessions/*.key`, and never surface the transcript line types that carry prompt plumbing.
- No network.
- The cache holds derived numbers only, never conversation text.
- No hardcoded prices.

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
| `test` | All tests with the race detector and coverage |
| `test-short` | Fast tests only |
| `fmt`, `vet`, `lint` | `gofmt -s -w .`, `go vet ./...`, `golangci-lint run ./...` |
| `check` | `fmt`, `vet`, `lint`, `test` |
| `snapshot` | Build release archives locally with GoReleaser; nothing is published |
| `clean` | Remove `bin` and `dist` |

The CI workflow runs `go vet ./...`, `go test -race -cover ./...` and golangci-lint on every push to `main` and every pull request. Tests use only synthetic fixtures and never read your real `~/.claude`.

To look at the running UI without a terminal of your own, start it in tmux and read the screen back, using `--demo` so that no real data is shown:

```sh
tmux new-session -d -s ccdeck-test -x 120 -y 34 'ccdeck --demo'
tmux send-keys -t ccdeck-test 2
tmux capture-pane -t ccdeck-test -p
tmux kill-session -t ccdeck-test
```

Tagged releases (`vX.Y.Z`) are built by GoReleaser from the release workflow. Changes are recorded in [CHANGELOG.md](https://github.com/DanielTso/ccdeck/blob/main/CHANGELOG.md).
