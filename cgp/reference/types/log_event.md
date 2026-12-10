# `LogEvent`, `LogEventWithContext`, `LogSite`, `LogFields`

`LogEvent` and `LogEventWithContext` are the details a log call passes to
[`CanLog`](../components/can_log.md): the call's static `LogSite`, its unformatted message, and its
`LogFields`, and for a call with a receiver, a reference to the context. Nothing in them is
formatted or collected before a backend decides to record the event.

## Purpose

These types give every log call one detail type that a provider can be written for, whatever fields
the call has. The values are type-erased as `&dyn LogValue`, so `LogEvent<'a>` stays one type for
every call, a function's bound names one detail type per level, and each backend compiles once. The
message stays the `fmt::Arguments` that `format_args!` builds, so a backend formats it only if it
records the event.

The two details differ only in whether a context is present, which the type states statically, as
[`ArgumentsWithContext` and `FormattedArguments`](arguments_with_context.md) do for error messages.
A call with a receiver passes a `LogEventWithContext<'_, Self>`, and one without a `LogEvent`. A
provider that reads from the context, such as a backend that adds the context's
[common fields](../components/has_common_log_fields.md), serves `LogEventWithContext`, and the
compiler rejects a wiring that would route a call without a receiver to a provider that serves only
that type.

## Definition

`LogSite` and the two details have public fields; `LogFields` keeps its slices private:

```rust
#[derive(Debug)]
pub struct LogSite {
    pub target: &'static str,
    pub module_path: &'static str,
    pub file: &'static str,
    pub line: u32,
}

impl LogSite {
    pub const fn new(
        target: &'static str,
        module_path: &'static str,
        file: &'static str,
        line: u32,
    ) -> Self;
}

#[derive(Clone, Copy)]
pub struct LogFields<'a> {
    keys: &'a [&'static str],
    values: &'a [&'a dyn LogValue],
}

impl<'a> LogFields<'a> {
    pub const fn new<const LEN: usize>(
        keys: &'a [&'static str; LEN],
        values: &'a [&'a dyn LogValue; LEN],
    ) -> Self;
    pub fn keys(&self) -> &'a [&'static str];
    pub fn values(&self) -> &'a [&'a dyn LogValue];
}

impl Debug for LogFields<'_> { /* a map from each key to its value's `LogPrimitive` */ }

#[derive(Debug)]
pub struct LogEvent<'a> {
    pub site: &'static LogSite,
    pub message: Arguments<'a>,
    pub fields: LogFields<'a>,
}

#[derive(Debug)]
pub struct LogEventWithContext<'a, Context: ?Sized> {
    pub context: &'a Context,
    pub event: LogEvent<'a>,
}
```

`LogEvent` and `LogEventWithContext` are in the prelude. `LogSite` and `LogFields` are imported from
`cgp::core::log`.

## Behavior

The types keep these guarantees:

- **`LogSite` is a static with an address of its own.** A call declares its site as a `static`
  inside the function that logs, which Rust allows in a generic function because the site's type and
  initializer use none of the function's generic parameters. The site holds only constants, and a
  static inside a generic function is one item for every instantiation, so the address identifies
  the call, and a backend that keeps state per call site keys it by that address in a map of its
  own.
- **`LogFields` pairs every key with a value.** Its doc comment states the invariant
  `self.keys.len() == self.values.len()`: its fields are private, and its one constructor takes two
  arrays of one length `LEN`, so a mismatch fails to compile. `LogFields` does not bound the field
  count.
- **`LogEventWithContext` nests a whole `LogEvent`**, so a backend serves both details through one
  function that takes the inner event, and adds what it reads from the context.

Keys and values of different lengths fail where the call builds the fields:

```rust
let fields = LogFields::new(&["a", "b"], &[&1u8]);
```

The compiler rejects it with ``error[E0308]: mismatched types``, "expected an array with a size of
2, found one with a size of 1".

The details borrow their message, field values, and context for the call, so a backend that hands an
event to another thread formats or copies what it keeps before `log` returns.

## Examples

A call builds its site once, as a static, and its fields and message only after the filter admits
it:

```rust
use cgp::core::log::{LevelInfo, LogFields, LogSite};
use cgp::prelude::*;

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
```

The [`CanLog` document](../components/can_log.md#examples) wires a context to a provider that
records this event.

## Related constructs

- [`CanLog` / `CanFilterLog`](../components/can_log.md): the components that take the details, the
  site, and the keys.
- [`LogValue`](../traits/log_value.md): the trait behind each field value.
- [`HasCommonLogFields`](../components/has_common_log_fields.md): the fields a backend adds from the
  context of a `LogEventWithContext`.
- [`ArgumentsWithContext` / `FormattedArguments`](arguments_with_context.md): the error messages
  that split on the context in the same way.
- [`#[handle_log]`](../attributes/handle_log.md): the attribute whose magic macros build these
  details, picking one by whether the function has a receiver.

## Source

- `LogSite` is defined in
  [crates/core/cgp-log/src/site.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-log/src/site.rs).
- `LogFields` is defined in
  [crates/core/cgp-log/src/fields.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-log/src/fields.rs).
- `LogEvent` and `LogEventWithContext` are defined in
  [crates/core/cgp-log/src/event.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-log/src/event.rs).
