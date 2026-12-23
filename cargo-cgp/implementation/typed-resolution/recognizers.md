# Recognizing CGP's items

The resolver and the class detectors tell CGP's traits and types from lookalikes by their shape, or
by the crate that defines them. A name alone never decides.

## A component's traits

- **CGP's traits are recognized by what `#[cgp_component]` generates, without `IsProviderFor`.** A
  provider trait has the delegation blanket
  `impl<Ctx, P> ProviderTrait<Ctx> for P where P: DelegateComponent<Marker>, …`, which also yields
  the component marker. A consumer trait has the blanket
  `impl<C> Consumer for C where C: Provider<C>` routing to such a provider. `DelegateComponent` and
  the other traits CGP defines are matched by name and defining crate, so a same-named trait
  elsewhere does not count.

## Blanket traits

A `#[cgp_fn]` or `#[blanket_trait]` **blanket trait** is the third shape, walked as a consumer is. A
blanket impl alone proves nothing, since `ToString` and `Into` carry one, so the trait qualifies only
when its blanket depends on a CGP construct
([`upstream_blanket_trait_use_site`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/upstream_blanket_trait_use_site.rs),
[`local_blanket_trait_reached`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/local_blanket_trait_reached.rs)).

A blanket impl over a bare context is the only structural mark a `#[cgp_fn]` or `#[blanket_trait]`
trait carries, and it is far too broad alone: `ToString`, `Into`, and a CGP crate's own
`impl<T: Clone> Describe for T` all have one. So `is_blanket_trait` accepts a trait, local or
foreign, only when its blanket bounds name a trait from CGP's crates, a CGP consumer, or another
blanket trait that does, followed a few links. That admits a trait a library publishes, where such
traits normally live
([`upstream_blanket_trait_use_site`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/upstream_blanket_trait_use_site.rs)),
while a plain one keeps rustc's diagnostic
([`local_blanket_trait_reached`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/local_blanket_trait_reached.rs)).
A blanket trait CGP's own crates define, such as `CanUpcast`, is excluded; the data-call anchor
reaches it under `[CGP-E050]`
([`upcast_missing_variant`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/upcast_missing_variant.rs)).

## Builder steps

A builder step is a trait that `#[builder]` or `#[cgp_builder]` generates.
Its trait carries one of `cgp-field`'s marker supertraits,
`IsFieldBuilderStep<Tag>`, `IsRecordBuilderStep<Record>`, or `IsCompositeBuilderStep`, which
`builder_step_marker` finds by `DefId` among the supertraits.

## Dispatch walks

- **Recognition:** a walk is a trait named `__CgpDispatchWalk__{Trait}__{method}` with an impl for
  `cgp-field`'s `Either` and one for its `Void`. The name is a contract with `cgp`'s [dispatch
  module](../../../cgp/implementation/asts/dispatch.md#the-names), and the impls anchor it to CGP,
  so a trait that only takes the name is not a walk.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- `tests/ui/pass-through/`: the lookalikes that keep rustc's report.

## Source

- [`resolve/query/cgp_item/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/resolve/query/cgp_item):
  the structural trait recognition, `is_blanket_trait` included.
