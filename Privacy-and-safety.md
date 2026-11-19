# Privacy and safety

After this page you know what ccdeck reads, what it writes and where, which files it never opens, and what is in the two small directories it keeps.

## The short version

- ccdeck is read-only under the Claude directory. It never creates, modifies or deletes anything there.
- It makes no network connections, sends no telemetry and fetches no prices.
- The only programs it starts are `claude` and `tmux`, when you ask for a resume, fork, new session or focus, and, for the status-line helper, the command you give `--wrap`.
- It never sends prompts and never approves permission requests.

## What it reads

Under the Claude directory (`~/.claude`, or `--claude-dir`, or `$CLAUDE_CONFIG_DIR`):

| Path | Used for |
| --- | --- |
| `projects/<slug>/<session id>.jsonl` | Session transcripts: usage, title, branch, conversation |
| `projects/<slug>/<session id>/subagents/` | Subagent transcripts and their small metadata files |
| `sessions/<pid>.json` | The registry of running sessions: status and what a session waits for |
| `history.jsonl` | Prompt search |
| `cache/model-catalog/*.json` | Context-window sizes |

It also reads Claude Code's global config file (`~/.claude.json`, or `.claude.json` inside a Claude directory you name), and uses only the price cache in it (`additionalModelCostsCache`).

Conversation text is read from the transcripts when a view needs it and kept in memory only while ccdeck runs. `--demo` reads nothing from the Claude directory.

## What it never reads

- `sessions/*.key` files, which hold a peer secret, are never opened.
- The sockets Claude Code keeps are never touched.
- Transcript line types that carry prompt plumbing and account details (`attachment`, `api-request`, `api-request-blob`, `api-request-shape`, `session-owner`) are skipped while parsing: nothing from them is kept, not even a timestamp.

## What it writes

Nothing under the Claude directory. It writes two small things of its own, both created with owner-only permissions:

### The index cache

`$XDG_CACHE_HOME/ccdeck/` (default `~/.cache/ccdeck/`), one `index-<hash>.json` per Claude directory, mode `0600` in a `0700` directory. It makes later start-ups fast.

For each transcript it holds file size and modification time, how far ccdeck has read, line counts, the project directory path, git branch, model ids, message ids, timestamps, token counts per model, and byte offsets. It holds no conversation text, titles or prompts. Delete it whenever you like; the next start reads the transcripts again.

### The meter state

Only if you enable the [status-line meter](Status-line-meter). `ccdeck statusline` writes `$XDG_STATE_HOME/ccdeck/meter/<session id>.json` (default `~/.local/state/ccdeck/meter/`), mode `0600` in a `0700` directory, one file per session, replaced whole on every refresh.

A file holds numbers only: the time, context percentage, window size and tokens, cost, lines added and removed, and the rate-limit windows. It holds no prompt, title, path, model name or session name. Reports of sessions that are no longer running are deleted after 30 days. Delete the directory to remove all of it.

The helper reads nothing but its standard input and never touches the Claude directory.

## What ccdeck prints

Some commands print conversation-derived text to your terminal:

- `ccdeck show <id>` prints recent conversation entries.
- `ccdeck list --json` includes each session's `title`, `lastPrompt` and project path.
- `ccdeck doctor` prints project paths and session ids in its Live sessions block.

Check that output before pasting it into an issue or a chat.

## Independence

ccdeck is an independent project, not affiliated with or endorsed by Anthropic. The Claude Code file formats it reads are undocumented and may change; see [Architecture](Architecture) and [Troubleshooting](Troubleshooting).

Related: [Cost and context](Cost-and-context), [FAQ](FAQ).
