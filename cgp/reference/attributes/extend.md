# `#[extend(...)]`

`#[extend(...)]` adds supertraits to the trait that a CGP macro defines. Whoever has a bound on
the trait may use them.

## Purpose

The attribute publishes a dependency, and [`#[uses]`](uses.md) hides one. Both take the same
bounds and read like imports: `#[uses]` is the `use` of a trait, and `#[extend]` its `pub use`.
Here, a caller of `Greeting` can also call `name`:

```rust
use cgp::prelude::*;

#[cgp_auto_getter]
pub trait HasName {
    fn name(&self) -> &str;
}

#[cgp_fn]
#[extend(HasName)]
pub fn greeting(&self) -> String {
    format!("Hello, {}!", self.name())
}

fn greet_with_name<Person: Greeting>(person: &Person) -> String {
    format!("{} ({})", person.greeting(), person.name())
}
```

With `#[uses(HasName)]` in its place, `greeting` compiles as before, and `person.name()` fails
with an `E0599`, since the bound is no part of the trait.

Take it for a trait whose methods callers need, such as `HasName`. For an abstract type that the
signatures name, such as the `Error` of [`HasErrorType`](../components/has_error_type.md), take
[`#[use_type]`](use_type.md), which adds the supertrait and also gives the type its short name.

## Syntax

The attribute takes a list of bounds, and may be repeated:

```rust
#[extend(HasName, CanCalculateArea<Rectangle>)]
```

These macros take it:

- **[`#[cgp_fn]`](../macros/cgp_fn.md)**, where it is the only way to write such a supertrait,
  since the function's `where` clause stays on the impl.
- **[`#[cgp_module]`](../macros/cgp_module.md)**, on the module, for both of its traits.
- **[`#[cgp_component]`](../macros/cgp_component.md), [`#[cgp_type]`](../macros/cgp_type.md),
  [`#[cgp_getter]`](../macros/cgp_getter.md), and
  [`#[cgp_auto_getter]`](../macros/cgp_auto_getter.md)**, where it means the same as
  `pub trait CanGreet: HasName`. Prefer the attribute, as
  [adding method supertraits](../../guides/method-supertraits.md) explains.

A [`#[cgp_impl]`](../macros/cgp_impl.md) block defines no trait, so the attribute fails there with
``cannot find attribute `extend` in this scope``, and a call of the trait's method in the body
with an `E0599`. Write `#[uses]` there, or put the bound on the component's trait.
[`#[cgp_builder]`](../macros/cgp_builder.md) refuses it with a message.

**Each provider of a component states the supertrait again.** Rust has every impl prove the bounds
of its trait. So a `#[cgp_impl]` provider of a component with `#[extend(HasName)]` needs
`#[uses(HasName)]`, also when its body does not call `name`. Without it, the provider fails with
``E0277 the trait bound `__Context__: HasName` is not satisfied``, which `cargo cgp check` reports
as `[CGP-E036]`.

## Syntax Grammar

The argument is a list of bounds, which may be empty:

```ebnf
ExtendArgs -> ( TypeParamBound ( `,` TypeParamBound )* `,`? )?
```

`TypeParamBound` is Rust's production, so a lifetime and an associated type, as
`HasErrorType<Error = String>`, are accepted too. Rust refuses `?Sized` on a trait.

## Expansion

On a function, each bound stands on the trait and on the impl. The function `greeting` becomes:

```rust
pub trait Greeting: HasName {
    fn greeting(&self) -> String;
}

impl<__Context__> Greeting for __Context__
where
    Self: HasName,
{
    fn greeting(&self) -> String {
        format!("Hello, {}!", self.name())
    }
}
```

The bounds of `#[uses]` follow in the same predicate of the impl. On a component, the bound
becomes a supertrait of the consumer trait, and a predicate on the context in
[the provider trait](../macros/cgp_component.md#the-provider-trait) and the generated impls.
