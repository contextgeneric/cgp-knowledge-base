# `#[cgp_component]`: implementation

`#[cgp_component]` turns one consumer trait into a full component by parsing the trait, deriving the
provider trait and the blanket impls that route between the two sides, and emitting the standard
provider impls. This document covers how that works internally; for the accepted syntax and the
complete expansion a user sees, read the reference document
[reference/macros/cgp_component.md](../../reference/macros/cgp_component.md).

## Entry point

The macro is driven by the thin `cgp_component` function in
[cgp-macro-lib/src/cgp_component.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_component.rs),
which follows the canonical entry-point shape: it parses the attribute into a `CgpComponentArgs` and
the item into a `syn::ItemTrait`, then runs the pipeline and emits the result.

```rust
let item_cgp_component = ItemCgpComponent { args, item_trait };
let derived = item_cgp_component.preprocess()?.eval()?.to_items()?;
```

All real logic lives in `cgp-macro-core`. Two failures surface here: a malformed attribute is
rejected while parsing `CgpComponentArgs` (the argument grammar is enforced by its `Parse` impl),
and applying the macro to a non-trait item fails at `syn::parse2::<ItemTrait>`.

## Pipeline

The macro moves through three stages, each a method on the AST type the previous one produced; the
[`cgp_component` AST stack](../asts/cgp_component.md) documents those types in full.

- **preprocess** first checks the `name:` parameters against the trait (below), then strips the CGP
  modifier attributes (`#[derive_delegate]`, `#[prefix]`, and the rest) off the trait, separating
  them from the plain trait the later stages transform.
- **eval** is the core derivation: it builds the provider trait, the consumer and provider blanket
  impls, and the component marker struct.
- **to_items** first runs `#[derive_dyn]`'s checks on a component that carries it, then renders
  everything into the final `Vec<syn::Item>`: the five core items, `#[derive_dyn]`'s dyn-compatible
  trait and `AsDyn` impl, and the standard provider impls, `UseContext`, `RedirectLookup`, one
  `UseDelegate` impl per `#[derive_delegate]`, the `UseDyn` impl of `#[derive_dyn]`, and one
  namespace impl per `#[prefix]`. Each provider impl (`UseContext`, `RedirectLookup`, `UseDelegate`,
  `UseDyn`) is paired with an `IsProviderFor` impl carrying the same `where` clause.

## Generated items

The macro emits five core items in a fixed order (consumer trait, consumer blanket impl, provider
trait, provider blanket impl, component struct), followed by `#[derive_dyn]`'s dyn-compatible trait
and `AsDyn` impl when the component carries the attribute, then `#[derive_dispatch]`'s walk traits
and their impls when it carries that one, then the standard provider impls. The order is what the
canonical snapshot pins, so it is a contract rather than an incidental detail.
[asts/attributes/derive_dyn.md](../asts/attributes/derive_dyn.md) covers how the three
`#[derive_dyn]` items are built, and
[asts/attributes/derive_dispatch.md](../asts/attributes/derive_dispatch.md) how the
`#[derive_dispatch]` items are.

The interesting work is deriving the provider trait from the consumer trait: the original `Self`
becomes an explicit leading context parameter, `self`/`Self` in every signature are rewritten to the
context (via the `replace_self` visitors), and the trait's sole supertrait becomes an
[`IsProviderFor`](../../reference/traits/is_provider_for.md) bound that captures the component and
its parameters. A method that took `&self` ends up taking the context by value-name:

```rust
// consumer trait
pub trait CanCalculateArea {
    fn area(&self) -> f64;
}

// derived provider trait
pub trait AreaCalculator<__Context__>:
    IsProviderFor<AreaCalculatorComponent, __Context__, ()>
{
    fn area(__context__: &__Context__) -> f64;
}
```

The two blanket impls are the routing machinery and are forwarding shells. The consumer impl makes
any context that implements the provider trait for itself gain the consumer trait, and the provider
impl lets any provider that delegates the component (via
[`DelegateComponent`](../../reference/traits/delegate_component.md)) inherit the provider trait from
its delegate. Both forward each method body to the chosen type through the shared
[delegated-impl helpers](../functions/derive/delegated_impls.md), which is why their bodies all read
as `<delegate>::method(context, …)`. The `UseContext` and `RedirectLookup` provider impls are two
more forwarding shells over the same helpers, one routing back through the context's own consumer
impl, the other along a namespace lookup path.

## Behavior and corner cases

**Every method parameter must have a name of its own.** The forwarding impls (the consumer blanket
impl, the provider blanket impl, the `UseContext` and `RedirectLookup` impls, any
`#[derive_delegate]` impl, and `#[derive_dyn]`'s `AsDyn` and `UseDyn` impls) call the delegate with
each parameter by name. They read each name through `arg_to_ident` and build the call through
`signature_to_delegated_impl_item_fn`, or, for `#[derive_dyn]`'s impls,
`signature_to_qualified_call_impl_item_fn` (see [delegated-impl
synthesis](../functions/derive/delegated_impls.md)). A `_`, `ref value`, `pair @ (a, b)`, or
destructuring parameter is therefore rejected with a message on its pattern saying to name it, such
as `_value`, and destructure inside a default body. A `mut value` parameter is forwarded by its
name, with the `mut` left off the forwarding impls' signatures.

A **supertrait** on the consumer trait is not kept as a supertrait on the provider trait; it is
lowered to a bound on the context, and the same context bound is threaded onto every generated impl.
So `pub trait CanGreet: HasName` produces:

```rust
pub trait Greeter<__Context__>: IsProviderFor<GreeterComponent, __Context__, ()>
where
    __Context__: HasName,
{ /* … */ }
```

Because a trait's `where` bound is not implied for its implementations, every provider impl of the
component must prove that context bound itself, so a `#[cgp_impl]` provider for `Greeter` needs
`#[uses(HasName)]` (or the matching `#[use_type]` for a type supertrait) even when its body never
calls the supertrait; without it the impl fails with `E0277` at its own definition.

A **default method body** is preserved into the provider trait, because the provider trait is a
clone of the consumer trait with only `self`/`Self` rewritten. This is what lets an empty
`#[cgp_impl]` provider inherit the default and satisfy the component with no method of its own. A
`Self::Item` naming an associated type or const the trait declares is not rewritten, so a default
body's `Self::LIMIT` reads the provider's own const rather than the unbounded context's.

**Generic parameters** on the component are appended after the context in the provider trait and
collected into the `IsProviderFor` params tuple. A lifetime stays ahead of the context (lifetimes
must precede type parameters) and is lifted into `Life<'a>` in that tuple, so `HasReference<'a, T>`
yields `IsProviderFor<…, (Life<'a>, T)>`. Only *type* parameters, not lifetimes or const parameters,
extend the `RedirectLookup` lookup path, and `generic_params_to_path` in `to_redirect_lookup_impl`
appends *all* of them in declaration order, as one `ConcatPath` bound over the whole list. So
`CanCompute<Code, Input>` looks up `…Code.Input`, and a table entry may key on any prefix of that
list; this is what lets `open` dispatch on a later parameter without a second `#[derive_delegate]`
dispatcher.

A **const generic parameter** on the component is rejected with a spanned `syn::Error` while
building the params tuple, since a const value has no representation in a tuple of types and cannot
key CGP's type-based wiring (see
[parse_is_provider_params](../functions/parse/is_provider_params.md)). This is the idiomatic way to
reject it rather than emitting a provider trait that uses the const parameter in type position and
fails to compile. A const *item* on the trait (`const CONSTANT: u64;`) is unaffected: that is an
associated const, not a generic parameter, and is provided by a const-generic provider struct.

The **`name:` parameters must be the trait's own.** The marker struct is declared with the name's
parameters while the generated impls name it with the trait's, so `ItemCgpComponent::preprocess`
first runs `check_component_name_params`, which looks up each lifetime, type, and const parameter of
the component name among the trait's generics by name and kind. One the trait lacks is rejected
with a spanned error on that parameter,
``the component name's parameter `T` is not a generic parameter of the trait `CanShape` ``, rather
than being emitted into impl positions where it is unbound (`E0425`, then an `E0034` on the
generated impls). A const name parameter therefore never reaches a type position: either the trait
lacks it and this check fires, or the trait declares it and the const-generic rejection does.

The **reserved identifiers** appear literally in the output: the context parameter is `__Context__`
(unless the `context` key overrides it), the provider-trait method's receiver is `__context__`, the
snake-cased context name wrapped in double underscores (a `context: Ctx` key gives `__ctx__`), the
provider parameter is `__Provider__`, and the `RedirectLookup` impl introduces `__Components__` and
`__Path__`. These names are chosen so they never clash with a user's own type parameters.

The marker struct carries a `#[doc]` line naming the consumer trait, so a crate that enables
`missing_docs` does not report it.

**The provider trait's doc names its component key.** `EvaluatedCgpComponent::to_items` emits the
trait through `to_documented_provider_trait`, which adds
``Provider trait for [`CanGreet`]. A provider imports this trait's component key, [`GreeterComponent`], beside it.``
after the consumer trait's copied doc, separated from it by an empty `#[doc = ""]` line so the
consumer's summary stays its own paragraph. Only a `#[doc = "…"]` string counts as a copied doc, so
a trait with `#[doc(hidden)]` alone gets the line without the empty one. The link takes the
component name's identifier, the one `name:` sets, without its parameters, so it resolves for a
renamed or parameterized key. The stored `provider_trait` lacks the line, because the provider
blanket impl, the `UseContext`, `RedirectLookup`, and `UseDelegate` impls, and `#[derive_dyn]`'s
dyn-compatible trait and impls copy its attributes, and a doc that names a trait does not belong on
an impl. The line serves the editor: the hover on a provider trait in a `use` line shows the trait
alone, so the doc is where a reader learns the key to import.

The **marker struct's name span** is the provider identifier's span, not `Span::call_site()`. When
the component name is not given explicitly, `CgpComponentArgs` derives it as `{Provider}Component`
and spans that identifier on the provider identifier the user wrote in `#[cgp_component(Provider)]`.
A `call_site` span would instead cover the whole `#[cgp_component(..)]` attribute, so the generated
`struct {Provider}Component` would report its definition on a range that also contains the
`cgp_component` macro path, and rust-analyzer go-to-definition on a delegate key naming the
component would then offer both the component and the macro as targets. That misdirection appears
only when navigating from another crate, where the editor relies on the recorded definition span
rather than a live expansion; deriving the span from the provider identifier keeps the definition on
a single user token, mirroring `derive_check_trait_ident`. See the
[Spans note](../README.md#spans) for why span
placement serves the editor as well as the compiler.

## Failure modes

A **name clash on the derived marker**, a module that declares its own `GreeterComponent` alongside
a `#[cgp_component(Greeter)]` that derives the same marker, defines the name twice and fails with
`E0428`, the [conflicting wiring](../../errors/wiring/conflicting-wiring.md) error class. What this
document pins is the **span**: the `E0428` "previous definition here" note lands on the `Greeter`
provider name inside `#[cgp_component(..)]`, not on the whole attribute, per the marker-span
behavior above. The `cargo-cgp` UI fixture
[`wiring/conflicting-wiring/duplicate_component_name.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_component_name.rs)
is the regression test for that span, since a regression to `call_site` would move the note onto the
attribute.

## Known issues

The namespace impl a `#[prefix]` attribute adds carries the macro `call_site` span.
`PrefixAttribute::to_namespace_impl` builds it with `parse_internal!` and does not re-span the
result, unlike the `#[default_impl]` registration (`override_item_span` onto its key) and the
`delegate_components!` entries (`respan_impl`). Two `#[prefix]` attributes naming the same namespace
therefore report their `E0119` with both carets on the `#[cgp_component]` attribute, and the message
does not say which registration is the duplicate. Re-spanning the impl onto the attribute's path
token would move the carets to the two `#[prefix]` lines; see
[asts/attributes/prefix.md](../asts/attributes/prefix.md#known-issues).

## Snapshots

Every `snapshot_cgp_component!` invocation across the suite is indexed here, since these snapshots
all belong to this entrypoint:

- [basic_delegation/component_macro.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/basic_delegation/component_macro.rs):
  the canonical plain expansion (one method, no parameters).
- [basic_delegation/default_methods.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/basic_delegation/default_methods.rs):
  a supertrait lowered to a context `where`-bound plus a default method body copied into the
  provider trait.
- [basic_delegation/component_assoc_const.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/basic_delegation/component_assoc_const.rs):
  an associated const beside a method, forwarded in every impl as a projection through the trait on
  the other side.
- [basic_delegation/doc_comment_on_cgp_component.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/basic_delegation/doc_comment_on_cgp_component.rs):
  the consumer trait's doc copied onto every derived item, the marker's generated line, and the
  provider trait's key line after the user's doc and an empty line.
- [basic_delegation/provider_trait_doc_hidden.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/basic_delegation/provider_trait_doc_hidden.rs):
  a `#[doc(hidden)]` consumer trait without doc text, whose provider trait's key line has no empty
  line before it.
- [async_and_send/component_async.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/async_and_send/component_async.rs):
  an `async` method stacked with `#[async_trait]`: each forwarded call gains `.await`, and the
  attribute is copied onto every generated trait and impl but not onto the `IsProviderFor` impls.
- [generic_components/component_type_param.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/generic_components/component_type_param.rs):
  a single type parameter, appended after `__Context__`, placed in the params tuple as `(Shape)`,
  and extending the `RedirectLookup` path via `ConcatPath<PathCons<Shape, Nil>>`, with no lifetime
  present.
- [generic_components/component_lifetime.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/generic_components/component_lifetime.rs):
  a lifetime kept ahead of `__Context__`, lifted to `Life<'a>`, with a type parameter extending the
  `RedirectLookup` path via `ConcatPath`.
- [namespaces/namespace_basic.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/namespaces/namespace_basic.rs),
  [namespaces/namespace_symbol_path.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/namespaces/namespace_symbol_path.rs),
  [namespaces/namespace_type_path.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/namespaces/namespace_type_path.rs),
  [namespaces/namespace_multi.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/namespaces/namespace_multi.rs),
  [namespaces/redirect_lookup.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/namespaces/redirect_lookup.rs),
  [namespaces/default_impls.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/namespaces/default_impls.rs),
  [namespaces/prefix_default_namespace.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/namespaces/prefix_default_namespace.rs):
  the namespace and prefix-impl variants.
- [dyn_providers/expansion.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dyn_providers/expansion.rs):
  `#[derive_dyn]` on a component with an imported abstract type, an associated type, and a
  `#[track_caller]` method, adding the dyn-compatible trait, its `AsDyn` impl, and the `UseDyn` impl
  with its `IsProviderFor` pair.
- [dispatch_derive/expansion.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/expansion.rs):
  `#[derive_dispatch]` on a component that dispatches on `value: &T` with an imported abstract type,
  on one that dispatches on `&self`, and on an async method over `value: &T`, each through an
  `only: [...]` view that pins the walk trait, its `Either` and `Void` impls, and the `UseDispatch`
  impl with its `IsProviderFor` pair, without the component's other items.

One variant has no snapshot yet: the `UseDelegate` impl a `#[derive_delegate]` attribute adds to a
bare component, exercised through the error and handler families instead.

## Tests

The behavioral tests confirm the generated wiring works:

- [basic_delegation/default_method_mut_parameter.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/basic_delegation/default_method_mut_parameter.rs)
  forwards a default method's `mut` parameter by its name, to an empty provider that inherits the
  body and to one that writes its own, and a default method's `mut self` receiver.
- [basic_delegation/default_methods.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/basic_delegation/default_methods.rs)
  checks at run time that an empty provider impl inherits the default bodies and `App.greet()`
  returns the expected string.
- [basic_delegation/self_local_assoc_const.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/basic_delegation/self_local_assoc_const.rs)
  checks that a default body reading the trait's own const as `Self::LIMIT` compiles in the provider
  trait and reads the wired provider's value at run time.
- [generic_components/component_type_param.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/generic_components/component_type_param.rs)
  wires a single-type-parameter component to one provider, passes `check_components!` for a concrete
  type argument, and computes an area at run time.
- [generic_components/component_lifetime.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/generic_components/component_lifetime.rs)
  wires the lifetime-carrying component and passes `check_components!`.
- [`cgp-error-eyre`'s eyre_location.rs](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-eyre/tests/integration/eyre_location.rs),
  in the `cgp-crates` repository,
  checks that a method attribute reaches every generated impl: `CanRaiseError::raise_error` is
  `#[track_caller]`, the macro copies the attribute onto the provider trait's declaration, and an
  eyre report raised through plain, `open`, and namespace-path wiring records the test's own line as
  its location.
- [cgp-macro-tests/tests/parser_rejections/cgp_component.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/cgp_component.rs)
  asserts the macro rejects a non-trait item, a trait carrying a const generic parameter, attribute
  arguments with a repeated key, an unknown key, or no `provider` key, a `name:` parameter the
  trait does not declare, a `#[uses]` attribute (its message naming `#[extend]`), and a `_`,
  `ref`, `@`, or destructuring method parameter, and that the same `name:` form expands when the
  trait declares the parameter.
- [cgp-macro-tests/tests/parser_rejections/handle_error.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/handle_error.rs)
  asserts that `#[cgp_component]`, `#[cgp_type]`, `#[cgp_getter]`, and `#[cgp_auto_getter]` reject
  `#[handle_error]`, each with the message `CgpComponentAttributes` gives, and
  [parser_rejections/handle_log.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/handle_log.rs)
  asserts the same of `#[handle_log]`.
- The `dyn_desugar` target of `cgp-macro-tests`, `parser_rejections/derive_dyn.rs`, and the
  `dyn_providers` target of `cgp-tests` test `#[derive_dyn]`'s checks and generated items, as
  [asts/attributes/derive_dyn.md](../asts/attributes/derive_dyn.md#tests) lists.
- The `dispatch_desugar` target of `cgp-macro-tests`, `parser_rejections/derive_dispatch.rs`, and
  the `dispatch_derive` target of `cgp-tests` test `#[derive_dispatch]`'s preprocessing step and
  generated items, as [asts/attributes/derive_dispatch.md](../asts/attributes/derive_dispatch.md#tests)
  lists.
- The `cargo-cgp` UI fixture
  [`wiring/conflicting-wiring/duplicate_component_name.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_component_name.rs)
  pins that the derived marker's `E0428` "previous definition" note falls on the provider name
  rather than the whole attribute, a regression test for the marker-name span (see
  [Failure modes](#failure-modes)). Its error class is
  [conflicting wiring](../../errors/wiring/conflicting-wiring.md).

## Source

- Entry point: `cgp_component` in
  [cgp-macro-lib/src/cgp_component.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_component.rs).
- Pipeline and AST types:
  [cgp-macro-core/src/types/cgp_component/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/cgp_component/),
  documented in [asts/cgp_component.md](../asts/cgp_component.md).
- Forwarding method bodies: the [delegated-impl helpers](../functions/derive/delegated_impls.md).
- `IsProviderFor` params tuple:
  [parse_is_provider_params](../functions/parse/is_provider_params.md).
- Fragment construction: [parse_internal!](../macros/parse_internal.md).
