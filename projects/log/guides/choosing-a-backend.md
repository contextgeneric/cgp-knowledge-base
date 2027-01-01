# Choosing a backend and wiring it

Pick the backend for the logging library the application already uses, and wire its provider as the
context's log filter and both of its loggers. This guide covers that choice, the wiring forms,
removing a level, when a context needs `RECHECK`, and building against a local change. The design
behind it is in [../architecture.md](../architecture.md).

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

A backend is not needed to drop logging: wiring `IgnoreLog` as the filter and the loggers keeps
every call from running, and the [log providers](../../../cgp/reference/providers/log_providers.md)
describe it.

## The wiring forms

The simplest form wires a backend's aggregate provider at `@cgp.core.log`, in a context that joins
`DefaultNamespace`. The aggregate provider serves every level, adds no common field by default, and
takes the context's own provider of the common fields as its parameter:

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.log: LogToLogComponents,
    }
}
```

`@cgp.core.log: LogToLogComponents<RequestIdFields>` wires the context's own common fields, where
`RequestIdFields` stands for the application's `CommonLogFieldsGetter` provider.

A context that wires the backend as `<true>` names the logging components by their paths instead,
`@cgp.core.log.logger` for both loggers, `.filter`, and `.fields`, and wires the backend's two roles
in one entry:

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.log.[logger, filter]: LogToLog<true>,
        @cgp.core.log.fields: NoCommonLogFields,
    }
}
```

A context that wires a level's filter separately forwards only the logger's whole path, as [Removing
a level](#removing-a-level) shows, because a `.filter` entry beside its per-level entries fails with
`E0119`.

A context outside the namespace wires the bare keys instead, with one array key for the filter and
both loggers:

```rust
delegate_components! {
    App {
        [LoggerComponent, LoggerWithContextComponent, LogFilterComponent]: LogToLog,
        CommonLogFieldsGetterComponent: NoCommonLogFields,
    }
}
```

A context that joins the namespace cannot use a bare key for a logging component: its entry conflicts
with the namespace's route for that key, and the wiring fails with `E0119`.

`cgp-log-slog` also needs the context's logger, and a context whose functions without a receiver log
needs a global one. Both getters sit at `@cgp.log.slog`, outside the aggregate provider, so a
context wires them beside it:

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.log: LogToSlogComponents,
        @cgp.log.slog.SlogLoggerGetterComponent: UseField<Symbol!("slog_logger")>,
        @cgp.log.slog.GlobalSlogLoggerGetterComponent: GlobalLogger,
    }
}
```

`GlobalLogger` stands for a provider of the application's own that returns a
`&'static slog::Logger`, such as one kept in a `OnceLock`. The wiring imports each name it uses
from the module that holds it:

- **`cgp::core::log`:** the loggers', the filter's, and the common fields' keys, and
  `NoCommonLogFields`.
- **`cgp::core::field::impls`:** `UseField`.
- **The backend crate:** the providers, the aggregate providers, and the `slog` getter keys.

A path entry still names its component's key, so the context imports the key.

## Removing a level

Only the filter decides whether a call reaches the logger, so a context removes a level by wiring that
level's filter to `IgnoreLog` and keeps one logger entry for every level. In the namespace, the
context forwards the logger's whole path and wires the filter per level under
`@cgp.core.log.filter.LogFilterComponent`, whose last segment names the level:

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.log.logger: LogToTracing,
        @cgp.core.log.filter.LogFilterComponent.LevelTrace: IgnoreLog,
        @cgp.core.log.filter.LogFilterComponent.[LevelDebug, LevelInfo, LevelWarn, LevelError, AnyLogLevel]:
            LogToTracing,
        @cgp.core.log.fields: NoCommonLogFields,
    }
}
```

A context that wires the filter per level cannot also wire a path above those entries:
`@cgp.core.log.filter` or `@cgp.core.log` beside an entry under it fails with `E0119`, so such a
context does not use the aggregate provider.

Outside the namespace, the `open` statement dispatches the filter per level the same way, beside an
array key for both loggers:

```rust
delegate_components! {
    App {
        open LogFilterComponent;

        [LoggerComponent, LoggerWithContextComponent]: LogToTracing,
        @LogFilterComponent.LevelTrace: IgnoreLog,
        @LogFilterComponent.[LevelDebug, LevelInfo, LevelWarn, LevelError, AnyLogLevel]: LogToTracing,
        CommonLogFieldsGetterComponent: NoCommonLogFields,
    }
}
```

A TRACE call in either context skips its body, field expressions included, while the other levels
reach `tracing`. [Removing a level](../../../cgp/reference/components/can_log.md#removing-a-level)
says what stays: the bound on a logger for the level, and the call's code in an unoptimized build. A
context whose functions log at `AnyLogLevel` wires it like any level type, as the bracket group
does. Wiring cannot remove a call at `AnyLogLevel` per level, since its level is a value, so the
backend filters it at runtime.

## When a context needs `RECHECK`

Each backend's logger trusts the filter by default, so it needs the filter wired to the same backend.
Wire the backend as `<true>` for the logger when the filter is wired to another provider, or when
code calls `CanLog::log` or `CanLogWithContext::log_with_context` directly:

| Filter | Logger | Result |
|---|---|---|
| the backend | the backend | correct, and the default |
| `EnableLog` | the backend | wrong: `LogToTracing` records events that the subscribers' cached interest rejects, `LogToLog` records above `log`'s maximum level unless the logger filters by level, and `LogToSlog` records above `slog`'s compile-time maximum unless a drain filters by level |
| `EnableLog` | the backend as `<true>` | correct; the fields run before the backend's own check |
| `IgnoreLog` | any | nothing is logged |

## Testing the log under `tracing`

A test that captures what `LogToTracing` records stands alone in its test binary, which means in a
file of its own under `tests/`. A subscriber set by `tracing::subscriber::with_default` serves one
thread, and `tracing` keeps its decision on each call for the whole process. When a process has a
single subscriber, `tracing` takes that decision from the thread that logs the call first. If
another test makes the same call first, on a thread without a subscriber, the call is off for every
thread, and the capturing test misses its lines.

The loss can be too rare to notice: with the capturing test of the [payment
import](../../../examples/payment-import.md) beside the crate's other tests in one file, 5 of 3000
runs failed. `tracing::info!` loses lines in the same way without CGP. A test that needs no
library can wire a logger that writes into a field of the context, which any number of tests can
do at once.

## Building against a local change to `cgp`

The workspace names `cgp` by Git, so a local change to `cgp` reaches the backends through a
`--config` patch of that Git source, run from the repository's root, and the patched `Cargo.lock` is
not committed:

```sh
cargo test --workspace \
  --config "patch.'https://github.com/contextgeneric/cgp'.cgp.path='../cgp/crates/main/cgp'"
git restore Cargo.lock
```

**Public material derived from this:** the page on the logging backends of the planned
[`cgp-crates` project section](../../../website/projects/cgp-crates.md).
