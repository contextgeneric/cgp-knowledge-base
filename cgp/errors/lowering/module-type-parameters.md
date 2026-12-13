# Module type parameter mismatch

A [`#[cgp_module]`](../../reference/macros/cgp_module.md) type's generated parameters do not match
its body or the arguments an open import passes, so the compiler rejects the generated items. A
parameter the body leaves unused fails with `E0392` or `E0091`, a borrowed abstract type without
its outlives bound with `E0309`, a private type that names `Self` in a signature without
`where Self: Sized` with `E0277`, and an open import whose pin gives the alias the wrong arguments
with `E0107`.

## What triggers it

This class is a *lowering* failure. `#[cgp_module]` emits each capturing module type as a hidden
item and an alias whose parameters the macro chooses: the context, the abstract types the type
reaches, and every `#[generics]` parameter, lifetimes first, as
[Module types](../../reference/macros/cgp_module.md#module-types) describes. An
[open import](../../reference/attributes/use_type.md#open-imports) pins the module's associated
type to that alias, with arguments it takes from the trait path and the open name. The macro adds
no field, no bound, and no check that the parameters fit the body, so the compiler checks the
generated items and reports each mismatch on them, in one of these shapes.

**A module parameter the type leaves unused.** In a module with `#[generics]`, every type takes
every module generic and the context, whatever its body mentions:

```rust
#[cgp_module]
#[generics(T)]
#[use_type(HasCurrencyType.Currency)]
pub mod tags {
    use super::HasCurrencyType;

    pub struct Tag {
        pub currency: Currency, // the hidden `__Tag<Currency, T>` never uses `T`
    }
}
```

The hidden item fails with `E0392` on `T`, and a module lifetime the type does not borrow for fails
the same way on `'a`. A type that names neither an abstract type nor `Self` leaves the alias's
`Context` unused, and the alias fails with `E0091`.

**A borrowed abstract type without its outlives bound.** A type that holds `&'a Currency` in a
module with `#[generics('a)]` needs `<Self as HasCurrencyType>::Currency: 'a` on the generated impl,
which sets the associated type to the alias over `Self`:

```rust
#[cgp_module]
#[generics('a)]
#[use_type(HasCurrencyType.Currency)]
pub mod views {
    use super::HasCurrencyType;

    pub struct View {
        pub currency: &'a Currency, // the impl needs `Currency: 'a`, which the module never states
    }
}
```

The macro adds no such bound, so the impl fails with `E0309`.

**A private type that names `Self` in a signature without `Self: Sized`.** The hidden item takes
the context as a type parameter, which Rust requires to be sized, while a trait's method does not
assume `Self: Sized`. A private function's signature names a private type through its alias over
`Self`, in the module's private trait, so the signature fails with `E0277`:

```rust
#[cgp_module]
pub mod holders {
    use core::marker::PhantomData;

    struct Holder {
        context: PhantomData<Self>, // the hidden `__Holder<__Context__>` needs a sized context
    }

    fn take(holder: Holder) -> u8 { // needs `where Self: Sized`
        let _ = holder;
        1
    }
}
```

A body that only builds or reads such a type needs no bound, since it runs in the impl, where the
context is sized.

**An open import whose pin gives the alias the wrong arguments.** The pin's alias takes the trait
path's lifetimes, the context, the trait path's other arguments, and the open name's own arguments,
and three mistakes leave it with the wrong count (`E0107`):

- **A type without abstract types:** in a module without `#[generics]`, such a type stays as
  written, without an alias, so the pin passes the context to a struct that takes no parameters.
- **An omitted defaulted argument:** an alias keeps a `#[generics]` default only for a type without
  type or const parameters of its own, so `Tags.{open Tagged<u32>}` beside `#[generics(T = u8)]`
  gives `Tagged<Context, T, V>` two arguments, where it takes three, as the example below shows.
- **A lifetime the alias lacks:** an open import of a hand-written trait's associated type passes
  `View<'static>` to an associated type and an alias that take no lifetime.

The omitted default, in the module `tags` whose `Tagged<V>` holds a `Currency`, a `T`, and a `V`:

```rust
#[cgp_fn]
#[use_type(Tags.{open Tagged<u32>})] // `Tagged`'s alias has no default for `T`
pub fn value_of(&self, tagged: Tagged<u32>) -> u32 {
    let Tagged { value, .. } = tagged;
    value
}
```

The macro leaves these to the compiler by design: the user places each unused parameter in a
`PhantomData` and writes the outlives bound and `where Self: Sized`, and `#[use_type]` cannot see
the module's items when it pins an open import. Each is an acceptable failure. The omitted default
is also one of the open import's
[known issues](../../reference/attributes/use_type.md#known-issues), which explain the alias's
missing default.

## The raw diagnostic

This section describes plain `cargo check` on stable; [How cargo-cgp presents
it](#how-cargo-cgp-presents-it) below covers the tool. This is a **surfaced** class: each shape
reports the mismatch as its primary error, without a note chain through CGP's traits.

- **Unused parameter:** [`E0392`](../error_codes/e0392.md) "type parameter `T` is never used", or
  "lifetime parameter `'a` is never used", labeled `unused type parameter` or
  `unused lifetime parameter`, with a `help:` to remove the parameter or use a marker such as
  `PhantomData`. The caret sits on the parameter in `#[generics(...)]`. The context's form is
  [`E0091`](../error_codes/e0091.md) "type parameter `Context` is never used", with the caret on
  the type's name and a `help:` to remove `Context` or refer to it in the body of the type alias.
- **Outlives bound:** [`E0309`](../error_codes/e0309.md) "the associated type
  `<__Context__ as HasCurrencyType>::Currency` may not live long enough", with the caret on the
  `#[cgp_module]` attribute, a label on the `'a` in `#[generics('a)]` saying the associated type
  "must be valid for the lifetime `'a`", and a note "...that is required by this bound" on the
  borrowing field. A `help:` suggests
  `#[cgp_module] where <__Context__ as HasCurrencyType>::Currency: 'a`, an edit after the
  attribute, where no `where` clause can go.
- **Unsized context:** [`E0277`](../error_codes/e0277.md) "the size for values of type `Self`
  cannot be known at compilation time", with the caret on the `#[cgp_module]` attribute and a note
  "required by an implicit `Sized` bound in `__Holder`" on the type's name. One `help:` adds
  `where Self: Sized` to the function, and another relaxes the type's parameter as
  `struct Holder: ?Sized`, which is not valid Rust for a struct.
- **Open import:** [`E0107`](../error_codes/e0107.md) on the opened name. A type without abstract
  types gives "struct takes 0 generic arguments but 1 generic argument was supplied". A lifetime
  the alias lacks gives two, "associated type takes 0 lifetime arguments but 1 lifetime argument
  was supplied" and "type alias takes 0 lifetime arguments" in the same form. An omitted default
  gives "type alias takes 3 generic arguments but 2 generic arguments were supplied" on the pin, and
  "but 1 generic argument was supplied" on the bare `Tagged<u32>` in the function's signature, each
  with a note that lists the alias's parameters, `Context`, `T`, and `V`. Two
  [`E0277`](../error_codes/e0277.md) errors follow, since the misplaced `u32` lands in the context's
  position:
  ``the trait bound `u32: DelegateComponent<CurrencyTypeProviderComponent>` is not satisfied``
  and its `IsProviderFor` counterpart, each "required for `u32` to implement
  `CurrencyTypeProvider<u32>`".

The nightly that `cargo-cgp` pins prints two of these differently, as its `.rust.stderr` snapshots
show: the `E0309` lacks the note on the field, and for the omitted default it repeats the pin's
`E0107` and reports the misplaced argument in one `E0277`, `u32: CurrencyTypeProvider<u32>`.

## Where the root cause is

The root cause is **present in the primary error** of each shape, though the message names
parameters and types the user did not write: the alias's `Context` and `T`, and the impl's
`__Context__`. The carets lead back to the user's tokens. The unused parameter's caret sits on the
`#[generics]` parameter or on the type's name, and the outlives bound's label sits on the module's
`'a`, with stable's note on the borrowing field. The unsized context's note names the type and its
hidden item, and its first `help:` writes the fix on the function. An open import's caret sits on
the opened name, and for an omitted default the note's parameter list names the trait argument the
import left out. The `E0277` errors after an omitted default are a consequence of the misplaced
argument, not a second mistake.

## How cargo-cgp presents it

`cargo-cgp` passes every shape through without a `[CGP-Exxx]` code. Seven fixtures record
`acceptable` quality. The tool drops rustc's `where` suggestion from the `E0309`, which names a
place the user cannot write, and keeps both of the unsized context's suggestions, the `?Sized`
relaxation included. For the omitted default, the tool prints the pin's `E0107` first and once, then
the signature's, and keeps the `E0277`; that fixture records `usability` quality.

## Resolving it

Match the type's body, or the import, to the parameters the macro generates:

- **Unused parameter:** add a `PhantomData` field for each parameter the body leaves unused, as
  `PhantomData<U>`, `PhantomData<Self>` for the context, or `PhantomData<&'a ()>` for a module
  lifetime; a module const needs none. A type alias cannot hold a field, so a capturing alias names
  the context and every module generic in its body. A type that should not take every module
  generic belongs in a module of its own.
- **Outlives bound:** state the bound on the module, as `#[uses(HasCurrencyType<Currency: 'a>)]` or
  `#[extend_where(Currency: 'a)]`, as [`#[generics]`](../../reference/attributes/generics.md#outlives-bounds)
  describes, and ignore rustc's suggestion. A consumer that opens such a type states its own bound.
- **Unsized context:** write `where Self: Sized` on each function whose signature names the type,
  and ignore the `?Sized` suggestion.
- **Open import:** name a type without abstract types directly, through a plain import; write the
  trait's argument that a default would fill, as `Tags<u8>.{open Tagged<u32>}`; and drop a lifetime
  argument, or give the associated type and its alias the lifetime.

## Backing fixtures

- [`lowering/module-type-parameters/cgp_module_unused_module_generic.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_unused_module_generic.rs):
  a type that leaves `T` of `#[generics(T)]` unused; the snapshots pin `E0392` on the
  `#[generics]` parameter (`acceptable`).
- [`lowering/module-type-parameters/cgp_module_unused_module_lifetime.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_unused_module_lifetime.rs):
  a type that does not borrow for `'a` of `#[generics('a)]`; the snapshots pin `E0392` on `'a`
  (`acceptable`).
- [`lowering/module-type-parameters/cgp_module_unused_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_unused_context.rs):
  a type in a generic module that names neither an abstract type nor `Self`; the snapshots pin
  `E0091` on the type's name (`acceptable`).
- [`lowering/module-type-parameters/cgp_module_missing_outlives_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_missing_outlives_bound.rs):
  a type that holds `&'a Currency` without the outlives bound; the snapshots pin `E0309` on the
  attribute, and the `.cgp.stderr` without rustc's suggestion (`acceptable`).
- [`lowering/module-type-parameters/cgp_module_private_type_without_sized_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_private_type_without_sized_bound.rs):
  a private type that names `Self` in a private function's signature without `where Self: Sized`;
  the snapshots pin `E0277` on the attribute with both suggestions (`acceptable`).
- [`lowering/module-type-parameters/cgp_module_open_type_without_abstract_types.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_open_type_without_abstract_types.rs):
  an open import of a type that stays as written; the snapshots pin `E0107` on the opened name
  (`acceptable`).
- [`lowering/module-type-parameters/cgp_module_open_omits_default.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_open_omits_default.rs):
  an open import of a generic associated type without the trait's defaulted argument; the
  snapshots pin the `E0107` errors on the pin and the signature and the `E0277` after them
  (`usability`).
- [`lowering/module-type-parameters/cgp_module_open_lifetime_without_parameter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_open_lifetime_without_parameter.rs):
  an open import that gives a lifetime to a hand-written associated type and alias that take none;
  the snapshots pin both `E0107` errors on the opened name (`acceptable`).

## Related

- [`#[cgp_module]`](../../reference/macros/cgp_module.md#module-types) and
  [`#[generics(...)]`](../../reference/attributes/generics.md): the parameters each module type
  takes, the `PhantomData` fields, the outlives bound, and `where Self: Sized`.
- [`#[use_type]`](../../reference/attributes/use_type.md#open-imports): the open import's pin and
  its arguments, and the limits its known issues list.
- [`cgp_module` implementation document](../../implementation/entrypoints/cgp_module.md#failure-modes):
  the failure modes the macro leaves to the compiler.
- [Out-of-scope generated name](out-of-scope-generated-name.md#a-cgp_modules-attribute-trait-or-an-open-imports-alias):
  the sibling lowering class for a module's attribute trait or an open import's alias that is not
  in scope (`E0405`, `E0425`, `E0422`).
- [Wrong component half](wrong-component-half.md): the other lowering class reported under
  `E0107`, a trait named with one argument too many or too few.
- [`E0392`](../error_codes/e0392.md), [`E0091`](../error_codes/e0091.md),
  [`E0309`](../error_codes/e0309.md), [`E0107`](../error_codes/e0107.md), and
  [`E0277`](../error_codes/e0277.md): the Rust codes this class is reported under.
- [Debugging CGP compile errors](../../guides/debugging.md): the prescriptive playbook this catalog
  supports.
