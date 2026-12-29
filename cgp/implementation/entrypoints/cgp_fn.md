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
    Self: HasField<Symbol!("name"), Value: AsRef<str>>,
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
