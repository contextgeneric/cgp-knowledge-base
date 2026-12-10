# Testing cgp-log-slog

The crate's tests sit in its `tests/` directory, in two test crates, and its end-to-end tests in the
unpublished `cgp-log-slog-tests` crate under `crates/tests/`. Each test context holds its own
logger over its own capturing drain, so the tests share only the global logger that a
function without a receiver logs to.

## What the tests pin

- [`tests/unit-tests.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-slog/tests/unit-tests.rs):
  the level law of `AsSlogLevel` for every level type.
- [`tests/integration-tests.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-slog/tests/integration-tests.rs),
  running `#[handle_log]` functions under capturing drains, some behind `slog::LevelFilter`: a
  record's level, tag, module, file, line, message, and typed key-values, a value behind `Any`, an
  absent value, and an owned `String`, which compiles through the crate's `alloc` feature; each
  context recording its common fields, ahead of the call's own, to its own logger;
  a function without a receiver logging to the global logger; runtime levels, with the levels above
  the compile-time maximum dropped; an INFO call that a WARNING drain drops after its field and
  argument ran; `LogToSlog<true>` keeping a direct DEBUG call from a drain whose `is_enabled`
  rejects DEBUG, which the default `LogToSlog` passes on; and contexts wired to
  `LogToSlogComponents` with both getters beside it, whose default fields add none to calls with or
  without a receiver and whose `Fields` parameter adds the context's own.
- [`cgp-log-slog-tests`](https://github.com/contextgeneric/cgp-crates/tree/main/crates/tests/cgp-log-slog-tests),
  under `slog-term`'s full format, with a context that joins `DefaultNamespace` and wires the backend
  and `HasSlogLogger` by path: it prints a call as it prints `slog::info!` with the same message and
  key-value.

The tests pass in a debug and a release build: the runtime-level test takes its expected levels from
`slog`'s default maximum for the build, DEBUG or INFO. Mutations of the recheck's `is_enabled`, the
filter's level check, the order of the common and own fields, and the absent value's handling each
fail the test that claims that path. Without `HasSlogLogger`'s prefix, the end-to-end context, which
wires the getter at `@cgp.log.slog`, lacks the trait its `greet` call needs and fails to compile.

## What nothing tests

- **`slog`'s level features.** The filter follows the compile-time maximum they set, but a test would
  need a build with a feature on.

**Public material derived from this:** None yet.
