# CGP implementation reference

These documents explain how the CGP macros work inside, for an agent that reviews, debugs, or
extends them. They have the reasons, the invariants, and what the tests leave open, while the
[construct reference](../reference/README.md) has what a user meets. The [macros'
source](https://github.com/contextgeneric/cgp/tree/main/crates/macros) is in `cgp-macro-core` and
`cgp-macro-lib`, and that of `#[cgp_computer]` and `#[cgp_producer]` in `cgp-macro-extra-core` and
`cgp-macro-extra-lib`.

A task on a macro reads [the documents that the section names for
it](../README.md#which-documents-a-task-needs), and [the framework of the macros](framework.md)
before any single document. The rules for these documents are in [the writing
guide](writing-guide.md).

## Catalog

Each directory holds one kind of document:

- [entrypoints/](entrypoints/): one for each macro that a programmer invokes, with its pipeline and
  the items that it generates.
- [asts/](asts/): one for each stack of types that a macro parses into and evaluates, where the
  entry point does not cover it.

Three documents stand beside them:

- [The framework of the macros](framework.md): what every macro uses and keeps to: the names of
  CGP's items and the facade crates, building nodes, keywords, the parsers of arguments and
  parameters, the order of lifetimes, reserved and derived names, doc comments, and building on
  another macro.
- [Spans](spans.md): the place of a generated token for the compiler and for an editor, which
  tokens a macro may move, and the helpers that do.
- [Reviewing a CGP macro](review.md): the review procedure: orientation, hardening the
  implementation and tests, scrutinizing the codegen, keeping the views in sync, and asking when in
  doubt.

### Entrypoints: [entrypoints/](entrypoints/)

The component and provider macros:

- [`#[cgp_component]`](entrypoints/cgp_component.md): the macro that defines a component, with the
  forwarding impls that it writes and `#[derive_delegate]`.
- [`#[cgp_impl]`](entrypoints/cgp_impl.md): turns a block in the form of the consumer trait into a
  provider impl, with the rewrite of `self` and `Self`.
- [`#[cgp_provider]` and `#[cgp_new_provider]`](entrypoints/cgp_provider.md): keep a provider-trait
  impl, derive its `IsProviderFor` impl, and declare the provider struct.

Functions and getters:

- [`#[cgp_fn]`](entrypoints/cgp_fn.md): a trait with a single blanket implementation, with the
  builder that writes it for several macros, and the lowering of `#[implicit]` arguments.
- [`#[cgp_module]`](entrypoints/cgp_module.md): one trait with a single blanket implementation
  from an inline module, with the names and the parameters of its types.
- [Builder functions](entrypoints/builder_functions.md): the step that `#[builder]` adds to a
  function, and the composite of `#[cgp_builder]`, with its chains and the wrapper of
  `#[finalize]`.
- [`#[cgp_getter]` and `#[cgp_auto_getter]`](entrypoints/cgp_getter.md): one document on both
  getter macros, with the forms of a read that implicit arguments share, and the four impls.

Abstract types and blanket traits:

- [`#[cgp_type]`](entrypoints/cgp_type.md): an abstract-type component, reusing the
  `#[cgp_component]` pipeline and adding `UseType`.
- [`#[blanket_trait]`](entrypoints/blanket_trait.md): a blanket impl generated from a trait with
  default methods.

Wiring and checking:

- [`delegate_components!`](entrypoints/delegate_components.md): how every form of a wiring table
  becomes one flat entry, which the namespaces and the check macro use too.
- [`check_components!` and `delegate_and_check_components!`](entrypoints/check_components.md): how
  a table becomes the impls of a check trait, which entries of a wiring table give a check, and
  the places of the errors.
- [`cgp_namespace!`, `#[prefix]`, and `#[default_impl]`](entrypoints/cgp_namespace.md): the
  entries of a namespace, and why each namespace has a marker struct.

Type-level construction macros:

- [`Symbol!`, `Product!`, `product!`, `Sum!`, `Struct!`, and
  `Enum!`](entrypoints/type_level_macros.md): one document on the macros that print a type, with the
  encoder that the shape macros share with the derives.
- [`Path!`](asts/path.md): the type-level path. Its document is among the AST stacks, since the
  wiring macros share its types.

Data derives:

- [`#[derive(CgpData)]`](entrypoints/derive_cgp_data.md): one document on it, on
  `#[derive(CgpRecord)]` and `#[derive(CgpVariant)]`, on `#[derive(HasField)]` and
  `#[derive(HasFields)]`, and on the builder, the extractor, and the constructors, which
  `#[derive(BuildField)]`, `#[derive(ExtractField)]`, and `#[derive(FromVariant)]` give alone.

Handlers and other extra macros:

- [`#[cgp_computer]`](entrypoints/cgp_computer.md),
  [`#[cgp_producer]`](entrypoints/cgp_producer.md): define `Computer`/`Producer` providers from
  functions.
- [`#[cgp_auto_dispatch]`](entrypoints/cgp_auto_dispatch.md): implement a plain trait for every
  extensible enum through the dispatch walk.
- [`#[async_trait]`](entrypoints/async_trait.md): allow the lint on `async fn` in a trait.
- [The `snapshot_*!` family](entrypoints/snapshot_macros.md): the `cgp-macro-test-util` macros that
  pin macro expansions as `insta` snapshots.

### AST stacks: [asts/](asts/)

One document per evaluation stack, grouped by the macro that owns it:

- [cgp_computer](asts/cgp_computer.md), [cgp_producer](asts/cgp_producer.md): the
  `cgp-macro-extra-core` stacks, which evaluate into IR made of `cgp-macro-core` AST nodes.
- [dispatch](asts/dispatch.md): the dispatch walk that
  [`#[cgp_auto_dispatch]`](entrypoints/cgp_auto_dispatch.md) and
  [`#[derive_dispatch]`](asts/attributes/derive_dispatch.md) share.
- [path](asts/path.md): the types behind every path that a macro takes.
- [attributes/](asts/attributes/README.md): the attribute modifiers. The overview says which host
  takes which, and what `#[uses]`, `#[extend]`, `#[extend_where]`, and `#[impl_generics]` become.
  A document each covers [`#[use_type]`](asts/attributes/use_type.md),
  [`#[use_provider]`](asts/attributes/use_provider.md),
  [`#[handle_error]`](asts/attributes/handle_error.md),
  [`#[handle_log]`](asts/attributes/handle_log.md),
  [`#[derive_dyn]`](asts/attributes/derive_dyn.md), and
  [`#[derive_dispatch]`](asts/attributes/derive_dispatch.md).
