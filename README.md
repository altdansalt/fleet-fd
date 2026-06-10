# fd 10.4.2

## Targets

- `legacy_build` runs upstream `cargo build --locked --offline --release --bin fd` with the pinned Bazel Rust toolchain.
- `legacy_binary` exposes the Cargo-built release `fd`.
- `legacy_test` runs upstream `cargo test --locked --offline` in a Bazel test action.
- `bazel_build` and `bazel_binary` build the same binary with native `rules_rust`; the exposed binary is forced through `opt_binary`.
- `bazel_test` runs Bazel-compiled upstream unit tests. The upstream integration file is excluded on the Bazel side for the documented runfiles path reason below.
- `parity_test` compares curated CLI cases byte-for-byte between the legacy and Bazel release binaries.

## Build profile

Upstream installs with Cargo, so the shipped binary profile is Cargo's release profile. `legacy_build` uses `--release`; `bazel_binary` wraps the native `rust_binary` with `@hello_build//tools:compilation_mode.bzl%opt_binary` so debug assertions and overflow checks match release behavior.

The upstream default feature set is used on both sides: `use-jemalloc` and `completions`. On Linux this enables `tikv-jemallocator` and `clap_complete`. The 10.4.2 archive has no `build.rs`; completion files in `contrib/completion/` are shipped source artifacts, not build outputs. The native Bazel target mirrors Cargo metadata through `CARGO_PKG_VERSION`, `CARGO_PKG_NAME`, and `CARGO_BIN_NAME`.

The upstream suite runs in Cargo's dev profile on the legacy side (`cargo test`) and in Bazel fastbuild `rust_test` targets on the native side, matching upstream's test profile rather than the installed binary profile.

## Upstream suite

The 10.4.2 archive includes unit tests under `src/**/*.rs` and one integration file, `tests/tests.rs`, with helper code under `tests/testenv/`. `legacy_test` runs the unmodified Cargo suite offline.

Excluded upstream test files: `tests/tests.rs` is excluded on the Bazel side because the integration helper captures `CARGO_BIN_EXE_fd` at compile time and then runs the binary from temporary working directories. Cargo provides an absolute path; Bazel's `$(rootpath :fd)` is runfiles-relative, so the binary path does not honestly survive those changed working directories. The file still runs in `legacy_test`, and `upstream_inventory_test` records the exclusion.

## Parity evidence

`parity_test` compares the release-profile Cargo and Bazel binaries on version output and deterministic fixture searches constrained to single directories, exact file names, fixed depth, no color, and one worker thread. No output normalization is applied. The Cargo upstream suite passes in `legacy_test`; Bazel-side upstream coverage is the unit-test tier because of the integration-test runfiles gap above.

## Known gaps

The port covers the Linux CLI behavior in the release archive. It does not model packaging artifacts, manpage installation, shell-completion installation, or platform-specific binary release archives. Bazel-side integration coverage is weaker than Cargo-side coverage until hello_build has a generic absolute `CARGO_BIN_EXE_*` story for chdir-heavy Rust integration tests. `vendor_crates.bzl` and the crate annotations in `MODULE.bazel` are generated pinned data and should be regenerated when `Cargo.lock` changes.
