# `HasCommonLogFields`

`HasCommonLogFields` gives the fields a context adds to every log call made with a receiver, such as
a request ID. A backend reads the keys from the context type alone and asks the context value for
the values, then records them ahead of the call's own fields.

## Purpose

`HasCommonLogFields` lets a context attach its own fields to every event without each log call
naming them. A function that logs stays generic over its context, so it cannot name a request ID
that only some contexts hold; the context names its common fields once, in its wiring, and a backend
adds them to each call made through a receiver. A context without common fields wires
[`NoCommonLogFields`](../providers/log_providers.md).

## Definition

`HasCommonLogFields` is a `#[cgp_component]` with an associated constant and one method:

```rust
#[cgp_component(CommonLogFieldsGetter)]
#[prefix(@cgp.core.log.fields in DefaultNamespace)]
pub trait HasCommonLogFields {
    const COMMON_LOG_KEYS: &'static [&'static str];

    fn with_common_log_values<R>(&self, f: impl FnOnce(&[&dyn LogValue]) -> R) -> R;
}
```

The trait splits the keys from the values:

- **The keys are a constant.** A backend's filter lacks a context value, since
  [`CanFilterLog::log_enabled`](can_log.md) does not take one, so it reads
  `Context::COMMON_LOG_KEYS` from the type and can name the common fields in a call site's metadata
  before any event.
- **The values come through a continuation.** A slice of references cannot outlive values that a
  provider builds inside the method, such as a formatted ID, so the method passes them to `f` by
  reference for the call and returns `f`'s result.
- **The provider trait is `CommonLogFieldsGetter`**, wired with the key
  `CommonLogFieldsGetterComponent`. Its path in `DefaultNamespace` is `@cgp.core.log.fields`, beside
  the loggers' `@cgp.core.log.logger` and the filter's `@cgp.core.log.filter`, so a context that
  joins the namespace wires its own fields apart from the backend that records them.

The method's doc comment states the postcondition every implementation keeps:
`with_common_log_values` returns what `f` returns, having called it with one value per key in
`COMMON_LOG_KEYS`, in that order. `f` is an `impl FnOnce`, so a provider can call it at most once,
and a provider that returns must call it, since it lacks any other value of type `R` to return; it
can still panic or loop instead.

`HasCommonLogFields` is in the prelude. `CommonLogFieldsGetter` and its key are not, and are
imported from `cgp::core::log`, which re-exports the `cgp-log-extra` crate.

## Behavior

A backend adds the common fields only to a call made with a receiver, which reaches its
[`CanLogWithContext`](can_log.md) provider with the context as `&self`. A call without a receiver
reaches `CanLog`, which lacks a context to ask, so the backend records it without the values.

A backend that keeps state per call site needs to keep it per site and per set of common keys,
because two contexts whose keys differ may call the same generic function and so the same call site.

## Examples

`RequestApp`, an environmental context with a `request_id` field, adds that field to every call
through `RequestIdFields`, a provider that reads it as an implicit argument:

```rust
use cgp::core::log::{CommonLogFieldsGetter, CommonLogFieldsGetterComponent, LogValue};
use cgp::prelude::*;

#[cgp_impl(new RequestIdFields)]
impl CommonLogFieldsGetter {
    const COMMON_LOG_KEYS: &'static [&'static str] = &["request_id"];

    fn with_common_log_values<R>(
        &self,
        #[implicit] request_id: &u64,
        f: impl FnOnce(&[&dyn LogValue]) -> R,
    ) -> R {
        f(&[request_id])
    }
}

#[derive(HasField)]
pub struct RequestApp {
    pub request_id: u64,
}

delegate_components! {
    RequestApp {
        CommonLogFieldsGetterComponent: RequestIdFields,
    }
}

fn common_fields<Context: HasCommonLogFields>(context: &Context) -> Vec<String> {
    context.with_common_log_values(|values| {
        Context::COMMON_LOG_KEYS
            .iter()
            .zip(values)
            .map(|(key, value)| format!("{key}={value}"))
            .collect()
    })
}
```

`common_fields(&RequestApp { request_id: 7 })` returns `["request_id=7"]`, pairing the constant's
keys with the values in the way a backend does.

## Related constructs

- [`CanLogWithContext`](can_log.md): the logger that gives a backend the calling context, so the
  backend can add the context's common fields.
- [`CanLog` / `CanFilterLog`](can_log.md): the logger for calls without a receiver, which records no
  common values, and the filter.
- [`LogValue`](../traits/log_value.md): the trait each common value implements.
- [Log providers](../providers/log_providers.md): `NoCommonLogFields`, for a context without common
  fields.

## Source

- `HasCommonLogFields` is defined in
  [crates/core/cgp-log-extra/src/components.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-log-extra/src/components.rs).
