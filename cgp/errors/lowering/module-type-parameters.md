# Module type parameter mismatch

A [`#[cgp_module]`](../../reference/macros/cgp_module.md) type's generated parameters do not match
its body, the arguments an open import passes, or a place that uses the type, so the compiler
rejects the generated items or the use. A parameter the body leaves unused fails with `E0392` or
`E0091`, a borrowed abstract type without its outlives bound with `E0309`, a private type that names
`Self` in a signature without `where Self: Sized` with `E0277`, and an open import whose pin gives
the alias the wrong arguments, or a use that gives an open name arguments, with `E0107`. A body that
uses a module type without opening it fails with `E0308`, and one that names the type without its
context with `E0284`.

## What triggers it

This class is a *lowering* failure. `#[cgp_module]` emits each capturing module type as an item and
an alias whose parameters the macro chooses: the context, the abstract types the type reaches, and
every `#[generics]` parameter, lifetimes first, as [Module
types](../../reference/macros/cgp_module.md#module-types) describes. An [open
import](../../reference/attributes/use_type.md#open-imports) pins the module's associated type to
that alias, with arguments it takes from the trait path and the open name. The macro adds no field,
no bound, and no check that the parameters fit the body, so the compiler checks the generated items
and reports each mismatch on them. The last three shapes below are mistakes at a place that uses a
module type, and the compiler reports them there.

**A module parameter the type leaves unused.** In a module with `#[generics]`, every type takes
every module generic and the context, whatever its body mentions:

```rust
#[cgp_module]
#[generics(T)]
#[use_type(HasCurrencyType.Currency)]
pub mod tags {
    use super::HasCurrencyType;

    pub struct Tag {
        pub currency: Currency, // the generated `Tag<Currency, T>` never uses `T`
    }
}
```

The macro writes the struct over its abstract types and the module's generics into a hidden
[inner module](../../reference/macros/cgp_module.md#module-types), as
`tags_types::Tag<Currency, T>`. This inner item fails with `E0392` on `T`, and a module lifetime the
type does not borrow for fails the same way on `'a`. A type that names neither an abstract type nor
`Self` leaves the alias's `Context` unused, and the alias fails with `E0091`.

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

**A private type that names `Self` in a signature without `Self: Sized`.** The inner item takes
the context as a type parameter, which Rust requires to be sized, while a trait's method does not
assume `Self: Sized`. A private function's signature names a private type through its alias over
`Self`, in the module's private trait, so the signature fails with `E0277`:

```rust
#[cgp_module]
pub mod holders {
    use core::marker::PhantomData;

    struct Holder {
        context: PhantomData<Self>, // the generated `Holder<__Context__>` needs a sized context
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
and these mistakes leave it with the wrong count (`E0107`):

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
pub fn value_of(&self, tagged: Tagged) -> u32 {
    let Tagged { value, .. } = tagged;
    value
}
```

**Arguments on the bare name of an open type.** The import gives the type its arguments once, and
the bare name stands for the result. A name with arguments of its own is not rewritten, so in a
signature it is the alias itself, whose first parameter is the context:

```rust
#[cgp_fn]
#[use_type(Tags<u8>.{open Tagged<u32>})]
pub fn value_of(&self, tagged: Tagged<u32>) -> u32 { // the import makes this `Tagged`
    let Tagged { value, .. } = tagged;
    value
}
```

This fails with `E0107` as well, and the `u32` that lands in the place of the context adds an
`E0277`.

**A module type that is not open.** Outside the module, a type is opaque unless `#[use_type]` opens
it, also when it is the field of a type that is open. In a module with a `Label` and a `Shape` that
holds one, a function that opens `Shape` alone cannot pass its `label` on:

```rust
#[cgp_fn]
#[uses(IsBlank)]
#[use_type(HasShapeTypes.{open Shape})] // needs `open Label` too
pub fn is_blank_shape(&self, shape: Shape) -> bool {
    self.is_blank(shape.label)
}
```

The field has the type `shape_types::shape_types_types::Label<…>`, and `is_blank` takes
`<Self as HasShapeTypes>::Label`. Without the pin of an open import, the compiler does not take the
two as one type, so the call fails with `E0308`. A plain import of `Label` leaves it just as opaque:
a function that takes a `Label` and puts it into a `Shape` fails the same way, with the two types
the other way round.

**A module type without its context.** The alias `Amount<Context>` stands for the inner item
`Amount<<Context as HasQuantityType>::Quantity>`, and many contexts can have one `Quantity`. The
compiler therefore cannot infer `Context` from the inner item, also where the signature names it,
and a bare name in an expression or a pattern fails with `E0284`:

```rust
pub fn double(amount: &Amount<App>) -> Amount<App> {
    let doubled = Amount { quantity: amount.quantity * 2 }; // `Amount::<App> { .. }`
    doubled
}
```

`#[use_type]` writes the context into each name of an open type, and `#[cgp_module]` does so for the
module's own types. Neither reads the tokens of another macro's call, so a variant inside `matches!`
or `vec!` keeps its bare name and fails too, although the type is open.

The macro leaves these to the compiler by design: the user places each unused parameter in a
`PhantomData` and writes the outlives bound and `where Self: Sized`, and `#[use_type]` cannot see
the module's items when it pins an open import. Nor does it see which types a body needs open. Each
is an acceptable failure. The omitted default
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
  "required by an implicit `Sized` bound in `holders_types::Holder`" on the type's name. One `help:`
  adds `where Self: Sized` to the function, and another relaxes the type's parameter as
  `struct Holder: ?Sized`, which is not valid Rust for a struct.
- **Open import:** [`E0107`](../error_codes/e0107.md) on the opened name. A type without abstract
  types gives "struct takes 0 generic arguments but 1 generic argument was supplied". A lifetime the
  alias lacks gives two, "associated type takes 0 lifetime arguments but 1 lifetime argument was
  supplied" and "type alias takes 0 lifetime arguments" in the same form. An omitted default gives
  "type alias takes 3 generic arguments but 2 generic arguments were supplied", with a note that
  lists the alias's parameters, `Context`, `T`, and `V`.
- **Arguments on an open name:** [`E0107`](../error_codes/e0107.md) on the name in the signature,
  "type alias takes 3 generic arguments but 1 generic argument was supplied", with the same note.
  [`E0277`](../error_codes/e0277.md) errors follow, on the function and on the name:
  ``the trait bound `u32: DelegateComponent<CurrencyTypeProviderComponent>` is not satisfied``
  and its `IsProviderFor` counterpart, each "required for `u32` to implement
  `CurrencyTypeProvider<u32>`".
- **Type that is not open:** [`E0308`](../error_codes/e0308.md) "mismatched types", with the caret
  on the value and a note that sets the associated type
  `<__Context__ as shape_types::HasShapeTypes>::Label` against the enum
  `shape_types::shape_types_types::Label<<__Context__ as HasNameType>::Name>`. A `help:` proposes to
  constrain the associated type to the enum. In a `#[cgp_impl]`, that is an edit after the
  attribute, where no bound can go.
- **Missing context:** [`E0284`](../error_codes/e0284.md) "type annotations needed", with the caret
  on the bare name and the label "cannot infer type for type parameter `Context` declared on the
  type alias `Amount`". A note adds "cannot satisfy `<_ as HasQuantityType>::Quantity == u64`".
  Inside the call of another macro, the caret stands on the name in the call.

The nightly that `cargo-cgp` pins prints some of these differently, as its `.rust.stderr` snapshots
show: the `E0309` lacks the note on the field, and the `E0107` of an omitted default comes twice.
For arguments on an open name, its `E0277` errors name `u32: CurrencyTypeProvider<u32>`.

## Where the root cause is

The root cause is **present in the primary error** of each shape, though the message names
parameters and types the user did not write: the alias's `Context` and `T`, and the impl's
`__Context__`. The carets lead back to the user's tokens. The unused parameter's caret sits on the
`#[generics]` parameter or on the type's name, and the outlives bound's label sits on the module's
`'a`, with stable's note on the borrowing field. The unsized context's note names the inner item,
and its first `help:` writes the fix on the function. An open import's caret sits on the opened
name, and for an omitted default the note's parameter list names the trait argument the import left
out. For a type that is not open, both sides of the note stand for one module type, and the missing
import is named nowhere. For a missing context, the caret is at the place of the fix, and the label
names a parameter `Context` that the program did not write. For arguments on an open name, the first
parameter in the note, `Context`, tells that the arguments belong to the import, and the `E0277`
errors are a consequence.

## How cargo-cgp presents it

`cargo-cgp` rewords the two mistakes at a use of a module type. Its `[CGP-E073]` names the type that
is not open, with a `help` that opens it, and `[CGP-E074]` the type that lacks its context, with a
`help` that writes it. Inside the call of another macro, a note says why the macros of CGP did not
write the context. A type that is not open beside a fixed abstract type keeps rustc's error, which
proposes a constraint on the inner item. Under `#[use_type(HasNameType.{Name = String})]`, that
item reads `Label<String>` and names no context, and a value of another context reads the same.

The other shapes pass through without a `[CGP-Exxx]` code. The tool drops rustc's `where` suggestion
from the `E0309`, which names a place the user cannot write, and keeps both of the unsized context's
suggestions, the `?Sized` relaxation included. For the omitted default, the tool prints the `E0107`
once. The mistake is inside one import, so its fixture has the quality `local`.

## Resolving it

Match the type's body, or the import, to the parameters the macro generates:

- **Unused parameter:** add a `PhantomData` field for each parameter the body leaves unused, as
  `PhantomData<U>`, `PhantomData<Self>` for the context, or `PhantomData<&'a ()>` for a module
  lifetime; a module const needs none. A type alias cannot hold a field, so a capturing alias names
  the context and every module generic in its body. A type that should not take every module
  generic belongs in a module of its own.
- **Outlives bound:** state the bound on the module, as `#[uses(HasCurrencyType<Currency: 'a>)]` or
  `#[extend_where(Currency: 'a)]`, as
  [`#[generics]`](../../reference/attributes/generics.md#outlives-bounds) describes, and ignore
  rustc's suggestion. A consumer that opens such a type states its own bound.
- **Unsized context:** write `where Self: Sized` on each function whose signature names the type,
  and ignore the `?Sized` suggestion.
- **Open import:** name a type without abstract types directly, through a plain import; write the
  trait's argument that a default would fill, as `Tags<u8>.{open Tagged<u32>}`; and drop a lifetime
  argument, or give the associated type and its alias the lifetime.
- **Arguments on an open name:** write the name bare, as `tagged: Tagged`, and leave the arguments
  to the import.
- **Type that is not open:** add the type to the open import, as
  `HasShapeTypes.{open Shape, open Label}`, or turn its plain import into an open one. An attribute
  takes each name once, so rename a second type of one name, as
  `Tags.{open Tagged<u8>, open Tagged<u32> as Tagged2}`. For a type of another parameter than the
  context, add an `in`, as `HasShapeTypes.{open Label} in Item`. Ignore rustc's constraint on the
  inner item.
- **Missing context:** write the context after the type's name, as `Amount::<App> { .. }` and
  `Balance::<App>::Held(..)`. In the call of another macro, inside a body that `#[use_type]` or
  `#[cgp_module]` rewrites, the context is `Self`, as `Slot::<Self>::Inside`. Naming the type
  outside the call, as `if let` does in place of `matches!`, needs no argument there.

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
  an open import of a generic associated type without the trait's defaulted argument; the snapshots
  pin the `E0107` on the opened name (`local`).
- [`lowering/module-type-parameters/cgp_module_open_lifetime_without_parameter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_open_lifetime_without_parameter.rs):
  an open import that gives a lifetime to a hand-written associated type and alias that take none;
  the snapshots pin both `E0107` errors on the opened name (`acceptable`).
- [`lowering/module-type-parameters/cgp_module_inner_type_not_open.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_inner_type_not_open.rs):
  a `#[cgp_fn]` that opens a struct and not the type of the field that it passes on; the snapshots
  pin `E0308` on the call (`[CGP-E073]`, `acceptable`).
- [`lowering/module-type-parameters/cgp_module_inner_types_not_open_in_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_inner_types_not_open_in_provider.rs):
  a `#[cgp_impl]` with two such fields of two types; the snapshots pin an `E0308` for each
  (`[CGP-E073]`, `acceptable`).
- [`lowering/module-type-parameters/cgp_module_type_not_open_on_named_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_type_not_open_on_named_context.rs):
  a `#[cgp_impl]` that names its context, with a field of a type that is not open; the snapshots pin
  `E0308` (`[CGP-E073]`, `acceptable`).
- [`lowering/module-type-parameters/cgp_module_type_not_open_on_component_parameter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_type_not_open_on_component_parameter.rs):
  a provider for a concrete context, with such a field of a type on an argument of its component;
  the snapshots pin `E0308` (`[CGP-E073]`, `acceptable`).
- [`lowering/module-type-parameters/cgp_module_types_of_one_name_not_open.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_types_of_one_name_not_open.rs):
  a call that takes `Tagged<u8>` and `Tagged<u32>` in one value, neither of them open; the snapshots
  pin one `E0308` on both (`[CGP-E073]`, `acceptable`).
- [`lowering/module-type-parameters/cgp_module_plain_import_in_open_struct.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_plain_import_in_open_struct.rs):
  a plain import of a type that goes into an open struct; the snapshots pin `E0308` with the inner
  item as the expected type (`[CGP-E073]`, `acceptable`).
- [`lowering/module-type-parameters/cgp_module_type_without_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_type_without_context.rs):
  plain code that names a struct and an enum of a module without a context, in expressions and in a
  pattern; the snapshots pin an `E0284` for each (`[CGP-E074]`, `acceptable`).
- [`lowering/module-type-parameters/cgp_module_type_under_written_paths_without_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_type_under_written_paths_without_context.rs):
  plain code that names a type by a renaming import and by a path; the snapshots pin an `E0284` for
  each (`[CGP-E074]`, `acceptable`).
- [`lowering/module-type-parameters/cgp_module_open_type_in_macro_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_open_type_in_macro_call.rs):
  open types named inside `matches!` and `vec!`, in a `#[cgp_fn]` and a `#[cgp_impl]`; the snapshots
  pin an `E0284` for each (`[CGP-E074]`, `acceptable`).
- [`lowering/module-type-parameters/cgp_module_own_type_in_macro_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_own_type_in_macro_call.rs):
  a module function that names the module's own type inside `matches!`; the snapshots pin `E0284`
  (`[CGP-E074]`, `acceptable`).
- [`lowering/module-type-parameters/cgp_module_type_in_macro_call_in_plain_code.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_type_in_macro_call_in_plain_code.rs):
  plain code that names a module type inside `matches!`; the snapshots pin `E0284`, as outside the
  call (`[CGP-E074]`, `acceptable`).
- [`lowering/module-type-parameters/cgp_module_type_in_macro_that_writes_definition.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_type_in_macro_that_writes_definition.rs):
  two macros of the program that each write a whole `#[cgp_fn]` with a bare name in it; the
  snapshots pin an `E0284` for each (`[CGP-E074]`, `acceptable`).
- [`lowering/module-type-parameters/cgp_module_plain_import_struct_literal.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_plain_import_struct_literal.rs):
  a struct literal of a type that is imported plain; the snapshots pin `E0308` (`[CGP-E073]`,
  `acceptable`).
- [`lowering/module-type-parameters/cgp_module_types_of_dependency.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_types_of_dependency.rs):
  both mistakes on the types of a module in another crate (`[CGP-E073]` and `[CGP-E074]`,
  `acceptable`).
- [`lowering/module-type-parameters/cgp_module_type_not_open_beside_equality.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_type_not_open_beside_equality.rs):
  a type that is not open in a function that fixes the abstract type; the snapshots pin rustc's
  `E0308` (`local`).

## Related

- [`#[cgp_module]`](../../reference/macros/cgp_module.md#module-types) and
  [`#[generics(...)]`](../../reference/attributes/generics.md): the parameters each module type
  takes, the `PhantomData` fields, the outlives bound, and `where Self: Sized`.
- [`#[use_type]`](../../reference/attributes/use_type.md#open-imports): the open import's pin and
  its arguments, and the limits its known issues list, a macro body among them.
- [`cgp_module` implementation document](../../implementation/entrypoints/cgp_module.md#failure-modes):
  the failure modes the macro leaves to the compiler.
- [Out-of-scope generated name](out-of-scope-generated-name.md#a-cgp_modules-attribute-trait-or-an-open-imports-alias):
  the sibling lowering class for a module's attribute trait or an open import's alias that is not in
  scope (`E0405`, `E0425`, `E0422`).
- [Wrong component half](wrong-component-half.md): the other lowering class reported under
  `E0107`, a trait named with one argument too many or too few.
- [`E0392`](../error_codes/e0392.md), [`E0091`](../error_codes/e0091.md),
  [`E0309`](../error_codes/e0309.md), [`E0107`](../error_codes/e0107.md),
  [`E0277`](../error_codes/e0277.md), [`E0308`](../error_codes/e0308.md), and
  [`E0284`](../error_codes/e0284.md): the Rust codes this class is reported under.
- [Debugging CGP compile errors](../../guides/debugging.md): the prescriptive playbook this catalog
  supports.
