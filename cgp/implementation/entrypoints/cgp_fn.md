# `#[cgp_fn]`: implementation

`#[cgp_fn]` turns one plain Rust function into a trait with a single blanket implementation by
deriving a trait carrying the method and a blanket impl of that trait over a generic context,
pulling every `#[implicit]` argument out of the signature and reading it from a field of the context
or of an earlier argument. This document covers how that works internally; for the accepted syntax
and the complete expansion a user sees, read the reference document
[reference/macros/cgp_fn.md](../../reference/macros/cgp_fn.md).

## Entry point

The macro is driven by the thin `cgp_fn` function in
[cgp-macro-lib/src/cgp_fn.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_fn.rs),
which parses the attribute into an optional trait-name `Ident` and the item into a `syn::ItemFn`,
then runs the two-stage pipeline and emits the result.

```rust
let item_cgp_fn = ItemCgpFn { ident, item_fn };
let items = item_cgp_fn.preprocess()?.to_items()?;
```

Two failures surface at the boundary: applying the macro to a non-function item fails at
`parse2::<ItemFn>`, and a malformed attribute (anything other than a single optional identifier)
fails at `parse2::<Option<Ident>>`. All real logic lives in `cgp-macro-core`.

## Pipeline

The macro moves through two stages, each a method on the AST type the previous one produced; the
[`cgp_fn` AST stack](../asts/cgp_fn.md) documents those types in full.

- **preprocess** normalizes the function into the pieces the emit stage needs: it derives the trait
  name (the attribute identifier, or the function name converted to PascalCase), extracts the
  `#[implicit]` arguments out of the signature and prepends their field-reading bindings to the
  body, splits the companion attributes (`#[uses]`, `#[extend]`, `#[use_type]`, and the rest) out of
  the raw attribute list, lowers [`#[handle_log]`](../asts/attributes/handle_log.md#what-the-host-injects)
  and then [`#[handle_error]`](../asts/attributes/handle_error.md#what-the-host-injects) when
  present, and moves the function's generics aside.
- **to_items** renders the two output items: the trait carrying the method signature, then the
  blanket impl over `__Context__` carrying the body. With
  [`#[handle_error]`](../asts/attributes/handle_error.md), both items apply the error import that
  preprocess added, and the impl joins the bounds of the rewritten magic methods into one `Self:`
  predicate when there are any; with [`#[handle_log]`](../asts/attributes/handle_log.md), the impl
  joins the bounds of the rewritten magic macros into one `Self:` predicate after it.

## Generated items

`#[cgp_fn]` emits exactly two items in a fixed order: the trait with the method, and the blanket
impl of that trait for the reserved context type `__Context__`. There is no provider struct, no
component marker, and no wiring: the method becomes available on every context that satisfies the
impl's `where` clause. The function's own doc comment stays on the method, where the function's body
lands, and the trait carries a `#[doc]` line naming the operation; when the function has no doc, the
method gets one too, so a crate that enables `missing_docs` reports neither.

The interesting transform is what happens to an `#[implicit]` argument. The argument is removed from
the method signature entirely, its field or getter is required as a predicate on the impl, and a
`let` binding that reads the value is spliced onto the front of the body so the original body sees
the name unchanged:

```rust
// input
#[cgp_fn]
pub fn greet(&self, #[implicit] name: &str) {
    println!("Hello, {}!", name);
}

// derived trait: the implicit argument is gone from the signature
pub trait Greet {
    fn greet(&self);
}

// derived blanket impl: the field is a bound, the binding is prepended
impl<__Context__> Greet for __Context__
where
    Self: HasField<Symbol!("name"), Value: AsRef<str> + 'static>,
{
    fn greet(&self) {
        let name: &str = self.get_field(PhantomData::<Symbol!("name")>).as_ref();
        println!("Hello, {}!", name);
    }
}
```

The read is decided by `implicit_read` in `types/implicits/read.rs`. A bare owned value becomes a
`CopyField: ValueGetter<Self, Tag, Value = T>` predicate and a `get_value` binding, checked by
`CopyField`'s `Value` type. A named getter, `#[implicit(G)]`, becomes a `G: ValueGetter` predicate
for an owned argument or a `G: FieldGetter` predicate for a `&T`, with no conversion; the binding
calls the matching trait method. A bare reference argument keeps the `HasField` bound and the
field-mode conversion, chosen as the getter macros choose it: a `&str` argument reads any
`AsRef<str>` field and appends `.as_ref()`, an `Option<&T>` reads an `Option<T>` field and appends
`.as_ref()`, an `Option<&str>` reads any `Option<U>` whose `U` implements `AsRef<str>` and appends
`.option_as_ref()`, an `&[T]` reads an `AsRef<[T]>` field and appends `.as_ref()`, and a plain `&T`
is taken by reference with no conversion. Each reference mode has a mutable mirror selected by a
`&mut` in the argument's type: a `&mut T` reads through `HasFieldMut`/`get_field_mut`; a `&mut [T]`
reads an `AsMut<[T]>` field and appends `.as_mut()`; an `Option<&mut T>` reads an `Option<T>` field
and appends `.as_mut()`; an `Option<&mut str>` appends `.as_deref_mut()`. Every mutable read
requires a `&mut self` receiver, while every immutable argument reads through `HasField`/`get_field`
regardless of the receiver. The slice and option modes are keyed off the *argument's own* reference,
not the receiver's, so an immutable `&[T]` keeps its shared `AsRef<[T]>` bound even under a
`&mut self` receiver rather than being forced mutable. These reference modes are shared with
`#[cgp_auto_getter]` and `#[cgp_getter]` through the
[field-parsing helpers](../asts/cgp_getter.md); the difference is only where the read lands: a
prepended `let` in the body here, a getter-method body there.

An argument with a source, `#[implicit(in request)]`, takes the same path with two parts replaced.
The type of `request` stands where the predicate names `Self`, and `request` itself, borrowed as its
type needs, stands where the binding passes `self`. Both parts come from one `ImplicitSource`, as
[asts/cgp_fn.md](../asts/cgp_fn.md#implicitsource-and-the-parts-that-decide-it) describes.

## Behavior and corner cases

**Generic parameters and the `where` clause split deliberately.** Every generic parameter in the
function's `<...>` list is copied onto both the generated trait and the impl, while the function's
own `where` clause is treated as an impl-side dependency and lands only on the impl, hidden from the
trait interface. The impl's `where` clause is assembled in a fixed order: the function's own clause,
then one `Self:` predicate carrying the `#[extend]` bounds followed by the `#[uses]` bounds, then
the `#[extend_where]` predicates, then the implicit arguments' predicates, on `Self` first and then
on the type of each source, and last the predicates `#[use_type]` and `#[use_provider]` add.
User-declared bounds therefore come first, but field bounds are not the last entries when an
abstract type or a provider is imported.

**The companion attributes are layered into the same two items.** `#[uses(Trait)]` and
`#[extend(Trait)]` each push a `Self: Trait` predicate onto the impl; `#[extend(Trait)]`
additionally makes `Trait` a supertrait of the generated trait, `#[extend_where(...)]` adds its
predicates to both the trait's and the impl's `where` clauses, `#[impl_generics(...)]` inserts
parameters into the impl generics only, and `#[use_type]`/`#[use_provider]` transform the trait and
impl as documented on their own pages. Any attribute the parser does not recognize (for example
`#[async_trait]` or `#[allow(...)]`) is preserved as a raw attribute and re-attached to both the
trait and the impl.

**The visibility is moved, not copied.** `preprocess` takes the function's visibility off the inner
`ItemFn` and re-applies it to the generated trait, so the emitted method inside the trait is always
inherited-visibility while the trait itself carries the `pub` the user wrote.

**A malformed `#[implicit]` attribute and an unsupported getter are rejected.**
`parse_implicit_attr` accepts a bare `#[implicit]`, a getter type, a source, or both, as
`#[implicit(G in foo)]`. It returns a spanned error for an empty list, a name-value form, more than
one getter type, and `in self`, which has a message of its own. It rejects them at
the attribute rather than leaving a stray attribute on the parameter, which would surface downstream
as an obscure `cannot find attribute 'implicit'` error. `implicit_read` returns a getter rejection
with its message when a named getter appears on `&str`, `&[T]`, `Option<&...>`, `MRef`, or a mutable
form.

**A source is found and bounded before the read is built.** `find_source` finds the nearest earlier
argument of the name, and `owner_of` finds the type that has the field from that argument's declared
type. Each returns an error of its own for every form that cannot be a source, and the extraction
places it on the name in the attribute. A mutable read from a source is rejected on the argument's
type. The macro does not reject two arguments of one name, since that would need a check of its own.

**A mutable implicit argument must be the only one that reads from the context.** The `field_mut` of
each argument follows the argument's own type, not the receiver: it is set from a `&mut` in the
type, whether the outer reference of a `&mut T`/`&mut [T]` or the inner reference of an
`Option<&mut T>`. So a mutable argument reads through `get_field_mut` while every immutable argument
reads through `get_field`, even under a `&mut self` receiver. Because a `get_field_mut` read borrows
the whole context exclusively for the rest of the body, a mutable implicit cannot coexist with any
other read from the context. `check_context_reads` rejects the combination rather than let the macro
emit a blanket impl that fails to borrow-check. The same function rejects a read from the context in
a function without a receiver. Both errors stand on the first argument at fault, and an argument
with a source counts for neither. Any number of purely immutable implicits, by contrast, are shared
borrows and combine freely. A mutable argument additionally requires the `&mut self` receiver
(checked in `parse_field_type`), and a `mut` *pattern* on any implicit argument is rejected
outright. These checks are enforced during implicit-argument extraction.

**Argument patterns reach only the impl.** Rust denies patterns in a trait method without a body
(`E0642`), so `LoweredMethod::to_trait_item` declares the method through `strip_patterns` in
`types/blanket_trait/builder.rs`: a by-value receiver and an identifier pattern lose `mut`, `ref`,
and a `@` subpattern, and every other pattern, such as `(a, b)`, becomes `_`. The impl's method
keeps the signature as written, so `mut steps: u32` and `(base, extra): (u32, u32)` bind in the
body. Every macro that lowers through `LoweredMethod` shares the rule, `#[cgp_module]` and
`#[cgp_builder]` included.

## Builder steps

With [`#[builder]`](../../reference/attributes/builder.md), `PreprocessedItemCgpFn::to_items`
appends a builder step's trait and impl after the function's two items, through `to_builder_items`
in `types/cgp_fn/builder_items.rs`, which `#[cgp_module]` shares. `FunctionAttributes::parse` reads
the attribute as a `BuilderAttribute`, a target, field or `..`, and the method's name, and rejects a
second one. `ItemCgpFn::preprocess` rejects `#[use_builder]` and `#[finalize]` through
`reject_composite_attributes`. The step's parts come from two pure helpers:

- **`ReturnShape::parse`** in `types/builder/return_shape.rs` reads the return type as `Plain` or
  `Fallible`, the latter for a last path segment `Result` with two type arguments, keeping the
  source's whole `Result` path for `with_success`. It rejects a `Result` with another argument count
  and a missing return type.
- **`builder_signature_and_call`** decides the call from the receiver: `&self` and `&mut self` call
  with `&__context__` or `&mut __context__`, and a source without a receiver makes an initializer.
  It renames the explicit arguments `__arg0__`, `__arg1__`, and so on, so any pattern still binds in
  the source's impl, and it rejects a consuming or typed receiver and a method named like the
  source.

`to_builder_items` then fills a `BlanketTraitBuilder`. The trait takes the method's name in
PascalCase, the source's generics and visibility, its `#[use_type]` imports, and its pass-through
attributes without its doc, and declares `type Output`. Its supertraits are the ones the caller
passes, then the step's marker: `IsFieldBuilderStep<field>` for a field step and
`IsRecordBuilderStep<success>` for a record step, initializers included, through the `exports`
entries of the same names. The impl adds `__Output__` and requires the
source trait and the insertion, `BuildField` or `CanBuildFrom`, on `__Context__` or, for an
initializer, on `<__Context__ as HasBuilder>::Builder` beside `__Context__: HasBuilder`.
`BlanketTraitBuilder` names an imported type in these predicates through its trait, as
[asts/cgp_fn.md](../asts/cgp_fn.md) describes. The body names each trait by its path in
`cgp::macro_prelude`, through the `BuildField` and `CanBuildFrom` entries of `crate::exports`.

## Failure modes

One acceptable failure follows directly from the generics split above, and it is the boundary that
decides whether a type dependency may stay an `#[impl_generics]` parameter at all. Because
`#[impl_generics(...)]` inserts its parameters into the *impl* generics only, a parameter it
declares is not in scope in the generated trait, so a signature that names one refers to nothing,
and the compiler rejects the generated trait:

```rust
#[cgp_fn]
#[impl_generics(Db: Database)]
pub fn fetch_row(&self, #[implicit] database: &Pool<Db>) -> Db::Row { todo!() }
```

The `&Pool<Db>` annotation is fine, since that parameter is stripped from the signature and becomes
a `HasField` bound on the impl where `Db` *is* in scope; the `Db::Row` return type is not, because
the return type stays on the trait. The macro cannot catch this earlier without deciding for the
author which of the two they meant (promoting the type to an abstract type, or keeping it out of the
signature), so it lowers faithfully and defers. The observable diagnostic is the
[out-of-scope generated name](../../errors/lowering/out-of-scope-generated-name.md) class (`E0433`),
pinned by
[`lowering/out-of-scope-generated-name/impl_generics_in_signature.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/out-of-scope-generated-name/impl_generics_in_signature.rs);
the prescriptive side, when to climb from an inferred parameter to an abstract type, is
[naming a type dependency](../../guides/naming-a-type-dependency.md). Note that an *abstract* type
has no such restriction: [`#[use_type]`](../../reference/attributes/use_type.md) adds its bound to
the generated trait as well as the impl and rewrites the alias in the trait's own signatures, which
is exactly why promoting the type is the fix.

Three further `#[impl_generics]` failures are deferred to the compiler the same way, each a plain
error on the emitted impl. A parameter absent from every implicit argument's type is unconstrained
(`E0207`, caret on the parameter inside the attribute), because the field bound is the only thing
that can determine it. A parameter named after the function collides with the generated trait, whose
name is the function's in PascalCase, so inside the impl the trait's name resolves to the parameter
(`E0404`, caret on the function name). And a parameter default such as `T = u32` parses, because the
argument is a `syn::GenericParam`, and the compiler rejects it on the impl with the deny-by-default
`invalid_type_param_default` lint. None of these is caught by the macro, and each is recorded in
[reference/attributes/impl_generics.md](../../reference/attributes/impl_generics.md).

## Known issues

`#[cgp_fn]` does not support generics on the desugared *method* itself: generic parameters are only
ever lifted onto the trait and impl. A method-level generic is silently treated as a trait/impl
generic rather than rejected, which is the intended limitation rather than a bug: method-level
generics are considered an advanced case better written as an explicit blanket impl or a
[`#[cgp_component]`](../../reference/macros/cgp_component.md) provider.

**A function named with a raw identifier makes the macro panic.** `ItemCgpFn::preprocess` derives
the default trait name by running the function name through `to_camel_case_str` without removing
its `r#` prefix, so `fn r#type` yields the string `R#type`, and `Ident::new` panics because that is
not a valid identifier; the compiler reports "custom attribute panicked". The correct behavior is to
unraw the name first, as `cgp-macro-extra-core`'s `derive_provider_ident` does for
[`#[cgp_computer]`](cgp_computer.md), giving `Type`. An explicit name, `#[cgp_fn(Type)]`, skips the
derivation and avoids the panic. The `panics_on_raw_function_name` test in
[parser_rejections/cgp_fn.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/cgp_fn.rs)
pins the current panic.

## Snapshots

Every `snapshot_cgp_fn!` invocation across the suite is indexed here, since these snapshots all
belong to this entrypoint:

- [implicit_arguments/cgp_fn_greet.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_greet.rs):
  the canonical plain case: one `#[implicit]` `&str` argument dropped from the signature and read
  via `HasField` with `AsRef::as_ref` applied.
- [implicit_arguments/cgp_fn_custom_trait_name.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_custom_trait_name.rs):
  `#[cgp_fn(CanCalculateRectangleArea)]` overrides the generated trait name; two owned `f64`
  implicits each lowered to a `CopyField: ValueGetter` predicate and `get_value` binding.
- [implicit_arguments/cgp_fn_mutable.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_mutable.rs):
  `&mut self` with a mutable implicit argument, reading through `HasFieldMut`/`get_field_mut`.
- [implicit_arguments/cgp_fn_mut_self_immutable.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_mut_self_immutable.rs):
  a `&mut self` receiver with two *immutable* implicit arguments, showing they read through
  `HasField`/`get_field` (the access mode follows the argument, not the receiver) and that several
  immutable implicits may share a `&mut self` receiver.
- [implicit_arguments/cgp_fn_slice.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_slice.rs):
  an immutable `&[u8]` implicit under a `&mut self` receiver, keeping its
  `Value: AsRef<[u8]> + 'static` bound and `.as_ref()` read because the slice mode follows the
  argument's own reference, not the receiver's; also mixes an implicit with a plain explicit
  argument.
- [implicit_arguments/cgp_fn_mut_slice.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_mut_slice.rs):
  a mutable `&mut [u8]` implicit, reading through `HasFieldMut` with a
  `Value: AsMut<[u8]> + 'static` bound and a `get_field_mut(...).as_mut()` read, the mutable mirror
  of the shared-slice case.
- [implicit_arguments/cgp_fn_option_mut.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_option_mut.rs):
  a mutable `Option<&mut u8>` implicit, reading an `Option<u8>` field through `HasFieldMut` with a
  `get_field_mut(...).as_mut()` read that yields `Option<&mut u8>`.
- [implicit_arguments/cgp_fn_owned_tuple.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_owned_tuple.rs):
  an owned, non-path implicit (a tuple) read by value through `CopyField`'s `ValueGetter` bound,
  showing owned types beyond path types are accepted.
- [implicit_arguments/cgp_fn_option_str.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_option_str.rs):
  an `Option<&str>` implicit backed by an `Option<String>` field and read with
  `OptionAsRef::option_as_ref`, composing the `&str` and option modes.
- [implicit_arguments/cgp_fn_implicit_getter.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_implicit_getter.rs):
  an owned getter argument `#[implicit(CloneField)] name: String` lowered to a
  `CloneField: ValueGetter` predicate and a `get_value` binding.
- [implicit_arguments/cgp_fn_implicit_borrow.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_implicit_borrow.rs):
  a borrowed getter argument `#[implicit(UseField<Symbol!("first_name")>)] name: &String` lowered
  to a `UseField<…>: FieldGetter` predicate and a `get_field` binding with no conversion.
- [implicit_arguments/cgp_fn_source_chain.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_source_chain.rs):
  a chain of two sources over imported abstract types, with one bound on each source's type and each
  binding reading from the argument before it.
- [implicit_arguments/cgp_fn_source_getter.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_source_getter.rs):
  `#[implicit(CloneField in request)]` over a by-value `request: Request`, whose type is the
  getter's context and whose read borrows it.
- [implicit_arguments/cgp_fn_source_without_self.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_source_without_self.rs):
  a function without `self`, whose trait method takes the regular argument alone.
- [implicit_arguments/cgp_fn_calling_fn.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_calling_fn.rs):
  one `#[cgp_fn]` trait depending on another through an explicit `where Self:` bound.
- [implicit_arguments/cgp_fn_multi_and_use_type.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_multi_and_use_type.rs):
  explicit and implicit arguments mixed, generic type parameters lifted onto the trait,
  `#[async_trait]` preserved as a raw attribute, and `#[use_type]` importing and renaming abstract
  types.
- [async_and_send/cgp_fn_async.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/async_and_send/cgp_fn_async.rs):
  the canonical async expansion, an `async fn` combined with `#[async_trait]`.
- [generic_components/fn_generic_param.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/generic_components/fn_generic_param.rs):
  a function generic over a type parameter, showing the parameter moved onto both trait and impl.
- [generic_components/fn_impl_generics.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/generic_components/fn_impl_generics.rs):
  `#[impl_generics(...)]` adding a generic parameter to the impl only, not the trait.
- [impl_side_dependencies/fn_extend.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/impl_side_dependencies/fn_extend.rs):
  `#[extend(...)]` adding a supertrait bound to the generated trait.
- [impl_side_dependencies/fn_uses.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/impl_side_dependencies/fn_uses.rs):
  `#[uses(...)]` importing a `Self` trait bound as an impl-side dependency.
- [impl_side_dependencies/fn_uses_associated_type.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/impl_side_dependencies/fn_uses_associated_type.rs):
  `#[uses(HasErrorType<Error = String>)]`, showing a full bound with an associated-type binding
  imported verbatim as a `Self:` predicate.
- [higher_order_providers/use_provider_fn.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/higher_order_providers/use_provider_fn.rs):
  `#[use_provider]` on a `#[cgp_fn]`, borrowing another provider's behavior.
- [abstract_types/use_type_fn_alias.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_alias.rs),
  [use_type_fn_equality.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_equality.rs),
  [use_type_fn_extend.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_extend.rs),
  [use_type_fn_foreign.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_foreign.rs),
  [use_type_fn_foreign_equality.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_foreign_equality.rs),
  [use_type_fn_nested_foreign.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_nested_foreign.rs),
  [use_type_fn_deep_foreign.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_deep_foreign.rs),
  [use_type_fn_equality_cross_trait.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_equality_cross_trait.rs),
  [use_type_fn_foreign_equality_cross_trait.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_foreign_equality_cross_trait.rs),
  [use_type_fn_equality_nested.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_equality_nested.rs),
  [use_type_fn_expr_path.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_expr_path.rs),
  [use_type_fn_generic_trait_equality.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_generic_trait_equality.rs),
  [use_type_fn_stacked_attributes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_stacked_attributes.rs),
  [use_type_fn_trait_arg_alias.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_trait_arg_alias.rs):
  the `#[use_type]` variants: local alias, type-equality bound, `#[extend]` form, foreign generic
  parameter, a three-hop foreign chain, their combinations, an alias nested inside a pin's
  right-hand side, an alias qualifying an expression path in the body, a pin on a trait path that
  already has generic arguments, stacked `#[use_type]` attributes in both orders, and an alias used
  as a trait path's own argument. The `#[extend_where(...)]` attribute's effect on the trait's own
  `where` clause is pinned by
  [use_type_fn_nested_foreign.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_nested_foreign.rs),
  where it adds a `Scalar: Copy` bound (rewritten to the two-hop path) alongside the `#[use_type]`
  imports.
- [error_handling/expand_cgp_fn.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/error_handling/expand_cgp_fn.rs):
  `#[handle_error]` with a listed source type and every magic method once: each becomes its inline
  `match` or direct call on the error traits with a context, passing the borrowed context first, the
  `where` clause lists the attribute's bound and then the body's in the order of first use, once
  each, and the trait gains `HasErrorType`.
- [builder_functions/field_step.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/builder_functions/field_step.rs),
  [record_step.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/builder_functions/record_step.rs), and
  [initializer_step.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/builder_functions/initializer_step.rs): a fallible field
  step, a plain record step, and a fallible initializer, each beside its source's two items.
- [logging/expand_handle_log.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/logging/expand_handle_log.rs):
  `#[handle_log]` with a static-level call that has a field of each kind and a `log_any_level!` call
  with a target: each becomes a block that declares its site and keys and filters before it binds
  the fields and calls `log_with_context` on the borrowed context, and the `where` clause holds one
  filter and one logger bound per level.

## Tests

Because `#[cgp_fn]` emits a blanket impl, its snapshot tests double as behavioral checks: the
snapshot file also derives a concrete context and asserts it implements the generated trait, so a
compile of the file is itself the wiring check. The runtime assertions worth calling out:

- [implicit_arguments/cgp_fn_greet.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_greet.rs)
  proves any context with a `name: String` field implements the generated `Greet` trait via a
  `CheckPerson` bound.
- [implicit_arguments/cgp_fn_calling_fn.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_calling_fn.rs)
  confirms one trait's method calling another resolves through both blanket impls at run time.
- [impl_side_dependencies/fn_uses.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/impl_side_dependencies/fn_uses.rs)
  and
  [impl_side_dependencies/fn_extend.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/impl_side_dependencies/fn_extend.rs)
  exercise the two ways of stating a dependency and confirm the resulting bounds are satisfiable.
- [abstract_types/use_type_uses_supertrait.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_uses_supertrait.rs)
  re-imports an abstract type with `#[use_type]` on a `#[cgp_fn]` that already receives it as a
  supertrait through `#[uses]`, and passes a value through it end to end.
- [higher_order_providers/rectangle_or_circle.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/higher_order_providers/rectangle_or_circle.rs)
  gives one context the fields of two calculators, so both `#[cgp_fn]`s and both providers apply to
  it and are called explicitly.
- [implicit_arguments/cgp_fn_mref.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_mref.rs)
  checks an `MRef<'_, T>` implicit, the one reference-shaped mode with no mutable mirror: it reads a
  plain `T` field, wraps the borrow as `MRef::Ref(..)`, and stays a shared `HasField` read even
  under a `&mut self` receiver, which the second function in the file pins.
- [implicit_arguments/owned_copy.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/owned_copy.rs)
  reads `f64` and tuple fields through bare owned implicits in `#[cgp_fn]` and `#[cgp_impl]`.
- [implicit_arguments/owned_copy_clone_concern.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/owned_copy_clone_concern.rs)
  confirms `CopyField` copies a `Copy` field whose hand-written `Clone` impl returns another value.
- [implicit_arguments/cgp_fn_mut_self_owned.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_mut_self_owned.rs)
  confirms a bare owned read works under a `&mut self` receiver.
- [implicit_arguments/implicit_getter_owned.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/implicit_getter_owned.rs)
  confirms `CloneField` clones an owned field and leaves the stored value intact in `#[cgp_fn]` and
  `#[cgp_impl]`.
- [implicit_arguments/implicit_getter_paths.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/implicit_getter_paths.rs)
  confirms named getters read renamed and nested fields through `UseField` and `ChainGetters`.
- [implicit_arguments/source_examples.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/source_examples.rs)
  reads from implicit and regular sources and through chains over abstract types, and returns the
  borrows, with a named lifetime, without `self`, and with the bound that a chain's link needs.
- [implicit_arguments/source_reads.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/source_reads.rs)
  reads from a source passed as `&T`, `T`, and `&mut T`, and from one bound with `mut`, through
  `CloneField`, `UseField`, `ChainGetters`, and the conversions, and along a chain from the context
  that branches.
- [implicit_arguments/source_types.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/source_types.rs)
  covers the source's type as a type parameter, an `#[impl_generics]` parameter, and `Self`, and an
  import `in User` beside a read `in user`.
- [implicit_arguments/source_beside_context.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/source_beside_context.rs)
  puts reads from arguments beside a mutable read from the context, under a `self` taken by value,
  in an `async` provider method, and in a function that starts a build.
- The `implicit_source` target of `cgp-macro-tests` unit-tests the deciding functions:
  [attribute_forms.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/implicit_source/attribute_forms.rs)
  for `parse_implicit_attr`,
  [source_lookup.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/implicit_source/source_lookup.rs)
  for `find_source` over every short list of arguments,
  [source_owners.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/implicit_source/source_owners.rs)
  for `owner_of`'s accepted and rejected types,
  [context_reads.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/implicit_source/context_reads.rs)
  for `check_context_reads`, and
  [owner_groups.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/implicit_source/owner_groups.rs)
  for `group_by_owner` over every short list of bounds.
- The `implicit_read` target,
  [implicit_read/mod.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/implicit_read/mod.rs),
  checks `implicit_read`'s getter table exhaustively for every form with and without a getter.
- The `error_handling` target runs `#[handle_error]` functions end to end, including where their
  errors record their location and when a message's arguments run;
  [asts/attributes/handle_error.md](../asts/attributes/handle_error.md#tests) indexes its files.

- The `builder_functions` target runs the steps: each function form in
  [function_forms.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/builder_functions/function_forms.rs),
  and in
  [source_shapes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/builder_functions/source_shapes.rs)
  a generic source with pattern arguments, tuple and raw field names, a record initializer, a
  `#[handle_error]` source with a custom trait name, and a source whose `Result` path ignores a
  one-argument alias. The snapshot files above also run their steps, and the step's source error
  reaching the caller.
  [provider_fields.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/builder_functions/provider_fields.rs)
  runs a step whose source calls a provider reading a field of the partial record. `build_field`
  builds that field first.
  [step_markers.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/builder_functions/step_markers.rs)
  compiles a `#[cgp_module]` record step on a module type, whose marker needs the module trait as a
  supertrait. The expansion snapshots above pin each step's marker, and the target's other tests
  compile only if their steps' markers hold.
  [imported_types.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/builder_functions/imported_types.rs)
  runs steps whose sources return a type that `#[use_type]` imports: a field step, an initializer, a
  record step, a `#[cgp_module]` step, and steps that import a type `in` another context and a
  module type with `open`. The file also runs a composite that names an imported type in a step's
  type arguments, and pins the expansion of the field step.
- [implicit_arguments/cgp_fn_pattern_arguments.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_pattern_arguments.rs)
  compiles and runs `mut` and tuple argument patterns.
- The `builder_parsing` target of `cgp-macro-tests` unit-tests the helpers:
  [return_shape.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/builder_parsing/return_shape.rs),
  [step_call.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/builder_parsing/step_call.rs),
  [builder_attribute.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/builder_parsing/builder_attribute.rs), and
  [mut_patterns.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/builder_parsing/mut_patterns.rs), the last for
  `strip_patterns`.

The failure cases pin the inputs `#[cgp_fn]` refuses during expansion, each asserting the entrypoint
returns `Err`:

- [parser_rejections/cgp_fn.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/cgp_fn.rs)
  covers a read from the context in a function that lacks a `self` receiver, alone and beside an
  argument with a source, a `mut` binding pattern on an implicit argument, a `&mut` implicit
  argument beside another read from the context (which would borrow it mutably and again at once),
  an empty `#[implicit()]` and a name-value `#[implicit = ...]` attribute, the two mutable-reference
  forms under a `&self` receiver (a `&mut [T]` slice and an `Option<&mut T>`), each of which reads
  through `get_field_mut` and so requires `&mut self`, an `Option<&[u8]>` argument, and a named
  getter on each unsupported form (`&mut`, `&str`, `&[T]`, `Option<&T>`, and `MRef`), each with its
  message. For sources, it covers each error of `find_source` and `owner_of`, `in self`, and a
  mutable read. It also pins the raw-function-name panic from Known issues, as a `#[should_panic]`
  test rather than a rejection.
- [parser_rejections/handle_error.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/handle_error.rs)
  covers the magic-method calls `#[handle_error]` rejects and a second `#[handle_error]`, each with
  its message.
- [parser_rejections/handle_log.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/handle_log.rs)
  covers a malformed magic macro call, one in a macro body that does not parse, a second
  `#[handle_log]`, and one with arguments, each with its message.
- [parser_rejections/builder_attributes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/builder_attributes.rs)
  covers the builder attributes each host refuses: a second or malformed `#[builder]`,
  `#[use_builder]` and `#[finalize]` on `#[cgp_fn]`, `#[finalize]` with arguments, the builder
  attributes on a `#[cgp_module]` module and its functions, `#[builder]` on a private module
  function, each builder attribute on `#[cgp_impl]`, and the step sources the generator refuses: a
  consuming receiver, a one-argument `Result`, a method named like the source, and no return type;
  with a test that runs the macros on the near miss of each.

## Source

- Entry point: `cgp_fn` in
  [cgp-macro-lib/src/cgp_fn.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_fn.rs).
- Pipeline and its AST types:
  [cgp-macro-core/src/types/cgp_fn/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/cgp_fn/),
  documented in [asts/cgp_fn.md](../asts/cgp_fn.md).
- Implicit-argument extraction, read decision, and field-reading bindings:
  [cgp-macro-core/src/functions/implicits/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/functions/implicits/)
  and
  [cgp-macro-core/src/types/implicits/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/implicits/).
- Field-mode helpers:
  [cgp-macro-core/src/functions/field/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/functions/field/).
- Owned-read trait, providers, and copy helper:
  [crates/core/cgp-field/src/traits/value_getter.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-field/src/traits/value_getter.rs),
  [crates/core/cgp-field/src/impls/copy_field.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-field/src/impls/copy_field.rs),
  [crates/core/cgp-field/src/impls/clone_field.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-field/src/impls/clone_field.rs),
  and
  [crates/core/cgp-field/src/functions/copy_value.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-field/src/functions/copy_value.rs).
- Builder steps:
  [cgp-macro-core/src/types/cgp_fn/builder_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_fn/builder_items.rs),
  [types/builder/return_shape.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/builder/return_shape.rs),
  and [types/attributes/builder.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/builder.rs).
- Companion-attribute parsing:
  [cgp-macro-core/src/types/attributes/function.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/function.rs).
- Fragment construction: [parse_internal!](../macros/parse_internal.md).
