# `CanLog`, `CanLogWithContext`, `CanFilterLog`

`CanLog<Level, Detail>` and `CanLogWithContext<Level, Detail>` record a log call's detail at a
level, the first for a call without a receiver and the second for a call with one, and their
companion `CanFilterLog<Level>` answers whether a call at that level is wanted before the call
builds its detail. A context wires them per level, so generic code logs without naming a logging
library, and wiring a level's filter to [`IgnoreLog`](../providers/log_providers.md) removes that
level's calls at compile time.

## Purpose

`CanLog` separates the code that logs from the library that records the log. A function bounded on
`CanLog<LevelInfo, LogEvent<'a>>` passes its call's site, message, and fields to whatever provider
its context wires, such as a backend for `tracing`, `log`, or `slog`, a capturing provider in a
test, or `IgnoreLog`. All three traits dispatch on the [level type](../types/log_levels.md), so one
context can send each level to a different provider.

`CanLogWithContext` records a call made in a function with a receiver and gives the provider the
calling context as `&self`, from which it reads such values as the context's
[common fields](has_common_log_fields.md). A provider that needs the context implements only
`CanLogWithContext`'s provider trait, so the compiler rejects a wiring that would route a call
without a receiver to it. A provider that implements only `CanLog`'s provider trait serves the calls
with a receiver too, once the context wires
[`LogWithoutContext`](../providers/log_providers.md), which hands them to `CanLog`.

`CanFilterLog` keeps a rejected call cheap. A call asks `log_enabled` first and builds its fields
and message only when the answer is `true`, so a field expression with a cost or a side effect runs
only for a wanted event, as in the `log` and `tracing` macros. The filter is a component of its own,
so it does not take a detail type, and a function bounds one filter per level whatever detail it
passes.

## Definition

The three traits are `#[cgp_component]`s, each registered at a path in `DefaultNamespace`.
`CanLog` and `CanFilterLog` lack a receiver, so a function without `self` logs too, and
`CanLogWithContext` takes `&self`:

```rust
#[cgp_component(Logger)]
#[prefix(@cgp.core.log.logger in DefaultNamespace)]
pub trait CanLog<Level, Detail> {
    fn log(level: Level, detail: Detail);
}

#[cgp_component(LoggerWithContext)]
#[prefix(@cgp.core.log.logger in DefaultNamespace)]
pub trait CanLogWithContext<Level, Detail> {
    fn log_with_context(&self, level: Level, detail: Detail);
}

#[cgp_component(LogFilter)]
#[prefix(@cgp.core.log.filter in DefaultNamespace)]
pub trait CanFilterLog<Level> {
    fn log_enabled(level: &Level, site: &'static LogSite, keys: &[&'static str]) -> bool;
}
```

The traits share these conventions:

- **The provider traits are `Logger`, `LoggerWithContext`, and `LogFilter`**, wired with the keys
  `LoggerComponent`, `LoggerWithContextComponent`, and `LogFilterComponent`. `LogFilter` takes the
  level after the context, and both loggers take the level and then the detail. A per-level key that
  names only the level, as `@LoggerComponent.LevelInfo`, therefore covers every detail type, and
  `@[LogFilterComponent, LoggerComponent, LoggerWithContextComponent].LevelInfo` wires all three
  components at one level.
- **Each has a path in `DefaultNamespace`**, which [`#[prefix]`](../attributes/prefix.md) registers.
  Both loggers are under `@cgp.core.log.logger` and the filter under `@cgp.core.log.filter`, beside
  [`HasCommonLogFields`](has_common_log_fields.md) under `@cgp.core.log.fields`, so a context that
  joins the namespace wires each role by its path.
- **The filter takes the call's static site and its field keys.** A backend that keeps state per
  call site keys it by the [`LogSite`](../types/log_event.md)'s address, and a backend whose library
  names a call's fields in static metadata, as `tracing` does, builds that metadata from the keys at
  the first check. The method's doc comment states the precondition that every call at one site
  passes the same keys.
- **The level moves into the logger**, so `log_enabled` borrows it.
- **The details are open.** `Detail` is any type. A magic macro passes a
  [`LogEvent`](../types/log_event.md), to `CanLogWithContext` from a function with a receiver and to
  `CanLog` from one without.

`CanLog`, `CanLogWithContext`, and `CanFilterLog` are in the prelude, while their provider traits
and component keys are not. The loggers' provider traits and keys come from `cgp::core::log`, the
`cgp-log` crate, as do the level types other than `AnyLogLevel`. `LogFilter` and its key come from
`cgp::core::log_extra`, the `cgp-log-extra` crate.

## Behavior

The filter and the loggers state one law between them in their doc comments, assumed from how the
logging libraries' own entry points behave: if `log_enabled` returns `false` for a level and site,
`log` or `log_with_context` at that level and site records nothing, and after a `true`, the logger
records only what the backend's own filters admit. A call therefore checks the filter, then builds
the detail and calls the logger inside the `if`, here `log` for a call without a receiver:

```rust
if Context::log_enabled(&LevelInfo, &SITE, &KEYS) {
    let fields = LogFields::new(&KEYS, &[&port]);
    Context::log(LevelInfo, LogEvent { site: &SITE, message: format_args!("listening"), fields });
}
```

A backend may trust that check in its loggers and skip its library's own checks, so a filter wired
to another provider, or a direct call of a logger without the check, can record what the library
would reject. A backend that offers a rechecking form, such as a `RECHECK` const parameter, keeps
such a context correct.

`IgnoreLog` and `EnableLog` follow the law trivially: `IgnoreLog` answers `false` and records
nothing through either logger, and `EnableLog` answers `true` for a logger that filters for itself.
`LogWithoutContext` records only through the context's `CanLog`, so it keeps the law whenever that
logger does.

A context outside the namespace wires the components by their keys, per level with `open`, or all at
once with an array key when one provider serves every level, as
`[LoggerComponent, LoggerWithContextComponent, LogFilterComponent]: SomeBackend`. A context that
joins `DefaultNamespace` wires them by their paths instead, as
`@cgp.core.log.[logger, filter]: SomeBackend`, since a bare key there conflicts with the namespace's
route. A level the context does not wire leaves a function that logs at it without its trait for
that context, as with any unwired component. [`AnyLogLevel`](../types/log_levels.md) is a level type
like the others, so a context wires it to serve calls whose level is chosen at runtime, and wiring
cannot remove such calls per level.

A context that joins `DefaultNamespace` wires the paths in one of three forms:

```rust
// Each role by its own path.
@cgp.core.log.logger: Record,
@cgp.core.log.filter: EnableLog,
@cgp.core.log.fields: RequestIdFields,

// The logger forwarded whole, and the filter per level, with TRACE removed.
@cgp.core.log.logger: Record,
@cgp.core.log.filter.LogFilterComponent.LevelTrace: IgnoreLog,
@cgp.core.log.filter.LogFilterComponent.[LevelInfo, LevelWarn]: EnableLog,
@cgp.core.log.fields: RequestIdFields,

// All of `@cgp.core.log`, through an aggregate provider that joins `DefaultNamespace` itself.
@cgp.core.log: RecordAllLog,
```

Only the filter needs entries per level to remove one: a filter wired to `IgnoreLog` keeps every
call at its level from reaching a logger, so the loggers serve every level from one entry. Two
wirings fail with ``error[E0119]: conflicting implementations of trait `DelegateComponent<…>` ``:

- **A path beside a longer one beneath it:** `@cgp.core.log: X` or `@cgp.core.log.filter: X` with an
  entry under it, such as `@cgp.core.log.filter.LogFilterComponent.LevelTrace: IgnoreLog`, so a
  context that removes a level does not forward the whole path.
- **A bare key inside the namespace:** `LoggerComponent: X` in a context that joins
  `DefaultNamespace`, which conflicts with the route the namespace gives the key.

Forwarding `@cgp.core.log` straight to a backend fails as well, because the path also holds the
common fields, which a backend does not provide. The compiler then reports, for a backend
`SomeBackend`,
``error[E0277]: the trait bound `SomeBackend: DelegateComponent<CommonLogFieldsGetterComponent>` is not satisfied``.
An aggregate provider wires the backend and the fields together. Each backend crate exports one,
such as `cgp-log-tracing`'s `LogToTracingComponents`, which the logging backends'
[architecture](../../../projects/log/architecture.md#the-aggregate-providers) describes.

## Examples

`App`, an environmental context, records INFO calls through `RecordLog`, a provider it defines for
`LogEvent`, and drops DEBUG calls through `IgnoreLog`. `log_listening` and `log_detail` are written
by hand in the shape that [`#[handle_log]`](../attributes/handle_log.md)'s magic macros generate:

```rust
use core::cell::RefCell;
use core::fmt::Debug;

use cgp::core::log::{IgnoreLog, LevelDebug, LevelInfo, Logger, LoggerComponent};
use cgp::core::log_extra::{EnableLog, LogFields, LogFilterComponent, LogSite};
use cgp::prelude::*;

std::thread_local! {
    static RECORDED: RefCell<Vec<String>> = const { RefCell::new(Vec::new()) };
}

#[cgp_impl(new RecordLog)]
impl<'a, Level: Debug> Logger<Level, LogEvent<'a>> {
    fn log(level: Level, event: LogEvent<'a>) {
        let mut line = format!("{level:?} {}: {}", event.site.target, event.message);
        for (key, value) in event.fields.keys().iter().zip(event.fields.values()) {
            line.push_str(&format!(" {key}={value}"));
        }
        RECORDED.with(|recorded| recorded.borrow_mut().push(line));
    }
}

pub struct App;

delegate_components! {
    App {
        open { LoggerComponent, LogFilterComponent };

        @[LogFilterComponent, LoggerComponent].LevelDebug: IgnoreLog,
        @LogFilterComponent.LevelInfo: EnableLog,
        @LoggerComponent.LevelInfo: RecordLog,
    }
}

fn log_listening<Context>(port: u16)
where
    Context: CanFilterLog<LevelInfo> + for<'a> CanLog<LevelInfo, LogEvent<'a>>,
{
    static SITE: LogSite = LogSite::new("app::server", module_path!(), file!(), line!());
    const KEYS: [&str; 1] = ["port"];

    if Context::log_enabled(&LevelInfo, &SITE, &KEYS) {
        Context::log(
            LevelInfo,
            LogEvent {
                site: &SITE,
                message: format_args!("listening"),
                fields: LogFields::new(&KEYS, &[&port]),
            },
        );
    }
}

fn log_detail<Context>(evaluated: &mut bool)
where
    Context: CanFilterLog<LevelDebug> + for<'a> CanLog<LevelDebug, LogEvent<'a>>,
{
    static SITE: LogSite = LogSite::new("app::server", module_path!(), file!(), line!());
    const KEYS: [&str; 1] = ["detail"];

    if Context::log_enabled(&LevelDebug, &SITE, &KEYS) {
        *evaluated = true;
        Context::log(
            LevelDebug,
            LogEvent {
                site: &SITE,
                message: format_args!("detail"),
                fields: LogFields::new(&KEYS, &[&1u8]),
            },
        );
    }
}
```

`log_listening::<App>(8080)` records `LevelInfo app::server: listening port=8080`, and
`log_detail::<App>` leaves its flag `false`, because the DEBUG filter answers `false` before the
body runs.

## Related constructs

These constructs are the ones `CanLog`, `CanLogWithContext`, and `CanFilterLog` work with:

- [`LogEvent` / `LogSite` / `LogFields`](../types/log_event.md): the event a log call passes, and
  the site and fields it carries.
- [The log levels](../types/log_levels.md): the level types the components dispatch on, and
  `AnyLogLevel`.
- [`LogValue`](../traits/log_value.md): the trait every field value implements.
- [`HasCommonLogFields`](has_common_log_fields.md): the fields a context adds to every call made
  with a receiver.
- [Log providers](../providers/log_providers.md): `IgnoreLog`, `EnableLog`, `NoCommonLogFields`, and
  `LogWithoutContext`.
- [`delegate_components!`](../macros/delegate_components.md): the `open` statement, the array key,
  and the `@`-paths that wire the components.
- [`#[handle_log]`](../attributes/handle_log.md): the attribute whose magic macros, such as
  `log_info!`, write a log call through the filter and a logger.

## Source

- `CanLog` and `CanLogWithContext` are defined in
  [crates/core/cgp-log/src/components.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-log/src/components.rs).
- `CanFilterLog` is defined in
  [crates/core/cgp-log-extra/src/components.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-log-extra/src/components.rs).
- They enter the prelude in
  [crates/main/cgp-core/src/prelude.rs](https://github.com/contextgeneric/cgp/blob/main/crates/main/cgp-core/src/prelude.rs).
