# `LevelTrace` to `LevelError`, `AnyLogLevel`

The log levels are five unit structs, `LevelTrace`, `LevelDebug`, `LevelInfo`, `LevelWarn`, and
`LevelError`, which the logging components take as a type parameter, and `AnyLogLevel`, an enum of
the same five for a level chosen at runtime.

## Purpose

A level as a type lets wiring dispatch on it.
[`CanLog<Level, Detail>`, `CanLogWithContext<Level, Detail>`, and `CanFilterLog<Level>`](../components/can_log.md)
take the level as a type parameter, so a context wires each level to a provider of its own, and
wiring a level's filter to [`IgnoreLog`](../providers/log_providers.md) removes that level's calls
at compile time.

`AnyLogLevel` serves a call whose level is a value, such as a level read from configuration or
chosen by a response's status. A context wires one provider for it, and that provider filters the
call at runtime, so wiring cannot remove such calls per level.

## Definition

The level types and `AnyLogLevel` are plain types without a trait over them:

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub struct LevelTrace;
// LevelDebug, LevelInfo, LevelWarn, and LevelError alike

#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord)]
pub enum AnyLogLevel {
    Trace,
    Debug,
    Info,
    Warn,
    Error,
}

impl From<LevelTrace> for AnyLogLevel { /* AnyLogLevel::Trace */ }
// and one `From` impl for each other level type
```

`AnyLogLevel` is in the prelude, since code that logs at a runtime level names it. The five level
types are imported from `cgp::core::log`.

## Behavior

The variants of `AnyLogLevel` are declared from the least to the most severe, so the derived `Ord`
orders them by severity, with `AnyLogLevel::Trace` the smallest. `log::Level` and `tracing::Level`
order their levels the other way, with the more verbose level greater.

The level types do not share a trait, so a backend maps the five level types and `AnyLogLevel` to
its library's level through a trait of its own, implemented for those six types. A trait in
`cgp-log` over the levels would not serve for this: a backend's blanket impl over such a trait and
its impl for `AnyLogLevel` would overlap under coherence, because `cgp-log` could later implement
the trait for `AnyLogLevel`. A level type outside the five reaches only the backends that map it,
such as a user's own backend.

## Examples

Each level type converts to the `AnyLogLevel` of its name, and the conversion preserves the order:

```rust
use cgp::core::log::{LevelError, LevelTrace, LevelWarn};
use cgp::prelude::*;

assert_eq!(AnyLogLevel::from(LevelWarn), AnyLogLevel::Warn);
assert!(AnyLogLevel::from(LevelTrace) < AnyLogLevel::from(LevelError));

let configured: AnyLogLevel = LevelWarn.into();
assert!(configured >= AnyLogLevel::Info);
```

## Related constructs

- [`CanLog` / `CanLogWithContext` / `CanFilterLog`](../components/can_log.md): the components that
  dispatch on the levels.
- [Log providers](../providers/log_providers.md): `IgnoreLog`, which removes a level by wiring.

## Source

- The levels are defined in
  [crates/core/cgp-log/src/levels.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-log/src/levels.rs).
