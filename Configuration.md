# Configuration

fpm-monitor never invents pool data: process metrics come from the OS, and
everything else (type, limits, log paths) comes from the PHP-FPM configuration
files it discovers.

## File discovery

Order, when `--config` is **not** given:

1. `include` directives are followed recursively from the usual main files:
   - `/etc/php-fpm.conf`
   - `/usr/local/etc/php-fpm.conf`
   - `/usr/local/var/etc/php-fpm.conf`
2. Whole directories are read:
   - `/etc/php-fpm.d`
   - `/usr/local/etc/php-fpm.d`
   - `/etc/php-fpm`
3. Versioned layouts are inspected:
   - `/usr/local/etc/php/*/php-fpm.conf` and `/usr/local/etc/php/*/pool.d`
   - `/opt/homebrew/etc/php/*/php-fpm.conf` and `/opt/homebrew/etc/php/*/pool.d`

With `--config <PATH>`:

- a **file** → this file plus its `include` graph;
- a **directory** → every `*.conf` file inside (non-recursive, sorted).

Files are de-duplicated, and include loops are stopped by a visited set. Globs
in `include` (`*.conf`, `pool.d/*.conf`) are expanded against the filesystem.

The top-level file is kept too, because it usually holds `[global]` directives
such as `error_log` and `pid`.

## Parsed directives

Global section:

| Directive | Used for |
| --- | --- |
| `error_log` | PHP log sub-tab (unless a pool overrides it) |
| `pid` | Master PID when the process scan has none |
| `include` | Recursive file discovery |

Per pool (`[www]`, `[api]`, …):

| Directive | Displayed as |
| --- | --- |
| `pm` | `TYPE` (`static`, `dynamic`, `ondemand`) |
| `pm.max_children` | `MAX_CHILD` and the grey threshold |
| `pm.start_servers` | Configuration tab |
| `pm.min_spare_servers` | `min_spare` threshold (idle chart) |
| `pm.max_spare_servers` | `max_spare` threshold (idle chart) |
| `pm.max_requests` | `MAX_REQ` and the red threshold |
| `listen` | Backlog lookup (TCP port vs Unix socket) |
| `listen.backlog` | Maximum backlog shown as `current/max` |
| `slowlog` | Slow queries sub-tab |
| `access.log` | Access sub-tab |
| `php_admin_value[error_log]` | Per-pool PHP log override |

Directives are read as plain `key = value` pairs; comments (`;`, `#`) and
section headers are ignored. The **last** value wins when a directive is
repeated across included files.

Anything not listed above is still shown in the **Configurations** tab: the
tool keeps every directive it read, including unknown ones.

## What is *not* used

- **No `pm.status_path`**: fpm-monitor does not query the FPM status page. It
  reads processes from `/proc` (Linux) or `ps` (macOS/BSD), and socket queues
  from `/proc/net/tcp{,6}` or `netstat`.
- **No network access** of any kind.

## Permissions

- Running as `root` (or the PHP-FPM user) gives complete visibility.
- As another user, `/proc/<pid>` entries owned by PHP-FPM may be unreadable:
  workers can be missing or show `?` for state and `-` for RSS.
- On macOS/BSD, `ps -axo pid=,state=,rss=,command=` must be allowed; `netstat`
  is used for the listen queue.

## Log files

For the **Logs** tab, fpm-monitor tails the last lines of:

- the global `error_log`, or the pool's `php_admin_value[error_log]`;
- the pool's `slowlog`;
- the pool's `access.log`.

Relative or missing paths simply produce an empty sub-tab. Files are read with
a tail algorithm, so very large logs are not loaded entirely.

## Example

```ini
; /etc/php-fpm.d/www.conf
[www]
pm = dynamic
pm.max_children = 25
pm.start_servers = 5
pm.min_spare_servers = 5
pm.max_spare_servers = 15
pm.max_requests = 500
listen = /run/php-fpm/www.sock
slowlog = /var/log/php-fpm/www-slow.log
php_admin_value[error_log] = /var/log/php-fpm/www-error.log
```

```sh
fpm-monitor -c /etc/php-fpm.d/www.conf -v
```

## Next steps

- [Usage](Usage) — command-line options
- [TUI dashboard](TUI) — what each tab shows
- [Troubleshooting](Troubleshooting) — missing pools or logs
