# `#[derive_dispatch]`: the AST stack

`#[derive_dispatch]` on a `#[cgp_component]` trait adds one hidden walk trait per method and a
`UseDispatch` provider impl, so a context can dispatch the value each method marks with
`#[dispatch]` on its enum variant. It is a modifier attribute collected by the component host. This
page covers its AST type, the preprocessing step that strips and records the markers, and the
generator of the walks and the impl. The shared collection mechanism lives in the
[attribute-modifier overview](README.md). For the user-facing syntax and expansion, read the
reference document
[reference/attributes/derive_dispatch.md](../../../reference/attributes/derive_dispatch.md).

## `DeriveDispatchAttribute`

The attribute parses into a `DeriveDispatchAttribute`, whose one field, `records`, holds what the
preprocessing step records and starts empty. `DeriveDispatchAttribute::parse_attribute` accepts only
a bare `Meta::Path` and rejects any argument list with the message that tells the user to mark each
method with `#[dispatch]`. `CgpComponentAttributes::parse` collects it into the
`derive_dispatch: Option<DeriveDispatchAttribute>` field, and rejects a second attribute on the same
trait, spanned on it, with `` `#[derive_dispatch]` may appear once on a component ``.

## The preprocessing step

`CgpComponentAttributes::preprocess` runs the step right after `parse`, before `#[extend]` adds its
supertraits and before `#[use_type]` rewrites the trait, so every error points at the source the
user wrote. With the attribute, it calls `extract_dispatch` and keeps the stripped trait. Without
it, it calls `reject_stray_dispatch_markers`, which fails on the first `#[dispatch]` it finds. The
stripped trait then goes through the usual pipeline, so the consumer trait, the provider trait, and
`#[derive_dyn]`'s copy carry no marker.

`extract_dispatch(item_trait, imported_types)` walks the trait's items once:

- **Each method** goes through `extract_method_marker`, which removes every `#[dispatch]` from the
  receiver and the arguments, rejects a typed receiver, a marker with arguments, and a second
  marker, and records the marker's position, its form, and the target it implies. A marked argument
  is classified by `classify_argument`, which accepts `P`, `&P`, or `&mut P` for a type parameter of
  the trait that the method's own generics do not shadow. It reads through parentheses and through
  the invisible group that a `macro_rules!` `$t:ty` fragment puts around a type.
- **Each associated const** is rejected.
- **The target** of the first method must match every later one's, or the trait mixes receiver and
  argument dispatch or two parameters, which is rejected on the later marker.

A second pass then runs `check_method_elsewhere` on each method, which collects the types of the
unmarked arguments, the return type, and the types of the method's generic bounds and `where`
clause, and asks `find_dispatched_type` about each. A third pass asks `first_use_in_bounds` about
each associated type's bounds. Each use of the dispatched type found there is rejected through
`dispatched_type_error`, which names the place and either the dispatched type or, under receiver
dispatch, a supertrait type projected on `Self` by hand.

The step's result is the stripped trait and a `DispatchRecords`:

- **`target`:** `DispatchTarget::Receiver` or `DispatchTarget::TypeParam(P)`.
- **`methods`:** one `DispatchMethodRecord` per method, in order, each with its `ident`, its
  `DispatchPosition` (`Receiver`, or `Argument(i)` counting the arguments after the receiver only,
  so the index survives the provider trait's rewrite of the receiver), and its `DispatchForm`
  (`Owned`, `Ref(lifetime)`, or `Mut(lifetime)`).
- **`associated_types`:** the trait's own associated types, which every variant must agree on.
- **`imported_types`:** under receiver dispatch, the own name of each type the trait imports with
  `#[use_type]`, which `preprocess` reads from the `UseTypeAttributes` whatever alias the trait
  writes it as; empty under argument dispatch.

`find_dispatched_type(ty, target, own_associated_types)` is a `syn::visit::Visit` walker. For a type
parameter target, it finds any path type whose first segment is `P`, so `P::Item` counts. For the
receiver target, it finds `Self` alone as a use of the dispatched type. It finds `Self::X` or
`<Self as Tr>::X` as a hand-written supertrait type when `X` is not one of the trait's own
associated types, so `Self::Summary` for the trait's own `Summary` passes.

## The generator

`to_dispatch_items.rs` holds the generator. `EvaluatedCgpComponent::dispatch_parts` reads the
records and calls `to_argument_dispatch_items` for a type parameter target or
`to_receiver_dispatch_items` for the receiver target. Both build through `build_dispatch_items`.
`EvaluatedCgpComponent::to_dispatch_items` and `to_use_dispatch_provider_impl` return its two
halves, and each returns nothing for a component without the attribute.

`build_dispatch_items` builds a `TraitShape` from the provider trait, which carries the trait's
generics, the dispatched parameter, the associated types, and, under receiver dispatch, the imported
types' projections. It then emits one helper per associated type through `to_assoc_helper`, one
`MethodWalk` per method record with its trait and its `Either` and `Void` impls through
`MethodWalk::to_items`, and the `UseDispatch` impl through `to_use_dispatch_impl`:

- **The helper** `__{Provider}__type__{Type}` has one `Either` impl that takes the associated type
  from the first variant's provider, and no `Void` impl, so an empty enum gets no impl of a trait
  with associated types.
- **The walk** `__{Provider}__method__{method}` takes the walk lifetime when the form is borrowed,
  the provider trait's parameters other than the dispatched one, `__Inner__`, `__Extractor__`, and
  one parameter per associated type and per imported projection. Its method keeps the provider
  method's arguments in order, with the extractor in the marked argument's place, and drops the
  context argument under receiver dispatch. The `Either` impl bounds `__Extractor__: ExtractField<__Tag__, Value = …>`, the
  inner provider at the payload, the rest of the list at the remainder, each copied bound on `P`
  through `dispatched_bounds`, and, under receiver dispatch, `__Value__: Tr<X = __X__>` for each
  imported projection.
- **The `UseDispatch` impl** implements the provider trait for `UseDispatch<__Inner__>`, bounds the
  dispatched type with `HasFields` and the form's extractor trait, and bounds `P::Fields` with each
  walk, `for<'__a__>` when the walk quantifies its lifetime. Its methods rebind every argument by
  position, as `__arg_0__`, `__arg_1__`, and so on, through `positional_ident`, and call the walk
  with the extractor in the marked place.

`to_use_dispatch_provider_impl` wraps the impl in an `ItemProviderImpl`, which pairs it with an
`IsProviderFor` impl under the same generics and predicates. `EvaluatedCgpComponent::to_items` emits
the walks after the `#[derive_dyn]` items that follow the marker struct, and `to_provider_impls`
adds the `UseDispatch` impl after the `UseDyn` impl.

## Behavior and corner cases

**The walk's lifetime is decided once per method.** `fixed_lifetime` returns the lifetime of a
marked borrow that the trait declares, as `'a` in `&'a self` of `CanPrefix<'a>`. The walk then keeps
that lifetime, and `MethodWalk::is_quantified` is false, so `UseDispatch`'s bound has no
`for<'__a__>`. Otherwise a borrowed form takes `'__a__`, and `tie_walk_lifetime` rewrites the walk's
signature. A method lifetime on the marked borrow, as `'a` in
`fn label<'a>(&self, value: &'a T) -> &'a str`, becomes `'__a__` throughout and leaves the method's
generics. Under a borrowed receiver, `NameElidedLifetimes` names each elided lifetime of the return
type `'__a__`, skipping `Fn(..)` sugar and bare function types.

**Imported projections follow the import's own name.** `imported_projections` finds each projection
`<__Context__ as Tr>::X` in the provider trait whose `X` is in `imported_types`, and names its walk
parameter after `X`, numbering a repeat, so `HasErrorType.{Error as Failure}` binds `__Error__`, and
two traits' `Error` imports bind two parameters. A projection that no method names gets no
parameter.

**The receiver counts apart from the arguments.** `DispatchPosition::Argument(i)` skips the
receiver, and `MethodWalk::new` receives whether the consumer method has a receiver, so the walk and
`UseDispatch`'s call place the context and the extractor correctly whether the provider method
starts with a context argument or not.

**`async` is read from the provider trait.** A method whose provider signature is `async`, or whose
return type is an `impl Future` that `#[async_trait]` wrote, gets a walk method that returns
`impl Future` with an `async move` body. `future_output` reads the future's `Output` for the walk's
signature.

**An async walk over a borrow drops `'__a__` when it can.** `MethodWalk::new` sets `lifetime_free`
for an async method with a quantified borrow whose signature names `'__a__` only in the marked
input. `names_lifetime_outside` decides that with a `syn` visitor. Such a walk takes no lifetime
parameter. Its `Either` impl bounds `<__Extractor__ as ExtractField<__Tag__>>::Value` by
`Borrow<__Value__>`, or `BorrowMut<__Value__>` for `&mut`, and calls `Inner` with
`borrow(&__value__)` or `borrow_mut(&mut __value__)`. `to_use_dispatch_predicates` still bounds the
walk `for<'__a__>` over the extractor. With the parameter, rustc cannot prove the dispatched future
`Send` (rust-lang issue 100013). Without it, `Send` follows each variant's future.

**`#[track_caller]` passes through the walk.** `MethodWalk::new` copies the provider method's
`#[track_caller]` onto the walk trait's `dispatch` declaration, which every walk impl inherits.
`UseDispatch`'s method inherits the attribute from the provider trait. A payload's provider that
reads `Location::caller()` therefore sees the dispatched call's location, not the generated walk's.

**`#[cgp_getter]` rejects the attribute, and `#[cgp_type]` fails its preprocessing.**
`ItemCgpGetter::to_items` checks `derive_dispatch` and returns a spanned error on the trait. A
`#[cgp_type]` trait goes through the same preprocessing, which fails on a trait without methods.

**The synthetic names use the reserved double-underscore form.** `__Inner__`, `__Extractor__`,
`__Tag__`, `__Value__`, `__Rest__`, `'__a__`, and the `__arg_i__` bindings cannot clash with the
component's own generics or arguments.

## Known issues

**A borrowing enum dispatches by reference only as `'static`.** Under `&self`, `&mut self`, or a
marked `&P` with an elided or method lifetime, `UseDispatch`'s
`for<'__a__> P::Fields: Walk<'__a__, …, P::ExtractorRef<'__a__>>` bound holds only for an enum that
outlives every lifetime, since `ExtractorRef<'__a__>` requires `Self: '__a__`. An outlives marker in
the walk's parameters does not remove the limit. A `Borrowed<'a>` therefore dispatches only as
`Borrowed<'static>`, where a borrow for the enum's own lifetime would be correct:

```rust
#[cgp_component(LengthGetter)]
#[derive_dispatch]
pub trait HasLength {
    fn length(#[dispatch] &self) -> usize;
}
// With `local: String`, `Borrowed::Word(Word(local.as_str())).length()` fails to prove the walk's
// bound, while a `Borrowed<'static>` dispatches.
```

**An async method that returns a borrow of its dispatched value gives a future that is not provably
`Send`.** `names_lifetime_outside` finds `'__a__` in the return, so the walk keeps its lifetime
parameter. Requiring `Send` then fails with rustc's "not general enough" error on the walk's impl,
under rust-lang issue 100013. By the design report's reading, a walk without the parameter cannot
serve such a method, since the payload's borrow would live only as long as the walk's local
binding. No probe has tested that reading.

**A self-containing enum overflows with a provider generic over the context.** Under argument
dispatch, a `Box<Expr>` payload whose provider is generic over the context and names
`CanEvaluate<Expr>` in `#[uses]` makes `UseDispatch`'s bound for `Expr` depend on itself, and rustc
reports `E0275`. A provider written for the concrete context dispatches.

## Tests

The preprocessing step and the generator have unit tests in the `dispatch_desugar` target of
`cgp-macro-tests`:

- [dispatch_desugar/marked_arguments.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_desugar/marked_arguments.rs)
  records a marked argument's position, form, and type parameter for every form, position, and
  receiver, and through the invisible group of a `macro_rules!` fragment.
- [dispatch_desugar/marked_receivers.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_desugar/marked_receivers.rs)
  records a marked receiver's form and the imported types that receiver dispatch keeps.
- [dispatch_desugar/stripped_trait.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_desugar/stripped_trait.rs)
  checks that `extract_dispatch` returns the input without its markers and nothing else changed.
- [dispatch_desugar/dispatched_type_uses.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_desugar/dispatched_type_uses.rs)
  classifies each type as a use of the dispatched type, a hand-written supertrait type, or neither.
- [dispatch_desugar/bound_substitution.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_desugar/bound_substitution.rs)
  rewrites the trait's bounds on the dispatched type for a payload.
- [dispatch_desugar/generated_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_desugar/generated_items.rs)
  checks the argument-dispatch items against `to_argument_dispatch_items`'s postcondition through
  the real expansion.
- [dispatch_desugar/receiver_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_desugar/receiver_items.rs)
  checks the receiver-dispatch items against `to_receiver_dispatch_items`'s postcondition, the walk
  lifetime's ties, and the imports' own names.
- [parser_rejections/derive_dispatch.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/derive_dispatch.rs)
  pins each rejection's message through the macro, and the attribute on `#[cgp_getter]` and
  `#[cgp_type]`.

The generated items have behavior tests in the `dispatch_derive` target of `cgp-tests`:

- [dispatch_derive/variant_position.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/variant_position.rs)
  reaches the provider of whichever variant the value holds.
- [dispatch_derive/marked_forms.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/marked_forms.rs)
  dispatches through each marked form, with the marker first or later, with and without a receiver.
- [dispatch_derive/marked_lifetimes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/marked_lifetimes.rs)
  dispatches a marked borrow with a method lifetime and a receiver for a trait lifetime parameter.
- [dispatch_derive/trait_shapes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/trait_shapes.rs)
  carries an associated type, several methods, a method type parameter, a copied bound, a later
  dispatched parameter, and `async` methods over `&T` and `&mut T`, whose futures are `Send`.
- [dispatch_derive/inner_providers.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/inner_providers.rs)
  serves the payloads through `UseContext`, a named provider, and a nested enum.
- [dispatch_derive/generic_enum.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/generic_enum.rs)
  dispatches an enum with a type parameter from a generic function.
- [dispatch_derive/lifetime_parameter.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/lifetime_parameter.rs)
  dispatches a trait with a lifetime parameter.
- [dispatch_derive/concerns.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/concerns.rs)
  covers two variants with one payload type, fieldless variants, a default method, and a
  self-containing enum under argument dispatch.
- [dispatch_derive/caller_location.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/caller_location.rs)
  passes a `#[track_caller]` method's caller location through the walk to the payload's provider.
- [dispatch_derive/macro_marked_type.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/macro_marked_type.rs)
  dispatches a component that a `macro_rules!` macro declares, with the marked type from a `$t:ty`
  fragment.
- [dispatch_derive/receiver_forms.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/receiver_forms.rs)
  dispatches `&self`, `&mut self`, and `self` to payloads with direct impls, their own wiring, a
  foreign type, and `Nil`.
- [dispatch_derive/receiver_shapes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/receiver_shapes.rs)
  carries an imported type that every payload shares, an associated type, several methods, a method
  type parameter, and an `async` method under receiver dispatch, whose future is `Send`.
- [dispatch_derive/receiver_imports.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/receiver_imports.rs)
  binds an import renamed with `as` and two imports that share an associated name.
- [dispatch_derive/receiver_concerns.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/receiver_concerns.rs)
  records the `'static` limit of a borrowing enum, an owned receiver that borrows freely, and a
  self-containing enum under receiver dispatch.
- [dispatch_derive/with_dyn.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/with_dyn.rs)
  combines `#[derive_dyn]` and `#[derive_dispatch]`, with a dyn value that holds a `UseDispatch`.
- [dispatch_derive/handler_traits.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/handler_traits.rs)
  dispatches an enum input through each of the eight handler traits, with their `Err` paths and the
  `Send` of the owned and borrowed async futures.
- [dispatch_derive/ported/](https://github.com/contextgeneric/cgp/tree/main/crates/tests/cgp-tests/tests/dispatch_derive/ported/)
  ports each case of the `auto_dispatch` target to receiver dispatch, one file per case, each
  difference recorded in its file's opening comment.
- The `generated_docs` module of `cgp-tests`' library denies `missing_docs` while using
  `#[derive_dispatch]` under argument and receiver dispatch, and `cgp-no-std-tests` builds a
  receiver-dispatch component with and without `alloc`.

## Snapshots

- [dispatch_derive/expansion.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/expansion.rs)
  pins three whole expansions: `expand_encoder`, a component that dispatches on `value: &T` with an
  imported abstract type, `expand_area_calculator`, a component that dispatches on `&self`, and
  `expand_async_pricer`, an `#[async_trait]` method over `value: &T` whose walk takes no lifetime
  parameter. Each
  holds the walk, its `Either` and `Void` impls, and the `UseDispatch` impl with its
  `IsProviderFor` pair, among the component's other items. The owned and mutable forms, the
  associated-type helper, and the imported projections have no snapshot; `generated_items.rs` and
  `receiver_items.rs` check them. The
  [entrypoint document's Snapshots](../../entrypoints/cgp_component.md#snapshots) index the file
  with the other `#[cgp_component]` snapshots.

## Source

- The `derive_dispatch/` submodule in
  [cgp-macro-core/src/types/attributes/derive_dispatch/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/attributes/derive_dispatch/):
  `attribute.rs` holds `DeriveDispatchAttribute`; `extract.rs` holds `extract_dispatch` and
  `reject_stray_dispatch_markers`; `records.rs` holds `DispatchRecords` and its parts;
  `find_type.rs` holds `find_dispatched_type`; `substitute.rs` holds `dispatched_bounds` and
  `first_use_in_bounds`.
- The preprocessing hook: `CgpComponentAttributes::preprocess` in
  [cgp-macro-core/src/types/attributes/cgp_component_attributes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/cgp_component_attributes.rs).
- The generator in
  [cgp-macro-core/src/types/cgp_component/evaluated/to_dispatch_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_component/evaluated/to_dispatch_items.rs).
- The provider in
  [cgp-component/src/providers/use_dispatch.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-component/src/providers/use_dispatch.rs).
- The host that drives it: [entrypoints/cgp_component.md](../../entrypoints/cgp_component.md).
