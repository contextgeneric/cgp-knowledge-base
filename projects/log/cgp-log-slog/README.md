# cgp-log-slog

`cgp-log-slog` sends a CGP context's log calls to a `slog::Logger` that the context gives it, as
records whose key-values carry the call's fields.

- **Source**:
  [`crates/log/cgp-log-slog/`](https://github.com/contextgeneric/cgp-crates/tree/main/crates/log/cgp-log-slog)
  in the `cgp-crates` repository, on `main`; see
  [which revision](../README.md#which-revision-these-documents-describe)
- **Crate**: `cgp-log-slog` 0.1.0, depending on `cgp` with its `alloc` feature and on `slog` 2.8.2
  with its default features
- **Tests**: the crate's unit and integration test crates, and the end-to-end crate
  `cgp-log-slog-tests`, which [testing.md](testing.md) lists

## What it provides

The crate exports `LogToSlog<const RECHECK: bool = false>`, the provider of the log filter and both
loggers; `LogToSlogComponents`, the aggregate provider that wires it and the common fields at
`@cgp.core.log`; `AsSlogLevel`, which maps the level types to `slog::Level`; the `HasSlogLogger`
getter and the `HasGlobalSlogLogger` component, through which a context gives the backend its
logger; and the filter's and the logger's functions, `enabled` and `record`.
[reference.md](reference.md) documents each.

`slog` passes loggers as values, so the context holds the logger, and the filter, which has no
context value, checks only `slog`'s compile-time maximum level. Without `slog`'s level features that
maximum is DEBUG in a debug build and INFO in a release build, as for `slog`'s own macros. The
logger's drains filter each record afterwards, so a call that a drain drops has already evaluated its
fields and arguments.

A context wires the provider for the filter and both loggers, the field that holds its logger, and
its common fields, and a context whose functions without a receiver log also wires
`HasGlobalSlogLogger`. In `DefaultNamespace` the aggregate provider wires the provider and the
common fields, and the getters sit beside it at `@cgp.log.slog`:

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.log: LogToSlogComponents,
        @cgp.log.slog.SlogLoggerGetterComponent: UseField<Symbol!("slog_logger")>,
    }
}
```

The crate's README runs this wiring as a doctest, with a logger over `slog::Discard`.

## A run

The [wiring above](#what-it-provides) serves this function, on a context with a field
`slog_logger: slog::Logger`:

```rust
#[cgp_fn]
#[handle_log]
pub fn serve(&self, port: u16) {
    log_debug!("opening the socket");
    log_info!(port = port; "listening");
}
```

The logger prints through `slog_term::FullFormat` over a `PlainSyncDecorator`, with
`o!("server" => "a")` as its own key-values. In a debug build, `app.serve(8080)` prints each line
after its time:

```text
DEBG opening the socket, server: a
INFO listening, port: 8080, server: a
```

A release build leaves out the first line, and a `log_trace!` call prints in neither build, by
`slog`'s default level features. When the drain filters at INFO in a debug build, the debug call
prints nothing but still computes its fields.

The decorator has to be a synchronized one: `slog_term::term_full()` gives a drain that is not
`Sync`, which `Logger::root` rejects with `E0277`, so it needs a `Mutex` around it.

## Who uses it

The ecosystem's projects do not wire it yet.

## The catalog

- [reference.md](reference.md): `LogToSlog`, `LogToSlogComponents`, `AsSlogLevel`, `HasSlogLogger`,
  `HasGlobalSlogLogger`, `enabled`, and `record`.
- [testing.md](testing.md): what the tests pin and what nothing tests.
- [issues.md](issues.md): open items.

**Public material derived from this:** the crate's README, which is its rustdoc front page, and the
page `cgp-log-slog` of the [`cgp-crates` project section](../../../website/projects/cgp-crates.md).
