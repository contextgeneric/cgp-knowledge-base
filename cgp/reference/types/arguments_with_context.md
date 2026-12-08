# `ArgumentsWithContext`, `FormattedArguments`

`ArgumentsWithContext` and `FormattedArguments` are the formatted error messages a context raises
through `CanRaiseError` or attaches through `CanWrapError`: the first carries a reference to the
context that raised it, and the second carries the message alone.

## Purpose

These types give a formatted message a type that error providers can dispatch on. A `String` would
do as a message, but formatting it allocates, and a provider that receives it cannot tell a
formatted message from any other string, nor reach the context that raised it. Both types instead
hold the `fmt::Arguments` that `format_args!` builds, so a provider decides how to format, or
whether to format at all, and `ArgumentsWithContext` also lends the provider the context, so a
raiser can add details such as a session or a request ID from it.

The two types differ only in whether a context is present, which the type states statically. A
method with a receiver can raise an `ArgumentsWithContext<'_, Self>`, and code without one, such as
an associated function, a `FormattedArguments`. A provider for messages that need the context then
implements its raiser only for `ArgumentsWithContext`, and the compiler rejects a wiring that would
route a context-free message to it. [`#[handle_error]`](../attributes/handle_error.md)'s magic methods
build these messages: an `ArgumentsWithContext` in a function with a receiver, and a
`FormattedArguments` in one without.

Neither type implements `Display` or `core::error::Error`, and both say so through the
[kind traits](../traits/impl_kind.md), so one provider can serve them beside every standard error.

## Definition

Both are plain structs with public fields and one constructor each. Both are in the prelude, and
both are also reachable as `cgp::core::base::types::{ArgumentsWithContext, FormattedArguments}`:

```rust
pub struct ArgumentsWithContext<'a, Context: ?Sized> {
    pub context: &'a Context,
    pub arguments: Arguments<'a>,
}

impl<'a, Context: ?Sized> ArgumentsWithContext<'a, Context> {
    pub fn new(context: &'a Context, arguments: Arguments<'a>) -> Self;
}

pub struct FormattedArguments<'a> {
    pub arguments: Arguments<'a>,
}

impl<'a> FormattedArguments<'a> {
    pub fn new(arguments: Arguments<'a>) -> Self;
}
```

`Context` may be unsized, so a message can borrow a trait object or a slice as its context. The
lifetime `'a` bounds both the context borrow and the borrows inside the `Arguments`.

## Behavior

`Debug` on either type prints the formatted message alone, by forwarding to `Arguments`'s `Debug`,
which prints the formatted text without quotes. The context never appears in the output, so a
provider such as [`DebugError`](../providers/error_providers.md) that formats its source with `{:?}`
turns either type into the message text.

Neither type implements `Display`, `Error`, `Clone`, or `Copy`. The first two are a promise rather
than an omission: `cgp-base-types` declares both types `IsUnimplemented` for `ErrorImplKind` and
`DisplayImplKind`, and an impl of `Display` or `Error` on either would overlap the kind traits'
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

A function that takes the message reads both the context and the text, and the message is built in
the call's argument list:

```rust
use cgp::prelude::*;

pub struct App {
    pub session: u64,
}

fn describe(message: ArgumentsWithContext<'_, App>) -> String {
    format!("session {}: {:?}", message.context.session, message)
}

let app = App { session: 7 };
let file = "config.toml";

let text = describe(ArgumentsWithContext::new(&app, format_args!("cannot open {file}")));
assert_eq!(text, "session 7: cannot open config.toml");

let text = format!("{:?}", FormattedArguments::new(format_args!("cannot open {file}")));
assert_eq!(text, "cannot open config.toml");
```

A raiser for a concrete context reads the context to add a detail, here a session number, which is
the case the context exists for. The provider sits in its own module, because a module that imports
`ErrorRaiser` and calls `App::raise_error` finds both the consumer and the provider trait's method
and fails with `E0034`:

```rust
use cgp::core::error::{ErrorRaiser, ErrorRaiserComponent};
use cgp::prelude::*;

#[cgp_impl(new RaiseWithSession)]
#[use_type(HasErrorType.{Error = String})]
impl<'a> ErrorRaiser<ArgumentsWithContext<'a, App>> for App {
    fn raise_error(message: ArgumentsWithContext<'a, App>) -> String {
        format!("[session {}] {}", message.context.session, message.arguments)
    }
}
```

The `App` context, an environmental context that holds the session and wires
`ErrorTypeProviderComponent` to `UseType<String>` and `ErrorRaiserComponent` to `RaiseWithSession`,
then raises `App::raise_error(ArgumentsWithContext::new(&app, format_args!("disk full")))` as
`"[session 7] disk full"` for a session of 7.

## Related constructs

- [`CanRaiseError` / `CanWrapError`](../components/can_raise_error.md): the components through
  which a context raises these messages and attaches them as detail.
- [`#[handle_error]`](../attributes/handle_error.md): the magic methods that raise and wrap with
  these messages.
- [`ErrorImplKind` / `DisplayImplKind`](../traits/impl_kind.md): the kind traits that record that
  neither type implements `Error` or `Display`.
- [Error providers](../providers/error_providers.md): `DebugError` formats either type as its
  message text.

## Source

- `ArgumentsWithContext` is defined in
  [crates/core/cgp-base-types/src/types/arguments_with_context.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-base-types/src/types/arguments_with_context.rs).
- `FormattedArguments` is defined in
  [crates/core/cgp-base-types/src/types/formatted_arguments.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-base-types/src/types/formatted_arguments.rs).
- Both enter the prelude in
  [crates/main/cgp-core/src/prelude.rs](https://github.com/contextgeneric/cgp/blob/main/crates/main/cgp-core/src/prelude.rs).
