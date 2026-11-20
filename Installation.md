# Installation

fpm-monitor is a single self-contained executable. Pick the method that fits
your platform; every release ships raw binaries, archives, Linux packages, a
Homebrew formula and a Docker image.

## Requirements

- **PHP-FPM** running on the same machine (the tool reads its processes).
- **Linux** (any architecture), **macOS** or **BSD** for live data. On Windows
  only `--mock` and the UI are usable: process scanning is unsupported.
- No PHP extension, no `pm.status_path`, no database, no network call.

## Prebuilt binaries

Each [release](https://github.com/filoucrackeur/fpm-monitor/releases) contains
one raw binary per target:

| Platform | Architectures | Targets |
| --- | --- | --- |
| Linux (static musl) | amd64, arm64, armv7, armv6, armv5, 386, i586, riscv64, ppc64le, ppc64 | `x86_64-unknown-linux-musl`, `aarch64-unknown-linux-musl`, `armv7-unknown-linux-musleabihf`, `arm-unknown-linux-musleabihf`, `armv5te-unknown-linux-musleabi`, `i686-unknown-linux-musl`, `i586-unknown-linux-musl`, `riscv64gc-unknown-linux-musl`, `powerpc64le-unknown-linux-musl`, `powerpc64-unknown-linux-musl` |
| Linux (glibc ≥ 2.17) | s390x, loong64, sparc64 | `s390x-unknown-linux-gnu`, `loongarch64-unknown-linux-gnu`, `sparc64-unknown-linux-gnu` |
| macOS 11+ | Apple Silicon, Intel | `aarch64-apple-darwin`, `x86_64-apple-darwin` |
| Windows | x86_64, x86, ARM64 | `x86_64-pc-windows-msvc.exe`, `i686-pc-windows-msvc.exe`, `aarch64-pc-windows-msvc.exe` |

```sh
chmod +x fpm-monitor-x86_64-unknown-linux-musl
sudo install -m 0755 fpm-monitor-x86_64-unknown-linux-musl /usr/local/bin/fpm-monitor
```

## Archives

Every target is also shipped as a `.tar.gz` (`.zip` on Windows) containing the
executable, `LICENSE` and `README.md`:

```sh
tar -xzf fpm-monitor-<version>-x86_64-unknown-linux-musl.tar.gz
sudo install -m 0755 fpm-monitor-<version>-x86_64-unknown-linux-musl/fpm-monitor /usr/local/bin/
```

## Linux packages

`.deb` and `.rpm` packages cover 11 architectures: amd64, arm64, armhf, armel,
i386, riscv64, ppc64el, ppc64, s390x, loong64 and sparc64.

```sh
# Debian / Ubuntu
sudo apt install ./fpm-monitor-<version>-1.amd64.deb

# Fedora / RHEL / Rocky
sudo dnf install ./fpm-monitor-<version>-1.x86_64.rpm
```

## macOS (Homebrew)

The supported installation path is the tap:

```sh
brew tap filoucrackeur/fpm-monitor
brew install fpm-monitor
```

A versioned formula is still generated and attached to each release for
inspection, but it is not an install source.

## Docker

A multi-architecture image is published on GHCR for `linux/amd64`,
`linux/arm64`, `linux/ppc64le` and `linux/riscv64`:

```sh
docker run --rm --pid=host \
  -v /etc/php-fpm.d:/etc/php-fpm.d:ro \
  -v /var/log:/var/log:ro \
  ghcr.io/filoucrackeur/fpm-monitor:latest -t
```

`--pid=host` is **required**: the container must see the host PHP-FPM
processes. Mount the pool configuration and the log directory so the
Configurations and Logs tabs have data. Add `-it` for the interactive TUI.

## From source

Rust **1.78** or newer:

```sh
git clone https://github.com/filoucrackeur/fpm-monitor
cd fpm-monitor
cargo build --release
./target/release/fpm-monitor --help
```

Static musl build:

```sh
rustup target add x86_64-unknown-linux-musl
cargo build --release --target x86_64-unknown-linux-musl
```

Cross-compilation for the other targets uses
[`cargo-zigbuild`](https://github.com/rust-cross/cargo-zigbuild) with Zig
0.17.1, exactly as the release workflow does. See
[Release process](Release-process).

## Verify a download

```sh
sha256sum -c SHA256SUMS --ignore-missing
```

`SHA256SUMS` covers the binaries, archives, packages and the Homebrew formula.

## Next steps

- [Usage](Usage) — run it for the first time
- [Configuration](Configuration) — point it at the right files
- [Troubleshooting](Troubleshooting) — if no pool is detected
