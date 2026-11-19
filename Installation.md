# Installation

After this page you have `ccdeck` on your `PATH`, know how to check that it can read your Claude directory, and know how to upgrade or remove it.

## Requirements

- Claude Code installed and used at least once, so that its directory (`~/.claude`) holds sessions. ccdeck reads that directory; it does not create it.
- `claude` on your `PATH` if you want to resume, fork or start sessions from ccdeck. Without it the dashboard still works; those actions report that `claude` was not found.
- `tmux` is optional. It is needed only for the `tmux-window` and `tmux-split` resume modes and for focusing a running session. See [Resume, fork, new and focus](Resume-fork-new-and-focus).
- Go 1.27.4 or newer, only if you install with `go install` or build from source (this is the `go` line in `go.mod`).

Linux is the primary target, WSL2 included. Release archives are also built for macOS, and the test suite runs on macOS in CI, but the dashboard has not been used interactively on a Mac; on macOS there is no `/proc`, so a stale registry file can show a dead session as running and Focus is unavailable. There are no Windows builds.

## Install

### With `go install`

```sh
go install github.com/DanielTso/ccdeck@latest
```

This puts `ccdeck` in `$GOBIN`, which defaults to `~/go/bin`. Make sure that directory is on your `PATH`. A binary installed this way reports the module version it was built from (for example `ccdeck v0.1.1`).

### From a release archive

Each tagged release on the [Releases page](https://github.com/DanielTso/ccdeck/releases) publishes `tar.gz` archives for Linux and macOS, each for amd64 and arm64, named `ccdeck_<version>_<os>_<arch>.tar.gz` (for example `ccdeck_0.1.1_linux_amd64.tar.gz`), plus a `checksums.txt`. An archive holds the `ccdeck` binary, `LICENSE`, `README.md` and `CHANGELOG.md`.

```sh
# pick the archive for your system from the Releases page, then:
sha256sum --check --ignore-missing checksums.txt
tar -xzf ccdeck_<version>_linux_amd64.tar.gz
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

`ccdeck version` prints the version and commit, for example `ccdeck v0.1.1 (e4cb885)`. `ccdeck -v` and `ccdeck --version` print the same.

`ccdeck doctor` reports what ccdeck finds in your Claude directory: how many project directories and transcripts, how many sessions are live, how many lines it could not parse, whether `tmux` and `claude` were found, and which config file it would read. If `projects` shows `0 directories`, ccdeck is probably looking in the wrong place; [Troubleshooting](Troubleshooting) explains each line. `ccdeck doctor` also prints an example config file.

To try the dashboard without touching your own data, run `ccdeck --demo`.

## Shell completion

ccdeck can generate completion scripts for bash, zsh, fish and PowerShell. For bash:

```sh
source <(ccdeck completion bash)
```

`ccdeck completion <shell> --help` shows how to load it permanently. See [Command line](Command-line).

## Upgrade

Run the same install again: `go install github.com/DanielTso/ccdeck@latest`, or unpack a newer archive over the old binary, or `git pull` and `make install`. Your config file is never rewritten.

The cache that ccdeck keeps may change format between versions. When it does, the first start after the upgrade reads every transcript again and later starts are fast again; nothing needs to be done by hand. [CHANGELOG.md](https://github.com/DanielTso/ccdeck/blob/main/CHANGELOG.md) says when this happens.

## Uninstall

1. Remove the binary: `rm "$(command -v ccdeck)"`.
2. Remove the cache of derived numbers: `rm -r ~/.cache/ccdeck`.
3. If you turned on the [status-line meter](Status-line-meter), remove the `statusLine` setting from Claude Code's `settings.json` (or the `ccdeck statusline` part of it, keeping any command you wrapped), then remove its state: `rm -r ~/.local/state/ccdeck`.
4. If you wrote one, remove the config file: `rm -r ~/.config/ccdeck`.

The paths above are the defaults. ccdeck uses `$XDG_CACHE_HOME`, `$XDG_STATE_HOME` and `$XDG_CONFIG_HOME` instead of `~/.cache`, `~/.local/state` and `~/.config` when they are set to an absolute path. `ccdeck doctor` prints the cache, state and config paths it is using. ccdeck never wrote anything under `~/.claude`, so there is nothing to clean up there.
