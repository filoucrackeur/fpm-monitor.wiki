# Development

## Requirements

- Rust **1.78** or newer (MSRV enforced by CI)
- `cargo` and `rustfmt` (and `clippy` for lints)
- Optional: `cargo-llvm-cov` for coverage, `nfpm` for packages, `actionlint` for
  workflows, Python 3 for the documentation check

## Get started

```sh
git clone https://github.com/filoucrackeur/fpm-monitor
cd fpm-monitor
cargo build
cargo run -- --mock
cargo run -- --mock -t
```

## Checks

Run the same checks as CI before pushing:

```sh
cargo fmt --all -- --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked --all-targets
python3 scripts/check-readmes.py
```

Coverage:

```sh
cargo install cargo-llvm-cov     # once
cargo llvm-cov --locked --all-targets --summary-only
```

CI fails below **75 %** line coverage. The HTML report is available with
`cargo llvm-cov --open`.

## Project layout

```
src/
  main.rs      argument parsing and mode selection
  config.rs    discovery + directive parsing
  proc.rs      /proc and ps backends
  data.rs      scan + config -> rows
  logs.rs      log tailing
  render.rs    CLI table
  tui.rs       interactive dashboard
  term.rs      colors and styles
  i18n.rs      labels, usage, language resolution
  i18n/        one module per added locale
tests/cli.rs   end-to-end CLI tests
scripts/       artifact, package and documentation helpers
docs/          logo and animated screenshots
Formula/       Homebrew formula template
nfpm.yaml      deb/rpm packaging template
```

## Running against real FPM

You need PHP-FPM on the same host (Linux, macOS or BSD) and permission to read
its processes:

```sh
cargo run -- -c /etc/php-fpm.d/www.conf -v
cargo run -- -t --interval 2
```

`--mock` is the recommended starting point: it exercises every tab without PHP.

## CI overview

The `CI` workflow runs on every push and pull request:

| Category | What it checks |
| --- | --- |
| Formatting | `cargo fmt --check` and `scripts/check-readmes.py` |
| Clippy | `-D warnings` on Linux, macOS and Windows |
| MSRV | Build with Rust 1.78 |
| Tests | Matrix across Linux, macOS and Windows |
| Coverage | `cargo llvm-cov` with a 75 % line threshold, badge updated on `badges` |

Pull requests must keep all jobs green. Dependabot keeps actions and the Docker
base image up to date.

## Adding a feature

1. Keep the module boundaries: parsing in `config`/`proc`/`logs`, composition in
   `data`, presentation in `render`/`tui`.
2. Add unit tests next to the code and, for user-visible behavior, an e2e test in
   `tests/cli.rs`.
3. Any new user-facing string goes through `i18n::Labels` — and therefore into
   all 22 locales.
4. Update the READMEs when behavior changes, then run
   `python3 scripts/check-readmes.py`.
5. Check the coverage threshold locally.

## Commit and PR conventions

- Small, focused commits with a `type(scope): summary` subject (`feat`, `fix`,
  `docs`, `ci`, `chore`, `test`, `refactor`).
- Describe user-visible changes and the platforms you tested.
- Do not reuse an existing release tag.

## Next steps

- [Architecture](Architecture) — module responsibilities
- [Localization](Localization) — adding a language
- [Release process](Release-process) — producing artifacts
