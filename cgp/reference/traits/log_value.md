# `LogValue`, `LogPrimitive`, `LogAny`

`LogValue` is the trait every log field value implements: it converts the value into a
`LogPrimitive`, an enum of the value kinds every backend records, with `Any` for a type
`cgp-log-extra` does not know. `LogDisplay`, `LogDebug`, and `LogOption` wrap a value to record it
through `Display`, through `Debug`, or as optional.

## Purpose

`LogValue` lets a log call carry fields of any type while keeping the common kinds typed. A field's
value is passed as `&dyn LogValue` in [`LogFields`](../types/log_event.md), because the bound a log
call writes cannot name the type of an arbitrary field expression. A context's [common
fields](../components/has_common_log_fields.md) are passed in the same way. The backend then asks
the value for its `LogPrimitive` and passes numbers, booleans, strings, and errors to its library
typed, as `tracing`'s `record_u64` or `log`'s `kv::Value` take them, rather than as text.

`Display` is `LogValue`'s supertrait, so a backend can record any value as text. A backend in
another crate needs this in the fallback arm that `#[non_exhaustive]` requires of its `match`, and
for a value behind `Any` whose type it does not recognise.

## Definition

A type is a log value through one method, and a backend downcasts an unknown type through `LogAny`:

```rust
pub trait LogValue: Display {
    fn log_value(&self) -> LogPrimitive<'_>;
}

pub trait LogAny: Any + Display {
    fn as_any(&self) -> &dyn Any;
}
```

Every `Any + Display` type implements `LogAny`, which exists because a trait object names only one
trait besides auto traits. The wrappers are tuple structs: `LogDisplay(value)`, `LogDebug(value)`,
and `LogOption(option)`. All of these names are imported from `cgp::core::log`.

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

Other common types have no impl: `char`, `Cow<str>`, `Rc<str>`, `Arc<str>`, and concrete error
types. Record one through the `%` or `?` form of
[`#[handle_log]`](../attributes/handle_log.md#syntax), or an error [as an
error](#recording-an-error).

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

### Recording an error

An error is recorded with its sources when the field holds it as a `dyn Error + 'static`. A concrete
error type such as `io::Error` has no `LogValue` impl, so the call casts a reference to it. For a
field without the cast, `cargo cgp check` reports
``[CGP-E083] the log field `error` has the type `std::io::Error`, which is not a `LogValue` ``. Its
help names the forms `?error` and `%error`, which record text alone:

```rust
#[cgp_fn]
#[handle_log]
pub fn report(&self, error: std::io::Error) {
    log_warn!(error = &error as &(dyn std::error::Error + 'static); "cannot read the file");
    log_warn!(%error; "cannot read the file"); // the text alone, without the sources
}
```

A `&(dyn Error + 'static)` or a `Box<dyn Error + Send + Sync>` needs no cast, the box with the
`alloc` feature.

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
