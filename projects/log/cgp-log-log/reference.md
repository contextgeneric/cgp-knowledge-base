# cgp-log-log reference

The crate's provider `LogToLog` serves both logging components through `log`'s global logger, and
its work is in two public functions, `enabled` for the filter and `record` for the logger.

## `LogToLog`

`LogToLog` filters a log call by `log`'s maximum levels and the global logger's `enabled`, and
records it as a `log::Record`.

### Definition

```rust
pub struct LogToLog<const RECHECK: bool = false>;

#[cgp_impl(LogToLog<RECHECK>)]
impl<L, const RECHECK: bool> LogFilter<L>
where
    L: AsLogLevel,
{ ... }

#[cgp_impl(LogToLog<RECHECK>)]
impl<'a, L, const RECHECK: bool> Logger<L, LogEvent<'a>>
where
    L: AsLogLevel,
{ ... }

#[cgp_impl(LogToLog<RECHECK>)]
#[uses(HasCommonLogFields)]
impl<'a, L, const RECHECK: bool> Logger<L, LogEventWithContext<'a, Self>>
where
    L: AsLogLevel,
{ ... }
```

### Behavior

The filter answers [`enabled`](#enabled-and-record) for the call's level and its site's target, and
ignores the keys. The logger calls [`record`](#enabled-and-record); for `LogEventWithContext` it
records inside the context's `with_common_log_values`, so the common fields come first, and for
`LogEvent` it records the call's own fields alone.

A record's level is the call's, its target, module path, file, and line are the site's, its
arguments are the call's `format_args!`, and its key-values follow the
[value table](../architecture.md#recording-each-value-kind): an error reaches a visitor's
`visit_borrowed_error`, whose default forwards it to `visit_any`, and a `Display`, `Debug`, or `Any`
value reaches `visit_any` as its text.

### Context dependencies

`HasCommonLogFields`, for the `LogEventWithContext` impl only; the filter and the `LogEvent` impl
need nothing from the context.

## `AsLogLevel`

`AsLogLevel` gives the `log::Level` of a level type.

### Definition

```rust
pub trait AsLogLevel {
    fn log_level(&self) -> Level;
}
```

It is implemented for `LevelTrace` to `LevelError`, mapped to `Level::Trace` to `Level::Error`, and
for `AnyLogLevel`, by its variant.

### Behavior

The trait states the [level law](../architecture.md#levels): a level type and its `AnyLogLevel` map
to the same `log` level. A user implements it for a level type of their own.

### Context dependencies

None.

## `enabled` and `record`

`enabled` is the filter's decision, and `record` sends a record to the global logger.

### Definition

```rust
pub fn enabled(level: Level, target: &str) -> bool;

pub fn record<const RECHECK: bool>(
    level: Level,
    common_keys: &[&'static str],
    common: &[&dyn LogValue],
    event: LogEvent<'_>,
);
```

### Behavior

`enabled` returns `true` exactly when `level` is within `log::STATIC_MAX_LEVEL` and `log::max_level()`
and the global logger's `enabled` admits metadata of that level and target; it asks the logger only
when both levels pass.

`record` builds the record and passes it to `log::logger().log`. As `RECHECK` it first returns
without recording when the level exceeds either maximum, the check `log`'s own macros make before
calling `Log::log`; either way the logger filters the record it receives. Its precondition is that
`common` holds one value per key in `common_keys`, which a debug build checks. The key-values are a
private `KeyValues` type that implements `log::kv::Source` over the common and own fields, and an
absent value leaves its key out.

### Context dependencies

None; the providers call them.

## Source

- [`src/provider.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-log/src/provider.rs):
  `LogToLog`
- [`src/levels.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-log/src/levels.rs):
  `AsLogLevel`
- [`src/record.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-log/src/record.rs):
  `enabled`, `record`, and the key-value source

**Public material derived from this:** the crate's README, and the item docs in its source.
