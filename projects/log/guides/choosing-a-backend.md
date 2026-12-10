# Choosing a backend and wiring it

Pick the backend for the logging library the application already uses, and wire its provider for
both logging components. This guide covers that choice, the wiring forms, removing a level at
compile time, when a context needs `RECHECK`, and building against a local change. The design behind
it is in [../architecture.md](../architecture.md).

## Which backend

The three crates serve the same calls and differ in the library they record to:

- **`cgp-log-tracing`** suits an application that already uses `tracing` and its subscribers. Its
  filter decides before a call evaluates its fields, from the callsite's cached interest when every
  subscriber agrees, and subscribers filter by target, level, and field name, as `EnvFilter` does.
- **`cgp-log-log`** suits an application that installs a `log` logger, such as `env_logger`. Its
  filter also decides before the fields run, from the maximum levels and the logger's `enabled`, so a
  logger that drops a call by its target stops it early.
- **`cgp-log-slog`** suits an application that passes `slog` loggers around. The context holds its
  logger, so the filter decides only from `slog`'s compile-time maximum level, and a call that the
  logger's drains drop has already evaluated its fields, as under `slog`'s own macros.

A backend is not needed to drop logging: wiring `IgnoreLog` for both components removes every call,
and the [log providers](../../../cgp/reference/providers/log_providers.md) describe it.

## The wiring forms

The simplest form wires one backend for every level, with the context's common fields:

```rust
delegate_components! {
    App {
        [LoggerComponent, LogFilterComponent]: LogToLog,
        CommonLogFieldsGetterComponent: NoCommonLogFields,
    }
}
```

`cgp-log-slog` also needs the context's logger, and a context whose functions without a receiver log
needs a global one:

```rust
delegate_components! {
    App {
        [LoggerComponent, LogFilterComponent]: LogToSlog,
        SlogLoggerGetterComponent: UseField<Symbol!("slog_logger")>,
        GlobalSlogLoggerGetterComponent: GlobalLogger,
        CommonLogFieldsGetterComponent: NoCommonLogFields,
    }
}
```

`GlobalLogger` stands for a provider of the application's own that returns a
`&'static slog::Logger`, such as one kept in a `OnceLock`. The wiring keys of the logging components
and `NoCommonLogFields` come from `cgp::core::log`, `UseField` from `cgp::core::field::impls`, and the
providers and the `slog` getter keys from the backend crate.

## Removing a level at compile time

The `open` statement dispatches each component per level, so a context can wire one level to
`IgnoreLog` and the rest to a backend. `LogFilter` takes the level as its one parameter and `Logger`
the level and then the detail, so a key that names only the level covers every detail type of
`Logger` at that level, and one entry serves both components:

```rust
delegate_components! {
    App {
        open { LoggerComponent, LogFilterComponent };

        @[LogFilterComponent, LoggerComponent].LevelTrace: IgnoreLog,
        @[LogFilterComponent, LoggerComponent].[LevelDebug, LevelInfo, LevelWarn, LevelError, AnyLogLevel]:
            LogToTracing,
        CommonLogFieldsGetterComponent: NoCommonLogFields,
    }
}
```

A TRACE call in that context skips its body, field expressions included, while the other levels,
and a level chosen at runtime, reach `tracing`. A context whose functions log at `AnyLogLevel`
wires it like any level type. A call at `AnyLogLevel`
cannot be removed per level this way, since its level is a value; the backend filters it at runtime.

## When a context needs `RECHECK`

Each backend's logger trusts the filter by default, so it needs the filter wired to the same backend.
Wire the backend as `<true>` for the logger when the filter is wired to another provider, or when
code calls `CanLog::log` directly:

| Filter | Logger | Result |
|---|---|---|
| the backend | the backend | correct, and the default |
| `EnableLog` | the backend | wrong: `LogToTracing` records events that the subscribers' cached interest rejects, `LogToLog` records above `log`'s maximum level unless the logger filters by level, and `LogToSlog` records above `slog`'s compile-time maximum unless a drain filters by level |
| `EnableLog` | the backend as `<true>` | correct; the fields run before the backend's own check |
| `IgnoreLog` | any | nothing is logged |

## Building against a local change to `cgp`

The workspace names `cgp` by Git, so a local change to `cgp` reaches the backends through a
`--config` patch of that Git source, run from the repository's root, and the patched `Cargo.lock` is
not committed:

```sh
cargo test --workspace \
  --config "patch.'https://github.com/contextgeneric/cgp'.cgp.path='../cgp/crates/main/cgp'"
git restore Cargo.lock
```

**Public material derived from this:** None yet.
