# `#[derive_dyn]`: the AST stack

`#[derive_dyn]` on a `#[cgp_component]` trait adds a dyn-compatible trait, its impl for `AsDyn`,
and a `UseDyn` provider impl, so a context can choose the component's provider at runtime. It is a
modifier attribute collected by the component host; this page covers its AST type, the checks that
run before anything is generated, and the builders of the three items, and the shared collection
mechanism lives in the [attribute-modifier overview](README.md). For the user-facing syntax and
expansion, read the reference document
[reference/attributes/derive_dyn.md](../../../reference/attributes/derive_dyn.md).

## `DeriveDynAttribute`

The attribute parses into a `DeriveDynAttribute`, whose one field, `dyn_trait_ident`, holds the
dyn-compatible trait's name when the attribute gives one. Its `Parse` impl reads an empty input as
the default and otherwise one identifier. `CgpComponentAttributes::parse` collects it into the
`derive_dyn: Option<DeriveDynAttribute>` field: a bare `#[derive_dyn]`, a `Meta::Path`, takes the
default without parsing, and a list form, `#[derive_dyn(Name)]` or `#[derive_dyn()]`, is parsed
with the `Parse` impl. A second attribute on the same trait is rejected, spanned on it, with
`` `#[derive_dyn]` may appear once on a component ``.

## The checks

`check_dyn_component` rejects a component the dyn-compatible trait cannot serve, before anything is
emitted. `EvaluatedCgpComponent::to_items` runs it first when the component has the attribute, so a
rejected component produces no item at all. It reads the consumer trait as the user wrote it, after
`#[extend]` and `#[use_type]` have rewritten it but before any attribute below `#[cgp_component]`
runs, so an `async fn` there is still an `async fn`.

The check walks the trait's items:

- each method through `check_dyn_method`;
- an associated const, rejected;
- an associated type with generic parameters, rejected;
- an associated type without parameters, and anything else, accepted.

`check_dyn_method` checks, in order, the receiver, the generic parameters, and the `impl Trait`
positions, and returns the first failure:

- **The receiver** must be `&self` of any lifetime: `Signature::receiver` must exist, carry no
  `colon_token` (which rejects every typed receiver, `self: &Self` included), carry a `reference`,
  and lack `mutability`. A method without a receiver gets a message saying `UseDyn` reads the dyn
  value from the context, and every other receiver a message naming `&self`.
- **The generic parameters** may only be lifetimes; the first type or const parameter is rejected.
- **The `impl Trait` positions** are found by `find_impl_trait`, a `syn::visit::Visit` walker over a
  type that returns the first `TypeImplTrait` at any depth, so `Option<impl Fn()>` and
  `&[(u8, impl Clone)]` are found as a top-level `impl Trait` is. Each typed argument is walked,
  then the return type. A return-position `impl Trait` whose bounds include a path ending in
  `Future` (`names_future`) gets the message that says to write an `async fn`; any other gets the
  general one.

Each error is spanned on the offending item: the signature for a missing receiver, the receiver, the
parameter, the `impl Trait` type, or the associated item.

## The builders

`to_dyn_items.rs` holds three free functions that build the generated items from the provider
trait, and two methods of `EvaluatedCgpComponent` that call them:

- **`to_dyn_trait(provider_trait, dyn_ident, doc)`** clones the provider trait under the new name,
  clears its supertraits and their colon, and pushes the doc line, after an empty `#[doc = ""]`
  when the trait carries a `#[doc = "…"]` string, so a copied summary stays its own paragraph. In
  each method it drops the default body, sets the semicolon, strips `mut` from each parameter
  through `strip_parameter_mutability`, ties the output to the context through
  `tie_output_to_context`, and inserts `&self` as the first input; each associated type loses its
  default. Every other item stays as it is.
- **`to_as_dyn_impl(provider_trait, dyn_trait)`** implements the dyn-compatible trait for
  `AsDyn<__Provider__>`. It takes the dyn-compatible trait's generics, appends `__Provider__`, and
  adds `__Provider__: ProviderTrait<…>` to the `where` clause. Each method forwards its typed
  arguments, which leaves out `&self`, to the provider by qualified call; each associated type is
  `<__Provider__ as ProviderTrait<…>>::Name`.
- **`to_use_dyn_impl(provider_trait, dyn_trait, context_ident)`** implements the provider trait for
  `UseDyn<__Tag__>`. It takes the provider trait's generics, appends `__Tag__`, `__Value__`, and
  `__Dyn__`, and adds three predicates after the provider trait's own:
  `Context: HasField<__Tag__, Value = __Value__>`, `__Value__: ::core::ops::Deref<Target = __Dyn__>`,
  and `__Dyn__: ?Sized + DynTrait<…>`. Each method takes its first parameter as the context, named
  through `arg_to_ident`, and calls the dyn-compatible trait's method on `__Dyn__` with the
  dereferenced field, the context, and the rest of its arguments; each associated type is
  `<__Dyn__ as DynTrait<…>>::Name`.

Both impls copy the provider trait's attributes and its `unsafe` marker, and both build their
method bodies through `signature_to_qualified_call_impl_item_fn`, one of the
[delegated-impl helpers](../../functions/derive/delegated_impls.md), which writes
`<callee as Trait>::name(args)` with `.await` for an `async` signature. A trait item other than a
method or an associated type fails with the spanned error `a dyn-compatible trait has no such item`,
which the checks leave unreachable.

`EvaluatedCgpComponent::to_dyn_trait` names the trait, from `dyn_trait_ident` or else as
`Dyn{Provider}` spanned on the provider trait's identifier, and writes the doc line, which names the
consumer trait and the component key's identifier. `to_dyn_items` then returns the trait and the
`AsDyn` impl, and `to_use_dyn_provider_impl` returns the `UseDyn` impl wrapped in an
`ItemProviderImpl`, which pairs it with an `IsProviderFor` impl under the same generics and
predicates. Each returns nothing for a component without the attribute. `to_items` emits the first
two after the marker struct, and `to_provider_impls` adds the third after the `UseDelegate` impls.
The `AsDyn` impl implements a trait that is not a provider trait, so it has no `IsProviderFor` pair.

## Behavior and corner cases

**The dyn-compatible trait starts from the provider trait, not the consumer trait.** The provider
trait has already moved `Self` to the context parameter and lowered the consumer trait's supertraits
onto it, so the dyn-compatible trait needs only the receiver added. A `Self` in a signature names
the context there, which keeps the trait dyn compatible.

**An elided output is tied to the context before `&self` goes in.** `tie_output_to_context` applies
the `NameElidedLifetimes` visitor, which the [dispatch
walk](../dispatch.md#behavior-and-corner-cases) uses too, to the output. Where the output changes,
the context argument and the method's generics get the same lifetime. The provider trait keeps its
elided signature. Each impl copies the signatures of the trait that it implements, so neither needs
a change.

**The stored provider trait lacks its generated doc line.** `to_dyn_trait` clones the
`provider_trait` field, which `to_documented_provider_trait` documents only at emission, so the
dyn-compatible trait carries the consumer trait's copied doc and its own line, not the provider
trait's.

**`#[cgp_type]` and `#[cgp_getter]` reject the attribute before they emit any item.**
`ItemCgpType::to_items` and `ItemCgpGetter::to_items` each check `derive_dyn` first and return a
spanned error on the consumer trait's identifier. `#[cgp_auto_getter]` discards the collected
attributes, so it drops `#[derive_dyn]` without an error, as its
[entrypoint document](../../entrypoints/cgp_auto_getter.md#known-issues) records for `#[prefix]` and
`#[derive_delegate]`.

**The synthetic parameters use the reserved double-underscore form.** `__Provider__`, `__Tag__`,
`__Value__`, and `__Dyn__` cannot clash with the component's own generics, which precede them.

## Tests

The checks have unit tests in the `dyn_desugar` target of `cgp-macro-tests`, which call
`check_dyn_component` on parsed traits:

- [dyn_desugar/receivers_by_async.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dyn_desugar/receivers_by_async.rs)
  enumerates every class of receiver, with and without `async`, and accepts only `&self` and
  `&'a self`, the named lifetime included.
- [dyn_desugar/typed_ref_receiver.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dyn_desugar/typed_ref_receiver.rs)
  rejects `self: &Self` with the message naming `&self`.
- [dyn_desugar/generic_parameters.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dyn_desugar/generic_parameters.rs)
  accepts a lifetime parameter and rejects a type and a const parameter.
- [dyn_desugar/impl_trait_positions.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dyn_desugar/impl_trait_positions.rs)
  rejects an `impl Trait` argument and an `impl Iterator` and an `impl Future` return, and accepts a
  named type, a boxed `dyn` argument and return, and the boxed future the `async-trait` crate writes.
- [dyn_desugar/nested_impl_trait_argument.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dyn_desugar/nested_impl_trait_argument.rs)
  rejects an `impl Trait` nested in an argument or the return type.
- [dyn_desugar/associated_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dyn_desugar/associated_items.rs)
  accepts an associated type without parameters and rejects a generic associated type and an
  associated const.
- [parser_rejections/derive_dyn.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/derive_dyn.rs)
  pins each rejection's message through the macro, a repeated attribute, a malformed attribute,
  and the attribute on `#[cgp_type]` and `#[cgp_getter]`, and checks that the supported forms
  expand with the attribute consumed.

The generated items have behavior tests in the `dyn_providers` target of `cgp-tests`:

- [dyn_providers/configuration_selects_the_provider.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dyn_providers/configuration_selects_the_provider.rs)
  calls the provider a configuration stores in an `Arc<dyn … + Send + Sync>` field, each provider
  reading its own fields.
- [dyn_providers/stateful_dyn_value.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dyn_providers/stateful_dyn_value.rs)
  calls a value with state that implements the dyn-compatible trait directly, in a `Box` field.
- [dyn_providers/checked_providers.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dyn_providers/checked_providers.rs)
  passes `check_components!` on a `UseDyn` entry and `#[check_providers]` on each selectable
  provider.
- [dyn_providers/associated_type.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dyn_providers/associated_type.rs)
  returns the stored provider's output through an associated type that the dyn type names.
- [dyn_providers/lifetime_parameter.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dyn_providers/lifetime_parameter.rs)
  serves every lifetime from one higher-ranked dyn value.
- [dyn_providers/lifetime_context.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dyn_providers/lifetime_context.rs)
  calls a dyn value from a context with a lifetime parameter that borrows for less than `'static`.
- [dyn_providers/namespace_path.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dyn_providers/namespace_path.rs)
  reaches a `UseDyn` entry wired at a `DefaultNamespace` path, for a component that `#[prefix]`
  registers there.
- [dyn_providers/type_parameter_with_open.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dyn_providers/type_parameter_with_open.rs)
  wires each type argument to its own field through `open`.
- [dyn_providers/track_caller.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dyn_providers/track_caller.rs)
  reports the caller's line through the dyn call.
- [dyn_providers/send_future.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dyn_providers/send_future.rs)
  returns a `Send` future through `UseDyn` under the `async-trait` crate's default form.
- [dyn_providers/as_dyn_is_send_and_sync.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dyn_providers/as_dyn_is_send_and_sync.rs)
  requires `Send + Sync` of `AsDyn` over a provider that is neither.
- [dyn_providers/named_dyn_trait.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dyn_providers/named_dyn_trait.rs)
  serves `UseDyn` through a trait that `#[derive_dyn(Name)]` names, beside a user's item with the
  default name.
- [dyn_providers/renamed_context.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dyn_providers/renamed_context.rs)
  reads the field from a context that the `context:` key renames.
- [dyn_providers/default_method_mut_parameter.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dyn_providers/default_method_mut_parameter.rs)
  keeps a valid declaration for a default method with a `mut` parameter.
- The `generated_docs` module of `cgp-tests`' library denies `missing_docs` while using
  `#[derive_dyn]`, so a dyn-compatible trait without its doc line fails the build.

## Snapshots

- [dyn_providers/expansion.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dyn_providers/expansion.rs)
  pins the whole expansion of a component with an imported abstract type, an associated type, and a
  `#[track_caller]` method: the dyn-compatible trait, the `AsDyn` impl, and the `UseDyn` impl with
  its `IsProviderFor` pair, among the component's other items. The
  [entrypoint document's Snapshots](../../entrypoints/cgp_component.md#snapshots) index it with the
  other `#[cgp_component]` snapshots.

## Source

- The `derive_dyn/` submodule in
  [cgp-macro-core/src/types/attributes/derive_dyn/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/attributes/derive_dyn/):
  `attribute.rs` holds `DeriveDynAttribute` and its parser; `check.rs` holds `check_dyn_component`,
  `check_dyn_method`, and the `impl Trait` finder.
- The builders in
  [cgp-macro-core/src/types/cgp_component/evaluated/to_dyn_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_component/evaluated/to_dyn_items.rs).
- The qualified-call helper: the [delegated-impl helpers](../../functions/derive/delegated_impls.md).
- The host that drives it: [entrypoints/cgp_component.md](../../entrypoints/cgp_component.md).
