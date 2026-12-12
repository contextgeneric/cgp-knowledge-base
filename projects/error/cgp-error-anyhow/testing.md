# Testing cgp-error-anyhow

The crate's own tests live in its `tests/` directory, and the tests that run all three backends side
by side live in the unpublished `cgp-error-tests`. Both run with the rest of the `cgp-crates`
workspace. Each file that wires a context also
asserts the wiring with `check_components!`, and checks at runtime what the raised and wrapped
errors print and whether the source survives.

## What the tests pin

These files cover this crate:

- [`anyhow_raise_and_wrap.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-anyhow/tests/integration/anyhow_raise_and_wrap.rs):
  `RaiseAnyhowError` as raiser and wrapper: an `io::Error` survives `downcast_ref` before and after
  wrapping, a `&'static str` and a `String` detail both wrap, and `{}` and `{:#}` print the
  outermost detail and the chain.
- [`anyhow_formatting.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-anyhow/tests/integration/anyhow_formatting.rs):
  `DebugAnyhowError` and `DisplayAnyhowError` dispatched per source and detail type with `open`: a
  `Debug`-only struct, a `String`, and a `&'static str` raise, the string's `Debug` form keeps its
  quotes, a formatted error has a one-link chain, and both wrappers stack.
- [`display_details.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/tests/cgp-error-tests/tests/integration/display_details.rs):
  the standard-error provider of each backend, `RaiseAnyhowError` here, wraps a `u32` and a type of
  the test's own that implements only `Display`, each printed as the outermost message above the
  raised `io::Error`.
- [`formatted_messages.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/tests/cgp-error-tests/tests/integration/formatted_messages.rs):
  the standard-error provider of each backend, `RaiseAnyhowError` here, under the one-line wiring: a
  message raises as its text with a one-link chain, and two messages wrap an `io::Error` as the
  outermost messages above it in `{:#}`.
- [`aggregate_wiring.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/tests/cgp-error-tests/tests/integration/aggregate_wiring.rs):
  each backend's aggregate, `UseAnyhowError` here, wired by `@cgp.core.error` in `DefaultNamespace`
  and by every bare key, serves `#[handle_error]` functions with and without a receiver: a wrapped
  `io::Error` prints the message, then the source, and a raised message prints its text alone.
- [`registered_kinds.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-anyhow/tests/integration/registered_kinds.rs):
  a type of the test crate's own, declared `IsUnimplemented` for both kind traits and given
  `IntoAnyhowError` and `IntoAnyhowContext` impls, raises and wraps through `RaiseAnyhowError` under
  the one-line wiring, beside an `io::Error` that still downcasts.
- [`namespace_wiring.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-anyhow/tests/integration/namespace_wiring.rs):
  the same providers wired by `@cgp.core.error.*` paths on a context that joins `DefaultNamespace`.
- [`generic_equivalents.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-anyhow/tests/integration/generic_equivalents.rs):
  `UseType<anyhow::Error>` with the generic `RaiseFrom` raises an `io::Error` exactly as the backend
  does, and re-raises an `anyhow::Error` through the reflexive `From`, which are the claims in
  [architecture.md](../architecture.md#what-a-backend-adds-over-the-generic-providers).
- The crate README's two examples, the aggregate in `DefaultNamespace` and a raiser routed per
  source type beside it, which run as the crate's doctests through its
  `#![doc = include_str!("../README.md")]`.
- [`swapping_backends.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/tests/cgp-error-tests/tests/integration/swapping_backends.rs):
  one provider generic over `CanRaiseError` and `CanWrapError` runs unchanged on an anyhow, an eyre,
  and a std context and produces the same messages from each.

## Downstream coverage

Hypershell, cgp-serde, and cgp-examples depend on the crate: the first two from crates.io, and
cgp-examples through its `[patch.crates-io]` section with the `cgp` repository's `main` branch.
Against `cgp` commit `adc616c`, the
four Hypershell tests, the tests of the four cgp-serde examples, and the three cgp-examples tests
passed, and every Hypershell target compiled. Which of their tests reach an error path is recorded in their own
testing documents.

## What nothing tests

- **Without `std`.** Nothing builds the crate for a target without `std`. The workspace never
  enables anyhow's `std` feature, so the tests do run anyhow in its `no_std` mode, but on a host
  that has `std`.
- **With anyhow's `std` feature.** Because the workspace never enables it, backtrace capture and
  anything else that feature changes are unexercised.
- **`{:?}` output.** The tests assert `{}` and `{:#}` but not the multi-line `Debug` form, which is
  anyhow's own.

**Public material derived from this:** None yet.
