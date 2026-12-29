# Crates and features

The `cgp` crate builds for a target without `std`, and its default features need neither `std` nor
`alloc`. This document says what the `alloc` feature adds, and what the error backends need.

## The `alloc` feature

The `alloc` feature turns on the parts that need an allocator, such as the
[`DebugError` and `DisplayError`](providers/error_providers.md) providers, and
[`LogValue`](traits/log_value.md) for `String` and `Box`. A `no_std` build without an allocator
leaves the feature off.

The error backends are separate crates with needs of their own: `cgp-error-anyhow` and
`cgp-error-std` need `alloc`, and `cgp-error-eyre` needs `std`.
[Their section](../../projects/error/README.md) documents them.

The `cgp-no-std-tests` crate builds the library for `x86_64-unknown-none`, with and without `alloc`,
so code that needs `std` or `alloc` by mistake fails that build. The [README of the test
suite](https://github.com/contextgeneric/cgp/blob/main/crates/tests/README.md) says how to run it.
