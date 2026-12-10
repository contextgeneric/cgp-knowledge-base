# `CanLog`, `CanFilterLog`

`CanLog<Level, Detail>` records a log call's detail at a level, and its companion
`CanFilterLog<Level>` answers whether a call at that level is wanted before the call builds its
detail. A context wires both per level, so generic code logs without naming a logging library, and
wiring a level's filter to [`IgnoreLog`](../providers/log_providers.md) removes that level's calls
at compile time.

## Purpose

`CanLog` separates the code that logs from the library that records the log. A function bounded on
`CanLog<LevelInfo, LogEvent<'a>>` passes its call's site, message, and fields to whatever provider
its context wires, such as a backend for `tracing`, `log`, or `slog`, a capturing provider in a
test, or `IgnoreLog`. Both traits dispatch on the [level type](../types/log_levels.md), so one
context can send each level to a different provider.

`CanFilterLog` keeps a rejected call cheap. A call asks `log_enabled` first and builds its fields
and message only when the answer is `true`, so a field expression with a cost or a side effect runs
only for a wanted event, as in the `log` and `tracing` macros. The filter is a component of its own,
so it does not take a detail type, and a function bounds one filter per level whatever detail it
passes.

## Definition

Both traits are `#[cgp_component]`s whose methods lack a receiver, so a function without `self` logs
too:

```rust
#[cgp_component(Logger)]
pub trait CanLog<Level, Detail> {
    fn log(level: Level, detail: Detail);
}

#[cgp_component(LogFilter)]
pub trait CanFilterLog<Level> {
    fn log_enabled(level: &Level, site: &'static LogSite, keys: &[&'static str]) -> bool;
}
```

The two traits share these conventions:

- **The provider traits are `Logger` and `LogFilter`**, wired with the keys `LoggerComponent` and
  `LogFilterComponent`. `LogFilter` takes the level after the context, and `Logger` takes the level
  and then the detail. A per-level key that names only the level, as `@LoggerComponent.LevelInfo`,
  therefore covers every detail type, and `@[LogFilterComponent, LoggerComponent].LevelInfo` wires
  both components at one level.
- **The filter takes the call's static site and its field keys.** A backend that keeps state per
  call site keys it by the [`LogSite`](../types/log_event.md)'s address, and a backend whose library
  names a call's fields in static metadata, as `tracing` does, builds that metadata from the keys at
  the first check. The method's doc comment states the precondition that every call at one site
  passes the same keys.
- **The level moves into `log`**, so `log_enabled` borrows it.
- **The details are open.** `Detail` is any type; the details a log call passes are
  [`LogEvent` and `LogEventWithContext`](../types/log_event.md), the second carrying the context of
  a call with a receiver.

`CanLog` and `CanFilterLog` are in the prelude. The provider traits and component keys are not, and
are imported from `cgp::core::log`, as are the level types other than `AnyLogLevel`.

## Behavior

The two components state one law between them in their doc comments, assumed from how the logging
libraries' own entry points behave: if `log_enabled` returns `false` for a level and site, `log` at
that level and site records nothing, and after a `true`, `log` records only what the backend's own
filters admit. A call therefore checks the filter, then builds the detail and calls `log` inside the
`if`:

```rust
if Context::log_enabled(&LevelInfo, &SITE, &KEYS) {
    let fields = LogFields::new(&KEYS, &[&port]);
    Context::log(LevelInfo, LogEvent { site: &SITE, message: format_args!("listening"), fields });
}
```

A backend may trust that check in its `log` and skip its library's own checks, so a filter wired to
another provider, or a direct call of `log` without the check, can record what the library would
reject. A backend that offers a rechecking form, such as a `RECHECK` const parameter, keeps such a
context correct.

`IgnoreLog` and `EnableLog` follow the law trivially: `IgnoreLog` answers `false` and records
nothing, and `EnableLog` answers `true` for a logger that filters for itself.

A context wires the two components per level with `open`, or both at once with an array key when one
provider serves every level, as `[LoggerComponent, LogFilterComponent]: SomeBackend`. A level the
context does not wire leaves a function that logs at it without its trait for that context, as with
any unwired component. [`AnyLogLevel`](../types/log_levels.md) is a level type like the others, so a
context wires it to serve calls whose level is chosen at runtime, and wiring cannot remove such
calls per level.

## Examples

`App`, an environmental context, records INFO calls through `RecordLog`, a provider it defines for
`LogEvent`, and drops DEBUG calls through `IgnoreLog`. `log_listening` and `log_detail` are written
by hand in the shape that [`#[handle_log]`](../attributes/handle_log.md)'s magic macros generate:

```rust
use core::cell::RefCell;
use core::fmt::Debug;

use cgp::core::log::{
    EnableLog, IgnoreLog, LevelDebug, LevelInfo, LogFields, LogFilterComponent, LogSite, Logger,
    LoggerComponent,
};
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

These constructs are the ones `CanLog` and `CanFilterLog` work with:

- [`LogEvent` / `LogEventWithContext` / `LogSite` / `LogFields`](../types/log_event.md): the details
  a log call passes, and the site and fields they carry.
- [The log levels](../types/log_levels.md): the level types both components dispatch on, and
  `AnyLogLevel`.
- [`LogValue`](../traits/log_value.md): the trait every field value implements.
- [`HasCommonLogFields`](has_common_log_fields.md): the fields a context adds to every call made
  with a receiver.
- [Log providers](../providers/log_providers.md): `IgnoreLog`, `EnableLog`, and `NoCommonLogFields`.
- [`delegate_components!`](../macros/delegate_components.md): the `open` statement and the array key
  that wire both components.
- [`#[handle_log]`](../attributes/handle_log.md): the attribute whose magic macros, such as
  `log_info!`, write a log call through both components.

## Source

- Both traits are defined in
  [crates/core/cgp-log/src/components.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-log/src/components.rs).
- Both enter the prelude in
  [crates/main/cgp-core/src/prelude.rs](https://github.com/contextgeneric/cgp/blob/main/crates/main/cgp-core/src/prelude.rs).
