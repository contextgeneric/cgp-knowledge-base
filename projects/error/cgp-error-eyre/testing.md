# Testing cgp-error-eyre

The crate's own tests live in its `tests/` directory, and the tests that run all three backends side
by side live in the unpublished `cgp-error-tests`. Both run with the rest of the `cgp-crates`
workspace. No test in either crate calls `eyre::set_hook`, so every eyre test also checks that the
crate's `auto-install` feature supplies a handler: with the feature removed, every test that builds
an eyre report fails with the handler panic.

## What the tests pin

These files cover this crate:

- [`eyre_raise_and_wrap.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-eyre/tests/integration/eyre_raise_and_wrap.rs):
  `RaiseEyreError` as raiser and wrapper: an `io::Error` survives `downcast_ref` before and after
  wrapping, `{}` and `{:#}` print the outermost detail and the chain, and `{:?}` begins with the
  default handler's numbered `Caused by:` form. The `{:?}` check matches a prefix because the
  handler appends a `Location:` section, and a backtrace when `RUST_BACKTRACE` or
  `RUST_LIB_BACKTRACE` is set.
- [`eyre_location.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-eyre/tests/integration/eyre_location.rs):
  the `Location:` a report records is the line that called `raise_error`, through plain, `open`, and
  namespace-path wiring, for each of the three raisers and for the generic `RaiseFrom` over
  `UseType<eyre::Report>`, and wrapping keeps it. With the `#[track_caller]` removed from
  `raise_error`, the test fails with a location inside `raise_eyre_error.rs`.
- [`eyre_message_location.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-eyre/tests/integration/eyre_message_location.rs):
  a formatted message raised through `RaiseEyreError` records the line that called `raise_error`,
  and also when `raise_error_with_context` raises it through `RaiseErrorWithoutContext`, and
  wrapping with a message keeps it. With the `#[track_caller]` removed from
  `IntoEyreReport::into_eyre_report`, this test and `eyre_location.rs` fail with a location inside
  `raise_eyre_error.rs`; removed from `CanRaiseErrorWithContext::raise_error_with_context`, the
  forwarded case fails with a location inside `cgp-error`'s `providers.rs`.
- [`formatted_messages.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/tests/cgp-error-tests/tests/integration/formatted_messages.rs):
  the standard-error provider of each backend, `RaiseEyreError` here, under the one-line wiring: a
  message raises as its text with a one-link chain, and two messages wrap an `io::Error` as the
  outermost messages above it in `{:#}`.
- [`aggregate_wiring.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/tests/cgp-error-tests/tests/integration/aggregate_wiring.rs):
  each backend's aggregate, `UseEyreError` here, wired by `@cgp.core.error` in `DefaultNamespace`
  and by every bare key, serves `#[handle_error]` functions with and without a receiver: a wrapped
  `io::Error` prints the message, then the source, and a raised message prints its text alone.
- [`eyre_formatting.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-eyre/tests/integration/eyre_formatting.rs):
  `DebugEyreError` and `DisplayEyreError` dispatched per type with `open`: a `Debug`-only struct and
  a `String` raise, a formatted report has a one-link chain, and both wrappers stack.
- [`display_details.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/tests/cgp-error-tests/tests/integration/display_details.rs):
  the standard-error provider of each backend, `RaiseEyreError` here, wraps a `u32` and a type of
  the test's own that implements only `Display`, each printed as the outermost message above the
  raised `io::Error`.
- [`swapping_backends.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/tests/cgp-error-tests/tests/integration/swapping_backends.rs):
  the same generic provider on an eyre context as on the anyhow and std ones.
- The crate README's two examples, the aggregate in `DefaultNamespace` and a raiser routed per
  source type beside it, which run as the crate's doctests through its
  `#![doc = include_str!("../README.md")]`.

## What nothing tests

- **A custom handler.** Nothing installs one, so the interaction with `set_hook` rests on eyre's
  source and on a probe in which `set_hook` returned an error after the first report.
- **Downstream use.** No project wires the crate.

**Public material derived from this:** None yet.
