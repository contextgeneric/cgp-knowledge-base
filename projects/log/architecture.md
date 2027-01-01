# Architecture of the logging backends

Each backend serves a context's log calls through one provider that plays two roles, filtering a
call and recording it, in the same way in every crate. This document states that shared design once,
so the per-crate references only record what differs. The components themselves, `CanFilterLog`,
`CanLog`, `CanLogWithContext`, and `HasCommonLogFields`, and the event they take are documented in
[cgp/](../../cgp/README.md): see [`CanLog` / `CanLogWithContext` /
`CanFilterLog`](../../cgp/reference/components/can_log.md),
[`HasCommonLogFields`](../../cgp/reference/components/has_common_log_fields.md),
[`LogEvent`](../../cgp/reference/types/log_event.md), and
[`LogValue`](../../cgp/reference/traits/log_value.md).

## The two roles

Every crate's provider implements the three provider traits, so a context wires the filter and both
loggers to it in one entry: `@cgp.core.log.[logger, filter]` in a context that joins
`DefaultNamespace`, or an array key over the three components outside it:

| Role | Implements | tracing | log | slog |
|---|---|---|---|---|
| Answer whether a call is wanted | `LogFilter<L>` | `LogToTracing` | `LogToLog` | `LogToSlog` |
| Record a call without a receiver | `Logger<L, LogEvent<'a>>` | `LogToTracing` | `LogToLog` | `LogToSlog` |
| Record a call with a receiver | `LoggerWithContext<L, LogEvent<'a>>` | `LogToTracing` | `LogToLog` | `LogToSlog` |

The magic macros ask the filter before they evaluate a call's fields and message, so a call the
filter rejects evaluates neither. What a filter can check depends on where the library keeps its
filter state. `tracing` and `log` keep it in global state, so their filters answer fully: a
callsite's cached interest and the subscriber for `tracing`, the maximum levels and the logger's
`enabled` for `log`. `slog` keeps its filter in a logger that the context holds, while the filter
lacks a context value, so `LogToSlog`'s filter checks only `slog`'s compile-time maximum level, and a
call that a drain drops has already evaluated its fields.

## The aggregate providers

Each crate also exports an aggregate provider that serves all of `@cgp.core.log`, so a context that
joins `DefaultNamespace` wires a backend in one entry, as `@cgp.core.log: LogToTracingComponents`.
Each is generic over the provider of the common fields, which defaults to `NoCommonLogFields`:

```rust
pub struct LogToTracingComponents<Fields = NoCommonLogFields>(PhantomData<Fields>);

delegate_components! {
    <Fields> LogToTracingComponents<Fields> {
        namespace DefaultNamespace;

        @cgp.core.log.[logger, filter]: LogToTracing,
        @cgp.core.log.fields: Fields,
    }
}
```

`LogToLogComponents` and `LogToSlogComponents` have the same shape. The design rests on these
choices:

- **It joins the namespace itself.** The context's lookup reaches the aggregate provider keyed by
  the component's own path, and the aggregate provider's `namespace` line routes that key to the
  path entries. Without that line, a context wired to it lacks every logging trait.
- **The fields are a parameter.** The aggregate provider takes the fields' provider as its
  parameter, as in `LogToLogComponents<RequestIdFields>`, because a whole-path forward straight to a
  backend would route `@cgp.core.log.fields` to the backend too, which does not implement it.
- **`RECHECK` stays at its default.** A context that needs the recheck wires the backend by its
  paths instead.
- **It covers the whole path.** An entry under `@cgp.core.log` beside it conflicts with it
  (`E0119`), so a context that wires a level's filter separately wires the backend by its paths.
- **`slog`'s getters stay outside it.** They sit at `@cgp.log.slog` and read the context's own
  loggers, so a context wires them beside `LogToSlogComponents`.

## The trusted logger and `RECHECK`

Each provider takes a const parameter, as in `LogToLog<const RECHECK: bool = false>`. By default the
logger trusts its caller to have asked the filter, as the magic macros do, and skips the checks its
library's own macros make before recording. Wired as `<true>`, the logger repeats them:

- **`LogToTracing<true>`** repeats the level filters and the callsite's interest, since
  `Event::dispatch` asks only the subscriber's `event_enabled`.
- **`LogToLog<true>`** repeats the static and global maximum levels, which `log`'s macros check
  before calling `Log::log`; the logger filters the record itself either way.
- **`LogToSlog<true>`** repeats the compile-time maximum level and asks the logger's `is_enabled`;
  the drains filter the record either way.

A context needs `<true>` when its filter is wired to another provider, such as `EnableLog`, or when
code calls `CanLog::log` or `CanLogWithContext::log_with_context` directly. The choice sits in the
wiring entry that picks the backend, so it needs neither another entry nor a bound on the context.

## Levels

Each crate maps `cgp-log`'s five level types and `AnyLogLevel` to its library's level through a
public trait of its own, `AsTracingLevel`, `AsLogLevel`, or `AsSlogLevel`, implemented for those six
types alone. Each trait states one law: for every level type `L`, `L` and `AnyLogLevel::from(L)` map
to the same library level, so a level chosen at runtime logs where a static call would. `cgp-log`
lacks a trait over its levels, because a backend impl over such a trait would overlap the backend's
impl for `AnyLogLevel` under coherence. A user maps a level type of their own to one backend by
implementing that backend's trait. `AsSlogLevel` maps `LevelWarn` to `Warning`, `slog`'s name for
WARN.

## Common fields

A context's [common fields](../../cgp/reference/components/has_common_log_fields.md) come first in
every record logged with a receiver, then the call's own fields. Each `LoggerWithContext` impl asks
`self`'s `with_common_log_values` for the values and records inside its continuation. A call without
a receiver lacks a context value: `LogToLog` and `LogToSlog` leave the common fields out, and
`LogToTracing` names them in the callsite and leaves them without values, because its callsite's
field names come from the context's `COMMON_LOG_KEYS` for every call.

A context therefore wires its common fields whenever it logs through `LogToTracing`, whose filter
needs the keys, or logs with a receiver through `LogToLog` or `LogToSlog`: at `@cgp.core.log.fields`
in `DefaultNamespace`, or by `CommonLogFieldsGetterComponent` outside it, to `NoCommonLogFields`
when it adds none.

## The library handles

Each backend reaches its library where the library keeps its handle. `LogToTracing` dispatches to
the current dispatcher and `LogToLog` to the global logger, so both serve functions without a
receiver like any other. `slog` passes loggers as values, so `cgp-log-slog` adds two components that
a context wires, both registered at `@cgp.log.slog` in `DefaultNamespace`:

- **`HasSlogLogger`**, a `#[cgp_getter]` trait with `slog_logger(&self) -> &slog::Logger`, required
  by the `LoggerWithContext` impl.
- **`HasGlobalSlogLogger`**, a `#[cgp_component]` trait with
  `global_slog_logger() -> &'static slog::Logger`, required by the `Logger` impl.

Each requirement sits on one impl, so a context wires `HasGlobalSlogLogger` only when its functions
without a receiver log through `LogToSlog`.

## Recording each value kind

Each backend converts a field's `LogPrimitive` to its library's typed path. `LogPrimitive` is
`#[non_exhaustive]`, so every backend keeps a fallback arm, which records the value itself through
`LogValue`'s `Display` supertrait; the backends leave the `Display` variant to that arm too, since it
records the same text, and so their tests reach it.

| Kind | tracing | log | slog |
|---|---|---|---|
| `Str`, `I64`, `U64`, `I128`, `U128`, `F64`, `Bool` | the matching `Value` | `kv::Value::from` | `emit_str`, `emit_i64`, and the other typed methods |
| `Error` | `&dyn Error`, which `record_error` receives | `kv::Value::from_dyn_error` | `emit_error` |
| `Debug` | `field::debug` | `kv::Value::from_dyn_debug` | `emit_arguments` of `{:?}` |
| `Display`, `Any`, and any later kind | `field::display` of the value | `kv::Value::from_dyn_display` of the value | `emit_arguments` of `{}` |
| `Absent`, from `LogOption(None)` | an empty slot: the callsite names the field, which stays without a value | the key left out | the key left out |

None of the backends recognises a type behind `Any`, so such a value is recorded through its
`Display`. `slog` takes only `&'static str` keys without its `dynamic-keys` feature, which
`cgp-log-slog` does not enable; the keys of `cgp-log-extra`'s `LogFields` are `&'static str`, so
they pass as they are.

Neither `log`'s nor `slog`'s traits can be implemented on `cgp-log-extra`'s types in a third crate,
so `cgp-log-log` and `cgp-log-slog` each wrap a record's fields in a local `KeyValues` type, which
implements `log::kv::Source` or `slog::KV` and borrows the fields for the call.

## Features and dependencies

Each crate depends on the `cgp` facade and on its one library through the workspace's
`[workspace.dependencies]`. `cgp-log-tracing` takes `tracing` and `tracing-core` 0.1 with `std`
only. `cgp-log-log` enables `log`'s `kv_std` feature, which brings `log`'s key-value API and its
typed path for errors, and with it the `value-bag` crate. `cgp-log-slog` takes `slog` 2.8 with its
default features. The crates allocate, so none is `no_std`; `cgp-log` and `cgp-log-extra` stay
`no_std`.

Each crate turns on `cgp`'s `alloc` feature, which gives `String` and `Box` their `LogValue` impls,
so a project that wires a backend logs `String` and `Box` values without turning the feature on
itself.

The libraries' level features keep working: `tracing`'s and `log`'s `max_level_*` features change
the static maximum levels that the backends' filters read, and `slog`'s change the compile-time
maximum that `LogToSlog` reads.

## Source

- [`crates/log/cgp-log-tracing/`](https://github.com/contextgeneric/cgp-crates/tree/main/crates/log/cgp-log-tracing)
- [`crates/log/cgp-log-log/`](https://github.com/contextgeneric/cgp-crates/tree/main/crates/log/cgp-log-log)
- [`crates/log/cgp-log-slog/`](https://github.com/contextgeneric/cgp-crates/tree/main/crates/log/cgp-log-slog)
- [`crates/core/cgp-log/src/`](https://github.com/contextgeneric/cgp/tree/main/crates/core/cgp-log/src):
  the loggers and the level types the providers implement and map
- [`crates/core/cgp-log-extra/src/`](https://github.com/contextgeneric/cgp/tree/main/crates/core/cgp-log-extra/src):
  the filter, the common fields, and the event and value types the providers implement and read

**Public material derived from this:** the crates' READMEs, and the `/cgp` skill's
[logging backends](https://github.com/contextgeneric/cgp-skills/blob/main/cgp/references/log-backends.md)
reference, and the page on the logging backends of the planned
[`cgp-crates` project section](../../website/projects/cgp-crates.md).
