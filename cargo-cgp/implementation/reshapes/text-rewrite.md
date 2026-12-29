# The text rewrite

A wiring diagnostic that no stage and no resolution took is reworded from its text, with the name
map of the crate's components. A wiring overflow is worded elsewhere, from [the walk that explains
it](../typed-resolution/endless-lookups.md#an-overflow-at-a-caret). The fixtures cited here are
under [`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui).

## Component markers

The text rewrite serves a diagnostic the resolver declined. It renames the compiler's marker-based
notes to the traits a reader thinks in, because a component marker names neither trait:

```text
required for `RectangleArea` to implement `IsProviderFor<AreaCalculatorComponent, Rectangle>`
required for the provider `RectangleArea` to implement the provider trait `AreaCalculator` for the context `Rectangle`
```

An unsatisfied `IsProviderFor` main message also gains `[CGP-E002]`, and a check's `CanUseComponent`
header stays the resolver's to word. The full dispatch applies only to a main message and the note
rename to its children, since a code belongs on a main message alone. A message whose marker is
absent from the map passes through.

**The name map inverts two links `#[cgp_component]` generates.** A provider trait carries
`IsProviderFor<Marker, …>` as a supertrait, matched by `DefId` to `cgp_component`, which yields each
provider and marker. A consumer's blanket reads `impl<C> Consumer for C where C: Provider<C>`. Its
bound's self type must be the impl's own, which tells it from the provider blanket, where a
projected `Delegate` is bounded. The resolver does not use this map, since it reads names off the
`DefId`s it walks.

These points are easy to break:

- **Entries are keyed by the marker's full path,** because rustc prints a marker bare when its
  name is unique and qualified when two share it. When the keys a printed name matches stand for
  different traits, the lookup declines, so a note never names the other component's trait. rustc
  also prints a marker bare that shares its name with one of CGP's own, such as `RunnerComponent`,
  and [the message then stays](../../issues/usability.md#cycles-and-long-lookups).
- **A trait is named with its module where another item has its name,** as [the resolver names
  it](../typed-resolution/output.md#the-names-in-a-message)
  (`tests/ui/checks/check-trait-failure/generic/same_named_component_generic_provider_check.rs`).
  Two components whose traits share their names therefore stand for different traits.
- **One marker keeps one provider trait.** A program's own trait may have `IsProviderFor<Marker, …>`
  as a supertrait beside the component's provider trait. The map then takes the one with the
  delegation blanket impl, which `#[cgp_component]` generates
  (`tests/ui/checks/check-trait-failure/providers/own_trait_over_component_marker.rs`). Where no
  trait of the marker has one, as for a provider trait written by hand, the hash of each trait's
  path decides, so the choice is the same on every run.
- **The map is lazy and consulted last, after the message parses as a wiring form.** The walk over
  every trait therefore never runs for a diagnostic without a mention of wiring, and the emitter
  does not need an "is this CGP?" pre-check. Its initializer is a plain `fn` pointer reaching the
  `TyCtxt` through thread-local scope, so `ComponentNameMap` itself holds no compiler type. It stays
  valid for the compilation, since the traits and impls it reads are fixed by then.
- **Only the rewrites that look a name up take the map.** They read it as an implicit argument from
  the context's field `names`, which the emitter's memory holds. A function that only calls them
  does not take it.
- **A header reattaches a generic component's parameters while a note elides them.** The map records
  each component's parameter count, because a one-parameter component whose parameter is a tuple
  arrives in the shape of two parameters (`CanFormatPair<(u32, u64)>`).
- **The subject is named as the obligation gives it.** It is usually a provider, but a context that
  stands in as its own provider reads `` the provider `Rectangle` … for the context `Rectangle` ``.
- **A generated parameter in the context's place is not called a context:** the provider note leaves
  `__Context__` out, and the consumer note names it plainly.

**A declined consumer-method `E0599` loses rustc's method-probe advice first.** The probe meets
CGP's `self`-less provider methods and presents the failure as a call-syntax mistake. Its "use
associated function syntax" suggestion is wrong, and the unmet bound sits in a later note.
`strip_method_probe_advice` drops the probe's notes and that suggestion, and rustc's other
suggestions stay (`tests/ui/checks/check-trait-failure/use-site/generic_consumer_unwritten_arg.rs`,
`tests/ui/lowering/undeclared-dependency/undeclared_trait_on_non_context_parameter.rs`).
