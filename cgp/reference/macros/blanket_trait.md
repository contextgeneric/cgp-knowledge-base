# `#[blanket_trait]`

`#[blanket_trait]` implements a trait for every type that has its supertraits, from the trait's
default methods. The trait becomes an extension of its supertraits, or an alias for them.

## Purpose

The macro writes the impl of an extension trait, which would repeat the supertraits and each
default body:

```rust
use core::fmt::Debug;

use cgp::core::macros::blanket_trait;

#[blanket_trait]
pub trait CanDescribe: Clone + Debug {
    fn describe(&self) -> String {
        format!("{self:?}")
    }
}

fn describe_twice<Value: CanDescribe>(value: &Value) -> String {
    let copy = value.clone();
    format!("{} and {copy:?}", value.describe())
}
```

Every type with `Clone` and `Debug` has `describe` now, and a caller names one bound in place of
two.

**The supertraits are part of the interface.** `describe_twice` clones and prints its value
through the bound `CanDescribe` alone, so taking `Clone` off the trait later would break it. That
decides between this macro and [`#[cgp_fn]`](cgp_fn.md):

| | `#[blanket_trait]` | `#[cgp_fn]` with [`#[uses]`](../attributes/uses.md) |
| --- | --- | --- |
| the bounds | callers may use them | callers do not see them, and they can change |
| the fields of the context | through a getter trait among the supertraits | through `#[implicit]` arguments |
| the trait | methods, constants, and types | one method |
| best for | a trait alias, or an extension of a trait | an operation with dependencies of its own |

With `#[cgp_fn(CanDescribe)]` and `#[uses(Clone, Debug)]`, the function compiles as well, and
`describe_twice` fails with an `E0277`.

The trait has one implementation. For several, among which a context chooses, take a
[`#[cgp_component]`](cgp_component.md).

## Syntax

The macro is not in the prelude, so import `cgp::core::macros::blanket_trait`. Without the import,
Rust reports ``cannot find attribute `blanket_trait` in this scope``.

The attribute stands on a trait, whose items follow these rules:

- **A method and a constant** need a default, which the impl takes. Without one, the macro refuses
  them with "function item require implementation block" or "const item require implementation
  expression".
- **An associated type** has no default. A supertrait has to fix it, as
  `HasFooTypeAt<Bar, Foo = Self::FooBar>` does, and Rust otherwise reports an `E0207`.
  [Associated types](#associated-types) shows one.
- **Every other item,** such as a macro call, is refused with "unsupported trait item".

A trait without items is an alias for its supertraits, which stable Rust has no syntax for:

```rust
#[blanket_trait]
pub trait CloneDebug: Clone + Debug {}
```

An argument names the parameter for the context in the impl, as `#[blanket_trait(Ctx)]`, in place
of `__Context__`. Parameters of the trait go on the impl too. The companion attributes of the
other macros, such as `#[extend]` and `#[use_type]`, are not taken.

**The impl covers every sized type that has the supertraits.** A second impl for such a type, by
hand, conflicts with it (`E0119`).

## Syntax Grammar

The argument is an optional name for the context's parameter:

```ebnf
BlanketTraitArgs -> ContextName?

ContextName      -> IDENTIFIER
```

## Expansion

The macro emits the trait as it is written, and the impl:

```rust
pub trait CanDescribe: Clone + Debug {
    fn describe(&self) -> String {
        format!("{self:?}")
    }
}

impl<__Context__> CanDescribe for __Context__
where
    __Context__: Clone + Debug,
{
    fn describe(&self) -> String {
        format!("{self:?}")
    }
}
```

Each default stands in both. The one in the trait serves only an impl by hand for an unsized type,
such as `str`, which the generated impl does not cover.

### Associated types

An associated type gives a type of a supertrait a name on this trait. The impl has a parameter for
it, which the supertrait fixes:

```rust
#[blanket_trait]
pub trait HasFooTypeAtBar: HasFooTypeAt<Bar, Foo = Self::FooBar> {
    type FooBar: Clone;
}
```

becomes:

```rust
pub trait HasFooTypeAtBar: HasFooTypeAt<Bar, Foo = Self::FooBar> {
    type FooBar: Clone;
}

impl<__Context__, FooBar> HasFooTypeAtBar for __Context__
where
    __Context__: HasFooTypeAt<Bar, Foo = FooBar>,
    FooBar: Clone,
{
    type FooBar = FooBar;
}
```

In the impl, the macro replaces `Self::FooBar` by the parameter everywhere, also in the default
bodies.

## Known issues

- **The impl repeats parts that belong on the trait alone.** Severity: low. Confidence: confirmed.
  A default of a parameter, as `trait Go<T = u8>`, fails with "generic parameters with a default
  must be trailing". `#[deprecated]` on the trait warns at the impl, and `#[must_use]` on the
  trait or on a method warns that it cannot stand there. Leave the default and the attribute out,
  or write the impl by hand. `ItemBlanketTrait::to_item_impl` copies both.
- **An associated type cannot have the name of the trait that bounds it.** Severity: medium.
  Confidence: confirmed. With `std::error::Error` imported, `type Error: Error;` fails with an
  `E0404`, since the impl has a parameter of that name. Write the bound by its path, as
  `type Error: std::error::Error`. A fix would give the parameter a reserved name, as
  `AssocTypeParam` does for the getters.
- **Two forms of an associated type give an `E0207`.** Severity: low. Confidence: confirmed. The
  macro takes `type Out<T>;`, which has parameters, and `<Self as Go>::X` in place of `Self::X`,
  and then writes an impl whose parameter nothing fixes. It should refuse the first, and rewrite
  the second. Write `Self::X`.
