# `#[generics(...)]`

`#[generics(...)]` gives the traits a [`#[cgp_module]`](../macros/cgp_module.md) generates lifetime,
type, and const parameters of their own, which the module's functions and types may name.

## Purpose

A module's traits take no parameters by default: a function's own generics stay on its method, as on
any trait method. `#[generics(...)]` adds parameters that the whole module shares, such as the tag
of a module that every context instantiates per tag. Both traits and both impls take them, and every
module type of the module takes the context and every parameter, so each type's alias takes the
same arguments as the trait, with the lifetimes before the context and the rest after it.

## Syntax

The attribute is written beside `#[cgp_module]` and takes a comma-separated list of lifetime, type,
and const parameters, each with its optional inline bounds, and a type or a const with an optional
default:

```rust
#[cgp_module]
#[use_type(HasCurrencyType.Currency)]
#[generics(T: Clone + Debug + PartialEq = u8)]
pub mod pairs {
    use super::HasCurrencyType;
    use core::fmt::Debug;

    #[derive(Clone, Debug, PartialEq)]
    pub struct Pair {
        pub currency: Currency,
        pub tag: T,
    }

    pub fn pair(currency: Currency, tag: T) -> Pair {
        Pair { currency, tag }
    }
}
```

A module over a lifetime and a const declares them the same way, here with the bound a borrowed
abstract type needs, which [Outlives bounds](#outlives-bounds) explains:

```rust
#[cgp_module]
#[use_type(HasCurrencyType.Currency)]
#[generics('a, T, const N: usize = 3)]
#[uses(HasCurrencyType<Currency: 'a>)]
pub mod tags {
    use super::HasCurrencyType;
    use core::marker::PhantomData;

    pub struct Tag {
        pub currency: &'a Currency,
        pub tag: T,
        pub codes: [u8; N],
        pub context: PhantomData<Self>,
    }

    pub fn make_tag(currency: &'a Currency, tag: T) -> Tag {
        Tag { currency, tag, codes: [0; N], context: PhantomData }
    }
}
```

Several `#[generics]` attributes on one module add their parameters in order.

## Syntax Grammar

The grammar covers the tokens inside `#[generics(...)]`:

```ebnf
GenericsArgs -> GenericParam ( `,` GenericParam )* `,`?
```

`GenericParam` is Rust's generic parameter: a lifetime with its bounds, as `'b: 'a`; a type
parameter with its bounds and default, as `T: 'a + Clone = u8`; or a const parameter with its type
and default, as `const N: usize = 3`.

## Expansion

The parameters go on both traits, with their bounds and defaults, and on both impls, with their
bounds and without their defaults, which an impl rejects; the lifetimes come first and the others
after `__Context__`, as `impl<'a, __Context__, T, const N: usize> Tags<'a, T, N> for __Context__`.
Every module type of the module takes every parameter: the module's lifetimes before its own, and
the type and const parameters after its abstract types, a const keeping its type. So `Pair` becomes
`Pair<Currency, T>` in the module's
[inner module](../macros/cgp_module.md#module-types), and `Tag` above
`Tag<'a, Currency, T, const N: usize>`. The alias puts the
lifetimes before `Context` and the rest after it, as `Pair<Context, T = u8>` and
`Tag<'a, Context, T, const N: usize = 3>`, keeping the defaults when the type has no type or const
parameters of its own. Inside the module, a `pub` type is named `Self::Pair`, as in a module without
generics, and a private type's form over `Self` names the module's lifetimes first and every other
module generic after `Self`, as `Mismatch<Self, T>` or `Mismatch<'a, Self, T, N>`.

A type that does not use every parameter, or does not name the context, holds the rest in
`PhantomData`, as `pub struct Wrapper { pub inner: T, pub context: PhantomData<Self> }`, where
`Self` stands for the context; the macro adds no field, and a missing one fails with `E0392` or
`E0091`, as [`#[cgp_module]`](../macros/cgp_module.md#module-types) describes. A type that does not
borrow for a module lifetime holds it as `PhantomData<&'a ()>`, or fails on its inner item with
`E0392`, "lifetime parameter `'a` is never used"; a const needs no field, since Rust accepts an
unused const parameter. A type that should not take every parameter belongs in a module without
them.

### Outlives bounds

A module type that borrows an abstract type for a module lifetime, as `pub currency: &'a Currency`,
makes the impl's associated type need `<Self as HasCurrencyType>::Currency: 'a`, which the macro
does not add. Without it, the impl fails with `E0309`, "the associated type
`<__Context__ as HasCurrencyType>::Currency` may not live long enough". The module states the bound
in one of two forms:

- **`#[uses(HasCurrencyType<Currency: 'a>)]`,** an associated-type bound on `Self`, which goes on
  the impls.
- **`#[extend_where(Currency: 'a)]`,** which goes on the traits as well as the impls, so every user
  of the trait must prove it.

A consumer that opens such a type states the bound for itself, since a bound on the module's impl
does not reach the consumer's own impl, as [`#[use_type]`](use_type.md#open-imports) shows.

## Examples

A context implements the trait once per tag, and a consumer names the instantiation it needs:

```rust
let pair = <App as Pairs<u8>>::pair("EUR".into(), 7);
```

## Related constructs

`#[generics(...)]` is specific to [`#[cgp_module]`](../macros/cgp_module.md). A function's own
generics stay on its method, and [`#[impl_generics]`](impl_generics.md) adds parameters to the impls
alone. A module type is imported through the trait's instantiation, as `Pairs<u8>.Pair` with
[`#[use_type]`](use_type.md), or opened, as `Pairs<u8>.{open Pair}`, whose pin passes the trait's
lifetimes to the alias before the context and its type and const arguments after it, as
`Tags<'a, u8, 3>.{open Tag}` pins `Tag<'a, Self, u8, 3>`.

## Known issues

These cases are unsupported or left to the compiler:

- **A module type named like a parameter, or with a type parameter named like one,** is rejected.
  So is a parameter named `Context`, which the module types' aliases declare beside it, and a
  parameter named like an imported alias, the name an import is written as, which the module's items
  would read as the import. A module type's own lifetime or const parameter named like a
  `#[generics]` one is rejected too, since its inner item and its alias would declare it twice. A
  lifetime `'a` leaves the name `a` free for a module type.
- **A borrowed abstract type without the outlives bound** fails with `E0309` on the generated impl,
  which the macro does not add; see [Outlives bounds](#outlives-bounds).
- **An open import that omits a defaulted argument** of a type with type or const parameters of its
  own, as `Tags.{open Tagged<V>}` beside `#[generics(T = u8)]`, fails with `E0107` on the pin, since
  the pin passes only the trait arguments the import writes, and that type's alias keeps no default;
  write the argument, as `Tags<u8>.{open Tagged<V>}`.

## Source

- Parsing: `ModuleAttributes` in
  [crates/macros/cgp-macro-core/src/types/cgp_module/attributes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_module/attributes.rs),
  and the name checks `reject_name_collisions` in `checks.rs`.
- Placement: `ItemCgpModule::preprocess` in `item.rs` builds the traits' generics and the impls'
  generics without defaults; `ModuleTypeNames::new` in `names.rs` keeps each parameter's kind and
  gives every type the module's lifetimes; `capture_module_generics` in `params.rs` gives every
  capturing type every type and const module generic, and `hidden_item` and `context_alias` in
  `types.rs` declare them, the aliases with their defaults.
- Implementation document:
  [implementation/entrypoints/cgp_module.md](../../implementation/entrypoints/cgp_module.md).
