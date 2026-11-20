# Architecture

fpm-monitor is a small, dependency-free Rust program (standard library only).
The layout is intentionally flat: one module per concern.

## Modules

| File | Responsibility |
| --- | --- |
| `src/main.rs` | Argument parsing, `--lang` pre-scan, mode selection (CLI, TUI, mock) |
| `src/config.rs` | Configuration discovery, `include` expansion, directive parsing |
| `src/proc.rs` | Process scanning (`/proc` on Linux, `ps` on macOS/BSD) and accept-queue lookup |
| `src/data.rs` | Merges the scan and the configuration into renderable rows |
| `src/logs.rs` | Tails PHP, slow and access logs for the Logs tab |
| `src/render.rs` | One-shot CLI table, summary and legend |
| `src/tui.rs` | Interactive dashboard, tabs, charts, alternate screen, key handling |
| `src/term.rs` | Color/ANSI handling and style detection |
| `src/i18n.rs` | `Labels`/`Usage` registry, language resolution, 22 locales |

## Data flow

```
argv ──► main
          ├─ i18n::set(--lang)          (before any output)
          ├─ config::discover(path?)    follow include, collect *.conf
          ├─ config::load(files)        Config { pools, globals }
          ├─ proc::scan()               ScanResult { pools, masters }
          ├─ data::build_rows(scan,cfg) Vec<Row>
          └─ render::render(rows)   or  tui::run(closure, cfg, interval)
                                         └─ logs::collect(...) for the Logs tab
```

- `config::discover` never invents a path: it reads the documented defaults,
  the `include` graph and, when `--config` is given, exactly that file or
  directory. A visited set prevents include loops.
- `proc::scan` lists every process whose command starts with `php-fpm:`. A
  process containing `master process` is recorded as a master and excluded from
  worker counts. The pool name is extracted from `php-fpm: pool <name>`.
- `data::build_rows` unions the detected pools with the configured ones, so a
  pool with no live worker still appears (`WORKERS = 0`).
- Backlog comes from the listen socket: `/proc/net/tcp{,6}` on Linux, `netstat
  -an -p tcp` on BSD/macOS. Unix sockets expose only the configured maximum.
- The TUI collects data in a background thread at `--interval`, so a slow scan
  never blocks rendering.

## Platform backends

| Platform | Process data | Socket queue |
| --- | --- | --- |
| Linux | `/proc/<pid>/cmdline`, `/stat`, `/status` | `/proc/net/tcp`, `/proc/net/tcp6` |
| macOS, FreeBSD, OpenBSD, NetBSD, DragonFly | `ps -axo pid=,state=,rss=,command=` | `netstat -an -p tcp` (Recv-Q) |
| Windows | unsupported (`--mock` only) | — |

Worker states are normalized to the `/proc` convention: `R` = running,
`S` = sleeping/idle. On BSD, multi-character `ps` states (`Ss`, `R+`) are
reduced to their first character.

## Localization

`i18n::LANG` is a `OnceLock<Lang>` set once from `--lang`. `l()` returns the
`Labels` table for the current language, and `usage()` returns the localized
`--help` text. The 8 original locales live in `src/i18n.rs`; the 14 newer ones
live in `src/i18n/<code>.rs` and are exposed as `LABELS` / `USAGE` constants.

## Mock mode

`--mock` bypasses the OS entirely: `data::mock_scan`, `data::mock_rows` and
`logs::mock` produce deterministic pools, workers and log lines. This is what
makes the interface testable on any platform and usable for screenshots and
demos.

## Testing strategy

| Layer | Where | What |
| --- | --- | --- |
| Parsing | `config.rs`, `proc.rs`, `logs.rs` unit tests | INI parsing, `include`, `ps`/`netstat` lines, tail reading |
| Rendering | `tui.rs`, `render.rs` tests | Frames, tabs, charts, narrow terminals |
| End-to-end | `tests/cli.rs` | `--help`, `--mock`, localization of every locale, exit codes |
| Coverage | CI | `cargo llvm-cov`, threshold **75 %** lines |

## Design constraints

- **No third-party crate** in the binary: fast builds, no supply-chain surface,
  static musl binaries on every Linux target.
- **No network**: no HTTP client, no status page, no daemon.
- **No daemonization**: one process, one job; the TUI is the only long-running
  mode.

## Next steps

- [Development](Development) — build and test locally
- [Localization](Localization) — adding a language end to end
- [Release process](Release-process) — how the 18 targets are produced
