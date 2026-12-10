# Testing cgp-log-log

The crate's tests sit in its `tests/` directory, in three test crates, and its end-to-end tests in
the unpublished `cgp-log-log-tests` crate under `crates/tests/`. `log::set_logger` may be
called once in a process, so the tests in one binary share one capturing logger, and each test reads
only the records of its own targets; `log`'s maximum level is global too, so the checks that set it
to INFO run in a binary of their own.

## What the tests pin

- [`tests/unit-tests.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-log/tests/unit-tests.rs):
  the level law of `AsLogLevel` for every level type.
- [`tests/integration-tests.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-log/tests/integration-tests.rs),
  running `#[handle_log]` functions under a capturing `Log` whose `enabled`, and so its `log`, rejects
  one target: a record's level, target, module path, file, line, message, and typed key-values, a
  value behind `Any`, an absent value, and an owned `String`, which compiles through the crate's
  `alloc` feature; the common fields ahead of the call's own, and none for a
  context without them; a function without a receiver; runtime levels; a call that the logger's
  `enabled` rejects, which evaluates none of its fields or arguments; and contexts wired to
  `LogToLogComponents`, whose default fields add none to calls with or without a receiver and whose
  `Fields` parameter adds the context's own.
- [`tests/max-level-tests.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-log/tests/max-level-tests.rs),
  under `log`'s maximum level of INFO: a DEBUG call that the filter's level check stops before its
  fields are evaluated, and `LogToLog<true>` dropping a direct DEBUG call that the default
  `LogToLog` passes to the logger.
- [`cgp-log-log-tests`](https://github.com/contextgeneric/cgp-crates/tree/main/crates/tests/cgp-log-log-tests),
  one test binary per check under `env_logger`, with a context that joins `DefaultNamespace` and
  wires the backend by path: its `warn,e2e::admitted=debug` directive prints a
  DEBUG call at the admitted target and drops one at another target before its field is evaluated,
  and it prints a call as it prints `log::info!` with the same target, message, and key-value.

Mutations of the filter's logger check, its maximum-level check, the recheck, the order of the
common and own fields, and a `log_with_context` that drops the common fields each fail the test that
claims that path; the logger-check mutation also fails
the `env_logger` directive test. Without `cgp`'s `alloc` feature in the manifest, a build of the
crate alone, as CI's per-crate job makes, fails to compile the integration tests on the owned
`String`. A workspace build still passes, because it takes the feature from the other backends.

## What nothing tests

- **`log`'s `max_level_*` features.** The filter checks `STATIC_MAX_LEVEL`, which the features set,
  but a test would need a build with a feature on.

**Public material derived from this:** None yet.
