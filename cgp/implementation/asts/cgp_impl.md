# The `cgp_impl` AST stack

The `cgp_impl` stack is the sequence of AST types that `#[cgp_impl]` parses into and lowers through:
the argument type `ImplArgs`, then the two lowering stages `ItemCgpImpl` and `LoweredCgpImpl`, then
the `CgpProviderOrBareImpl` output that either forwards to the
[`cgp_provider` stack](cgp_provider.md) or emits an untouched consumer impl. The data flows one way:
args plus a `syn::ItemImpl` become `ItemCgpImpl`, which `lower`s into `LoweredCgpImpl`, which
`lower`s again into `CgpProviderOrBareImpl`. The [entrypoint document](../entrypoints/cgp_impl.md)
covers what each stage produces; this document covers the types. The `self`/`Self` rewrite that
these stages depend on is done by the [`replace_self` visitors](#the-replace_self-visitors)
described at the end.

## `ImplArgs`

`ImplArgs` is the parsed attribute argument: an optional `new` keyword, the provider type, and an
optional `: ComponentType` override. Its `Parse` impl reads the keyword, then the provider type,
then a component type if a colon follows:

```rust
pub struct ImplArgs {
    pub new: Option<Keyword<New>>,
    pub provider_type: Type,
    pub component_type: Option<Type>,
}
```

When the macro lowers to the provider stage, these fields are copied straight into a
[`ProviderArgs`](cgp_provider.md#providerargs) (the `new` and `component_type` fields), and the
`provider_type` becomes the `Self` type of the generated provider impl.

## `ItemCgpImpl`

`ItemCgpImpl` is the raw input stage: the parsed args and the `impl` block before any lowering. Its
`lower` step does the attribute processing and header normalization: it parses the CGP modifier
attributes off the block into a `CgpImplAttributes`, extracts `#[implicit]` parameters into field
or getter predicates on `Self` or on a source's type, checks each source with
`reject_own_associated_types`, folds `#[uses]`/`#[use_type]`/`#[use_provider]` into the impl
generics and bodies, lowers [`#[handle_log]`](attributes/handle_log.md#what-the-host-injects) and
then
[`#[handle_error]`](attributes/handle_error.md#what-the-host-injects) before the `#[use_type]`
transform, builds a namespace-registration impl for each `#[default_impl]`, and resolves the
provider trait path and context type. `ItemCgpImpl::qualified_self` reads from the header alone the
context type the expansions of `#[handle_error]` and `#[handle_log]` name, since the lowering
resolves the context only after the attributes' rewrites: `Self` for `#[cgp_impl(Self)]`, the type
after `for`, or the `__Context__` that `lower` inserts. The registrations are built from the impl's
generics as written, before `__Context__` is inserted, which is the source of the explicit-form
defect under Known issues.

The header handling is the one structural point worth knowing. When the block has a `for` clause,
the trait path is the provider trait and the block's `Self` type is the context. When the `for`
clause is omitted, the block's `Self` type *is* the provider trait path, and `lower` inserts the
reserved `__Context__` as the leading impl generic so the next stage always has an explicit context
to move into position:

```rust
// input, no `for`            // recorded on LoweredCgpImpl
impl AreaCalculator {         provider_trait_path = AreaCalculator
    fn area(&self) -> f64      context_type        = __Context__
    { … }                      item_impl generics gain a leading __Context__
}
```

`lower` hands the cleaned `item_impl`, the args, the `context_type`, the `provider_trait_path`, and
the `default_impls` to `LoweredCgpImpl`.

## `LoweredCgpImpl`

`LoweredCgpImpl` owns the consumer-to-provider rewrite. Its `lower` step branches on the provider
type. For the ordinary case it calls `to_raw_item_impl` to produce a provider-trait impl and wraps
it in an [`ItemCgpProvider`](cgp_provider.md#itemcgpprovider), reusing that stack's `IsProviderFor`
derivation and struct emission. For the `#[cgp_impl(Self)]` case, where the provider type is the
literal `Self`, it returns the original block unchanged as a bare consumer impl, requiring a `for`
clause and erroring otherwise.

`to_raw_item_impl` is where the rewrite happens: it swaps the block's `Self` type to the provider
type, inserts the context type as the provider trait's leading type argument, and runs the
`replace_self` visitors with the receiver identifier `__context__`. It first collects the block's
own associated types, so the type visitor skips rewriting `Self::Output` and other local associated
types, and the block's own consts, which `QualifySelfConstVisitor` names through the provider trait.

## `CgpProviderOrBareImpl`

`CgpProviderOrBareImpl` is the output of the second `lower`: an enum with a `Bare` variant holding
the untouched consumer impl and a `Provider` variant holding a
[`LoweredCgpProvider`](cgp_provider.md#loweredcgpprovider). Its `ToTokens` renders whichever variant
it holds, so the `Bare` case emits a single consumer impl while the `Provider` case emits the
provider impl, its `IsProviderFor` impl, and any provider struct. The entrypoint appends the
`default_impls` after this.

## The `replace_self` visitors

Four `VisitMut` passes in
[cgp-macro-core/src/visitors/replace_self/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/visitors/replace_self/)
perform the rewrite that turns consumer-style syntax into provider-style, and they run in this
order:

- **`QualifySelfConstVisitor`** rewrites a `Self::LIMIT` naming a const the block declares to the
  qualified `<Provider as ProviderTrait<Context>>::LIMIT`, in expressions, patterns, and macro
  bodies (at the token level). A bare `Self::LIMIT` would be ambiguous once `Self` is the provider,
  since the consumer blanket impl gives the provider struct the consumer trait's const too. Only
  `#[cgp_impl]` runs this pass.
- **`ReplaceSelfTypeVisitor`** rewrites the `Self` type to the context type and `Self::Foo` paths to
  `Context::Foo`, or to `<(u8, u8)>::Foo` for a context that is no plain path. A plain path stays
  without angle brackets, since it alone can name an enum, and Rust rejects `<Shape>::V { x: 1 }`.
  The visitor skips any path whose second segment is in the block's list of local associated items,
  so a trait's own `Self::Output` is left intact. It handles macro bodies at the token level too,
  since `VisitMut` does not see inside a `macro!( … )`. There, nothing tells an expression from a
  type, so a context with arguments is written with a turbofish, as `Vec::<T>`, which Rust takes in
  both.
- **`ReplaceSelfReceiverVisitor`** rewrites the method receiver into an explicit context parameter,
  preserving the reference and mutability shape: `&self` becomes `__context__: &Context`,
  `&mut self` becomes `__context__: &mut Context`, `self` becomes `__context__: Context`, and
  `mut self` becomes `mut __context__: Context`, where `mut` binds the parameter and so precedes the
  identifier rather than the type. A lifetime on the receiver is carried onto the parameter type.
  The parameter keeps the receiver's place, as [Error spans](../entrypoints/cgp_impl.md#error-spans)
  describes.
- **`ReplaceSelfValueVisitor`** rewrites every `self` *value* expression to the context identifier,
  again descending into macro bodies at the token level. Inside a macro body it rewrites only the
  value form: a `self::` module path is left intact, since a `self` immediately followed by `::` is
  the current module rather than the receiver. Each identifier keeps the place of its `self`, as
  [Spans](../README.md#spans) describes.

All four visitors override `visit_item_mut` to a no-op, so they **stop at any item nested inside a
method body**: a local `struct`, `impl`, `trait`, or `fn` introduces its own `self`/`Self` scope
that names that item, not the enclosing context, and must be left untouched. Because a trait's or
impl's associated items are `TraitItem`/`ImplItem` rather than `Item`, this guard fires only for
block-nested items; the block's own methods and associated types are still rewritten, and closures,
which *do* capture the outer `self`, are still descended into. The token-level macro pass cannot see
scope, so this stopping applies at the AST level only.

The receiver identifier and the context type these visitors substitute are the ones
`to_raw_item_impl` computed. The last three visitors are also used elsewhere. The
[`cgp_component` stack](cgp_component.md) runs them to lower a consumer trait's default method bodies
into the provider trait, so the nested-item guard protects those bodies too. There the local-item
list holds the trait's own associated types and consts, and a default body's `Self::LIMIT` stays
`Self::LIMIT`, which resolves to the provider's const inside the trait. The getter-field parser runs
the type visitor to rewrite `Self` in a typed receiver. None of them is used by the
[`cgp_provider` stack](cgp_provider.md), which already receives provider-form input.

## Known issues

A `#[default_impl]` on the explicit form `impl<Context> Trait for Context` copies the `Context`
parameter into the registration impl, where nothing constrains it, so the expansion fails with
`E0207`; only the concise form can register a default. The defect and its fix are described in the
[entrypoint document's Known issues](../entrypoints/cgp_impl.md#known-issues).

## Tests

- The stage transforms are exercised end to end by the `snapshot_cgp_impl!` expansion snapshots and
  the behavioral tests indexed in the [entrypoint document](../entrypoints/cgp_impl.md).
- [error_handling_desugar/qualified_self.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/error_handling_desugar/qualified_self.rs)
  checks `ItemCgpImpl::qualified_self` for each header form.

## Source

- The stack lives in
  [cgp-macro-core/src/types/cgp_impl/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/cgp_impl/):
  `ImplArgs` in `args.rs`, `ItemCgpImpl` in `item.rs`, `LoweredCgpImpl` and `to_raw_item_impl` in
  `lowered.rs`, and `CgpProviderOrBareImpl` in `provider_or_bare.rs`.
- The companion-attribute parsing is in
  [cgp-macro-core/src/types/attributes/cgp_impl_attributes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/cgp_impl_attributes.rs),
  and the `self`/`Self` rewriting in
  [cgp-macro-core/src/visitors/replace_self/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/visitors/replace_self/).
- The provider stage this stack hands off to is documented in
  [asts/cgp_provider.md](cgp_provider.md).
