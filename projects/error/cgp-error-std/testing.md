# Testing cgp-error-std

The crate's own tests live in its `tests/` directory, and the tests that run all three backends side
by side live in the unpublished `cgp-error-tests`. Both run with the rest of the `cgp-crates`
workspace.

## What the tests pin

These files cover this crate:

- [`std_raise_and_wrap.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-std/tests/integration/std_raise_and_wrap.rs):
  `RaiseBoxedStdError` as raiser and wrapper, including the wrapper impl: an `io::Error` survives
  `downcast_ref`, a `&'static str` and a `String` detail wrap, `check_components!` covers a `u32`
  detail, `{}`, `{:#}`, and `{:?}` print the detail and the chain, and the result downcasts to
  `WrapError`.
- [`std_formatting.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-std/tests/integration/std_formatting.rs):
  `DebugBoxedStdError` and `DisplayBoxedStdError` dispatched per type with `open`: a `Debug`-only
  struct raises a `StringError` with the formatted message, and both wrappers stack.
- [`std_wrap_error.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-std/tests/integration/std_wrap_error.rs):
  `WrapError` and `StringError` on their own: walking `source()` down a three-level chain yields
  each message exactly once, `{:#}` and `{:?}` print the joined chain, and `StringError` prints
  unquoted.
- [`formatted_messages.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/tests/cgp-error-tests/tests/integration/formatted_messages.rs):
  the standard-error provider of each backend, `RaiseBoxedStdError` here, under the one-line wiring:
  a message raises as a `StringError` holding its text, and two messages wrap an `io::Error` as the
  outermost messages above it in `{:#}`.
- [`aggregate_wiring.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/tests/cgp-error-tests/tests/integration/aggregate_wiring.rs):
  each backend's aggregate, `UseBoxedStdError` here, wired by `@cgp.core.error` in
  `DefaultNamespace` and by every bare key, serves `#[handle_error]` functions with and without a
  receiver: a wrapped `io::Error` prints the message, then the source, and a raised message prints
  its text alone.
- [`display_details.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/tests/cgp-error-tests/tests/integration/display_details.rs):
  the standard-error provider of each backend, `RaiseBoxedStdError` here, wraps a `u32` and a type
  of the test's own that implements only `Display`, each printed as the outermost message above the
  raised `io::Error`.
- [`swapping_backends.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/tests/cgp-error-tests/tests/integration/swapping_backends.rs):
  the same generic provider on a std context as on the anyhow and eyre ones.
- The crate README's two examples, the aggregate in `DefaultNamespace` and a raiser routed per
  source type beside it, which run as the crate's doctests through its
  `#![doc = include_str!("../README.md")]`.

## What nothing tests

- **Without `std`.** Nothing builds the crate for a target without `std`; the `no_std` claim rests
  on its source, which uses only `core` and `alloc`.
- **Conversion into another backend.** Nothing converts a boxed error into an `anyhow::Error` or
  `eyre::Report` to confirm those reporters print the chain once; the chain walk in
  `std_wrap_error.rs` is the same traversal they perform.
- **Downstream use.** No project wires the crate.

**Public material derived from this:** None yet.
