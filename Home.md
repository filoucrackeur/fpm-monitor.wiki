<p align="center">
  <img src="https://raw.githubusercontent.com/filoucrackeur/fpm-monitor/main/docs/logo.png" alt="fpm-monitor" width="760">
</p>

# fpm-monitor wiki

**fpm-monitor** is a PHP-FPM pool monitor written in Rust (a port of
`fpm-monitor.c`), with an interactive terminal dashboard inspired by
[Ember](https://github.com/alexandre-daubois/ember). It ships as a single,
dependency-free binary and runs on **Linux, macOS and Windows** across **18
target architectures**.

<p align="center">
  <img src="https://raw.githubusercontent.com/filoucrackeur/fpm-monitor/main/docs/screenshot.en.animated.svg" alt="fpm-monitor TUI dashboard" width="760">
</p>

## What it does

- **CLI table**: pool, type, workers, running, idle, backlog, `max_children`,
  `max_requests`, memory — plus per-worker details (`-v`: pid, state, RSS).
- **TUI dashboard** (`-t`) with four tabs: Monitoring, Graphs, Logs and
  Configurations.
- **No network calls and no status page**: data comes from `/proc` on Linux
  (processes, RSS, state, TCP accept queue) and from `ps`/`netstat` on macOS and
  BSD. `pm.status_path` is not required.
- **Automatic discovery** of `php-fpm.conf`, pool directories and `include`
  directives.
- **22 interface languages** via `--lang`, and the same 22 languages for the
  documentation.
- **No runtime dependency**: static musl binaries, `.deb`/`.rpm` packages, a
  Homebrew tap and a multi-architecture Docker image.

## Quick start

```sh
# Homebrew (macOS)
brew tap filoucrackeur/fpm-monitor
brew install fpm-monitor

# Debian / Ubuntu
sudo apt install ./fpm-monitor-<version>-1.amd64.deb

# or run the static binary directly
./fpm-monitor --help
```

Then:

```sh
fpm-monitor                 # one-shot table
fpm-monitor -v              # one line per worker
fpm-monitor -t              # interactive dashboard
fpm-monitor --mock          # demo data, no PHP-FPM required
```

## Documentation

| Page | Content |
| --- | --- |
| [Installation](Installation) | Binaries, archives, packages, Homebrew, Docker, source builds |
| [Usage](Usage) | Options, examples, exit codes, language selection |
| [TUI dashboard](TUI) | Tabs, sub-tabs, keys, colors, refresh |
| [Configuration](Configuration) | File discovery, parsed directives, permissions, logs |
| [Localization](Localization) | The 22 languages and how to add another one |
| [Architecture](Architecture) | Modules, data flow, platform backends |
| [Development](Development) | Build, test, lint, coverage, project layout |
| [Release process](Release-process) | Tagging, artifacts, Docker, Homebrew tap |
| [Troubleshooting](Troubleshooting) | Common errors and how to fix them |

## Project links

- Repository: <https://github.com/filoucrackeur/fpm-monitor>
- Releases: <https://github.com/filoucrackeur/fpm-monitor/releases>
- Issues: <https://github.com/filoucrackeur/fpm-monitor/issues>
- README (22 languages): <https://github.com/filoucrackeur/fpm-monitor#readme>

## License

MIT — see [LICENSE](https://github.com/filoucrackeur/fpm-monitor/blob/main/LICENSE).
