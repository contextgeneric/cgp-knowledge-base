# `#[impl_generics(...)]`

`#[impl_generics(...)]` adds generic parameters to the impl of a
[`#[cgp_fn]`](../macros/cgp_fn.md) or a [`#[cgp_module]`](../macros/cgp_module.md), and not to its
trait. The compiler infers each one from the context, usually from the type of a field.

## Purpose

A parameter of the function goes on the trait, so every caller that is generic over the context
has to repeat it. That is right for a type that the caller chooses. This attribute is for a type
that the body needs and the context's field already decides:

```rust
use core::fmt::Display;

use cgp::prelude::*;

#[cgp_fn]
#[impl_generics(Name: Display)]
pub fn greet(&self, #[implicit] name: &Name) -> String {
    format!("Hello, {name}!")
}

#[cgp_fn]
#[uses(Greet)]
pub fn announce(&self) -> String {
    format!("{} Welcome aboard.", self.greet())
}

#[derive(HasField)]
pub struct Person {
    pub name: String,
}

#[derive(HasField)]
pub struct Robot {
    pub name: u32,
}
```

`Person` and `Robot` are value contexts, and both have `greet` and `announce`, with `Name` as a
`String` for one and a `u32` for the other. Were `Name` a parameter of `greet`, `announce` would
have to declare it too, and repeat its bound.

The type has no name outside the impl. When a signature or a second trait has to name it, make it
an [abstract type](../../concepts/abstract-types.md).
[Naming a type dependency](../../guides/naming-a-type-dependency.md) compares the two.

## Syntax

The attribute takes a list of generic parameters as an `impl<…>` has them, with inline bounds, and
may be repeated. A bound can also stand in the function's `where` clause. On a `#[cgp_module]`,
the parameters go on both impls.

**An associated type in a bound has to fix each parameter.** Rust accepts a parameter of an impl
only when the context decides it:

- **The type of an implicit argument** is the usual way: `name: &Name` fixes `Name`, and
  `pool: &Pool<Db>` fixes `Db`.
- **A bound that names an associated type** does it too, as `#[uses(HasFoo<Foo = Foo>)]` or
  `where Self: IntoIterator<Item = Item>`. For an abstract type, `#[use_type]` is the better form.

A parameter without such a bound fails with an `E0207`, "not constrained by the impl trait, self
type, or predicates". Read a field whose type mentions it, or make it a parameter of the function
when the caller chooses it.

An implicit argument of a parameter's type can be the [source](implicit.md#sources) of another
one. The body then reads a field of a type that it does not know, and that field can fix a further
parameter:

```rust
#[cgp_fn]
#[impl_generics(Config, Database)]
pub fn database_url(
    &self,
    #[implicit] config: &Config,
    #[implicit(in config)] database: &Database,
    #[implicit(in database)] host: &str,
) -> String {
    format!("db://{host}")
}
```

These uses fail in the generated code:

- **In the signature:** the trait does not declare the parameter. A return type or an explicit
  argument `Db` fails with an `E0425`, and `Db::Row` with an `E0433`, as
  [the error class](../../errors/lowering/out-of-scope-generated-name.md) explains. Make it an
  abstract type.
- **With the name of the trait:** `fn count` with `#[impl_generics(Count)]` fails with an `E0404`
  on the function's name, since the parameter hides the trait. Rename one of them.
- **With a default:** `#[impl_generics(T = u32)]` is refused by Rust, "defaults for generic
  parameters are not allowed here".

A lifetime and a const parameter are accepted, as `#[impl_generics(const N: usize)]` with
`#[implicit] data: &[u8; N]`.

No other macro takes the attribute. On a [`#[cgp_impl]`](../macros/cgp_impl.md) and a
[`#[cgp_component]`](../macros/cgp_component.md), it fails with
``cannot find attribute `impl_generics` in this scope``, and
[`#[cgp_builder]`](../macros/cgp_builder.md) refuses it with a message. A provider declares such a
parameter in its own list, as `impl<Name: Display> Greeter`.

## Syntax Grammar

The argument is a list of generic parameters, which may be empty:

```ebnf
ImplGenericsArgs -> ( GenericParam ( `,` GenericParam )* `,`? )?
```

`GenericParam` is Rust's production for a lifetime, a type, or a const parameter.

## Expansion

The function `greet` becomes a trait without a parameter, and an impl that has one:

```rust
pub trait Greet {
    fn greet(&self) -> String;
}

impl<__Context__, Name: Display> Greet for __Context__
where
    Self: HasField<Symbol!("name"), Value = Name>,
{
    fn greet(&self) -> String {
        let name: &Name = HasField::get_field(self, PhantomData::<Symbol!("name")>);

        format!("Hello, {name}!")
    }
}
```

The binding `Value = Name` fixes `Name`. The parameters stand after those of the function, and a
lifetime always comes first.
