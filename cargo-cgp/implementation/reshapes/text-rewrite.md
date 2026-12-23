# The text rewrite

A wiring diagnostic that no stage and no resolution took is reworded from its text, with the name
map of the crate's components.

## Naming the traits behind a component marker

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
provider and marker. A consumer's blanket reads `impl<C> Consumer for C where C: Provider<C>`, and
requiring the bound's self type to be the impl's tells it from the provider blanket, which bounds a
projected `Delegate`. The resolver does not use this map, since it reads names off the `DefId`s it
walks.

These points are easy to break:

- **Entries are keyed by the marker's full path,** because rustc prints a marker bare when its name
  is unique and qualified when two share it. When the keys a printed name matches stand for
  different traits, the lookup declines, so a note never names the other component's trait
  ([`same_name_marker_rename`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/same_name_marker_rename.rs)).
- **The map is lazy and consulted last, after the message parses as a wiring form,** so the walk
  over every trait never runs for a diagnostic that mentions no wiring, and the emitter needs no "is
  this CGP?" pre-check. Its initializer is a plain `fn` pointer reaching the `TyCtxt` through
  thread-local scope, so `ComponentNameMap` itself holds no compiler type. It stays valid for the
  compilation, since the traits and impls it reads are fixed by then.
- **A header reattaches a generic component's parameters while a note elides them.** The map records
  each component's parameter count, because a one-parameter component whose parameter is a tuple
  arrives in the shape of two parameters (`CanFormatPair<(u32, u64)>`).
- **The subject is named as the obligation gives it.** It is usually a provider, but a context that
  stands in as its own provider reads `` the provider `Rectangle` … for the context `Rectangle` ``.
- **A generated parameter in the context's place is not called a context:** the provider note leaves
  `__Context__` out, and the consumer note names it plainly.

**A declined consumer-method `E0599` loses rustc's method-probe advice first.** Meeting CGP's
`self`-less provider methods, the probe frames the failure as a call-syntax mistake, with a "use
associated function syntax" suggestion that is actively wrong, while the unmet bound sits in a later
note. `strip_method_probe_advice` drops that suggestion only, so rustc's others stay
([`generic_consumer_unwritten_arg`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/use-site/generic_consumer_unwritten_arg.rs),
[`undeclared_trait_on_non_context_parameter`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_trait_on_non_context_parameter.rs)).

### Wiring overflows

**An `E0275` is worded by why the lookup never resolves, which its text does not say.** The emitter
walks the consumer obligation at the caret first, a check entry's or a consumer-method call's, and
the walk reports how it was cut:

- **A cycle** (`[CGP-E020]`, "the lookup leads back to itself"): an obligation met again among its
  ancestors
  ([`use_context_cycle`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/use_context_cycle.rs),
  [`use_context_cycle_call`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/use_context_cycle_call.rs)).
- **A lookup that grows** (`[CGP-E021]`): the depth cap reached with no repeat, worded with the
  first larger requirement
  ([`divergent_wiring`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/divergent_wiring.rs),
  [`divergent_self_wiring`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/divergent_self_wiring.rs)).

The emitter then drops the note on the generated `__Check…` trait and rustc's advice to raise the
recursion limit, which no limit satisfies. Its `help` names the provider that closes or grows the
loop, but only when a wiring entry chose that provider, so a provider held inside a higher-order
provider is not named
([`dispatcher_cycle`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/dispatcher_cycle.rs)).

**An overflow the walk does not cut keeps rustc's wording,** as does one on a check that carries a
generic parameter, whose wiring the walk cannot read
([`generic_check_cycle`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/generic_check_cycle.rs)).
The resolver never takes an `E0275`, because a walk that stops at a bound means that bound's own
evaluation overflowed, which no root cause states truly
([`cross_context_cycle_reuse_distinct`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/cross_context_cycle_reuse_distinct.rs)).
An overflow can also follow from an unresolved name, whose `{type error}` makes a lookup overflow
with no cycle. When the name is a wiring entry's, the emitter drops the overflow as
[that entry's consequence](wiring-names.md).

## Tests
- [`tests/error_processing/rewrite/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/tests/error_processing/rewrite):
  the text rewrite over a hand-built name map, including that the lazy map is not forced when no
  message matches.
- [`tests/ui/checks/check-trait-failure/generic/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/checks/check-trait-failure/generic):
  the rewrite's parameters end to end.
- [`tests/ui/wiring/wiring-cycle/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/wiring/wiring-cycle):
  the overflows, end to end.

## Source
- [`component_map.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/component_map.rs)
  and
  [`cargo-cgp-error-processing/src/rewrite/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/src/rewrite):
  the name map and the string rewrite.
