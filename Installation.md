# Installation

After this page you have `ccdeck` on your `PATH`, know how to check that it can read your Claude Code and Antigravity CLI directories, and know how to upgrade or remove it.

## Requirements

- Claude Code (`~/.claude`) and/or Antigravity CLI (`~/.gemini/antigravity-cli`) installed and used at least once. Either default directory may be missing as long as at least one exists; ccdeck reads them and never creates or writes to them.
- `claude` and/or `agy` on your `PATH` if you want to resume, fork (`claude` only) or start sessions from ccdeck. Without them the dashboard still works; those actions report that the binary was not found.
- `tmux` or a supported native terminal tab launcher (`Windows Terminal`/WSL via `wt.exe` + `wsl.exe`, `WezTerm`, `Kitty`, `gnome-terminal`, `konsole`, `xfce4-terminal`) is optional. It is needed only for the `tab`, `tmux-window`, and `tmux-split` resume modes (`tmux` is also used to focus a running session). See [Resume, fork, new and focus](Resume-fork-new-and-focus).
- Go 1.27.4 or newer, only if you install with `go install` or build from source (this is the `go` line in `go.mod`).

Linux is the primary target, WSL2 included. Release archives are also built for macOS (amd64 and arm64), and the test suite runs on macOS in CI, though interactive testing has focused on Linux/WSL2. On macOS there is no `/proc`: ccdeck uses direct-argv `ps` for live `agy` session detection, OS process-tree CPU/RSS resource sampling, and tmux `Focus` parent-PID lookup, while Claude Code `sessions/<pid>.json` registry liveness checks still lack `/proc` and only verify that the registered PID exists (so a stale registry file can show a dead Claude session as running). There are no Windows builds, though running under WSL2 in Windows Terminal supports native tab launching via `wt.exe` + `wsl.exe`.

## Install

### Quick install (`install.sh`)

On Linux and macOS, download the matching release tarball over HTTPS (`--proto '=https' --proto-redir '=https' --tlsv1.2`), verify its SHA-256 checksum against `checksums.txt`, and install to `~/.local/bin/ccdeck` (or `$CCDECK_INSTALL_DIR/ccdeck`):

```sh
curl -fsSL https://raw.githubusercontent.com/DanielTso/ccdeck/main/install.sh | sh
```

Set `CCDECK_VERSION=v0.4.1` to install a specific release tag, or `CCDECK_INSTALL_DIR=/some/dir` to override the target directory. Make sure `~/.local/bin` (or `$CCDECK_INSTALL_DIR`) is on your `PATH`.

### With `go install`

```sh
go install github.com/DanielTso/ccdeck@latest
```

This puts `ccdeck` in `$GOBIN`, which defaults to `~/go/bin`. Make sure that directory is on your `PATH`. A binary installed this way reports the module version it was built from (for example `ccdeck v0.4.1`).

### From a release archive

Each tagged release on the [Releases page](https://github.com/DanielTso/ccdeck/releases) publishes `tar.gz` archives for Linux and macOS, each for amd64 and arm64, named `ccdeck_<version>_<os>_<arch>.tar.gz` (for example `ccdeck_0.4.1_linux_amd64.tar.gz`), plus a `checksums.txt`. An archive holds the `ccdeck` binary, `LICENSE`, `README.md` and `CHANGELOG.md`.

```sh
# pick the archive for your system from the Releases page, then:
sha256sum --check --ignore-missing checksums.txt
tar -xzf ccdeck_0.4.1_linux_amd64.tar.gz
install -m 755 ccdeck ~/.local/bin/ccdeck
```

On macOS use `shasum -a 256 --check` in place of `sha256sum`.

### From source

```sh
git clone https://github.com/DanielTso/ccdeck.git
cd ccdeck
make install     # installs into $GOBIN, embedding the version and commit
```

`make build` writes `./bin/ccdeck` instead of installing. `make help` lists every target.

## Check the install

```sh
ccdeck version
ccdeck doctor
```

`ccdeck version` prints the version and commit, for example `ccdeck v0.4.1 (e4cb885)`. `ccdeck -v` and `ccdeck --version` print the same.

`ccdeck doctor` reports what ccdeck finds in both your Claude directory and Antigravity CLI directory: how many project directories, `brain/` transcripts, and sessions are found, how many sessions are live, how many malformed lines were skipped, whether `tmux`, `claude`, and `agy` were found, the detected `tab launcher`, and which config file it would read. If counts look unexpectedly empty, [Troubleshooting](Troubleshooting) explains each line. `ccdeck doctor` also prints an example config file.

To try the dashboard without touching your own data, run `ccdeck --demo`.

## Shell completion

ccdeck can generate completion scripts for bash, zsh, fish and PowerShell. For bash:

```sh
source <(ccdeck completion bash)
```

`ccdeck completion <shell> --help` shows how to load it permanently. See [Command line](Command-line).

## Upgrade

Once installed, update in place from GitHub Releases over HTTPS with SHA-256 verification:

```sh
ccdeck update --check            # check whether a newer release exists
ccdeck update                    # download, verify SHA-256, and replace ccdeck
ccdeck update --version v0.4.1   # install a specific release tag
```

`ccdeck update` enforces HTTPS-only requests and redirects, verifies the archive's SHA-256 against `checksums.txt`, and replaces the binary atomically. Without `--version`, it also guards against downgrades when you are running a newer SemVer release or a `git describe` ahead-of-tag dev build.

You can also re-run `install.sh`, `go install github.com/DanielTso/ccdeck@latest`, unpack a newer archive over the old binary, or `git pull` and `make install`. Your config file is never rewritten by an upgrade.

The cache that ccdeck keeps may change format between versions. When it does, the first start after the upgrade reads every transcript again and later starts are fast again; nothing needs to be done by hand. [CHANGELOG.md](https://github.com/DanielTso/ccdeck/blob/main/CHANGELOG.md) says when this happens.

## Uninstall

1. Remove the binary: `rm "$(command -v ccdeck)"`.
2. Remove the cache of derived numbers: `rm -r ~/.cache/ccdeck`.
3. If you turned on the [status-line meter](Status-line-meter), remove the `statusLine` setting from Claude Code's `settings.json` (or the `ccdeck statusline` part of it, keeping any command you wrapped), then remove its state: `rm -r ~/.local/state/ccdeck`.
4. If you saved preferences in Settings or wrote a config file, remove it: `rm -r ~/.config/ccdeck`.

The paths above are the defaults. ccdeck uses `$XDG_CACHE_HOME`, `$XDG_STATE_HOME` and `$XDG_CONFIG_HOME` instead of `~/.cache`, `~/.local/state` and `~/.config` when they are set to an absolute path. `ccdeck doctor` prints the cache, state and config paths it is using. ccdeck never wrote anything under `~/.claude` or `~/.gemini/antigravity-cli`, so there is nothing to clean up there.
