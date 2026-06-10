# fd fleet port

Upstream: fd 10.4.2 from `https://github.com/sharkdp/fd/archive/refs/tags/v10.4.2.tar.gz`.

Port run: Codex in the exe.dev VM on 2026-06-10. Initial scouting and implementation took roughly 1 hour of wall-clock time.

Capability path: paved Rust/Cargo path using `@hello_build//tools:cargo.bzl%legacy_cargo`, `legacy_cargo_test`, `rules_rust`, and `crate_universe`.

Verification:

- `bazel clean --expunge && bazel test //...` passed on 2026-06-10.
- `bazel test //... --config=public` passed: `https://app.buildbuddy.io/invocation/5ac482a2-3c09-4c17-bd0c-811ae50e0352`.
- `legacy_test` ran 135 upstream unit tests and 106 upstream integration tests.
- `bazel_test` ran the 135 upstream unit tests as a native `rust_test`.
- `parity_test` ran four deterministic CLI cases without output normalization.
- Verbose Cargo scouting used the pinned Bazel Rust toolchain because host `cargo` was not installed. The fd release rustc line used edition 2024, `-C opt-level=3`, `-C lto`, `-C codegen-units=1`, `-C strip=symbols`, and default features `use-jemalloc`/`completions`.

What broke:

- The local VM did not have host `cargo`, so verbose Cargo scouting was done by invoking the pinned Bazel Rust/Cargo toolchain directly against the unpacked release archive.
- The upstream integration test helper stores `CARGO_BIN_EXE_fd` as the test binary path and then runs commands from temporary working directories. This is the same runfiles-relative path class documented in the port task, so `tests/tests.rs` is excluded from Bazel-side upstream coverage and remains covered by `legacy_test`.

Review findings:

- The release archive ships `Cargo.lock`, so no vendored lockfile patch is needed.
- Upstream has no first-class Bazel support in the 10.4.2 archive.
- The archive has no `build.rs`; release behavior is driven by Cargo features and profiles.
- All upstream `tests/*.rs` files are reconciled by `upstream_inventory_test`; the single integration file is a documented Bazel-side exclusion.

Residue:

- The port does not add generic hello_build wrappers; it stays on the existing paved Cargo path.
- A generic absolute `CARGO_BIN_EXE_*` helper for chdir-heavy Rust integration tests would let this port restore Bazel-side integration coverage without patching upstream sources.
- Regenerate `MODULE.bazel` crate annotations and `vendor_crates.bzl` after any upstream version or lockfile change.

## Review (Claude, 2026-06-10, adversarial pass)

- No defects found — fifth consecutive clean review. Verified hands-on:
  the Bazel-side unit target runs 135 real tests (not vacuous); the
  legacy side runs the full suite (135 units + 106 integration tests)
  offline; the exclusions probe turns the inventory red; parity cases
  are deterministic by construction (single thread, fixed depth, exact
  names); README states the asymmetry plainly. No hand-written driver,
  so no polarity canary needed (upstream-maintained harnesses).
- The absolute-CARGO_BIN_EXE residual now has its third paying customer
  (rmux, hexyl, fd) — fd alone leaves 106 integration tests Bazel-side
  excluded. It is the highest-value capability item on the hello-build
  backlog.
