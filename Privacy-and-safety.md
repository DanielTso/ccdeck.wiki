# Privacy and safety

After this page you know what ccdeck reads, what it writes and where, which files it never opens, and how it isolates its subprocesses and file readers.

## The short version

- ccdeck is read-only under both the Claude directory (`~/.claude`) and the Antigravity CLI directory (`~/.gemini/antigravity-cli`). It never creates, modifies or deletes anything in either directory.
- Normal operation makes zero network calls, sends no telemetry and fetches no prices. Only the explicit `ccdeck update` subcommand contacts GitHub Releases over HTTPS (enforcing HTTPS-only redirects and SHA-256 verification against `checksums.txt`).
- Config writes happen only when you explicitly press `s` in the `,` Settings overlay (`config.Save` to `$XDG_CONFIG_HOME/ccdeck/config.toml`, mode `0600`).
- Local programs are started with direct argument vectors (`exec.Command`) and zero shell interpolation: `claude`, `agy`, `tmux`, or a detected native terminal tab launcher when you ask to resume, fork, start, or focus a session; read-only `ps` on macOS for live `agy` detection, tmux focus, and CPU/RSS sampling; and, for `ccdeck statusline --wrap`, the command you pass.
- It never sends prompts and never approves permission requests.

## What it reads

### Claude Code (`~/.claude`, `--claude-dir`, or `$CLAUDE_CONFIG_DIR`)

| Path | Used for |
| --- | --- |
| `projects/<slug>/<session id>.jsonl` | Session transcripts: usage, title, branch, conversation |
| `projects/<slug>/<session id>/subagents/` | Subagent transcripts and their small metadata files |
| `sessions/<pid>.json` | The registry of running sessions: status and what a session waits for |
| `history.jsonl` | Prompt search |
| `cache/model-catalog/*.json` | Context-window sizes |

It also reads Claude Code's global config file (`~/.claude.json`, or `.claude.json` inside a Claude directory you name), and uses only the price cache in it (`additionalModelCostsCache`).

### Antigravity CLI (`~/.gemini/antigravity-cli`, `--agy-dir`, or `$ANTIGRAVITY_CLI_DIR`)

| Path | Used for |
| --- | --- |
| `brain/<id>/.system_generated/logs/transcript.jsonl` | Conversation transcripts: prompts, models, token usage, context tokens, tool calls/results |
| `brain/<id>/.system_generated/subagents/*.json` | Subagent metadata, workspace URIs (`ProjectDir`), and parent-child folding |

### OS process inspection and Markdown files

- **Live process detection & resources:** reads `/proc` on Linux and runs read-only `ps` on macOS to verify session liveness, sample process-tree CPU/RSS usage, and locate tmux panes for `Focus`.
- **Markdown reader (`M` in Sessions):** opens `.md` files referenced in a session's conversation. Relative `.md` links are confined inside the session's `projectDir` across `..` traversal and intermediate directory symlinks, and files are capped at `2 MiB`.
- **Regular-file and bounded-read guards:** transcript, registry, history, catalog, price cache, meter, config, `/proc`, and Markdown readers perform pre-open `os.Lstat` and post-open `f.Stat` / `os.SameFile` regular-file checks (preventing FIFO open hangs and symlink escapes) and enforce strict byte/line caps. (`config.Load` allows regular symlinked dotfiles while rejecting FIFOs and special files.)

Conversation text is read from the transcripts when a view needs it and kept in memory only while ccdeck runs. `--demo` reads nothing from either agent directory.

## What it never reads

- `sessions/*.key` files, which hold a peer secret, are never opened.
- The sockets Claude Code keeps (such as `/run/user/*/cc-socks`) are never touched.
- Transcript line types that carry prompt plumbing and account details (`attachment`, `api-request`, `api-request-blob`, `api-request-shape`, `session-owner`) are skipped while parsing: nothing from them is kept, not even a timestamp.

## What it writes

Nothing under `~/.claude` or `~/.gemini/antigravity-cli`. Outside those directories, ccdeck writes only its own state, cache, and (on explicit save) config—all created with owner-only permissions (`0600` files in `0700` directories):

### The index cache

`$XDG_CACHE_HOME/ccdeck/` (default `~/.cache/ccdeck/`), one `index-<hash>.json` per Claude directory, mode `0600` in a `0700` directory. It makes later start-ups fast.

For each transcript it holds file size and modification time, how far ccdeck has read, line counts, the project directory path, git branch, model ids, message ids, timestamps, token counts per model, and byte offsets. It holds no conversation text, titles or prompts. Delete it whenever you like; the next start reads the transcripts again.

### The meter state

Only if you enable the [status-line meter](Status-line-meter). `ccdeck statusline` writes `$XDG_STATE_HOME/ccdeck/meter/<session id>.json` (default `~/.local/state/ccdeck/meter/`), mode `0600` in a `0700` directory, one file per session, replaced whole on every refresh.

A file holds numbers only: the time, context percentage, window size and tokens, cost, lines added and removed, and the rate-limit windows. It holds no prompt, title, path, model name or session name. A session id that is not a plain id (`letters`, `digits`, `-`, `_`) is ignored and never used as a filename. Reports of sessions that are no longer running are deleted after 30 days. Delete the directory to remove all of it.

The helper reads nothing but its standard input and never touches the Claude or Antigravity CLI directories.

### Saved settings

Only when you open the `,` Settings overlay and explicitly press `s`: `config.Save` validates your settings and writes `$XDG_CONFIG_HOME/ccdeck/config.toml` (default `~/.config/ccdeck/config.toml`) atomically via a temporary file rename with mode `0600` in a `0700` directory.

## What ccdeck prints

Some commands print conversation-derived text to your terminal:

- `ccdeck show <id>` (including `--markdown`) prints session summaries and recent conversation entries.
- `ccdeck list --json` includes each session's `title`, `lastPrompt` and project path.
- `ccdeck doctor` prints project paths and session ids in its Live sessions block.

Check that output before pasting it into an issue or a chat.

## Independence

ccdeck is an independent project, not affiliated with or endorsed by Anthropic. The Claude Code and Antigravity CLI file formats it reads are undocumented and may change; see [Architecture](Architecture) and [Troubleshooting](Troubleshooting).

Related: [Cost and context](Cost-and-context), [FAQ](FAQ).
