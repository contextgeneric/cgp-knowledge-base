# Recognizing CGP's items

The [reader crates](../architecture.md#the-reader-crates) tell CGP's traits and types from
lookalikes by their shape, or by the crate that defines them, for the resolver and the readers for
each class of mistake. A name alone never decides.

**An item that CGP's own crates define is matched by its name and its crate.** `DelegateComponent`,
`HasField`, and the others are found this way, so a same-named trait elsewhere does not count. The
items that a macro generates in a program have no such crate. Each is recognized by the shape that
its macro generates, as the sections below give.

## A component's traits

**A component's traits are recognized by the blanket impls that `#[cgp_component]` generates,**
without `IsProviderFor`:

- **A provider trait** has the delegation blanket
  `impl<Ctx, P> ProviderTrait<Ctx> for P where P: DelegateComponent<Marker>, …`, which also gives
  the component's marker.
- **A consumer trait** has the blanket `impl<C> Consumer for C where C: Provider<C>`, which routes
  to such a provider trait.
- **An abstract-type component** is a consumer trait whose only associated item is a type, and whose
  provider trait has an impl for `UseType<T>`.

## Blanket traits

**A `#[cgp_fn]` or `#[blanket_trait]` trait is recognized by a blanket impl that depends on CGP.** A
blanket impl over a bare context is the only structural mark such a trait carries, and it is far too
broad alone: `ToString`, `Into`, and a CGP crate's own `impl<T: Clone> Describe for T` all have one.
So `is_blanket_trait` accepts a trait, local or foreign, only when its blanket's bounds name one of
these, followed a few links:

- a trait from CGP's crates,
- a CGP consumer trait,
- another blanket trait that does the same.

That admits a trait a library publishes, where such traits normally are defined
(`tests/ui/hidden/unsatisfied-dependency/upstream_blanket_trait_use_site.rs`). A plain one keeps
rustc's diagnostic (`tests/ui/pass-through/local_blanket_trait_reached.rs`). The walk then treats a
blanket trait as it treats a consumer trait.

A blanket trait that CGP's own crates define, such as `CanUpcast`, is excluded.
[The data-call anchor](call-site.md#calls-to-extensible-data-operations) reaches it under
`[CGP-E050]` (`tests/ui/data/extensible-data/upcast_missing_variant.rs`).

## Builder steps

**A trait that `#[builder]` or `#[cgp_builder]` generates carries one of `cgp-field`'s marker
supertraits:** `IsFieldBuilderStep<Tag>`, `IsRecordBuilderStep<Record>`, or
`IsCompositeBuilderStep`. `builder_step_marker` finds the marker by `DefId` among the supertraits,
whatever its position. A program's own trait with a `BuildField` bound lacks a marker, so it is no
builder step (`tests/ui/data/extensible-data/hand_written_build_field_trait_field_set.rs`).

## Dispatch walks

**The hidden trait that walks an enum's variants is recognized by its name and two impls.**
`#[derive_dispatch]` and `#[cgp_auto_dispatch]` name it `__CgpDispatchWalk__{Trait}__{method}`, and
implement it for `cgp-field`'s `Either` and for its `Void`. The name is a contract with `cgp`'s
[dispatch module](../../../cgp/implementation/asts/dispatch.md#the-names). The impls anchor it to
CGP, so a trait that only takes the name is not a walk. A `#[cgp_auto_dispatch]` trait is in turn
one with a blanket impl that bounds such a walk.

## Namespaces

**A namespace's lookup trait is recognized by its one associated type and evidence of CGP.** A
program's namespace is a trait of its own, whose only associated item is a type named `Delegate`.
Any trait can have that shape, so one of these must also hold:

- the trait is defined by CGP's crates,
- `cgp_namespace!` wrote it, which the macro's own definition tells, also under a renaming import
  and for a trait of another crate,
- an impl of it is keyed by a component marker or a path,
- it inherits from a namespace with the same evidence.

The last two are for a namespace that a program writes by hand. One with entries for ordinary types
alone passes for an ordinary trait
(`tests/ui/wiring/unconstrained-generic/for_loop_hand_written_table.rs`).

## Contexts

**The resolver takes a local struct or enum as a context, and a foreign type that carries wiring of
its own.** The wiring is a `DelegateComponent` impl on the type, which keeps a foreign type such as
`Vec` from counting. [The labels](../causes/README.md#labels) call a type a context only when it
carries wiring, whether it is local or not. A struct that is the `Self` of a provider-trait impl in
the crate is a provider, and the [use-site anchors](anchors.md#the-use-site-anchors) never take it
for the context.

## The entries of a table

**One reader lists the entries of a wiring table,** for the resolver and for the decisions on the
classes of mistakes. An entry is an impl of `DelegateComponent`, and the reader gives its impl, its
table, and its key. It has two forms, which `CanListWiringEntries` in `cargo-cgp-facts` describes:

- **`wiring_entries`** lists the entries of one table, those of other crates included. A parameter
  of an entry stands for any type, so an entry of `<T> Store<T>` is listed for `Store<u8>`, and one
  of `Store<u16>` is not. The comparison never leaves out an entry of the table, and lists a few
  more, such as one of `<T> Pair<T, T>` for `Pair<u8, u16>`.
  [The fixes](../causes/README.md#the-fix-helps) read this list as it is. The [use-site
  anchor](anchors.md#the-use-site-anchors) re-checks only the entries whose whole table is
  its context (`tests/ui/hidden/unsatisfied-dependency/use_site_beside_another_context.rs`).
- **`local_wiring_entries`** lists every entry that the crate wrote, for the forwarding-entry anchor
  and for [the wiring conflicts](../reshapes/wiring-conflicts.md), which start from a caret.

Entries come in the compiler's order, in which this crate's entries on one table are in written
order, after those of other crates. The reader leaves out an entry's `Delegate`. Reading it has the
compiler lower the type, so a function that needs it reads it from the impl.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- `tests/ui/pass-through/`: the lookalikes that keep rustc's report.
- `tests/ui/hidden/unsatisfied-dependency/` and `tests/ui/data/extensible-data/`: the blanket traits
  and builder steps that a call or a bound names.
- [`crates/rustc/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc):
  what each recognizer accepts and declines, in the `tests/` directory of its crate, over programs
  that the compiler built. The crates are those that Source lists.

## Source

- [`cargo-cgp-rustc-handle`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-handle):
  `name_anchor.rs`, which matches an item by its name and its crate.
- [`crates/rustc/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc):
  the recognizers, with a crate for each kind of item: `cargo-cgp-rustc-components`,
  `cargo-cgp-rustc-blanket-traits`, `cargo-cgp-rustc-builder-steps`,
  `cargo-cgp-rustc-dispatch-walks`, `cargo-cgp-rustc-namespaces`, and `cargo-cgp-rustc-wired-types`
  for the contexts.
- [`cargo-cgp-rustc-wiring-entries`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-wiring-entries):
  the reader of a table's entries, and what each maps its key to.
- [`cargo-cgp-rustc-method-traits`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-method-traits):
  the consumer and the blanket traits that declare a method.
- [`cargo-cgp-item-names`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-item-names):
  the crate and trait names that they match.
