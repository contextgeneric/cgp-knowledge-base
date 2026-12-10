# Testing cgp-log-slog

The crate's tests sit in its `tests/` directory, in two test crates, and its end-to-end tests in the
unpublished `cgp-log-slog-tests` crate under `crates/tests/`. Each test context holds its own
logger over its own capturing drain, so the tests share no state except the global logger that a
function without a receiver logs to.

## What the tests pin

- [`tests/unit-tests.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-slog/tests/unit-tests.rs):
  the level law of `AsSlogLevel` for every level type.
- [`tests/integration-tests.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-slog/tests/integration-tests.rs),
  running `#[handle_log]` functions under capturing drains, some behind `slog::LevelFilter`: a
  record's level, tag, module, file, line, message, and typed key-values, a value behind `Any`, and an
  absent value; two contexts sharing a site, each recording its own common fields to its own logger;
  a function without a receiver logging to the global logger; runtime levels, with the levels above
  the compile-time maximum dropped; an INFO call that a WARNING drain drops after its field and
  argument ran; and `LogToSlog<true>` keeping a direct DEBUG call from a drain whose `is_enabled`
  rejects DEBUG, which the default `LogToSlog` passes on.
- [`cgp-log-slog-tests`](https://github.com/contextgeneric/cgp-crates/tree/main/crates/tests/cgp-log-slog-tests),
  under `slog-term`'s full format behind a `slog::LevelFilter`: it prints a call as it prints
  `slog::info!` with the same message and key-value, and the filter drops an INFO call and prints a
  WARN one under a WARNING level.

The tests pass in a debug and a release build: the runtime-level test takes its expected levels from
`slog`'s default maximum for the build, DEBUG or INFO. Mutations of the recheck's `is_enabled`, the
filter's level check, the order of the common and own fields, and the absent value's handling each
fail the test that claims that path.

## What nothing tests

- **`slog`'s level features.** The filter follows the compile-time maximum they set, but a test would
  need a build with a feature on.

**Public material derived from this:** None yet.
