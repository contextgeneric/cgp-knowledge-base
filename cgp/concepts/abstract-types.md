# Abstract types

An abstract type is a trait carrying a single associated type that generic code refers to as
`Self::Foo` without committing to any concrete type, so that the concrete choice is supplied by
wiring and can differ from one context to another.

## The idea

An abstract type lets generic code name a type it does not fix. Instead of hard-coding `f64` or
`String`, a CGP trait declares an associated type, `trait HasScalarType { type Scalar; }`, and code
written against it refers to `Self::Scalar`, leaving the actual type open. The trait is the
abstraction; the associated type is the slot a context fills in. This is the type-level analogue of
dependency injection: just as a getter trait lets a context supply a *value* the provider needs, an
abstract-type trait lets a context supply a *type* the provider builds on.

The reason this matters is the same reason behavior is made swappable in CGP. A provider written in
terms of `Self::Scalar` works unchanged whether a context chooses `f32`, `f64`, or a fixed-point
type, and two contexts can make different choices from the same generic code. An abstract type is,
in the end, nothing more than an ordinary Rust trait with one associated type: generic functions
constrain `Context: HasScalarType` and use `Context::Scalar` exactly as they would any associated
type. CGP adds machinery to make declaring and wiring these traits cheap, but the underlying
construct is plain Rust, and a context can always implement the trait directly with
`impl HasScalarType for App { type Scalar = f64; }`.

There is a second reason, independent of swappability and easy to miss because vanilla Rust offers
no comfortable alternative: an abstract type is **not threaded**. The other way to leave a type open
is a generic parameter, and a parameter is an *input* the caller supplies, so it lands in the
signature and every intermediate function that merely passes a value along has to declare it and
repeat its bounds. An abstract type is an *output* the context determines, so it is named without
being chosen at any call site. A pipeline of three operations over a scalar, an error type, and a
runtime is `<Scalar, E, R>` plus their bounds at every layer when they are parameters, and nothing
at all when they are abstract types: the layers that do not touch a scalar never mention one. This
is why abstract types are what let generic code accumulate type dependencies without its signatures
growing: the count of things a context decides can rise freely, because deciding is not passing. The
mechanism is
[impl-side dependencies](impl-side-dependencies.md#type-dependencies)
applied to types, and the choice between an abstract type and a parameter is worked out in
[naming a type dependency](../guides/naming-a-type-dependency.md).

## Making a type swappable with `#[cgp_type]`

The [`#[cgp_type]`](../reference/macros/cgp_type.md) macro turns an abstract-type trait into a full
CGP component, so the concrete type can be chosen through wiring rather than a hand-written impl.
Applied to a trait with exactly one associated type, it produces everything
[`#[cgp_component]`](../reference/macros/cgp_component.md) would (the consumer trait, the provider
trait, the blanket impls, the component marker), but specialized to forward an associated type
rather than a method:

```rust
#[cgp_type]
pub trait HasScalarType {
    type Scalar: Copy;
}
```

The default provider name is keyed off the *associated type* name, not the trait name, so `Scalar`
yields `ScalarTypeProvider` and the component `ScalarTypeProviderComponent`. That key also has a
short name, `Scalar`, in a module of its own, `scalar_type_provider`. A bound on the associated
type, such as `Copy` above, is carried everywhere the type appears in the expansion and enforced
on the concrete type a context chooses, once the component is used or checked. The macro also
generates a blanket impl for `UseType`, described next, which lets a context pick a concrete type
without a provider of its own. A second impl connects the component to
[`HasType`](../reference/components/has_type.md), CGP's built-in abstract type that is keyed by a
tag.

## Binding a concrete type with `type`

A context binds an abstract type to a concrete one with a [`type`
statement](../reference/macros/delegate_components.md#binding-an-abstract-type-with-type) in its
wiring table. The left side is the short name of the key, imported from the key's module:

```rust
pub mod types {
    use cgp::prelude::*;

    #[cgp_type]
    pub trait HasScalarType {
        type Scalar: Copy;
    }
}

pub mod app {
    use cgp::prelude::*;

    use super::types::scalar_type_provider::Scalar;

    pub struct App;

    delegate_components! {
        App {
            type Scalar = f64;
        }
    }
}
```

The statement makes `App` implement `HasScalarType` with `Scalar = f64`, with no bespoke provider.
It means the same as the entry `ScalarTypeProviderComponent: UseType<f64>`. Because every
abstract-type provider has the same trivial shape, "the associated type *is* this concrete type",
`#[cgp_type]` generates that shape once as a blanket impl of the provider trait for
[`UseType<__Type__>`](../reference/providers/use_type.md), setting the associated type to the
generic parameter. The `Copy` bound is checked when something requires
`App: HasScalarType`, or at a [`check_components!`](../reference/macros/check_components.md) block
for the component, not at the entry itself, because wiring is lazy. This is the type-level mirror of
how `UseField` supplies a value-level getter. The
[`#[use_type]`](../reference/attributes/use_type.md) attribute has a similar name and another
purpose: it imports an abstract type into a definition, which can then write the bare name.

**The same word therefore names two things.** Under `#[use_type]`, `Scalar` is the abstract type
in a signature. Imported from `scalar_type_provider`, it is the key in a wiring table. Import the
short name only where a context is wired. In a module that has both, name the key by its path, as
`type scalar_type_provider::Scalar = f64;`. [The key and its short
name](../reference/macros/cgp_type.md#the-key-and-its-short-name) shows what goes wrong otherwise.

## Sharing a type across contexts

The point of an abstract type compounds when several pieces of generic code share one. Because the
type lives on a trait the context implements, every provider and trait that needs a `Scalar` refers
to the *same* `Self::Scalar`, so a context fixes the choice once and all of them agree. This is most
valuable when the main target of a trait is a generic parameter rather than the context itself, for
example a `CanCalculateAreaOfShape<Shape>` trait implemented by a common `Context` for many `Shape`
types. The shapes need not each declare a scalar type or coordinate on a common one; the shared
context supplies a single `Scalar`, and every shape interoperates through it:

```rust
#[cgp_type]
pub trait HasScalarType {
    type Scalar: Copy;
}

#[cgp_component(AreaOfShapeCalculator)]
#[use_type(HasScalarType.Scalar)]
pub trait CanCalculateAreaOfShape<Shape> {
    fn area(&self, shape: &Shape) -> Scalar;
}
```

Here `Rectangle` and `Circle` carry no scalar type of their own; the context that calculates their
areas does, via its `HasScalarType` wiring, and switching the context's `type Scalar = f32;` to
`f64` changes the scalar for every shape at once. The same arrangement is how CGP shares an error
type across an entire application, which is the canonical example.

## A shared error type

CGP's most-used abstract type is [`HasErrorType`](../reference/components/has_error_type.md), which
supplies one `Error` type that an entire context's code agrees on. It is defined with `#[cgp_type]`
exactly as above:

```rust
#[cgp_type]
pub trait HasErrorType {
    type Error: Debug;
}
```

A context binds it with `type Error = anyhow::Error;` (or any concrete error), and from then on
every fallible provider in that context refers to the same `Self::Error`, so errors compose
without each component declaring its own error type or converting between several. The `Debug`
bound lets that abstract error be unwrapped and logged. `HasErrorType` shows the pattern at its
most useful: a single associated type, supplied once by the context in its table, shared by
arbitrarily much generic code, and built on by the further error machinery (`CanRaiseError`,
`CanWrapError`) that constrains `Self: HasErrorType` and works against the abstract `Error`
throughout.

## Abstract types in a context's fields

A context's field can have a type that the context itself chooses. Name it through the context, as
`Amount<App>` for a type of a [`#[cgp_module]`](../reference/macros/cgp_module.md) or
`<App as HasQuantityType>::Quantity` for a bare abstract type:

```rust
#[derive(HasField)]
pub struct App {
    pub balance: Amount<App>,
    pub limit: <App as HasQuantityType>::Quantity,
    pub name: String,
}

delegate_components! {
    App {
        type currency_type_provider::Currency = String;
        type quantity_type_provider::Quantity = u64;
    }
}
```

**Two cases fail with an `E0275`,** "overflow evaluating the requirement". The compiler looks the
type up in the wiring of `App`, and has to know something about `App` first that depends on the
field:

- **The bare abstract type is the last field.** `App` is `Sized` only if its last field is, and the
  wiring needs a `Sized` context. `limit` therefore stands before `name` above. `Amount<App>` and
  `Option<<App as HasQuantityType>::Quantity>` do not fail there.
- **The type trait has `Send` as a supertrait,** as `trait HasQuantityType: Send`. `App` is `Send`
  only if every field is, so the field fails in any position, and `Amount<App>` fails too.

The errors stand at the field and at the wiring, and none of them names a remedy. Put another field
last in the first case. In the second, put the bound on the type, as `type Quantity: Send`, when the
trait is yours. Otherwise, take one of these forms, which also serve the first case:

- **An impl by hand.** `impl HasQuantityType for App { type Quantity = u64; }` in place of the
  wiring entry gives the type without a look-up. The partial records that [builder
  steps](../reference/attributes/builder.md) work on forward the wiring alone, so a step that needs
  the type does not find it.
- **A table for the types.** A unit struct wires the types, the fields name them through it, and the
  context delegates its type components to it:

```rust
pub struct AppTypes;

delegate_components! {
    AppTypes {
        type currency_type_provider::Currency = String;
        type quantity_type_provider::Quantity = u64;
    }
}

#[derive(HasField)]
pub struct App {
    pub balance: Amount<AppTypes>,
    pub limit: <AppTypes as HasQuantityType>::Quantity,
}

delegate_components! {
    App {
        [CurrencyTypeProviderComponent, QuantityTypeProviderComponent]: AppTypes,
    }
}
```

`Amount<AppTypes>` and `Amount<App>` are one type here, so a function that reads `balance` as the
context's own `Amount` accepts the field. A module type that mentions `Self`, as one with a field
`fn(&Self) -> bool`, holds the context itself. The two then differ, and a function that expects the
context's own is missing on `App`, with an `E0599`.

The field can also name the concrete type, `u64`, since the author of the context chooses it anyway.
If the field and the wiring disagree, each method that reads the field is missing, with an `E0599`
too.
