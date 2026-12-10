# cgp-log-slog reference

The crate's provider `LogToSlog` serves the log filter and both loggers through a `slog::Logger`
that the context gives it, through `HasSlogLogger` from a function with a receiver and
`HasGlobalSlogLogger` from one without. Its work is in two public functions, `enabled` for the
filter and `record` for the logger.

## `LogToSlog`

`LogToSlog` filters a log call by `slog`'s compile-time maximum level, and records it to the
context's logger as a `slog::Record`.

### Definition

```rust
pub struct LogToSlog<const RECHECK: bool = false>;

#[cgp_impl(LogToSlog<RECHECK>)]
impl<L, const RECHECK: bool> LogFilter<L>
where
    L: AsSlogLevel,
{ ... }

#[cgp_impl(LogToSlog<RECHECK>)]
#[uses(HasGlobalSlogLogger)]
impl<'a, L, const RECHECK: bool> Logger<L, LogEvent<'a>>
where
    L: AsSlogLevel,
{ ... }

#[cgp_impl(LogToSlog<RECHECK>)]
#[uses(HasSlogLogger, HasCommonLogFields)]
impl<'a, L, const RECHECK: bool> LoggerWithContext<L, LogEvent<'a>>
where
    L: AsSlogLevel,
{ ... }
```

### Behavior

The filter answers [`enabled`](#enabled-and-record) for the call's level, and ignores the site and
the keys. Both loggers call [`record`](#enabled-and-record): `log_with_context` with `self`'s
`slog_logger()` and inside its `with_common_log_values`, so the common fields come first, and `log`
with `global_slog_logger()` and the call's own fields alone.

A record carries the call's level and message, the site's target as its tag, and the site's module,
file, and line. Its column is 0, since a `LogSite` lacks a column, and its function is empty, as
`slog`'s own macros leave it. Its key-values follow the
[value table](../architecture.md#recording-each-value-kind): an integer, float, boolean, or string
reaches its typed `Serializer` method, `I128` and `U128` through `emit_i128` and `emit_u128`, an error
reaches `emit_error`, and every other value reaches `emit_arguments` as its text.

### Context dependencies

`HasSlogLogger` and `HasCommonLogFields` for the `LoggerWithContext` impl, and
`HasGlobalSlogLogger` for the `Logger` impl; the filter needs nothing from the context.

## `LogToSlogComponents`

`LogToSlogComponents` serves all of `@cgp.core.log` through `LogToSlog` and a provider of the common
fields, for a context that joins `DefaultNamespace`.

### Definition

```rust
pub struct LogToSlogComponents<Fields = NoCommonLogFields>(PhantomData<Fields>);

delegate_components! {
    <Fields> LogToSlogComponents<Fields> {
        namespace DefaultNamespace;

        @cgp.core.log.[logger, filter]: LogToSlog,
        @cgp.core.log.fields: Fields,
    }
}
```

### Behavior

The aggregate provider joins `DefaultNamespace` itself and routes the filter and both loggers to
`LogToSlog` with its default `RECHECK`, and the common fields to `Fields`, `NoCommonLogFields`
unless the context names its own. The [architecture](../architecture.md#the-aggregate-providers)
gives the reasons. An entry under `@cgp.core.log` beside it fails with `E0119`, so a context that
needs `LogToSlog<true>` or wires a level's filter separately wires `LogToSlog` by its paths. It
leaves out `HasSlogLogger` and `HasGlobalSlogLogger`, which a context wires beside it at
`@cgp.log.slog`.

### Context dependencies

Those of `LogToSlog`, and those of `Fields`.

## `AsSlogLevel`

`AsSlogLevel` gives the `slog::Level` of a level type.

### Definition

```rust
pub trait AsSlogLevel {
    fn slog_level(&self) -> Level;
}
```

It is implemented for `LevelTrace`, `LevelDebug`, `LevelInfo`, `LevelWarn`, and `LevelError`, mapped
to `Level::Trace`, `Level::Debug`, `Level::Info`, `Level::Warning`, and `Level::Error`, and for
`AnyLogLevel`, by its variant. `slog`'s `Critical` lacks a level type that maps to it.

### Behavior

The trait states the [level law](../architecture.md#levels): a level type and its `AnyLogLevel` map
to the same `slog` level. A user implements it for a level type of their own.

### Context dependencies

None.

## `HasSlogLogger`

`HasSlogLogger` gives the logger that a context's calls with a receiver log to.

### Definition

```rust
#[cgp_getter]
#[prefix(@cgp.log.slog in DefaultNamespace)]
pub trait HasSlogLogger {
    fn slog_logger(&self) -> &Logger;
}
```

### Behavior

As a `#[cgp_getter]` component, with provider trait `SlogLoggerGetter` and key
`SlogLoggerGetterComponent`, it is wired to `UseField<Symbol!("slog_logger")>` or another field, or
implemented by hand. Its path in `DefaultNamespace` is `@cgp.log.slog`, so a context there wires it
as `@cgp.log.slog.SlogLoggerGetterComponent`. A child logger built with `slog`'s `new` carries its
own key-values, which the logger passes to its drain beside every record.

### Context dependencies

None.

## `HasGlobalSlogLogger`

`HasGlobalSlogLogger` gives the logger that a context's calls without a receiver log to.

### Definition

```rust
#[cgp_component(GlobalSlogLoggerGetter)]
#[prefix(@cgp.log.slog in DefaultNamespace)]
pub trait HasGlobalSlogLogger {
    fn global_slog_logger() -> &'static Logger;
}
```

### Behavior

The method lacks a receiver, so its provider returns a logger the program keeps for its whole run,
such as one in a `OnceLock`. The crate leaves that provider to the application, which a context in
`DefaultNamespace` wires as `@cgp.log.slog.GlobalSlogLoggerGetterComponent`. Only the `Logger` impl
of `LogToSlog` requires it, so a context whose functions without a receiver do not log through
`LogToSlog` leaves it unwired.

### Context dependencies

None.

## `enabled` and `record`

`enabled` is the filter's decision, and `record` sends a record to a logger.

### Definition

```rust
pub fn enabled(level: Level) -> bool;

pub fn record<const RECHECK: bool>(
    level: Level,
    logger: &Logger,
    common_keys: &[&'static str],
    common: &[&dyn LogValue],
    event: LogEvent<'_>,
);
```

### Behavior

`enabled` returns whether `level` is within `slog::__slog_static_max_level()`, the hidden function
behind `slog`'s macros' own check; `slog` does not expose the level as a constant.

`record` builds `RecordLocation`, `RecordStatic`, and the record on the stack and passes the record
to `logger.log`. As `RECHECK` it first returns without recording when `enabled` rejects the level or
the logger's `is_enabled` does; either way the logger's drains filter the record. Its precondition is
that `common` holds one value per key in `common_keys`, which a debug build checks. The key-values are
a private `KeyValues` type that implements `slog::KV` over the common and own fields, and an absent
value emits nothing.

### Context dependencies

None; the providers call them.

## Source

- [`src/provider.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-slog/src/provider.rs):
  `LogToSlog`
- [`src/components.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-slog/src/components.rs):
  `LogToSlogComponents`
- [`src/levels.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-slog/src/levels.rs):
  `AsSlogLevel`
- [`src/loggers.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-slog/src/loggers.rs):
  `HasSlogLogger` and `HasGlobalSlogLogger`
- [`src/record.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-slog/src/record.rs):
  `enabled`, `record`, and the key-values

**Public material derived from this:** the crate's README, and the item docs in its source.
