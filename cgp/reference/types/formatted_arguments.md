# `FormattedArguments`

`FormattedArguments` is the formatted error message that a context raises through its error
components, or attaches as detail to an error it already holds.

## Purpose

`FormattedArguments` gives a formatted message a type that error providers can dispatch on. A
`String` would do as a message, but formatting it allocates, and a provider that receives it cannot
tell a formatted message from any other string. `FormattedArguments` instead holds the
`fmt::Arguments` that `format_args!` builds, so a provider decides how to format, or whether to
format at all.

[`#[handle_error]`](../attributes/handle_error.md)'s magic methods build a `FormattedArguments` for
every formatted message, in a function with a receiver and in one without. In a function with a
receiver, the call that carries the message also passes the context, through
[`CanRaiseErrorWithContext` and `CanWrapErrorWithContext`](../components/can_raise_error.md). A
raiser that adds details from the context, such as a session or a request ID, therefore reads them
from its own receiver rather than from the message.

`FormattedArguments` implements neither `Display` nor `core::error::Error`, and says so through the
[kind traits](../traits/impl_kind.md), so one provider can serve it beside every standard error.

## Definition

`FormattedArguments` is a plain struct with a public field and one constructor. It is in the
prelude, and also reachable as `cgp::core::base::types::FormattedArguments`:

```rust
pub struct FormattedArguments<'a> {
    pub arguments: Arguments<'a>,
}

impl<'a> FormattedArguments<'a> {
    pub fn new(arguments: Arguments<'a>) -> Self;
}
```

The lifetime `'a` bounds the borrows inside the `Arguments`.

## Behavior

`Debug` prints the formatted message alone, by forwarding to `Arguments`'s `Debug`, which prints the
formatted text without quotes. A provider such as [`DebugError`](../providers/error_providers.md)
that formats its source with `{:?}` therefore turns the message into its text.

`FormattedArguments` implements neither `Display`, `Error`, `Clone`, nor `Copy`. The first two are a
promise rather than an omission: `cgp-base-types` declares it `IsUnimplemented` for `ErrorImplKind`
and `DisplayImplKind`, and an impl of `Display` or `Error` on it would overlap the kind traits'
blanket impls and fail the crate's own build with `E0119`.

A message that formats a value must be built where it is used. `format_args!` borrows the values it
formats, including temporaries the call creates, and those temporaries end with the statement, so
such a message stored in a `let` and used later fails to compile:

```rust
let file = "config.toml";
let message = FormattedArguments::new(format_args!("cannot open {file}"));
format!("{message:?}")
```

The compiler rejects the second line with ``error[E0716]: temporary value dropped while borrowed``.
Passing the message straight to the call that consumes it, such as `raise_error`, compiles.

## Examples

A message's `Debug` output is its text, and the message is built in the call's argument list:

```rust
use cgp::prelude::*;

let file = "config.toml";
let text = format!("{:?}", FormattedArguments::new(format_args!("cannot open {file}")));
assert_eq!(text, "cannot open config.toml");
```

A raiser for a concrete context adds a detail from the context, here a session number, by
implementing `ErrorRaiserWithContext` for the message, which receives the context beside it:

```rust
use cgp::core::error::{
    ErrorRaiserWithContext, ErrorRaiserWithContextComponent, ErrorTypeProviderComponent,
};
use cgp::prelude::*;

pub struct App {
    pub session: u64,
}

#[cgp_impl(new RaiseWithSession)]
#[use_type(HasErrorType.{Error = String})]
impl<'a> ErrorRaiserWithContext<FormattedArguments<'a>> for App {
    fn raise_error_with_context(&self, message: FormattedArguments<'a>) -> String {
        format!("[session {}] {}", self.session, message.arguments)
    }
}

delegate_components! {
    App {
        ErrorTypeProviderComponent: UseType<String>,
        ErrorRaiserWithContextComponent: RaiseWithSession,
    }
}
```

The `App` context, an environmental context that holds the session, then raises
`app.raise_error_with_context(FormattedArguments::new(format_args!("disk full")))` as
`"[session 7] disk full"` for a session of 7, and a `#[handle_error]` method on it raises its
`raise_error!` messages the same way.

## Related constructs

- [`CanRaiseError` / `CanWrapError`](../components/can_raise_error.md): the components, with and
  without a context, through which a context raises this message and attaches it as detail.
- [`#[handle_error]`](../attributes/handle_error.md): the magic methods that raise and wrap with
  this message.
- [`ErrorImplKind` / `DisplayImplKind`](../traits/impl_kind.md): the kind traits that record that it
  implements neither `Error` nor `Display`.
- [Error providers](../providers/error_providers.md): `DebugError` and `DisplayError` format it as
  its text.

## Source

- `FormattedArguments` is defined in
  [crates/core/cgp-base-types/src/types/formatted_arguments.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-base-types/src/types/formatted_arguments.rs).
- It enters the prelude in
  [crates/main/cgp-core/src/prelude.rs](https://github.com/contextgeneric/cgp/blob/main/crates/main/cgp-core/src/prelude.rs).
