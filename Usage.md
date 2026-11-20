# Usage

## Synopsis

```
fpm-monitor [OPTIONS]
```

Without `--tui`, fpm-monitor prints one table and exits. With `--tui`, it opens
the interactive dashboard described in [TUI dashboard](TUI).

## Options

| Option | Description |
| --- | --- |
| `-c`, `--config <PATH>` | `php-fpm.conf` file or pools directory to analyze |
| `-v`, `--verbose` | Show each worker detail (pid, state, RSS) |
| `--color` | Force color output |
| `--no-color` | Disable color output |
| `-t`, `--tui` | Interactive dashboard (Monitoring, Graphs, Logs, Configurations) |
| `--interval <SEC>` | TUI refresh interval in seconds (default `1`, minimum `1`) |
| `--lang <LANG>` | Interface language (see [Localization](Localization)) |
| `--mock` | Show demo data, no PHP-FPM or `/proc` access |
| `-h`, `--help` | Show help |

`--config=value` and `--lang=value` are also accepted.

## Examples

```sh
# One-shot table for every detected pool
fpm-monitor

# Explicit configuration file
fpm-monitor -c /etc/php-fpm.d/www.conf

# Explicit pools directory (reads every .conf file inside)
fpm-monitor -c /etc/php-fpm.d

# Per-worker detail
fpm-monitor -v

# Interactive dashboard, refreshed every 2 seconds
fpm-monitor -t --interval 2

# French UI
fpm-monitor --lang fr -t

# Demo mode (macOS, Windows, CI, screenshots)
fpm-monitor --mock -t
```

## Output

The table has one row per pool:

| Column | Meaning |
| --- | --- |
| `POOL` | Pool name, as declared by PHP-FPM (`[www]`) |
| `TYPE` | `static`, `dynamic`, `ondemand`, or `?` when no configuration was found |
| `WORKERS` | Number of worker processes |
| `RUNNING` / `IDLE` | Workers in state `R` / `S` |
| `BACKLOG` | Pending connections on the listen socket (`current/max`) |
| `MAX_CHILD` | `pm.max_children` |
| `MAX_REQ` | `pm.max_requests` |
| `MEM` | Sum of the workers' RSS |

A summary line below the table gives pool, worker, state, backlog and memory
totals, followed by the master PIDs and the color legend.

With `-v`, each worker is printed under its pool with pid, state and RSS.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success (including `--help`) |
| `1` | Process scan failed — on Windows, or when `/proc`/`ps` is unavailable |
| `2` | Invalid option or unknown `--lang` value |

## Environment and permissions

fpm-monitor reads `/proc/<pid>` (Linux) or runs `ps` (macOS/BSD). Running as
`root` sees every pool; as a regular user it sees the processes it is allowed to
inspect. Colors are detected from the terminal and disabled when the output is
piped, unless `--color` is given.

## Next steps

- [TUI dashboard](TUI) — keys and tabs
- [Configuration](Configuration) — discovery rules and parsed directives
- [Localization](Localization) — the 22 interface languages
