# cgp-log-log

`cgp-log-log` sends a CGP context's log calls to the `log` crate's global logger, as records whose
key-values carry the call's fields.

- **Source**:
  [`crates/log/cgp-log-log/`](https://github.com/contextgeneric/cgp-crates/tree/main/crates/log/cgp-log-log)
  in the `cgp-crates` repository, on `main`; see
  [which revision](../README.md#which-revision-these-documents-describe)
- **Crate**: `cgp-log-log` 0.1.0, depending on `cgp` with its `alloc` feature and on `log` 0.4.35
  with its `kv_std` feature
- **Tests**: the crate's unit, integration, and maximum-level test crates, and the end-to-end crate
  `cgp-log-log-tests`, which [testing.md](testing.md) lists

## What it provides

The crate exports `LogToLog<const RECHECK: bool = false>`, the provider of the log filter and both
loggers, `LogToLogComponents`, the aggregate provider that wires it and the common fields at
`@cgp.core.log`, `AsLogLevel`, which maps the level types to `log::Level`, and the filter's and the
logger's functions, `enabled` and `record`. [reference.md](reference.md) documents each.

The filter checks `log`'s static and global maximum levels and then asks the global logger's
`enabled`, as `log`'s `log_enabled!` macro does, so a logger that drops a call by its target stops
it before its fields are evaluated. The logger builds a `log::Record` with the site's target, module
path, file, and line, the call's message as its arguments, and the fields as its key-values, the
context's common fields first.

A context wires the provider for the filter and both loggers, and its common fields when it logs with
a receiver; in `DefaultNamespace`, through the aggregate provider:

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.log: LogToLogComponents,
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

In a program named `server`, with `env_logger::builder().format_timestamp(None).init()` in `main`
and `env_logger`'s feature `kv`, `App.serve(8080)` prints under `RUST_LOG=debug`:

```text
[DEBUG server] opening the socket
[INFO  server] listening port=8080
```

Without the feature `kv`, `env_logger` leaves the fields out, so the second line ends after
`listening`. Under `RUST_LOG=info`, only the second line appears, and a field of the debug call is
not computed.

## Who uses it

The ecosystem's projects do not wire it yet.

## The catalog

- [reference.md](reference.md): `LogToLog`, `LogToLogComponents`, `AsLogLevel`, `enabled`, and
  `record`.
- [testing.md](testing.md): what the tests pin and what nothing tests.
- [issues.md](issues.md): open items.

**Public material derived from this:** the crate's README, which is its rustdoc front page, and the
page `cgp-log-log` of the [`cgp-crates` project section](../../../website/projects/cgp-crates.md).
