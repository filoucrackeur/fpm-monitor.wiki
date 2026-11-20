# Troubleshooting

## `unable to read /proc (Linux required)` — exit code 1

The scan failed. On Windows, process scanning is not supported at all; the same
message is printed on macOS/BSD when `ps` or `netstat` cannot be executed.

- **Windows**: use `--mock` (the UI works, live data does not).
- **macOS/BSD**: check that `ps -axo pid=,state=,rss=,command=` runs, and that
  `netstat` is available (it is part of the base system).
- **Linux container**: the container cannot see host processes without
  `--pid=host`.

## `No pool detected.`

The configuration was found but no `php-fpm:` process matched, or no
configuration was discovered.

1. Check that PHP-FPM is running: `ps aux | grep php-fpm`.
2. Point fpm-monitor at the right file or directory:

   ```sh
   fpm-monitor -c /etc/php-fpm.d/www.conf
   fpm-monitor -c /etc/php-fpm.d
   ```

3. Check permissions: another user's `/proc/<pid>` entries may be restricted.
4. In a container, PHP-FPM must run in the same PID namespace.

Pools that exist only in configuration are still listed, with `WORKERS = 0`;
that is expected and not an error.

## `TYPE` shows `?`

No configuration file matched that pool. The workers were detected but their
`pm`, limits and log paths are unknown. Fix the discovery path with `--config`,
or check that the pool file is included by `php-fpm.conf`.

## `BACKLOG` shows `-`

- The pool listens on a **Unix socket** (`listen = /run/php-fpm/www.sock`): the
  pending-connection count is not exposed by the kernel, so only the configured
  maximum (`listen.backlog`) can be shown.
- Or the socket was not found in `/proc/net/tcp{,6}` / `netstat` — verify the
  `listen` host and port.

## Logs sub-tabs are empty

- The file paths come from the configuration: `error_log`,
  `php_admin_value[error_log]`, `slowlog`, `access.log`.
- A missing or unreadable file displays `(no entries)`. Check the path and the
  read permissions of the user running fpm-monitor.
- The **access log** is not always configured in PHP-FPM; if your web server
  writes it elsewhere, add `access.log = /path/to/access.log` to the pool.

## Colors are missing

Colors are disabled automatically when stdout is not a terminal (pipe, CI,
`less`). Force them with `--color`, or disable them explicitly with
`--no-color`.

## The TUI is garbled or exits immediately

- The dashboard needs an interactive terminal; run it directly, not through a
  pipe.
- It uses `stty` to switch the terminal to raw mode. If `stty` is unavailable,
  input handling will misbehave.
- After a crash, restore the terminal with `stty sane` and `reset` if needed.
- Inside a container, use `docker run -it ... -t`.

Resize is handled dynamically; a very narrow terminal truncates columns by
design.

## `--lang` is rejected

The code or alias is unknown. Use one of the 22 codes (`en`, `fr`, `zh`, `ar`,
`es`, `it`, `ja`, `de`, `ru`, `hi`, `id`, `ko`, `no`, `sv`, `fi`, `da`, `el`,
`tr`, `pl`, `uk`, `th`, `vi`) or a documented alias. The error message lists the
accepted values, in the interface language already selected. See
[Localization](Localization).

## Docker shows no pool or no log

The image is built `FROM scratch` and runs as UID/GID `65534` (nobody):

```sh
docker run --rm --pid=host -it \
  -v /etc/php-fpm.d:/etc/php-fpm.d:ro \
  -v /var/log:/var/log:ro \
  ghcr.io/filoucrackeur/fpm-monitor:latest -t
```

- `--pid=host` is mandatory.
- Mount the configuration and log directories.
- If the mounted files are not readable by `65534`, either relax the
  permissions or run with `--user 0`.

## Release looks incomplete

- A tag push triggers the `Release` workflow; check all jobs, especially the
  build matrix.
- The Homebrew tap is only updated when the `TAP_TOKEN` secret exists; otherwise
  the job is skipped and a warning is emitted.
- Verify downloads with `sha256sum -c SHA256SUMS --ignore-missing`.

## Getting help

Open an issue with:

- the output of `fpm-monitor --help`,
- your OS and architecture (`uname -a`),
- the PHP-FPM version,
- the command you ran and its full output (mask sensitive data).

<https://github.com/filoucrackeur/fpm-monitor/issues>
