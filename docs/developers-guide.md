# Developers' guide

This guide records the conventions contributors need that are not in the
README: how the repository builds, and why.

## The build standard

Development, test, lint, and typecheck builds use the parallel `rustc` frontend
(`-Zthreads=8`) and, on Linux, the `mold` linker (`-Clink-arg=-fuse-ld=mold`).
These are defaults in `.cargo/config.toml`, which Cargo discovers on its own,
so a bare `cargo build` gets them. `mold` ships for Linux only, so the linker
flag lives in a Linux-only table and macOS and Windows keep their platform
linker. Cargo selects one `rustflags` source rather than merging them, so every
source repeats the same flags apart from the linker.

An assigned `RUSTFLAGS` replaces the configuration's flags, so the Makefile
recipes that set it compose the standard's flags onto any inherited value (CI's
`setup-rust` exports one). Two builds are deliberately excluded: coverage
assigns `RUSTFLAGS` without the fast flags, because a measurement should not
depend on them, and the release recipe and workflow keep the platform linker,
because they assign `RUSTFLAGS` (even an empty value displaces the
configuration). Cargo has no per-profile `rustflags`, so a direct
`cargo build --release` takes the configuration's flags unless `RUSTFLAGS` is
assigned too.

On Linux, install `mold` before building: the configuration names it, so a
build without it fails at link time. CI installs it through `setup-rust`'s
`install-mold` input. `tests/build_standard_contract.rs` holds the standard. It
reads the configuration sources, the commands `make -n` prints for each
development target on a Linux host and a macOS host (each keeping the caller's
own `RUSTFLAGS`) and for the release target (the coverage exclusion is checked
in the workflow steps) on a Linux host, and the `setup-rust` steps of the CI
workflows (each must pass `install-mold`), so a flag lost through a recipe or
workflow edit fails there. The decision is recorded in
[ADR 001](adrs/adr-0001-rust-build-standard.md). The contract runs `make -n`,
so a direct `cargo test` needs GNU make on the `PATH`. It fails when `make` is
missing instead of skipping, so a missing tool cannot read as a pass.

The Whitaker route is the third exclusion. `make lint` runs `lint-clippy`
(which takes the standard's flags) and `lint-whitaker`, whose installer-managed
toolchain must not inherit them: the route, an `env` prefix on the Whitaker
command, clears the inherited encoded flags, backend, target and linker
settings, assigns `RUSTFLAGS` the warning policy alone, and also passes the
warning policy through `DYLINT_RUSTFLAGS`. Assigning `RUSTFLAGS` matters: with
it unset, Cargo still reads the repository's `rustflags` and the route would
carry the parallel frontend and the linker flag. The route selects no backend.
`tests/build_standard_contract.rs` checks that `make lint` still runs Clippy
and Whitaker; the Concordat rule is the check for the route's isolation.

Cognitive complexity is not gated by Clippy. Clippy's `cognitive_complexity`
scores code after macro expansion, so it counts branching a macro generated,
and neither `Cargo.toml` nor `clippy.toml` enables it. Whitaker's experimental
`macro_aware_cognitive_complexity` gates it at `max_complexity = 9`,
CodeScene's ceiling. `dylint.toml` opts in with
`[whitaker] experimental = ["macro_aware_cognitive_complexity"]`. Fix a finding
by extracting named helpers, never by raising the threshold.

### The development footprint

The Concordat `rust-dev-build-footprint` rule keeps default development builds
small. `Cargo.toml` sets `incremental = false` and `debug = 0` in
`[profile.dev]`, which the test profile inherits, and `.cargo/config.toml` sets
`[unstable] embed-metadata = false`, the native Cargo setting for dated
nightlies from 2026-07-31. The trade-off is that a debugger sees no symbols or
line tables in a default development build and every rebuild recompiles whole
crates. To debug, run with `CARGO_PROFILE_DEV_DEBUG=true`; to rebuild
incrementally, set `CARGO_INCREMENTAL=1`. `tests/build_footprint_contract.rs`
holds all three settings.

### Cranelift

Exception: Cranelift is not the development-profile backend. The estate adopts
it only where the full suite passes under it, and that is not shown here on the
pinned `nightly-2026-10-30` (measured 2026-10-31): the link step fails
(`linking with cc failed`, with `mold` reporting undefined `aws_lc_*` symbols
from the TLS stack that `reqwest` pulls in) while the suite passes under LLVM.
The earlier measurement on `nightly-2025-12-15` (2026-10-02) failed the same
way. Revisit on the next toolchain bump: measure the whole suite under the
backend, with CI's environment, and adopt it if every test passes. The
measurement is two commands, each run under the gate's own `RUSTFLAGS`
(`-D warnings -Zthreads=8 -Clink-arg=-fuse-ld=mold`) and each given
`-Zcodegen-backend`, `--config 'unstable.codegen-backend=true'` and
`--config 'profile.dev.codegen-backend="cranelift"'`:

```sh
cargo +<pin> test --all-targets --all-features --no-fail-fast
cargo +<pin> test --doc --all-features
```

## The spelling gate

`make spelling` enforces en-GB-oxendict spelling by running the
`typos-config-builder` gate, pinned by `TYPOS_CONFIG_BUILDER_VERSION` in the
`Makefile` (currently `v0.1.3`). The gate regenerates `typos.toml` from the
live shared dictionary and this repository's `typos.local.toml` overlay on
every run, runs Typos over tracked Markdown, and enforces the shared phrase
corrections that single-word checks cannot express. `typos.toml` is generated
and never drift checked in continuous integration; commit the regenerated file
when it changes, and keep repository-specific exceptions in `typos.local.toml`
as narrow patterns. Quoted APIs and identifiers retain upstream spelling when
put in backticks or fenced code blocks, which the gate ignores. The builder
requires Python 3.14 or newer, so the target passes `--python 3.14` and `uv`
fetches that interpreter when the host lacks one. Raise the pin together with
the regenerated `typos.toml`, never on its own.

## CodeScene coverage and the CV-005 contract

Main owns coverage publication (estate rule CV-005). A pull request measures
coverage for its own ratchet check only, in the `build-test` job of `ci.yml`
(`with-ratchet: 'true'`, `publish-artefact: 'false'`); it never contacts
CodeScene. `.github/workflows/coverage-main.yml` runs on every push to `main`
in the `codescene` environment, generates coverage again and uploads it with
`mode: upload`, guarded on `github.ref == 'refs/heads/main'` alone. The token
reaches the uploader only through its `access-token` input, never an `env`.
When the repository has no `CS_ACCESS_TOKEN` (no CodeScene project yet) the
uploader records a `CodeScene upload skipped` notice and a step-summary line
and the run still succeeds.

`make test-workflow-contracts` checks that shape. It runs the shared
`cv005-contracts check --repository .` from the commit named by
`CV005_CONTRACTS_REF` in the `Makefile` (a bump of that pin is a reviewed
change, never a silent upgrade), then the local wiring tests in
`tests/workflow_contracts`. It needs `uv`, Python 3.13 for the checker, and
`pytest` and `pyyaml`, pinned in the `Makefile`. Both runs go through the
vendored `scripts/uv_gate.py` helper (`UV_GATE`), which needs `python3` 3.9 or
newer, finds `uv` on `PATH` (outside `~/.lody`) and runs offline first with at
most one online attempt; there is no `UV` override. `make all` and CI run the
target; `.github/cv005.toml` holds the repository name and nothing else. A
Dependabot pull request merged by the automerge workflow fires no push event,
so that merge publishes nothing until the next push to `main` (shared-actions
issue 518 tracks the fix).

A `uv` that reports only `Git operation failed` for a Git source missing from
the cache is not retried online by the helper: warm the cache once by running
`uv tool run` on that source, or use a `uv` that names the offline reason.

`make lint` runs `make interrogate`, which requires a docstring on every
definition under `INTERROGATE_TARGETS` (`scripts` and `tests` by default)
through the vendored helper. Add any new Python directory to the variable, and
run `make interrogate INTERROGATE_TARGETS="-vv scripts tests"` to list each
undocumented definition.

## YAML lint

`make lint` runs `make yamllint` and `make actionlint` as prerequisites.
`make yamllint` runs `yamllint --strict` over every tracked `.yml` and `.yaml`
file, reading `.yamllint.yml`, which extends the estate base
`.yamllint-estate.yml` (a verbatim copy of the concordat canon; do not edit
it). The base ignores Helm chart templates (`**/charts/**/templates/`), so a
tracked file there is passed to yamllint but not checked, and a local `ignore`
in `.yamllint.yml` replaces that entry rather than adding to it. Run it from
the repository root, because yamllint resolves `extends` against the current
directory. `make actionlint` checks the GitHub Actions workflows, accepting the
runner labels in `.github/actionlint.yaml`, and runs ShellCheck over their Bash
and `sh` `run:` scripts when it is on `PATH` (it skips PowerShell steps).

Install the tools locally at the versions CI uses:
`uv tool install yamllint==1.38.0`, and the `actionlint` 1.7.12 and
`shellcheck` 0.11.0 release binaries (a package manager's builds can differ and
change what the lint reports). CI installs the same pinned versions with the
`install-yaml-lint` action of `leynos/shared-actions` before it runs
`make lint`. The `YAMLLINT` and `ACTIONLINT` variables name the commands when
they are not on `PATH`.

## Mutation testing

`.github/workflows/mutation-testing.yml` runs cargo-mutants daily over what
changed, and over everything when started by hand, through the shared
`shared-actions` workflow. It is informational: a surviving mutant points at a
test gap and blocks nothing.
