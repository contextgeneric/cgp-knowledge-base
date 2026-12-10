# Testing cgp-log-log

The crate's tests sit in its `tests/` directory, in three test crates. `log::set_logger` may be
called once in a process, so the tests in one binary share one capturing logger, and each test reads
only the records of its own targets; `log`'s maximum level is global too, so the checks that set it
to INFO run in a binary of their own.

## What the tests pin

- [`tests/unit-tests.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-log/tests/unit-tests.rs):
  the level law of `AsLogLevel` for every level type.
- [`tests/integration-tests.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-log/tests/integration-tests.rs),
  running `#[handle_log]` functions under a capturing `Log` whose `enabled`, and so its `log`, rejects
  one target: a record's level, target, module path, file, line, message, and typed key-values, a
  value behind `Any`, and an absent value; a 40-field call; two contexts sharing a site with their
  own common fields; a function without a receiver; runtime levels; and a call that the logger's
  `enabled` rejects, which evaluates none of its fields or arguments.
- [`tests/max-level-tests.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-log/tests/max-level-tests.rs),
  under `log`'s maximum level of INFO: a DEBUG call that the filter's level check stops before its
  fields are evaluated, and `LogToLog<true>` dropping a direct DEBUG call that the default
  `LogToLog` passes to the logger.

Mutations of the filter's logger check, its maximum-level check, the recheck, and the order of the
common and own fields each fail the test that claims that path.

## What nothing tests

- **A real logger.** The tests use a capturing `Log`, which shows what reaches `log`, not how a real
  logger such as `env_logger` filters or prints the records.
- **`log`'s `max_level_*` features.** The filter checks `STATIC_MAX_LEVEL`, which the features set,
  but a test would need a build with a feature on.

**Public material derived from this:** None yet.
