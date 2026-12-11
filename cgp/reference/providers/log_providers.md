# Log providers

Four providers serve the logging components: `IgnoreLog` drops log calls, `EnableLog` admits every
call to a logger that filters for itself, `NoCommonLogFields` gives a context an empty set of common
fields, and `LogWithoutContext` sends a call with a receiver to the context's own `CanLog`.
`cgp-log` ships `IgnoreLog` with its loggers and `LogWithoutContext`, and `cgp-log-extra` ships
`IgnoreLog`'s filter, `EnableLog`, and `NoCommonLogFields`. The backends that record through a
logging library are separate crates in the
[`cgp-crates`](https://github.com/contextgeneric/cgp-crates) repository, documented in
[projects/log/](../../../projects/log/README.md).

## Purpose

These providers cover the wiring that does not need a logging library. `IgnoreLog` lets a context
remove a level at compile time: wiring a level's [`LogFilter`](../components/can_log.md) to it makes
every call at that level skip its body, field expressions included, without relying on the
optimizer, as a per-context counterpart of the `max_level_*` Cargo features of `log` and `tracing`,
which act on a whole build. `EnableLog` serves a context whose logger decides for itself, such as a
user's own backend or a library backend that repeats its library's checks. `NoCommonLogFields`
satisfies [`HasCommonLogFields`](../components/has_common_log_fields.md) for a context that a
backend requires to wire it but that does not add fields. `LogWithoutContext` lets a context whose
logger implements only `Logger`, such as a user's own backend, serve the calls made with a receiver,
which `#[handle_log]` sends to `CanLogWithContext`.

## Definition

Each is a unit struct with a `#[cgp_impl]` block per component, generic over the context and, for
the logging providers, every level and detail. Only `LogWithoutContext` bounds the context: it
requires the context's `CanLog`:

```rust
pub struct NoCommonLogFields;

#[cgp_impl(NoCommonLogFields)]
impl CommonLogFieldsGetter {
    const COMMON_LOG_KEYS: &'static [&'static str] = &[];

    fn with_common_log_values<R>(&self, f: impl FnOnce(&[&dyn LogValue]) -> R) -> R {
        f(&[])
    }
}

pub struct IgnoreLog;

#[cgp_impl(IgnoreLog)]
impl<Level, Detail> Logger<Level, Detail> {
    fn log(_level: Level, _detail: Detail) {}
}

#[cgp_impl(IgnoreLog)]
impl<Level, Detail> LoggerWithContext<Level, Detail> {
    fn log_with_context(&self, _level: Level, _detail: Detail) {}
}

#[cgp_impl(IgnoreLog)]
impl<Level> LogFilter<Level> {
    fn log_enabled(_level: &Level, _site: &'static LogSite, _keys: &[&'static str]) -> bool {
        false
    }
}

pub struct EnableLog;

#[cgp_impl(EnableLog)]
impl<Level> LogFilter<Level> {
    fn log_enabled(_level: &Level, _site: &'static LogSite, _keys: &[&'static str]) -> bool {
        true
    }
}

pub struct LogWithoutContext;

#[cgp_impl(LogWithoutContext)]
#[uses(CanLog<Level, Detail>)]
impl<Level, Detail> LoggerWithContext<Level, Detail> {
    fn log_with_context(&self, level: Level, detail: Detail) {
        Self::log(level, detail)
    }
}
```

`IgnoreLog` and `LogWithoutContext` are imported from `cgp::core::log`, and `EnableLog` and
`NoCommonLogFields` from `cgp::core::log_extra`; none is in the prelude.

## Behavior

Each provider other than `LogWithoutContext` lacks dependencies, so it serves any context, level,
and detail:

- **`IgnoreLog`** implements `LogFilter`, `Logger`, and `LoggerWithContext`, with the `LogFilter`
  impl in `cgp-log-extra`, beside the trait. A level whose filter is wired to it never reaches a
  logger; a level whose logger alone is wired to it runs the filter and the field expressions, then
  discards the detail.
- **`EnableLog`** implements `LogFilter` alone. Wired beside a backend's logger that trusts its
  filter, it lets through calls that the library would reject, so it belongs beside a logger that
  checks for itself.
- **`NoCommonLogFields`** gives `COMMON_LOG_KEYS` as an empty slice and calls `f` with an empty
  slice of values.
- **`LogWithoutContext`** implements `LoggerWithContext` alone, by calling the context's
  `CanLog<Level, Detail>` with the same level and detail, so a context wired to it needs `CanLog` at
  each level it logs at. The context's common fields do not reach the call, since `CanLog` lacks a
  context to ask.

Inside `DefaultNamespace`, a context wires `LogWithoutContext` at
`@cgp.core.log.logger.LoggerWithContextComponent`, beside its logger at
`@cgp.core.log.logger.LoggerComponent`. Beside a logger wired at the whole `@cgp.core.log.logger`
path, the wiring fails with `E0119`, because that path already covers the provider's longer one.
Outside the namespace, a context wires the two bare keys.

## Examples

`QuietApp` drops every log call through one array-key entry and wires an empty set of common fields,
while `LoudApp` admits every call:

```rust
use cgp::core::log::{IgnoreLog, LoggerComponent, LoggerWithContextComponent};
use cgp::core::log_extra::{
    CommonLogFieldsGetterComponent, EnableLog, LogFilterComponent, LogSite, NoCommonLogFields,
};
use cgp::prelude::*;

pub struct QuietApp;

delegate_components! {
    QuietApp {
        [LoggerComponent, LoggerWithContextComponent, LogFilterComponent]: IgnoreLog,
        CommonLogFieldsGetterComponent: NoCommonLogFields,
    }
}

pub struct LoudApp;

delegate_components! {
    LoudApp {
        LogFilterComponent: EnableLog,
    }
}

static SITE: LogSite = LogSite::new("app", "app", "app.rs", 1);

assert!(!<QuietApp as CanFilterLog<AnyLogLevel>>::log_enabled(&AnyLogLevel::Error, &SITE, &[]));
assert!(<LoudApp as CanFilterLog<AnyLogLevel>>::log_enabled(&AnyLogLevel::Trace, &SITE, &[]));
assert_eq!(QuietApp.with_common_log_values(|values| values.len()), 0);
```

`PlainApp`, an environmental context whose logger `PrintLog` implements only `Logger`, serves a
`#[handle_log]` function with a receiver through `LogWithoutContext`:

```rust
use core::fmt::Debug;

use cgp::core::log::{LogWithoutContext, Logger, LoggerComponent, LoggerWithContextComponent};
use cgp::core::log_extra::EnableLog;
use cgp::prelude::*;

#[cgp_impl(new PrintLog)]
impl<'a, Level: Debug> Logger<Level, LogEvent<'a>> {
    fn log(level: Level, event: LogEvent<'a>) {
        println!("{level:?} {}", event.message);
    }
}

#[cgp_fn]
#[handle_log]
fn serve(&self, port: u16) {
    log_info!("serving on {port}");
}

pub struct PlainApp;

delegate_components! {
    PlainApp {
        namespace DefaultNamespace;

        @cgp.core.log.logger.LoggerComponent: PrintLog,
        @cgp.core.log.logger.LoggerWithContextComponent: LogWithoutContext,
        @cgp.core.log.filter: EnableLog,
    }
}

PlainApp.serve(8080); // prints `LevelInfo serving on 8080`
```

The [`CanLog` document](../components/can_log.md#examples) shows `IgnoreLog` and `EnableLog` wired
per level beside a provider that records.

## Related constructs

- [`CanLog` / `CanLogWithContext` / `CanFilterLog`](../components/can_log.md): the components
  `IgnoreLog`, `EnableLog`, and `LogWithoutContext` serve.
- [`#[handle_log]`](../attributes/handle_log.md): the attribute whose calls with a receiver reach
  `LogWithoutContext`.
- [`HasCommonLogFields`](../components/has_common_log_fields.md): the component `NoCommonLogFields`
  serves.

## Source

- `IgnoreLog`, its loggers, and `LogWithoutContext` are defined in
  [crates/core/cgp-log/src/providers.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-log/src/providers.rs).
- `IgnoreLog`'s filter, `EnableLog`, and `NoCommonLogFields` are defined in
  [crates/core/cgp-log-extra/src/providers.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-log-extra/src/providers.rs).
