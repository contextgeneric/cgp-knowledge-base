# Log providers

Four providers serve the logging components without a logging library: `IgnoreLog` drops log calls,
`EnableLog` admits every call, `NoCommonLogFields` gives a context an empty set of common fields,
and `LogWithoutContext` sends a call with a receiver to the context's own `CanLog`. The backends
that record through a library are separate crates, documented in
[projects/log/](../../../projects/log/README.md).

## Purpose

Each provider serves some of the [logging components](../components/can_log.md), and all four are
imported from `cgp::core::log`:

| Provider | Components | Use it for |
| --- | --- | --- |
| `IgnoreLog` | the filter and both loggers | a level that a context leaves out |
| `EnableLog` | the filter | a logger that filters for itself |
| `NoCommonLogFields` | [`HasCommonLogFields`](../components/has_common_log_fields.md) | a context without common fields, whose backend asks for them |
| `LogWithoutContext` | `CanLogWithContext` | a logger that implements only `Logger`, beside calls with a receiver |

All but `LogWithoutContext` serve any context, level, and detail.

## Behavior

The provider that a component is wired to decides what a log call runs:

- **`IgnoreLog`** as a level's filter keeps the calls at that level from running. [Removing a
  level](../components/can_log.md#removing-a-level) says what the context still wires, and why
  `IgnoreLog` as the logger alone is not enough.
- **`EnableLog`** answers `true` for every call. Beside a backend's logger that trusts its filter,
  it lets through calls that the library would reject. So it belongs beside a logger that checks for
  itself, such as a user's own provider or a [backend that checks
  again](../../../projects/log/guides/choosing-a-backend.md#when-a-context-needs-recheck).
- **`NoCommonLogFields`** gives no keys, and passes an empty slice of values.
- **`LogWithoutContext`** calls the context's `CanLog<Level, Detail>` with the same level and
  detail, so the context needs `CanLog` at each level it logs at. The context's common fields do not
  reach the call, since `CanLog` lacks a context to ask.

### Wiring `LogWithoutContext`

A context that joins `DefaultNamespace` wires `LogWithoutContext` at
`@cgp.core.log.logger.LoggerWithContextComponent`, beside its logger at
`@cgp.core.log.logger.LoggerComponent`. Beside a logger at the whole `@cgp.core.log.logger` path,
the wiring fails with `E0119`, because that path already covers the longer one. Outside the
namespace, a context wires the two bare keys.

Several contexts can share the entry through a namespace of the application's own:

```rust
cgp_namespace! {
    new AppNamespace: DefaultNamespace {
        @cgp.core.log.logger.LoggerWithContextComponent: LogWithoutContext,
    }
}

delegate_components! {
    App {
        namespace AppNamespace;

        @cgp.core.log.logger.LoggerComponent: PrintLog,
        @cgp.core.log.filter: EnableLog,
    }
}
```

An entry of a namespace is final for the contexts that join it. A context that wires a logger with a
context of its own, or a backend at `@cgp.core.log`, conflicts with it (`E0119`) and joins
`DefaultNamespace` instead.

## Examples

`QuietApp` drops every log call through one array-key entry and wires an empty set of common fields,
while `LoudApp` admits every call:

```rust
use cgp::core::log::{
    CommonLogFieldsGetterComponent, EnableLog, IgnoreLog, LogFilterComponent, LogSite,
    LoggerComponent, LoggerWithContextComponent, NoCommonLogFields,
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

use cgp::core::log::{
    EnableLog, LogWithoutContext, Logger, LoggerComponent, LoggerWithContextComponent,
};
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
