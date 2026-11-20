# Release process

Releases are produced by the `Release` GitHub workflow, triggered by pushing a
`v*` tag. Nothing is built from a developer machine except the optional local
packaging scripts.

## 1. Prepare the version

```sh
# Cargo.toml
version = "1.2.3"

cargo check --offline      # updates Cargo.lock without network access
cargo test --locked --all-targets
```

Commit the bump alone, with a `chore: release v1.2.3` subject.

## 2. Tag and push

```sh
git push origin main
git tag -a v1.2.3 -m "fpm-monitor 1.2.3 — short summary"
git push origin v1.2.3
```

Never reuse or move a published tag: it would silently rewrite the meaning of
the artifacts users already downloaded.

## 3. What the workflow does

| Job | Result |
| --- | --- |
| **Build** (18 jobs) | One binary per target: 10 static musl Linux, 3 glibc Linux, 2 macOS, 3 Windows. Cross-compilation uses `cargo-zigbuild` with Zig 0.17.1; macOS ARM builds run on `macos-15` |
| **Archives and packages** | `.tar.gz` (Unix) and `.zip` (Windows) containing the binary, `LICENSE` and `README.md`; `.deb`/`.rpm` for 11 architectures via `nfpm` |
| **Homebrew formula** | Generates `fpm-monitor.rb` from `Formula/fpm-monitor.rb` and attaches it |
| **Update Homebrew tap** | Pushes the regenerated formula to `filoucrackeur/homebrew-fpm-monitor` — only when the `TAP_TOKEN` secret exists |
| **Docker** | Multi-arch image for `linux/amd64`, `linux/arm64`, `linux/ppc64le`, `linux/riscv64` |
| **Publish** | Computes `SHA256SUMS`, creates the GitHub Release with the notes body and the generated changelog |

A release has **62 assets**: 18 raw binaries, 15 `.tar.gz`, 3 `.zip`, 11 `.deb`,
11 `.rpm`, `SHA256SUMS`, `fpm-monitor.rb`, `LICENSE` and `README.md`.

## 4. Docker tags

`docker/metadata-action` derives, for tag `v1.2.3`:

- `1.2.3`
- `v1.2.3`
- `1.2`
- `latest`

```sh
docker pull ghcr.io/filoucrackeur/fpm-monitor:1.2.3
```

## 5. Homebrew tap

The tap update requires a repository secret `TAP_TOKEN` (a PAT with write access
to `filoucrackeur/homebrew-fpm-monitor`). Without it, every step of the job is
skipped and the workflow emits a warning — the tap then keeps the previous
version until updated manually:

```sh
git clone https://github.com/filoucrackeur/homebrew-fpm-monitor
cd homebrew-fpm-monitor
# regenerate Formula/fpm-monitor.rb from the release's macOS binaries,
# then commit and push
```

The formula template lives in `Formula/fpm-monitor.rb` at the root of this
repository; the workflow substitutes `__VERSION__`, `__URL_*__` and
`__SHA_*__`.

## 6. Verify a release

```sh
gh release view v1.2.3
gh release download v1.2.3 --pattern SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
```

Checklist:

- the release is not a draft and not a pre-release;
- 62 assets are attached;
- `SHA256SUMS` verifies (note: `LICENSE`, `README.md` and `SHA256SUMS` itself are
  not listed in it);
- the `README.md` inside an archive shows the current documentation;
- the attached `fpm-monitor.rb` matches the tag;
- the Docker image answers for the new version;
- the tap points to the new version.

## 7. Local packaging (optional)

For testing before tagging:

```sh
mkdir -p dist/bin
for t in x86_64-unknown-linux-musl aarch64-unknown-linux-musl; do
  cp "target/$t/release/fpm-monitor" "dist/bin/fpm-monitor-$t"
done
scripts/release-artifacts.sh <version> dist/bin dist
scripts/build-packages.sh <version> dist/bin dist   # needs nfpm on PATH
```

`nfpm.yaml` uses the placeholders `__ARCH__`, `__DEB_ARCH__`, `__RPM_ARCH__`,
`__VERSION__` and `__SRC__`; the script fills them in.

## Next steps

- [Development](Development) — checks to run before tagging
- [Installation](Installation) — what users do with the artifacts
- [Troubleshooting](Troubleshooting) — diagnosing a failed release
