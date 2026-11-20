# TUI dashboard

```sh
fpm-monitor -t
fpm-monitor -t --interval 2
fpm-monitor -t --lang de
fpm-monitor --mock -t
```

The dashboard fills the terminal, adapts to resizes, and keeps rendering even
when a data collection is slow: collection happens in a background thread at the
configured interval (`--interval`, default 1 s).

## Tabs

| Key | Tab | Content |
| --- | --- | --- |
| `1` | **Monitoring** | Pools table (type, workers, running, idle, backlog, `max_children`, `max_requests`, memory), totals, master PIDs, legend |
| `2` | **Graphs** | One large chart per pool, Ember style |
| `3` | **Logs** | PHP log, slow queries and access log per pool |
| `4` | **Configurations** | Directives read from the configuration files |

`Tab` cycles through the four tabs.

## Sub-tabs

Tabs 2 to 4 use one sub-tab per pool, plus a `global` sub-tab for
Configurations. Move with `←` and `→`.

### Graphs

Each pool has four sub-charts:

| Sub-chart | Series |
| --- | --- |
| `running` | Running workers over time |
| `workers` | Total workers over time |
| `idle` | Idle workers over time |
| `backlog` | Pending connections (always shown, even when empty) |

Dashed threshold lines come from the pool configuration: `max_children` (grey),
`max_requests` (red), and on the `idle` chart `min_spare` (pink) and `max_spare`
(purple).

### Logs

Sub-tabs show the last lines of:

- **PHP log** — `error_log` (global) or a pool override via
  `php_admin_value[error_log]`
- **Slow queries** — the pool's `slowlog` / `request_slowlog_timeout`
- **Access** — the pool's `access.log`, with HTTP status codes colorized

If a file is missing or unreadable, the sub-tab shows `(no entries)`.

### Configurations

Shows the directives actually parsed from the files: the `global` sub-tab plus
one per pool. A directive that could not be read is reported as
`(no directives read)`.

## Keys

| Key | Action |
| --- | --- |
| `q`, `Q`, `Ctrl-C` | Quit |
| `Tab` | Next tab |
| `1` – `4` | Jump to a tab |
| `←` / `→` | Previous / next sub-tab (tabs 2–4) |
| `↑` / `↓` | Scroll the pools table (Monitoring tab) |

## Colors

| Color | Meaning |
| --- | --- |
| Red | Saturation or backlog |
| Green | Healthy or idle |
| White | Neutral, or `ondemand` |
| Blue | Active, or `static` |

The legend is repeated at the bottom of the Monitoring tab, in the selected
interface language.

## Behavior notes

- The dashboard reads `/proc` on Linux and `ps`/`netstat` on macOS and BSD; no
  FPM status endpoint is involved.
- Backlog is read from the TCP accept queue of the listen socket. Unix sockets
  only show the configured maximum (`listen.backlog`).
- On Windows, live scanning is unsupported: use `--mock -t` to explore the
  interface.

## Next steps

- [Usage](Usage) — all options
- [Configuration](Configuration) — what feeds the tabs
- [Troubleshooting](Troubleshooting) — empty or garbled dashboard
