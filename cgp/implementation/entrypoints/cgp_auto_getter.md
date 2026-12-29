# `#[cgp_auto_getter]`: implementation

`#[cgp_auto_getter]` derives a single blanket getter impl over `HasField` from a trait's method
names, so any context whose field names match the getters gains the trait with no wiring. This
document covers how that works internally; for the accepted syntax and the complete expansion a user
sees, read the reference document
[reference/macros/cgp_auto_getter.md](../../reference/macros/cgp_auto_getter.md).

## Entry point

The macro is driven by the `cgp_auto_getter` function in
[cgp-macro-lib/src/cgp_auto_getter.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_auto_getter.rs),
which takes no attribute argument, parses the item into a `syn::ItemTrait`, then runs the two-step
transform and emits the result.

```rust
let item = ItemCgpAutoGetter::preprocess(&item_trait)?;
let items = item.to_items()?;
```

The macro rejects any attribute argument up front with "#[cgp_auto_getter] does not accept any
attribute argument", because unlike `#[cgp_getter]` it has no provider name, component, or keys to
accept. Applying it to a non-trait item fails at `parse2::<ItemTrait>`. All real logic lives in
`cgp-macro-core`.

## Pipeline

The macro moves through two short steps, both methods on `ItemCgpAutoGetter`, documented in the
[`cgp_getter` AST stack](../asts/cgp_getter.md) alongside `#[cgp_getter]`.

- **preprocess** strips the CGP modifier attributes off the trait and keeps the cleaned trait; there
  is no component to derive, so this stage does little more than the attribute split.
- **to_items** parses the trait's methods into `GetterField`s and emits the trait unchanged followed
  by one blanket impl of that trait for `__Context__`.

## Generated items

`#[cgp_auto_getter]` emits exactly two items: the trait as written, and a single blanket impl over
`__Context__` that implements every getter by reading the like-named field. Unlike `#[cgp_getter]`,
there is no provider trait, no component marker, and no `UseField`/`UseFields`/`WithProvider` impls:
the field each getter reads is fixed to the method name, so nothing is left to wire.

Each getter body reads its field with `get_field(PhantomData::<Symbol!("...")>)` and appends the
field-mode conversion for its return type, and the field itself becomes a `HasField` bound on the
impl:

```rust
// input
#[cgp_auto_getter]
pub trait HasFoo {
    fn foo(&self) -> &str;
}

// derived blanket impl
impl<__Context__> HasFoo for __Context__
where
    __Context__: HasField<Symbol!("foo"), Value = String>,
{
    fn foo(&self) -> &str {
        ::core::convert::AsRef::as_ref(self.get_field(PhantomData::<Symbol!("foo")>))
    }
}
```

The conversions are exactly those `#[cgp_getter]` uses, because both macros share the
[getter-field parsing](../asts/cgp_getter.md). A `&str` return reads a `String` field through
`AsRef::as_ref`, `Option<&T>` reads `Option<T>` through `Option::as_ref`, `&[T]` reads an
`AsRef<[T]>` field, `MRef<'_, T>` wraps the borrow in `MRef::Ref`, an owned return copies through
`copy_value` and requires the declared return type to be `Copy`, and a plain `&T` is taken by
reference. A `&mut self` receiver selects the mutable
mirrors: a plain `&mut T` is a bare `get_field_mut`, `&mut str` goes through `AsMut::as_mut`,
`&mut [T]` reads an `AsMut<[T]>` field via `.as_mut()`, `Option<&mut T>` appends `.as_mut()`, and
`Option<&mut str>` appends `.as_deref_mut()`. The difference is only that `#[cgp_auto_getter]` emits
a blanket impl on `__Context__` while `#[cgp_getter]` emits provider impls.

## Behavior and corner cases

**A supertrait on the getter trait becomes a context bound on the impl.** The trait's supertrait
constraints are lowered to a `__Context__: Supertrait` predicate on the blanket impl, so a getter
trait can require other traits of any context that implements it without those constraints appearing
on the impl's `Self` in trait position.

**A single associated return type is supported and inferred.** A getter trait may declare one
`type Name;` used as its method's return type; the blanket impl adds `Name` as a generic parameter,
sets `type Name = Name;`, and carries any bound on it (for example `Name: Display`, or a
self-referential `Scalar: Mul<Output = Self::Scalar>`) onto the impl with `Self::Name` rewritten to
the parameter. More than one associated type, or an associated type alongside more than one method,
is rejected.

**A generic parameter on the trait is preserved onto the impl.** A trait generic over a type
parameter keeps that parameter on the blanket impl and threads it through the field bound, so the
same getter works for any field type inferred from the argument.

**A getter can read a field of another type.** A method with a typed receiver
(`fn foo_bar(foo: &Self::Foo) -> &Self::Bar`) reads the field out of that receiver type; `Self` in
the receiver is rewritten to the context, and the `HasField` bound lands on the receiver type rather
than the context.

**An optional reference to an unsized type is rejected.** The `Option<&T>` form reads an
`Option<T>` field, and an `Option` holds only a sized value, so `Option<&[T]>` and
`Option<&dyn Trait>` (and their `&mut` forms) have no field to read. `parse_field_type` rejects them
before lowering, with the caret on the written type and a message naming the sized container to read
instead, each with the referent the getter wrote, as for `Option<&[u8]>`:

```text
error: `Option<&[u8]>` would read an `Option<[u8]>` field, which cannot exist because a slice is unsized; read an `Option<Vec<u8>>` field as `Option<&Vec<u8>>` instead
```

A parenthesized trait object such as `Option<&(dyn Debug + Send)>` is read through its parentheses,
and a `macro_rules!` `$t:ty` fragment, as in `Option<&$t>`, through its invisible group. The check
is syntactic, so an unsized type written as a plain path, such as `Option<&Path>`, is not caught
here (see [Failure modes](#failure-modes)). The rejection is shared by `#[cgp_getter]` and
`#[cgp_fn]` implicit arguments, which call the same parser, and the `cargo-cgp` UI fixture
[`pass-through/option_slice.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/option_slice.rs)
pins what a user sees.

## Failure modes

**An optional reference to an unsized type named by a path reaches the compiler.** The parser sees
only tokens, and a path such as `Path`, `OsStr`, or a program's own dynamically sized struct does
not show that its type is unsized, so `Option<&Path>` is lowered by the `Option<&T>` rule to a
`HasField` bound over the ill-formed `Option<Path>`:

```rust
#[cgp_auto_getter]
pub trait HasConfigPath {
    fn config_path(&self) -> Option<&Path>; // reads an `Option<Path>` field, which cannot exist
}
```

The compiler rejects it with `E0277` on the attribute. Deciding this needs the type's definition,
which the macro cannot see at expansion, so the failure is deferred to the compiler by design. It is
the [ill-formed generated type](../../errors/lowering/ill-formed-generated-type.md) error class,
pinned by the `cargo-cgp` fixture
[`lowering/ill-formed-generated-type/option_unsized_path.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/ill-formed-generated-type/option_unsized_path.rs).

## Known issues

A `&mut self` getter returning a shared `Option<&T>` or `Option<&str>` fails with `E0308`.
`GetterField` in
[types/getter/method.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/getter/method.rs)
chooses the option conversion from the receiver's mutability rather than from the return type's, so
it emits `.as_mut()` or `.as_deref_mut()` and produces an `Option<&mut T>` that does not coerce to
the declared type. The fix is to key the conversion off the return type, as `#[cgp_fn]` implicits
already do; see the [reference Known issues](../../reference/macros/cgp_auto_getter.md#known-issues)
for the workaround.

`ItemCgpAutoGetter::preprocess` runs `CgpComponentAttributes::preprocess` on the trait so that
`#[extend]` and `#[use_type]` apply, then discards the returned `CgpComponentAttributes`. The
collector strips `#[prefix]`, `#[derive_delegate]`, `#[derive_dyn]`, and `#[derive_dispatch]` off
the trait along with the two it applies, so each of the four on a `#[cgp_auto_getter]` is accepted
silently and emits nothing, because the macro does not generate a component to register into a
namespace, to dispatch, or to call through a dyn value. Rejecting the four with a spanned error, as
the macro already rejects an attribute argument and as `#[cgp_getter]` rejects `#[derive_dyn]` and
`#[derive_dispatch]`, would be the cleaner behavior.

## Snapshots

Every `snapshot_cgp_auto_getter!` invocation across the suite is indexed here, since these snapshots
all belong to this entrypoint:

- [getters/string_auto.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/string_auto.rs):
  the canonical plain case: a `&str` getter over a `String` field, `AsRef::as_ref` applied, no wiring.
- [getters/copy_auto.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/copy_auto.rs):
  an owned return copied out by value through `copy_value`.
- [getters/mref_auto.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/mref_auto.rs):
  an `MRef<'_, String>` return wrapping the borrow in `MRef::Ref`.
- [getters/option_auto.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/option_auto.rs):
  an `Option<&String>` return reading an `Option<String>` field via `.as_ref()`.
- [getters/option_str_auto.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/option_str_auto.rs):
  an `Option<&str>` return reading an `Option<String>` field via `OptionAsRef::option_as_ref`,
  composing the `&str` and option cases.
- [getters/slice_auto.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/slice_auto.rs):
  a `&[u8]` return reading an `AsRef<[u8]>` field via `.as_ref()`.
- [getters/mut_str_auto.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/mut_str_auto.rs):
  a `&mut self` getter returning `&mut str`, reading the `String` field through
  `HasFieldMut`/`get_field_mut` and calling `AsMut::as_mut`.
- [getters/mut_slice_auto.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/mut_slice_auto.rs):
  a `&mut self` getter returning `&mut [u32]`, bounding the field by `AsMut<[u32]>` and
  calling `.as_mut()`.
- [getters/mut_option_auto.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/mut_option_auto.rs):
  a `&mut self` getter returning `Option<&mut u32>`, reading the `Option<u32>` field via
  `.as_mut()`.
- [getters/mut_option_str_auto.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/mut_option_str_auto.rs):
  a `&mut self` getter returning `Option<&mut str>`, reading the `Option<String>` field via
  `.as_deref_mut()`, the mutable mirror of `option_str_auto.rs`.
- [getters/mut_ref_auto.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/mut_ref_auto.rs):
  a `&mut self` getter returning a plain `&mut u32`, a bare `get_field_mut` with no conversion.
- [getters/non_self_auto.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/non_self_auto.rs):
  a non-`self` getter reading a field out of another type (`&Self::Foo`).
- [getters/auto_getter_generic.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/auto_getter_generic.rs):
  a trait generic over a type parameter, keyed by a `PhantomData<Foo>` tag.
- [getters/assoc_type_auto_getter.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/assoc_type_auto_getter.rs):
  a local associated return type inferred from the field, with a `Display` bound carried onto the
  impl.
- [getters/assoc_type_self_referential_auto.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/assoc_type_self_referential_auto.rs):
  a self-referential associated-type bound surviving onto the impl with `Self::Scalar` rewritten to
  the parameter.
- [getters/abstract_type_extend.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/abstract_type_extend.rs),
  [getters/abstract_type_use_type.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/abstract_type_use_type.rs):
  getters whose return type is an abstract type imported via `#[extend]` and `#[use_type]`; each
  file pins both the auto and the full getter variant.

Each conversion listed under Generated items has a snapshot; the plain `&T` form is covered by the
associated-type and non-`self` getters, which return `&Self::Name` and `&Self::Bar`.

## Tests

Each snapshot file also derives a concrete context and asserts the getter resolves, so the snapshot
files carry the behavioral checks too:

- [getters/string_auto.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/string_auto.rs)
  asserts `context.foo()` returns the `foo` field's contents as `&str`.
- [getters/assoc_type_auto_getter.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/assoc_type_auto_getter.rs)
  confirms the associated type is inferred and the getter compiles under the `Display` bound.
- [getters/auto_getter_generic.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/auto_getter_generic.rs)
  confirms the generic-parameter getter applies to any inferred field type.
- [abstract_types/use_type_foreign_getter.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_foreign_getter.rs)
  imports a foreign abstract type with `#[use_type(HasUserIdType.UserId in App)]`, so the getter's
  return type is `<App as HasUserIdType>::UserId` and the trait gains the `App: HasUserIdType`
  bound.
- [getters/copy_concern.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/getters/copy_concern.rs)
  confirms an owned return copies a `Copy` field through `copy_value` instead of calling its
  hand-written `Clone` impl.

The rejection cases confirm the macro refuses malformed input:

- [parser_rejections/getters.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/getters.rs)
  drives `cgp_auto_getter` with const, async, unsafe, and generic getter methods, a by-value `self`
  receiver, a `&mut` return under a `&self` receiver, an optional reference to a slice or a trait
  object (each with its message), two associated types, an associated type beside a second method,
  an associated const, and an attribute argument, and asserts each is rejected.

## Source

- Entry point: `cgp_auto_getter` in
  [cgp-macro-lib/src/cgp_auto_getter.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_auto_getter.rs),
  which rejects any attribute argument and runs `ItemCgpAutoGetter::preprocess(...).to_items()`.
- The stack:
  [cgp-macro-core/src/types/cgp_auto_getter/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/cgp_auto_getter/),
  documented in [asts/cgp_getter.md](../asts/cgp_getter.md): `item.rs` sets the `__Context__`
  identifier and drives field parsing, and `blanket.rs` builds the single blanket impl.
- Getter-method parsing and the return-type shorthands, shared with `#[cgp_getter]`:
  [cgp-macro-core/src/functions/getter/parse.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/functions/getter/parse.rs),
  [cgp-macro-core/src/functions/field/parse.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/functions/field/parse.rs),
  and
  [cgp-macro-core/src/types/getter/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/getter/).
- Fragment construction: [parse_internal!](../macros/parse_internal.md).
