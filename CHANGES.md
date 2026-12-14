# Changes from upstream

This is upstream Garage main-v2 at 2bde733e (2026-05-14, 52 commits after
v2.3.0) with the changes below. Upstream: https://git.deuxfleurs.fr/Deuxfleurs/garage. Licence: AGPL-3.0,
unchanged (see LICENSE).

## From upstream, ahead of their release

These shipped in Garage v2.5.0.

- f1549869 s3: restrict access to lifecycle configuration endpoints
- a0529ab3 s3 api: update router tests with new more restrictive permissions
- 7732eb93 api: fix empty lifecycle configuration causing error

## Ours

- quick-xml 0.39 -> 0.41 (RUSTSEC-2026-0194, RUSTSEC-2026-0195).
- Semver-compatible Cargo.lock updates that clear RustSec advisories.
- .cargo/audit.toml and .github/workflows/audit.yml: cargo audit on every
  push and weekly.
- .github/workflows/release.yml: builds the x86_64 musl binary for tags
  named tissue-*.

Build releases with plain cargo on Linux:

    cargo build --release --locked --target x86_64-unknown-linux-musl

Don't cross-build with cargo-zigbuild. Recent Zig links its own allocator in
place of musl's malloc, and Garage leaks memory under it.
