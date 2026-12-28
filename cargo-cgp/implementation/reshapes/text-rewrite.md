# The text rewrite

A wiring diagnostic that no stage and no resolution took is reworded from its text, with the name
map of the crate's components. A wiring overflow is reworded from the walk that explains it.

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

- **Entries are keyed by the marker's full path,** because rustc prints a marker bare when its name
  is unique and qualified when two share it. When the keys a printed name matches stand for
  different traits, the lookup declines, so a note never names the other component's trait.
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

### Wiring overflows

**An `E0275` is worded by why the lookup never resolves, which its text does not say.** The emitter
walks the consumer obligation at the caret first, a check entry's or a consumer-method call's. Of
the traits that have the called method, it takes the one that the overflow's requirement names, also
when rustc writes that trait with its module
(`tests/ui/wiring/wiring-cycle/use_context_cycle_call_module_trait.rs`). The headline keeps that
module, and the `help` names each trait of the loop with its own
(`tests/ui/wiring/wiring-cycle/same_named_component_cycle.rs`). The walk reports how it was cut:

- **A cycle** (`[CGP-E020]`, "the lookup leads back to itself"): an obligation met again among its
  ancestors (`tests/ui/wiring/wiring-cycle/use_context_cycle.rs`,
  `tests/ui/wiring/wiring-cycle/use_context_cycle_call.rs`).
- **A lookup that grows** (`[CGP-E021]`): ever larger requirements without a repeat, worded with the
  first larger one (`tests/ui/wiring/wiring-cycle/divergent_wiring.rs`,
  `tests/ui/wiring/wiring-cycle/divergent_self_wiring.rs`).

The emitter then drops the note on the generated `__Check…` trait and rustc's advice to raise the
recursion limit, which no limit satisfies. Its `help` names the provider that closes or grows the
loop, but only when a wiring entry chose that provider. A provider held inside a higher-order
provider is therefore not named (`tests/ui/wiring/wiring-cycle/dispatcher_cycle.rs`).

**A lookup that grows beside other causes gets a note without a code.** The error is then about the
other causes, and the note says ``the lookup also grows at every step (`<Larger>`, …)``, since the
reader would meet the growth only once they are fixed
(`tests/ui/wiring/wiring-cycle/growing_lookup_that_doubles_beside_missing_field.rs`).

**An overflow the walk does not cut keeps rustc's wording,** as does one on a check that carries a
generic parameter, whose wiring the walk cannot read
(`tests/ui/wiring/wiring-cycle/generic_check_cycle.rs`). The resolver never takes an `E0275`. A walk
that stops at a bound means that the bound's own evaluation overflowed, and a root cause cannot
state that truly (`tests/ui/wiring/wiring-cycle/cross_context_cycle_reuse_distinct.rs`). An overflow
can also follow from an unresolved name, whose `{type error}` makes a lookup overflow without a
cycle. When the name is a wiring entry's, the emitter drops the overflow as
[that entry's consequence](wiring-names.md).

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-rewrite/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-rewrite/tests):
  the text rewrite over a hand-built name map, including that the lazy map is not forced when no
  message matches, and that a marker name two components share is declined.
- [`cargo-cgp-wiring-overflow/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-wiring-overflow/tests):
  the wording of a cycle and of a lookup that grows, and rustc's advice on the recursion limit.
- [`cargo-cgp-signals/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-signals/tests):
  the trait that a requirement names.
- [`cargo-cgp-rustc-resolver/tests/rustc_resolver/rewrite_diagnostic.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-rustc-resolver/tests/rustc_resolver/rewrite_diagnostic.rs):
  the rewrite over a whole diagnostic, whose children never take a code.
- `tests/ui/checks/check-trait-failure/generic/`: the rewrite's parameters end to end.
- [`cargo-cgp-rustc-name-map/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter/cargo-cgp-rustc-name-map/tests):
  the path of a key, two components of one name, and what makes a trait a component's.
- [`cargo-cgp-rustc-resolver/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter/cargo-cgp-rustc-resolver/tests):
  `resolve.rs`: an overflow reworded with its reason, and left alone without one.
- [`cargo-cgp-rustc-overflow/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-overflow/tests):
  from which requirement the reason is looked for, at an entry of a check and at a call.
- `tests/ui/wiring/wiring-cycle/`: the overflows, end to end.

## Source

- [`cargo-cgp-rustc-name-map`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter/cargo-cgp-rustc-name-map)
  and
  [`cargo-cgp-rewrite`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-rewrite):
  the name map and the string rewrite.
- [`cargo-cgp-wiring-overflow`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-wiring-overflow):
  the wording of an overflow.
- [`cargo-cgp-rustc-overflow`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-overflow):
  the search for its reason, from the requirement at the caret.
