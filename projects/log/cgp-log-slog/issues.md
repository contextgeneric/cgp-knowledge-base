# cgp-log-slog issues

The crate has no open defects. One known limitation follows from `slog`'s design:

- **Fields run for dropped calls.** The filter has no context value, so it cannot ask the context's
  logger, and a call that the logger's drains drop has already evaluated its fields and arguments,
  as under `slog`'s own macros. `LogToSlog<true>` asks the logger's `is_enabled` before it builds the
  record, but only after the fields ran.

Its use of `slog`'s hidden interfaces is recorded in the project README's
[confirmed gaps](../README.md#confirmed-gaps).

**Public material derived from this:** None yet.
