# Recognizing CGP's items

The [reader crates](../crates.md#the-reader-crates) tell CGP's items from lookalikes, for the
resolver and the readers for each class of mistake. A name alone never decides. The fixtures cited
here are under [`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui).

There are three ways to recognize an item:

- **By its name and its crate,** for an item that CGP's own crates define. `DelegateComponent`,
  `HasField`, and the others are found this way, so a same-named trait elsewhere does not count.
- **By its shape,** for an item that a macro generates in a program, which has no such crate. An
  item that the program writes by hand in the same shape counts too. Most sections below give a
  shape.
- **By the macro that wrote it,** for [an impl whose author matters](#what-a-macro-wrote).

**A new class of mistake takes the macro when its rule is about what the macro wrote,** such as an
attribute that only the macro reads. It takes the shape when an item written by hand works alike.

## What a macro wrote

**The compiler keeps the macro behind each piece of an expansion,** and `is_from_macro_of_cgp`, in
[`cargo-cgp-rustc-macro-impls`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-macro-impls),
reads it from a span. It compares the macro's own definition. So it holds under a renaming import,
and a program's own macro of the same name does not count. It works only once the names of the
program are resolved.

**Which span to ask depends on what the macro keeps of the program's tokens.** `#[cgp_fn]`,
`#[cgp_module]`, and `#[cgp_builder]` write the whole impl, so the item's span tells.
`#[cgp_impl]` keeps the program's impl and writes the path of its trait. `#[cgp_auto_dispatch]`
puts its blanket impl on the name of the program's trait, so the type of the impl tells.

**The reserved parameter `__Context__` is another sign,** which `context_param_span` finds by its
name. The macros add it to an impl for the context. An impl of `#[cgp_impl]` that names its own
context has none, so its absence says nothing.

## A component's traits

**A component's traits are recognized by the blanket impls that `#[cgp_component]` generates,**
without `IsProviderFor`:

- **A provider trait** has the delegation blanket
  `impl<Ctx, P> ProviderTrait<Ctx> for P where P: DelegateComponent<Marker>, …`, which also gives
  the component's marker.
- **A consumer trait** has the blanket `impl<C> Consumer for C where C: Provider<C>`, which routes
  to such a provider trait.
- **An abstract-type component** is a consumer trait whose only associated item is a type, and
  whose provider trait has an impl for `UseType<T>`.

**The modules that `#[cgp_type]` writes for a key are recognized by three facts.** The key stands
in a private module, as `__has_scalar_type`, and the facts are these:

- **The marker:** the key has `IsTypeComponent` of `cgp`.
- **The alias:** a module beside the key holds an alias of it. The alias is the key's short name,
  which a `type` statement writes.
- **The exports:** the module around the private one re-exports the key and the module of the
  alias, each under its own name.

The names of the modules do not matter, since a provider trait can have any name. A key of `cgp`
0.8.0 has no such modules, and neither has that of `HasType` or one that the body of a function
declares.

**A search for short names by their name goes by the module's name as well,** so that the compiler
reads only the few aliases that could be meant. It compares the letters alone:
`error_detail_type_provider` is the module of `ErrorDetail`, whatever words the macro divides the
name into. A short name of a provider trait with a name of its own, such as
`provide_scalar::Scalar`, is therefore not found.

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
`Vec` from counting. [The labels](../dependency-graph-rendering.md#labels) call a type a context
only when it carries wiring, whether it is local or not. A struct that is the `Self` of a
provider-trait impl in the crate is a provider, and the [use-site
anchors](anchors.md#the-use-site-anchors) never take it for the context.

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
