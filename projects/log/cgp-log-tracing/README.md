# cgp-log-tracing

`cgp-log-tracing` sends a CGP context's log calls to `tracing`, with a registered callsite for each
log site, so subscribers filter the calls by target, level, and field name and cache their decisions
as they do for `tracing`'s own macros.

- **Source**:
  [`crates/log/cgp-log-tracing/`](https://github.com/contextgeneric/cgp-crates/tree/main/crates/log/cgp-log-tracing)
  in the `cgp-crates` repository, on `main`; see
  [which revision](../README.md#which-revision-these-documents-describe)
- **Crate**: `cgp-log-tracing` 0.1.0, depending on `cgp` with its `alloc` feature, and on `tracing`
  0.1.44 and `tracing-core` 0.1.36, both with `std` and without their other default features
- **Tests**: the crate's unit, integration, and interest-cache test crates, and the end-to-end
  crate `cgp-log-tracing-tests`, which [testing.md](testing.md) lists

## What it provides

The crate exports `LogToTracing<const RECHECK: bool = false>`, the provider of the log filter and
both loggers, `LogToTracingComponents`, the aggregate provider that wires it and the common fields
at `@cgp.core.log`, and `AsTracingLevel`, which maps the level types to `tracing::Level`. Its
helpers are public items too, so its tests reach them: the callsite map and its functions, the
cached interest and the decision it makes, and the filter's and the logger's functions.
[reference.md](reference.md) documents each.

`tracing`'s macros declare a static callsite at each call, and a subscriber registers each callsite
once and caches its interest there. The magic macros declare a `static LogSite` holding only
constants, so the backend keeps the callsites in a map of its own, keyed by the site's address and an
identity of the context's common keys, and builds one callsite per level on the first call at that
level. A call that every subscriber rejects then costs a map lookup and a read of the cached interest.

A context wires the provider for the filter and both loggers, and its common fields, which the
callsites name; in `DefaultNamespace`, through the aggregate provider:

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.log: LogToTracingComponents,
    }
}
```

The crate's README runs this wiring as a doctest, with a `#[handle_log]` function that logs at INFO.

## A run

The [wiring above](#what-it-provides) serves this function:

```rust
#[cgp_fn]
#[handle_log]
pub fn serve(&self, port: u16) {
    log_debug!("opening the socket");
    log_info!(port = port; "listening");
}
```

In a program named `server`, with `tracing_subscriber::fmt().without_time().init()` in `main`,
`App.serve(8080)` prints one line, since the subscriber's default level is INFO:

```text
 INFO server: listening port=8080
```

Under an `EnvFilter`, `debug` and `server=debug` each admit both calls, `[{port}]=info` admits the
second alone, and `warn` admits neither. A debug call whose field calls a function runs that
function only under a filter that admits the call.

## Who uses it

The ecosystem's projects do not wire it yet.

## The catalog

- [reference.md](reference.md): `LogToTracing`, `LogToTracingComponents`, `AsTracingLevel`, the
  filter's and the logger's functions, the callsite map, and the cached interest.
- [testing.md](testing.md): what the tests pin and what nothing tests.
- [issues.md](issues.md): open items.

**Public material derived from this:** the crate's README, which is its rustdoc front page, and the
page `cgp-log-tracing` of the [`cgp-crates` project
section](../../../website/projects/cgp-crates.md).
