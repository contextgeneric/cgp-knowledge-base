# `LogValue`, `LogPrimitive`, `LogAny`

`LogValue` is the trait every log field value implements: it converts the value into a
`LogPrimitive`, an enum of the value kinds every backend records, with `Any` for a type
`cgp-log-extra` does not know. `LogDisplay`, `LogDebug`, and `LogOption` wrap a value to record it
through `Display`, through `Debug`, or as optional.

## Purpose

`LogValue` lets a log call carry fields of any type while keeping the common kinds typed. A field's
value is passed as `&dyn LogValue` in [`LogFields`](../types/log_event.md), because the bound a log
call writes cannot name the type of an arbitrary field expression. The backend then asks the value
for its `LogPrimitive` and passes numbers, booleans, strings, and errors to its library typed, as
`tracing`'s `record_u64` or `log`'s `kv::Value` take them, rather than as text.

`Display` is `LogValue`'s supertrait, so a backend can record any value as text. A backend in
another crate needs this in the fallback arm that `#[non_exhaustive]` requires of its `match`, and
for a value behind `Any` whose type it does not recognise.

## Definition

`LogValue` has one method, and `LogAny` combines `Any` and `Display`, since a trait object names
only one trait besides auto traits:

```rust
pub trait LogValue: Display {
    fn log_value(&self) -> LogPrimitive<'_>;
}

pub trait LogAny: Any + Display {
    fn as_any(&self) -> &dyn Any;
}

impl<T: Any + Display> LogAny for T { /* returns self */ }

#[derive(Clone, Copy)]
#[non_exhaustive]
pub enum LogPrimitive<'a> {
    Str(&'a str),
    I64(i64),
    U64(u64),
    I128(i128),
    U128(u128),
    F64(f64),
    Bool(bool),
    Display(&'a dyn Display),
    Debug(&'a dyn Debug),
    Error(&'a (dyn core::error::Error + 'static)),
    Any(&'a dyn LogAny),
    Absent,
}

impl Debug for LogPrimitive<'_> { /* the variant and its value, through `Display` where the value lacks `Debug` */ }

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct LogDisplay<T>(pub T);
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct LogDebug<T>(pub T);
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct LogOption<T>(pub Option<T>);
```

The trait, the enum, and the wrappers are imported from `cgp::core::log`, which re-exports the
`cgp-log-extra` crate that defines them; none is in the prelude.

## Behavior

`cgp-log-extra` implements `LogValue` for the types `tracing` records other than `[u8]`, each giving
its own variant:

| Type | Variant |
| --- | --- |
| `str`, and `String` with the `alloc` feature | `Str` |
| `u8` to `u64`, `usize`, and their `NonZero` types | `U64` |
| `i8` to `i64`, `isize`, and their `NonZero` types | `I64` |
| `u128`, `NonZeroU128` | `U128` |
| `i128`, `NonZeroI128` | `I128` |
| `f32`, `f64` | `F64` |
| `bool` | `Bool` |
| `fmt::Arguments` | `Display` |
| `dyn Error + 'static`, with or without `Send` and `Sync` | `Error` |
| `LogDisplay<T>` for `T: Display` | `Display` |
| `LogDebug<T>` for `T: Debug` | `Debug` |
| `LogOption<T>` for `T: LogValue` | the value's variant, or `Absent` for `None` |
| `&T`, `&mut T`, `Wrapping<T>`, and `Box<T>` with the `alloc` feature, for `T: LogValue` | the value's variant |

The variants divide the values by who knows their type:

- **Typed kinds:** the numbers, `bool`, and strings have variants of their own, so a backend records
  them typed without inspecting the value. They stay variants rather than `Any`, because a downcast
  matches only the exact type, so a backend would have to try every integer type in turn.
- **Errors:** `Error` keeps the value an error, so a backend can pass it to its library's error path
  and a subscriber can walk its `source()` chain, which its `Display` output would lose.
- **Other types:** a user's type implements `LogValue` by returning `LogPrimitive::Any(self)`. A
  backend that knows the type may downcast it through `as_any`, [matching the primitive by
  value](#recovering-a-type), and records it through `Display` otherwise. `Any` needs a `'static`
  type, so a value that borrows goes through `LogDisplay` or `LogDebug` instead.
- **Absent values:** `Absent` tells the backend to record nothing for the field, as `tracing`
  records nothing for a `None`. `Option` itself cannot implement `LogValue`, which requires
  `Display`, so an optional value goes through `LogOption`, whose `Display` writes nothing for
  `None`.

`LogPrimitive` is `#[non_exhaustive]`, so a `match` on it in another crate needs a `_` arm, and one
without fails with `E0004`. A later version of `cgp-log-extra` may then add a variant without
breaking a backend, whose fallback arm records the value through `LogValue`'s `Display` supertrait.
`LogDebug`'s `Display` writes the value's `Debug` output, so it meets the supertrait too.

`cgp-log-extra` does not implement `LogValue` for `[u8]`, though `tracing` records it, because
`[u8]` lacks `Display`; a byte slice goes through `LogDebug`.

## Examples

`RequestId` is recorded through `Any`, and `describe` matches the kinds the way a backend in another
crate does, with a fallback arm that records the value through its `Display`:

```rust
use core::fmt::{self, Display};

use cgp::core::log::{LogDebug, LogDisplay, LogOption, LogPrimitive, LogValue};

pub struct RequestId(pub u64);

impl Display for RequestId {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "req-{}", self.0)
    }
}

impl LogValue for RequestId {
    fn log_value(&self) -> LogPrimitive<'_> {
        LogPrimitive::Any(self)
    }
}

fn describe(value: &dyn LogValue) -> String {
    match value.log_value() {
        LogPrimitive::U64(n) => format!("u64 {n}"),
        LogPrimitive::Str(s) => format!("str {s:?}"),
        LogPrimitive::Absent => "absent".to_owned(),
        _ => format!("text {value}"),
    }
}

assert_eq!(describe(&7u16), "u64 7");
assert_eq!(describe(&"ok"), "str \"ok\"");
assert_eq!(describe(&RequestId(3)), "text req-3");
assert_eq!(describe(&LogDisplay(1.5)), "text 1.5");
assert_eq!(describe(&LogDebug("quoted")), "text \"quoted\"");
assert_eq!(describe(&LogOption::<u8>(None)), "absent");
assert_eq!(describe(&LogOption(Some(4u8))), "u64 4");
```

### Recovering a type

A backend that knows `RequestId` recovers it from the `Any` variant. It matches the `LogPrimitive`
by value, or on `*p` where it has a reference `p`, which works because `LogPrimitive` is `Copy`:

```rust
fn request_id(p: &LogPrimitive<'_>) -> Option<u64> {
    match *p {
        LogPrimitive::Any(any) => any.as_any().downcast_ref::<RequestId>().map(|id| id.0),
        _ => None,
    }
}

assert_eq!(request_id(&RequestId(9).log_value()), Some(9));
```

A match on `p` itself binds `any` as a `&&dyn LogAny`. Where `LogAny` is imported, also by a glob,
`as_any` then takes the inner reference for the value, since a `&'static dyn LogAny` implements
`LogAny` too. The function above then fails with `E0521`, "borrowed data escapes outside of
function". With a `&LogPrimitive<'static>`, it compiles, and the downcast gives `None`.

## Related constructs

- [`LogFields`](../types/log_event.md): the keys and the `&dyn LogValue` values of a log call.
- [`CanLog`](../components/can_log.md): the component whose providers record the values.
- [`HasCommonLogFields`](../components/has_common_log_fields.md): a context's common fields, also
  passed as `&dyn LogValue`.

## Source

- `LogValue`, `LogPrimitive`, `LogAny`, and the wrappers are defined in
  [crates/core/cgp-log-extra/src/value.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-log-extra/src/value.rs).
