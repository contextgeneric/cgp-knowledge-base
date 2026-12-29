# The attribute modifiers

An attribute modifier, such as `#[uses]` or `#[use_type]`, is no macro of its own. A host macro
takes it off its input, parses it, and changes what it generates. This document covers what the
modifiers share: how a host collects them, which host takes which, and what the simple ones
become. The others have a document each:

- [`#[use_type]`](use_type.md) and [`#[use_provider]`](use_provider.md)
- [`#[handle_error]`](handle_error.md) and [`#[handle_log]`](handle_log.md)
- [`#[derive_dyn]`](derive_dyn.md) and [`#[derive_dispatch]`](derive_dispatch.md)
- [`#[derive_delegate]`](../../entrypoints/cgp_component.md#the-wrapper-of-derive_delegate), with
  the components
- [`#[prefix]`](../../entrypoints/cgp_namespace.md#prefix) and
  [`#[default_impl]`](../../entrypoints/cgp_namespace.md#default_impl), with the namespaces
- [`#[builder]`, `#[use_builder]`, and `#[finalize]`](../../entrypoints/builder_functions.md),
  with the builder functions
- `#[bounds]` and `#[generics]`, with
  [the modules](../../entrypoints/cgp_module.md#the-parameters-of-a-type)

The [references](../../../reference/README.md) have the syntax and the expansion of each.

## How a host collects a modifier

Each host reads the attributes of its item once, through a collector that matches their names:

| Collector | Hosts |
| --- | --- |
| `CgpComponentAttributes` | `#[cgp_component]`, and through its stages `#[cgp_type]` and `#[cgp_getter]`; `#[cgp_auto_getter]` |
| `CgpImplAttributes` | `#[cgp_impl]` |
| `FunctionAttributes` | `#[cgp_fn]`, `#[cgp_builder]`, and through `ModuleAttributes` `#[cgp_module]` |

- **An attribute that a collector does not know passes through** onto the generated code.
  `#[allow(...)]` and `#[async_trait]` rely on it. A modifier of another host passes through as
  well, and rustc then reports that it "cannot find attribute", since `cgp` exports none of them.
- **A collector may know an attribute only to refuse it.** Its message says where the attribute
  belongs, as for `#[uses]` on a trait.
- **A host that shares a collector has to look at each field of it.** `#[cgp_auto_getter]` uses
  the result of `#[extend]` and `#[use_type]` alone, and so drops four other attributes
  [without a message](../../../reference/macros/cgp_auto_getter.md#known-limitations).
  `#[cgp_fn]`, `#[cgp_builder]`, and `#[cgp_module]` each refuse what they do not use.
- **`#[uses]`, `#[use_type]`, `#[use_provider]`, and `#[extend]` are parsed in several
  collectors,** each with its own copy of the match. A change to the grammar of one belongs in
  each.

## Which host takes which modifier

In this table, "yes" means that the host applies the attribute, and "refused" that it reports a
message of its own. An empty cell leaves the attribute to rustc, as said above:

| Modifier | `cgp_component` | `cgp_type` | `cgp_getter` | `cgp_auto_getter` | `cgp_impl` | `cgp_fn` | `cgp_module` | `cgp_builder` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `#[uses]` | refused | refused | refused | refused | yes | yes | yes | refused |
| `#[use_type]` | yes | yes | yes | yes | yes | yes | yes | yes |
| `#[use_provider]` | | | | | yes | yes | yes | refused |
| `#[extend]` | yes | yes | yes | yes | | yes | yes | refused |
| `#[extend_where]` | | | | | | yes | yes | refused |
| `#[impl_generics]` | | | | | | yes | yes | refused |
| `#[handle_error]` | refused | refused | refused | refused | yes | yes | yes | refused |
| `#[handle_log]` | refused | refused | refused | refused | yes | yes | yes | refused |
| `#[derive_delegate]` | yes | yes | yes | dropped | | | | |
| `#[derive_dyn]` | yes | refused | refused | dropped | | | | |
| `#[derive_dispatch]` | yes | refused | refused | dropped | | | | |
| `#[prefix]` | yes | yes | yes | dropped | | | | |
| `#[default_impl]` | | | | | yes | | | |
| `#[builder]` | | | | | refused | yes | on a function | refused |
| `#[use_builder]` | | | | | refused | refused | refused | yes |
| `#[finalize]` | | | | | refused | refused | refused | yes |
| `#[generics]` | | | | | | | yes | |
| `#[bounds]` | | | | | | | on a type | |

A `#[cgp_module]` takes its modifiers on the module, for all items. It refuses those of
`MODULE_LEVEL_ATTRIBUTES` on a function or a type inside.

## What the simple modifiers become

These four are lists of `syn` nodes, which a host adds to its output as they are:

| Modifier | Parsed as a list of | Added to |
| --- | --- | --- |
| `#[uses]` | `TypeParamBound` | the bounds on `Self` of the impl |
| `#[extend]` | `TypeParamBound` | the supertraits of the trait, and in `#[cgp_fn]` and `#[cgp_module]` also the bounds on `Self` of the impl |
| `#[extend_where]` | `WherePredicate` | the `where` clause of the trait, and that of the impl |
| `#[impl_generics]` | `GenericParam` | the parameters of the impl, after those of the function |

- **`#[extend]` is needed on the impl too,** since an impl for every context has to show that the
  context has the supertraits (`E0277`). A component needs the attribute on the trait alone,
  because its impls copy [the supertraits of the trait](../../entrypoints/cgp_component.md) as a
  bound.
- **On a component, `#[extend]` becomes a supertrait before any later stage reads the trait.** The
  attribute and a supertrait written by hand are the same from there on.
- **Each accepts all that its `syn` node does,** such as a binding or a higher-ranked bound in
  `#[uses]`. A default in `#[impl_generics]` parses too, and Rust refuses it.

A new attribute of this kind needs a field in each collector whose hosts take it, and a place in
[the order of the `where` clause](../../entrypoints/cgp_fn.md#the-shared-builder).
