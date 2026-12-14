# `#[cgp_type]`: implementation

`#[cgp_type]` builds an abstract-type component by running the `#[cgp_component]` pipeline over a
trait carrying one associated type, then appending the two provider impls (`UseType` and
`WithProvider`) that let a context choose the concrete type through wiring. This document covers how
that works internally; for the accepted syntax and the full expansion, read the reference document
[reference/macros/cgp_type.md](../../reference/macros/cgp_type.md).

## Entry point

The macro is driven by the `cgp_type` function in
[cgp-macro-lib/src/cgp_type.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_type.rs).
It follows the canonical entry-point shape but with one preparatory step unique to this macro: after
parsing the attribute into `CgpComponentRawArgs` and the item into a `syn::ItemTrait`, it extracts
the trait's single associated type and, when the user gave no provider name, defaults
`provider_ident` to `{Type}TypeProvider`, keyed off the *associated type's* identifier rather than
the trait's. It then feeds the args and trait into the shared `#[cgp_component]` pipeline and wraps
the result in an `ItemCgpType` for the extra codegen.

```rust
if raw_args.provider_ident.is_none() {
    raw_args.provider_ident = Some(Ident::new(
        &format!("{}TypeProvider", item_type.ident),
        item_type.ident.span(),
    ));
}

let evaluated = item_cgp_component.preprocess()?.eval()?;
let item_cgp_type = ItemCgpType { item_component: evaluated };
let items = item_cgp_type.to_items()?;
```

Three failures surface here: a malformed attribute is rejected while parsing `CgpComponentRawArgs`;
a non-trait item fails at `syn::parse2::<ItemTrait>`; and a trait whose body is not exactly one
plain (non-generic, `where`-free) associated type is rejected by `extract_item_type_from_trait`,
with "type trait should contain exactly one associated type item" or, for a generic or
`where`-bounded associated type, "generic associated type and where clause are not supported".

## Pipeline

`#[cgp_type]` reuses the `#[cgp_component]` pipeline for the component itself and adds a final
rendering step of its own. The two shared stages, `preprocess` and `eval`, are exactly the ones
documented for the [`cgp_component` entrypoint](cgp_component.md) and are owned by the
[`cgp_component` AST stack](../asts/cgp_component.md); this macro does not re-implement them.

- **preprocess → eval** run the standard `#[cgp_component]` derivation over the associated-type
  trait, producing an `EvaluatedCgpComponent`: the consumer trait, provider trait, both blanket
  impls, and the component marker.
- **to_items** is where `#[cgp_type]` diverges: `ItemCgpType::to_items` first calls the evaluated
  component's own `to_items` (emitting the five core items plus the `UseContext` and
  `RedirectLookup` provider impls), then appends the `UseType` and `WithProvider` provider impls.
  The [`cgp_type` AST stack](../asts/cgp_type.md) documents `ItemCgpType`.

## Generated items

The macro emits the entire `#[cgp_component]` output for the trait, followed by two abstract-type
provider impls. The component output is the one described in the
[`cgp_component` entrypoint document](cgp_component.md), except that every blanket impl forwards an
*associated type* rather than a method body. Each of the two extra impls is paired with a matching
`IsProviderFor` impl carrying the same bounds, produced through the shared
[`ItemProviderImpl`/`ItemProviderImpls`](../asts/cgp_type.md) machinery.

The first extra impl is the `UseType` blanket impl, the heart of the macro. It implements the
provider trait for `UseType<Type>` by setting the abstract associated type to the free generic
parameter, so wiring a component to `UseType<f64>` supplies `f64` as the type with no bespoke
provider:

```rust
impl<Scalar, __Context__> ScalarTypeProvider<__Context__> for UseType<Scalar> {
    type Scalar = Scalar;
}
```

The second is a `WithProvider` bridge that adapts the built-in `TypeProvider` machinery into this
component, so a `#[cgp_type]` component can be backed by any generic `TypeProvider`:

```rust
impl<__Provider__, Scalar, __Context__> ScalarTypeProvider<__Context__>
    for WithProvider<__Provider__>
where
    __Provider__: TypeProvider<__Context__, ScalarTypeProviderComponent, Type = Scalar>,
{
    type Scalar = Scalar;
}
```

## Behavior and corner cases

A **bound on the associated type** is threaded not only into the provider trait (that comes for free
from the shared component pipeline) but also onto both extra impls. `to_item_provider_impls` reads
the bound with
[`get_bounds_and_replace_self_assoc_type`](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/visitors/self_assoc_type.rs),
which rewrites any `Self::Scalar` inside the bound to the free `Scalar` parameter, then adds it as a
`where Scalar: <bound>` predicate on both the `UseType` and `WithProvider` impls. A self-referential
bound such as `type Scalar: Mul<Output = Self::Scalar> + Clone` therefore emits
`where Scalar: Mul<Output = Scalar> + Clone`.

**Generic parameters** on the trait are handled entirely by the shared component pipeline and then
reused: `to_item_provider_impls` clones the provider trait's generics and inserts the
associated-type name (and, for `WithProvider`, `__Provider__`) as leading impl parameters, so a
`?Sized` or otherwise-bounded parameter carries through onto the extra impls unchanged.

The **provider-name default** is the one behavior `#[cgp_type]` adds ahead of the pipeline: an
omitted provider name becomes `{Type}TypeProvider` (from the associated type), where a bare
`#[cgp_component]` would instead reject a missing name with "the `provider` key must be given". A
supplied name such as `#[cgp_type(ProvideFooType)]` overrides this exactly as it does for
`#[cgp_component]`.

**`#[derive_dyn]` is rejected before any item is emitted.** The shared collector accepts it, so
`ItemCgpType::to_items` checks the collected attributes first and fails with a spanned error on the
trait's name, since an abstract-type trait has no method to call through a dyn value; see
[asts/attributes/derive_dyn.md](../asts/attributes/derive_dyn.md).

## Failure modes

One acceptable failure is worth recording because the expansion is what shapes its wording. Naming
the abstract type after the trait that bounds it (writing `type Database: Database` instead of
`type Db: Database`) makes the bound resolve to the associated type being declared rather than to
the trait in scope, since a nearer binding wins:

```rust
#[cgp_type]
pub trait HasDatabaseType {
    type Database: Database; // resolves to this very associated type
}
```

The collision is ordinary Rust name resolution rather than anything CGP introduces, so the macro
rightly does not intervene. What the expansion contributes is the *phrasing*: because the pipeline
lifts the associated type into a free parameter on the generated `UseType` and `WithProvider` impls,
the compiler reports `E0404` "expected trait, found **type parameter** `Database`" rather than
naming an associated type, which can read as though the author had written a generic parameter they
did not. The class is the
[shadowed-abstract-type sibling](../../errors/lowering/out-of-scope-generated-name.md#the-shadowed-abstract-type),
pinned by
[`lowering/out-of-scope-generated-name/cgp_type_name_shadows_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/out-of-scope-generated-name/cgp_type_name_shadows_bound.rs).

## Snapshots

Every `snapshot_cgp_type!` invocation across the suite is indexed here; the canonical variants live
in the `abstract_types` target, with one `UseDelegate`-focused variant owned by the dispatch target:

- [abstract_types/cgp_type_macro.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/cgp_type_macro.rs):
  the canonical plain expansion (one associated type, default `ScalarTypeProvider` name), showing
  the full component output plus the `UseType` and `WithProvider` impls.
- [abstract_types/cgp_type_bounded.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/cgp_type_bounded.rs):
  the associated type bounded by another abstract-type component (`type Types: HasScalarType`), with
  the bound propagating onto the `UseType` and `WithProvider` impls.
- [abstract_types/cgp_type_self_referential.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/cgp_type_self_referential.rs):
  a self-referential bound (`type Scalar: Mul<Output = Self::Scalar> + Clone`), where `Self::Scalar`
  is rewritten to the free parameter in the extra impls' `where` clause.
- [abstract_types/cgp_type_unsized.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/cgp_type_unsized.rs):
  a `#[cgp_type(ProvideFooType)]` overriding the default name together with a `?Sized` generic
  parameter threaded through every generated item.
- [dispatching/use_delegate_getter.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatching/use_delegate_getter.rs):
  a multi-parameter `#[cgp_type]` with `#[derive_delegate]` attributes, pinning the `UseDelegate`
  dispatch-provider impls; owned by the dispatch concept rather than repeated in the abstract-types
  target.

No snapshot yet captures the keyed argument form (`#[cgp_type { provider: …, context: … }]`)
distinct from the bare-name override.

## Tests

The behavioral tests confirm the generated wiring and the `UseType` route work:

- [abstract_types/cgp_type_bounded.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/cgp_type_bounded.rs)
  wires a context whose abstract type is itself an abstract-type component and checks the bound is
  enforced.
- [abstract_types/cgp_type_self_referential.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/cgp_type_self_referential.rs)
  wires a self-referentially bounded type through `delegate_components!` and passes its check.
- [abstract_types/cgp_type_unsized.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/cgp_type_unsized.rs)
  exercises a `?Sized` abstract type together with a dependent getter.

The failure cases pin the inputs `#[cgp_type]` refuses during expansion, each asserting the
entrypoint returns `Err`:

- [parser_rejections/cgp_type.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/cgp_type.rs)
  covers a non-trait item, an empty trait, a trait whose only item is a method, a trait with two
  associated types, a generic associated type, and an associated type with a `where` clause.
- [parser_rejections/derive_dyn.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/derive_dyn.rs)
  covers `#[derive_dyn]` on a `#[cgp_type]` trait, with its message.

## Source

- Entry point: `cgp_type` in
  [cgp-macro-lib/src/cgp_type.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_type.rs).
- Extra codegen:
  [cgp-macro-core/src/types/cgp_type/item.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_type/item.rs),
  documented in [asts/cgp_type.md](../asts/cgp_type.md).
- Shared component pipeline it wraps:
  [cgp-macro-core/src/types/cgp_component/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/cgp_component/),
  documented in [entrypoints/cgp_component.md](cgp_component.md).
- Associated-type-bound rewriting:
  [`get_bounds_and_replace_self_assoc_type`](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/visitors/self_assoc_type.rs).
- Paired provider/`IsProviderFor` impls: `ItemProviderImpl` in
  [cgp-macro-core/src/types/provider_impl.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/provider_impl.rs).
- Fragment construction: [parse_internal!](../macros/parse_internal.md).
