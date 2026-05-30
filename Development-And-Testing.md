# Development And Testing

This page covers contributor-facing testing conventions. For the full
contribution workflow, see
[CONTRIBUTING.md](https://github.com/apply-the/boundline/blob/main/CONTRIBUTING.md).

## Validation Commands

Run from the repository root before opening a PR:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
sh scripts/check-rust-no-panic.sh
cargo nextest run --workspace --all-features
cargo llvm-cov --workspace --all-features --lcov --output-path lcov.info
```

## Test Harness Layout

Cargo discovers tests through three top-level harness files:

| Harness | Modules |
|---------|---------|
| `tests/unit.rs` | `tests/unit/*.rs` |
| `tests/integration.rs` | `tests/integration/*.rs` |
| `tests/contract.rs` | `tests/contract/*.rs` |

Register new modules in the matching harness file. Source-level `#[cfg(test)]`
modules compile into per-crate library test binaries without requiring
registration.

## Test Isolation: Process-Global State

Rust test binaries run cases in parallel within the same process. Any test that
mutates process-global state must hold the appropriate shared lock for the
duration of the mutation.

### Shared Locks

| Shared resource | Lock | Location |
|-----------------|------|----------|
| Provider env vars (`OPENAI_API_KEY_ENV`, `ANTHROPIC_*`, `GITHUB_*`, etc.) | `SHARED_ENV_LOCK` | `src/adapters.rs` |
| Config-path env vars (`XDG_CONFIG_HOME`, `HOME`) | Same `SHARED_ENV_LOCK` | Same location |
| Current directory and `PWD` | `acquire_process_state_lock()` | `crates/boundline-cli/src/test_support.rs` |

### Rules

1. **One lock per binary for env mutations.** All source test modules compiled
   into the same library test binary must use `SHARED_ENV_LOCK`. Do not
   introduce a local `static ENV_LOCK`; that serializes only within one module
   while sibling modules run concurrently against the same process env.

2. **Poison-safe acquisition.** Always acquire with:
   ```rust
   .unwrap_or_else(|poisoned| poisoned.into_inner())
   ```
   A panic in one test must not cascade mutex-poison failures into unrelated
   tests.

3. **Save and restore.** Capture the prior value before mutation, restore it in
   a drop guard or explicit cleanup, and keep the lock held across both.

4. **Scope the lock broadly.** The lock must be held from before the first
   mutation through after the last assertion that depends on the mutated state.

### Why Not `serial_test` or Similar Crates?

The shared-lock approach avoids adding a proc-macro dependency and keeps
serialization explicit. It also allows tests that do not touch env to run in
parallel freely.

### Common Failure Mode (CI-Only Flakes)

When a test passes locally but intermittently fails in CI with unexpected env
values (for example, `load_provider_environment` seeing a global key instead of
the process-set override), the root cause is almost always a sibling test module
mutating the same env vars under a private lock. The fix is to switch that module
to `SHARED_ENV_LOCK`.

## Repository Safety

Never run `boundline` CLI commands against the repository root as a workspace.
Use a temporary fixture workspace, an isolated temp directory, or the existing
test harnesses. Running against the repo root writes `.boundline/` session
state and pollutes the tracked worktree.

## Coverage

Coverage is generated with `cargo-llvm-cov`. Patch-coverage tooling lives under
`scripts/common/coverage/`; use `intersect_patch_coverage.py` when the question
is about uncovered diff lines rather than full-file coverage.

For crate-scoped coverage validation:

```bash
cargo llvm-cov -p boundline-adapters --lib --no-report
cargo llvm-cov -p boundline-cli --lib --no-report
cargo llvm-cov -p boundline-core --lib --no-report
```
