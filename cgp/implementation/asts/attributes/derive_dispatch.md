# `#[derive_dispatch]`: the AST stack

`#[derive_dispatch]` on a `#[cgp_component]` trait adds one hidden walk trait per method and a
`UseDispatch` provider impl, so a context can dispatch the value each method marks with
`#[dispatch]` on its enum variant. It is a modifier attribute collected by the component host. This
page covers its AST type, the preprocessing step that strips and records the markers, and the
generator that builds the walk and wraps it in the `UseDispatch` impl. The walk itself, which
[`#[cgp_auto_dispatch]`](../cgp_auto_dispatch.md) shares, is in [the dispatch walk](../dispatch.md). The shared collection mechanism lives in the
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

`extract_dispatch(item_trait, imported_types)` is the marker pass, `extract_dispatch_markers`,
followed by the shared [`validate_dispatch`](../dispatch.md#validation) in `#[derive_dispatch]`'s
wording. The marker pass walks the trait's items once:

- **Each method** goes through `extract_method_marker`, which removes every `#[dispatch]` from the
  receiver and the arguments, rejects a typed receiver, a marker with arguments, and a second
  marker, and records the marker's position, its form, and the target it implies. A marked argument
  is classified by `classify_argument`, which accepts `P`, `&P`, or `&mut P` for a type parameter of
  the trait that the method's own generics do not shadow. It reads through parentheses and through
  the invisible group that a `macro_rules!` `$t:ty` fragment puts around a type.
- **Each associated const** is rejected, through the shared `associated_const_error`.
- **The target** of the first method must match every later one's, or the trait mixes receiver and
  argument dispatch or two parameters, which is rejected on the later marker.
- **A trait without methods** is rejected after the items.

`validate_dispatch` then rejects the dispatched type outside each marked value, in a method's
signature, its bounds, or an associated type's bounds, and, under receiver dispatch, a supertrait
type projected on `Self` by hand, whose message tells the user to import it with `#[use_type]`.

The step's result is the stripped trait and a [`DispatchRecords`](../dispatch.md#the-records), whose
`imported_types`, under receiver dispatch, hold the own name of each type the trait imports with
`#[use_type]`, which `preprocess` reads from the `UseTypeAttributes` whatever alias the trait writes
it as.

## The generator

`to_dispatch_items.rs` holds the generator. `EvaluatedCgpComponent::dispatch_parts` reads the
records and calls the [dispatch walk](../dispatch.md)'s `to_argument_dispatch_items` for a type
parameter target or `to_receiver_dispatch_items` for the receiver target. Both build the walk's
specification with `DispatchSpec::for_component` from the provider trait, the consumer trait, and
the records, and return a `DispatchItems`: the helpers and walks, and the walk's entry.
`EvaluatedCgpComponent::to_dispatch_items` returns the items, and `to_use_dispatch_provider_impl`
the `UseDispatch` impl, and each returns nothing for a component without the attribute.

`use_dispatch_impl` wraps the entry in the impl of the provider trait for `UseDispatch<__Inner__>`,
with the provider trait's attributes and safety, the entry's generics and predicates, its associated
types, and its methods in the provider form. The callee is `DispatchCallee::Provider`, so each walk
takes `__Inner__` and its `Either` impl calls
`<__Inner__ as Provider<…, __Value__>>::method(…)`.

`to_use_dispatch_provider_impl` wraps the impl in an `ItemProviderImpl`, which pairs it with an
`IsProviderFor` impl under the same generics and predicates. `EvaluatedCgpComponent::to_items` emits
the walks after the `#[derive_dyn]` items that follow the marker struct, and `to_provider_impls`
adds the `UseDispatch` impl after the `UseDyn` impl.

## Behavior and corner cases

The walk's own behavior, its lifetime cases, `async` methods, and `#[track_caller]`, is in the
[dispatch walk's Behavior and corner cases](../dispatch.md#behavior-and-corner-cases). These cases
belong to the component form:

**Imported projections follow the import's own name.** `imported_projections` finds each projection
`<__Context__ as Tr>::X` in the provider trait whose `X` is in `imported_types`, and names its walk
parameter after `X`, numbering a repeat, so `HasErrorType.{Error as Failure}` binds `__Error__`, and
two traits' `Error` imports bind two parameters. A projection that no method names gets no
parameter.

**The receiver counts apart from the arguments.** `DispatchPosition::Argument(i)` skips the
receiver, and `DispatchSpec::for_component` reads from the consumer trait whether each method has a
receiver, so the walk and `UseDispatch`'s call place the context and the extractor correctly whether
the provider method starts with a context argument or not.

**`async` is read from the provider trait.** The specification copies the provider trait's
signatures, so a method that `#[async_trait]` has already rewritten to return `impl Future` gets an
asynchronous walk too.

**`#[track_caller]` reaches `UseDispatch`'s method through the provider trait.** The walk's
`dispatch` declaration takes the provider method's `#[track_caller]`, and `UseDispatch`'s method
inherits the attribute from the provider trait.

**`#[cgp_getter]` rejects the attribute, and `#[cgp_type]` fails its preprocessing.**
`ItemCgpGetter::to_items` checks `derive_dispatch` and returns a spanned error on the trait. A
`#[cgp_type]` trait goes through the same preprocessing, which fails on a trait without methods.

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
`cgp-macro-tests`; the shared walk's own unit tests are in the `dispatch_walk` target, which
[the dispatch walk's Tests](../dispatch.md#tests) indexes:

- [dispatch_desugar/marked_arguments.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_desugar/marked_arguments.rs)
  records a marked argument's position, form, and type parameter for every form, position, and
  receiver, and through the invisible group of a `macro_rules!` fragment.
- [dispatch_desugar/marked_receivers.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_desugar/marked_receivers.rs)
  records a marked receiver's form and the imported types that receiver dispatch keeps.
- [dispatch_desugar/stripped_trait.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_desugar/stripped_trait.rs)
  checks that `extract_dispatch` returns the input without its markers and nothing else changed.
- [dispatch_desugar/rejection_order.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_desugar/rejection_order.rs)
  pins which rejection a trait with several problems gets, as the marker pass runs before
  `validate_dispatch`.
- [dispatch_desugar/generated_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_desugar/generated_items.rs)
  checks the argument-dispatch items against `to_argument_dispatch_items`'s postcondition through
  the real expansion.
- [dispatch_desugar/receiver_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_desugar/receiver_items.rs)
  checks the receiver-dispatch items against `to_receiver_dispatch_items`'s postcondition, the walk
  lifetime's ties, and the imports' own names.
- [dispatch_desugar/walk_lifetime_cases.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_desugar/walk_lifetime_cases.rs)
  samples each walk lifetime case once per target in the real expansion: the lifetimes the walk
  takes and the bound with which `UseDispatch` requires it.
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
- [dispatch_derive/walk_lifetimes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatch_derive/walk_lifetimes.rs)
  dispatches the walk lifetime cases that the other files leave out: a borrow fixed at `'static` or
  at a trait lifetime, a `&mut` argument named by the method, and async walks that keep their
  `'__a__`.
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
  pins three expansions through the snapshot macros' `only: ["__CgpDispatch", "UseDispatch"]` view,
  so each holds the walk, its `Either` and `Void` impls, and the `UseDispatch` impl with its
  `IsProviderFor` pair, and none of the component's other items: `expand_encoder`, a component that
  dispatches on `value: &T` with an imported abstract type, `expand_area_calculator`, a component
  that dispatches on `&self`, and `expand_async_pricer`, an `#[async_trait]` method over `value: &T`
  whose walk does not take a lifetime parameter. The owned and mutable forms, the associated-type
  helper, and the imported projections have no snapshot; `generated_items.rs` and
  `receiver_items.rs` check them. The component's own items are pinned with the other
  `#[cgp_component]` snapshots, which the
  [entrypoint document's Snapshots](../../entrypoints/cgp_component.md#snapshots) index with this
  file, and the trait without its markers in `dispatch_desugar/stripped_trait.rs`.

## Source

- The `derive_dispatch/` submodule in
  [cgp-macro-core/src/types/attributes/derive_dispatch/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/attributes/derive_dispatch/):
  `attribute.rs` holds `DeriveDispatchAttribute`; `markers.rs` holds `extract_dispatch`,
  `extract_dispatch_markers`, and `reject_stray_dispatch_markers`.
- The preprocessing hook: `CgpComponentAttributes::preprocess` in
  [cgp-macro-core/src/types/attributes/cgp_component_attributes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/cgp_component_attributes.rs).
- The `UseDispatch` impl in
  [cgp-macro-core/src/types/cgp_component/evaluated/to_dispatch_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_component/evaluated/to_dispatch_items.rs).
- The shared walk, the records, and the validation in
  [cgp-macro-core/src/types/dispatch/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/dispatch/),
  described in [the dispatch walk](../dispatch.md).
- The provider in
  [cgp-component/src/providers/use_dispatch.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-component/src/providers/use_dispatch.rs).
- The host that drives it: [entrypoints/cgp_component.md](../../entrypoints/cgp_component.md).
