# fd

Fork of sharkdp/fd. It finds files. This tree does not build for Windows. The CLI parser is lexopt.

## Commands

- `cargo test --locked` runs the unit tests and `tests/tests.rs`.
- `cargo build --locked --bin fd` builds the debug binary.
- On macOS the release binary is `cargo build --locked --profile dist --bin fd`. On Linux, `make release` runs `tasks/build.xsh`: Buildlib links the static Crabc libc pinned in `tasks/crabc.lock.json`, and the tests run linked the same way. It needs `mold`.

`rust-toolchain.toml` pins `nightly-2026-11-09`. The test and macOS release jobs pass `toolchain: stable` to `dtolnay/rust-toolchain`, which overrides that file.

## Invariants

- `lexopt` is the only CLI parser. Do not add `clap`, `clap_complete`, `structopt`, `argh`, or `pico-args`.
- Option spellings live in `src/cli/command.rs`. `fd -h` and `fd --help` both render that list. `doc/fd.1` is a second copy. Update it when a spelling changes.
- The default thread count is `available_parallelism`, capped at 64 (`default_num_threads` in `src/cli/fd.rs`).
- The build embeds `FD_GIT_SHA` from `git rev-parse --short=12 HEAD`, or from `FD_GIT_SHA_OVERRIDE` when that variable is non-empty hexadecimal. With neither a git checkout nor the override, the build fails.
- Default Cargo features enable `use-jemalloc` on Linux. The Linux release builds pass `--no-default-features` and use Crabc's allocator. macOS does not link jemalloc. The cfg in `Cargo.toml` matches `src/main.rs`.
- Published tags from this fork are `release-<git sha>` pre-releases, not `v<Cargo.toml version>`.

## Map

- Install and release: `README.md`, `.github/workflows/release.yml`, `doc/release-checklist.md`
- Open findings: `work/tickets/`
- Search: `src/walk.rs`, `src/cli/fd.rs`
- Tests: `tests/tests.rs`

## Verification

`make clean` removes this checkout’s build output in `./target`. It refuses symlinks and ordinary files at those paths.

- `make test` runs unit and CLI integration tests; `make lint` runs Clippy on all targets.
- Edit: `cargo test --locked --bin fd cli::fd::tests` for parser edits; Change: `make test` for shared behavior (301 tests on macOS).
- Scenario: external benchmark workload when available; Full: release target matrix, manual only. Costs depend on build cache and host load.
- Tests need TMPDIR outside any Git repository because `test_respect_ignore_files` assumes it.
- CLI parsing and errors: `cli::fd::tests` and `test_number_parsing_errors`; help and streams: `test_owned_help_footer_and_output_streams`.
- Search output and flags: `tests/tests.rs`; exit status: `exit_codes::tests` and `test_quiet`.
- Ignore files and paths: `test_respect_ignore_files`, `test_gitignore_and_fdignore`, and the path tests in `tests/tests.rs`.
- File output and command execution: `test_print0`, `test_exec`, and `test_exec_invalid_utf8`.
- No public library, network endpoint, or owned persistent file format; fd reads Git and fd ignore files.
- Performance workload: none locally; README links an external benchmark repository. Search and startup are performance-sensitive.
