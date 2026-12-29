# Typed root-cause resolution

The resolver turns a CGP wiring failure into a compact error that leads with the root cause, by
asking the compiler what failed rather than parsing rustc's text. rustc reports a wiring mistake
against generated types the programmer never wrote. The fact that matters, such as a missing field
or an unwired component, sits under `IsProviderFor` and `CanUseComponent` scaffolding, or is
dropped. The resolver recovers the failing obligation and walks the wiring down to each root cause
through the trait solver. It then replaces the diagnostic with one coded headline over a
`cargo tree`-style dependency chain.

The walk follows the **real consumer and provider obligations**, never the scaffolding, and a change
must keep it that way. `IsProviderFor` exists only so that plain rustc can report a wiring failure
(see [check traits](../../../cgp/concepts/check-traits.md)): it carries a copy of a provider's
`where` bounds, so the compiler names the missing one. The walk re-solves the real provider impl,
whose `where` clause holds the same bounds. The aim is to make `IsProviderFor` removable. These
parts of the resolver still read the scaffolding:

- **The two check anchors** read a check impl's assertion, `CanUseComponent` or `IsProviderFor`, to
  learn which component, and which provider, the entry names.
- **The [`[CGP-E128]` leaf](../causes/providers.md#wiring-without-isproviderfor)** reports a context
  that lacks its own `IsProviderFor`.
- **The [text rewrite](../reshapes/text-rewrite.md#component-markers)** of a declined diagnostic
  reads both names in rustc's rendered output.

The readers behind [the classes of mistakes](../reshapes/README.md) look for `IsProviderFor` as
well, since a wiring entry and a provider's macro each generate an impl of it.

The wording and the tree are built from the rustc-free
[`Resolved`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/model/cargo-cgp-leaf/src/resolved.rs)
model, so they are tested without a compiler. [Architecture](../architecture.md) places that line.

## A worked example

One failure end to end shows what the resolver produces. This program is distilled from the
`tests/ui/checks/check-trait-failure/fields/base_area_1.rs` fixture, itself the failure of the
[area-calculation example](../../../examples/area-calculation.md):

```rust
#[cgp_component(AreaCalculator)]
pub trait CanCalculateArea {
    fn area(&self) -> f64;
}

#[cgp_auto_getter]
pub trait HasRectangleFields {
    fn width(&self) -> f64;
    fn height(&self) -> f64;
}

#[cgp_impl(new RectangleArea)]
impl AreaCalculator
where
    Self: HasRectangleFields,
{
    fn area(&self) -> f64 {
        self.width() * self.height()
    }
}

#[derive(HasField)]
pub struct Rectangle {
    pub width: f64,
    // the `height` field is missing
}

delegate_components! {
    Rectangle {
        AreaCalculatorComponent: RectangleArea,
    }
}

check_components! {
    Rectangle {
        AreaCalculatorComponent,
    }
}
```

The **root cause is the absent `height` field**. Plain rustc reports an unmet
`HasField<Symbol<6, Chars<'h', …>>>` routed through `IsProviderFor` and `CanUseComponent`. The
fixture's snapshot replaces that with:

```text
error[E0277]: [CGP-E001] missing field `height` on `Rectangle`
  --> src/main.rs:64:9
   |
64 |         AreaCalculatorComponent,
   |         ^^^^^^^^^^^^^^^^^^^^^^^
   |
   = note: root cause: [CGP-E110] missing field `height` on `Rectangle`
           this is required through the dependency chain:
             [CGP-E101] consumer trait impl `CanCalculateArea` for context `Rectangle`
             └─ [CGP-E102] provider trait impl `AreaCalculator` with context `Rectangle` for provider `RectangleArea`
               └─ [CGP-E104] trait impl `HasRectangleFields` for `Rectangle`
                 └─ [CGP-E110] missing field `height` on `Rectangle`
   = help: add the field `height: f64` to `Rectangle`
```

The headline states the mistake, and `[CGP-E001]` classes it as a context that cannot implement a
consumer trait. The tree is the obligation chain the walk descended, and it holds no `IsProviderFor`
node because the walk never went through one. The `help` names the field with the type the getter
requires. [error-code.md](../../error-code.md) catalogs the codes.

## When the resolver engages

A diagnostic is a candidate when it reports an **unmet obligation**: `E0271`, `E0277`, or a
method-bounds `E0599` ("the method `…` exists … but its trait bounds were not satisfied"). The gate
goes by code rather than by whether the text names a CGP construct, because a failure that names
none can still come from a component. A hand-written `Send`-recovery wrapper, for example, fails
with an `E0271` on an opaque future. A candidate whose chain reaches no CGP cause **declines** to
the text fallback.

The gate excludes these shapes, and each exclusion prevents a false or fatal result:

- **A resolution-class `E0599`** (`no variant named …`, `no associated item …`) is emitted in the
  middle of type lowering. Running the solver there re-enters the diagnostic context and aborts the
  compiler, the
  [re-entrant-emission hazard](../panic-hazards.md#re-entering-the-diagnostic-context-lock-was-already-held).
- **A coherence conflict (`E0119`)** can name `HasField`, but two overlapping impls leave no bound
  unmet. A walk would therefore invent a missing-impl cause
  (`tests/ui/wiring/conflicting-wiring/deref_has_field_conflict.rs`).
- **An `E0275` overflow** is explained only by the reason a walk was cut: a cycle, or a lookup that
  grows. [The text path](../reshapes/text-rewrite.md#wiring-overflows) words it from the overflow
  walk. The walk stops at a bound whose own evaluation overflowed, which no root cause states truly.
- **A `?`-operator error** is about `Try` on the call's result, not about the call's bounds.

Two more shapes reach [the data-call anchor](call-site.md#calls-to-extensible-data-operations): the
probe's "no method named `…`" `E0599`, and an `E0308` on a call's argument. A call to an
extensible-data operation can fail with either before its bounds are checked, as when a builder
finalized too early has no `finalize_build`. An `E0308` is otherwise a plain type error, so it is
taken only when the walk finds a field or variant that is missing or in a state the operation
rejects. The "no method named" shape also reaches
[the dispatch-call anchor](call-site.md#methods-that-the-compiler-does-not-find), for a method of a
`#[cgp_auto_dispatch]` trait or of a trait that is in scope at the call.

## When it runs

The emitter runs the resolver on the diagnostics of rustc's analysis once the analysis ends, as
[The end of the analysis](../emitter/deferral.md) explains. Type checking has finished by then and
no diagnostic lock is held. The resolver runs the trait solver again there, with a fresh `InferCtxt`
for each query. Every fixture that the resolver reshapes exercises that use of the solver.

A diagnostic outside the analysis is still transformed under rustc's lock. The resolver therefore
keeps the rules in [the panic hazards](../panic-hazards.md) for every
diagnostic: it never forces a query that emits (`tcx.typeck` included), it instantiates a binder
before relating it, and it keeps each `InferCtxt`'s variables to itself.

## How the root cause is recovered

The stages run in order, and each has a document:

1. **[Anchoring the starting obligation](anchors.md)** recovers what the compiler failed to prove,
   from the diagnostic's spans or from [the failing call](call-site.md).
2. **[Walking to the root cause](walk.md)** descends the obligation's dependency graph to every
   terminal unmet bound.
3. **[Root causes](../causes/README.md)** decides what each terminal bound means and how each hop
   reads.
4. **[The transformed diagnostic](output.md)** words the headline and the note, and applies the plan
   to rustc's `DiagInner`. A rewritten main message carries its `[CGP-Exxx]` code inline, and
   everything else stays in rustc's own form, as the [error-code scheme](../../error-code.md)
   settles.

The stages fill rustc-free types with owned `String`s, so the wording needs no compiler. The
obligation and its causes come from typed lookups. Message text plays a smaller part: it tells the
`E0599` forms and the `?` cascade apart, the provider-check anchor reads which component it names,
and the headline decision reads the bound that rustc stated.

Two facts hold across every stage:

- **The walk's obligation is always a real one:** a consumer obligation
  `Ctx: ConsumerTrait<Params…>`, or a provider obligation `Provider: ProviderTrait<Ctx, Params…>`
  for a `#[check_providers]` entry or a provider's own method called directly.
- **CGP's traits are recognized by their shape or by their crate,** never by a name alone, as
  [Recognizing CGP's items](recognizers.md) describes.

## Boundaries

The resolver reports only what it can trust and declines the rest, so a change should not widen it
by guessing. It declines the consumer-trait walk in these cases:

- **A check that carries a generic parameter.** The walk solves under an empty parameter
  environment, where the solver does not prove a wiring lookup that names the check's own `T`. A
  walk would therefore blame wiring that exists. So any seed holding a type parameter declines, from
  a check (`tests/ui/checks/check-trait-failure/generic/generic_check_context.rs`), a generic
  wrapper impl (`tests/ui/checks/check-trait-failure/generic/generic_wrapper_impl.rs`), or an
  overflow (`tests/ui/wiring/wiring-cycle/generic_check_cycle.rs`). The check and the wrapper impl
  still lead with `[CGP-E002]`, because the failing bound names the provider's trait. The overflow
  keeps rustc's `E0275`. Checking or calling one instantiation resolves as usual
  (`tests/ui/checks/check-trait-failure/generic/generic_context_call.rs`).
- **A call whose receiver only typeck could type,** such as a field access. The call-site anchor
  reads types through [the expression typer](expression-typer.md), because the emitter cannot force
  `tcx.typeck`. A plain consumer still resolves, since rustc's note lands on the context's
  definition and the use-site anchor reads it
  (`tests/ui/hidden/unsatisfied-dependency/field_access_receiver_call.rs`), and so does the trait of
  a `#[cgp_fn]` (`tests/ui/hidden/unsatisfied-dependency/cgp_fn_called_on_field_access.rs`). A
  generic consumer does not, since its parameter is in the call
  (`tests/ui/hidden/unsatisfied-dependency/generic_consumer_field_access_receiver.rs`).
- **A parameter only an untyped argument carries,** such as a variable bound to a field access, or
  an unsuffixed literal. The by-component anchor skips a generic component's bare marker, and the
  by-consumer anchor needs a consumer whose only generic is `Self`. The call-site seed's unknown
  makes every root cause depend on it. The emitter strips the method-probe advice, so the unmet
  bound leads (`tests/ui/checks/check-trait-failure/use-site/generic_consumer_unwritten_arg.rs`).
- **A method's own `where` bound.** The bound-call anchor reads a path call's function, not a
  method's bound. An unmet bound still leads with `[CGP-E002]` from the provider's trait
  (`tests/ui/hidden/unsatisfied-dependency/method_own_bound_call.rs`), while an `E0271` on its
  associated type keeps rustc's report
  (`tests/ui/hidden/unsatisfied-dependency/method_own_bound_output_mismatch.rs`).
- **A written type beyond the call-site anchor's small hand lowering,** and a generic component's
  trait definition, which no anchor reads.
- **A provider struct's own impl.** The anchors skip its supertrait. That supertrait is only
  `IsProviderFor`, and routing through it would print `__Context__` in the tree. A failing bound of
  the impl's own `where` clause is still read, walked as the consumer obligation it names, so it
  de-duplicates into that context's own check
  (`tests/ui/checks/check-trait-failure/resolution/cross_context_node_key.rs`).

An unmet requirement alone is no cause, since a context can lack a trait that the failing code does
not need. So [something at the failure has to name it](anchors.md), such as the called method, whose
trait is [chosen among all that have one](call-site.md#the-receiver-and-the-candidate-traits). The
wrapper-chain descent follows real `where` clauses, reports only a CGP consumer on a context, and
stops at a depth bound.

The walk also drops what it cannot state truly: a wiring lookup that leads to no cause, a leaf that
depends on a call-site unknown, and an associated-type mismatch on anything but a trait's
projection. An opaque, inherent, or const alias has no `Trait::Assoc` to name. Where a projection
does not reduce to a concrete type, the leaf renders that side as `_`.

The cost grows with the square of the chain depth past about 120 chained hops, a known limit that
[Dependency-graph rendering](../dependency-graph-rendering.md#known-limits) explains.

## Further reading

- [The emitter](../emitter/README.md), which this resolver runs in.
- [The model crates](../architecture.md#the-model-crates), which hold the `Resolved` model and the
  message of a failure, and [the domain crates](../architecture.md#the-domain-crates), which word
  each cause.
- [Check traits](../../../cgp/concepts/check-traits.md): why `IsProviderFor` and `CanUseComponent`
  exist.
- [rustc diagnostic internals](../rustc-diagnostic-internals.md): where rustc drops what the
  resolver must recover.
- [Panic hazards](../panic-hazards.md): what the resolver must not do inside the emitter.
- [Architecture](../architecture.md#the-flow-of-a-diagnostic): where this transformation sits.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). The error classes
under [`cgp/errors/`](../../../cgp/errors/README.md) list each fixture with what it shows. These
directories pin the resolver:

- `tests/ui/checks/check-trait-failure/`:
  [the class](../../../cgp/errors/checks/check-trait-failure.md) that the resolver reshapes most,
  with a directory for each kind of cause and mechanism.
- `tests/ui/checks/higher-order-provider-layer/`: the provider-check anchor, whose tree starts at
  the failing layer.
- `tests/ui/hidden/unsatisfied-dependency/`: the use-site, call-site, provider-call, and bound-call
  anchors, and `tests/ui/hidden/unsatisfied-dependency/enum_hasfields_lock.rs`, the resolution-class
  `E0599` that the gate must decline.
- `tests/ui/data/extensible-data/`: the data-call anchor and the partial-value leaves.
- `tests/ui/lowering/wrong-component-half/`: the descent into a provider whose header names the
  consumer trait.
- `tests/ui/pass-through/`: lookalikes left as rustc wrote them.
- [`cargo-cgp-wording-wiring/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-wording-wiring/tests),
  [`cargo-cgp-diagnosis-plan/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-diagnosis-plan/tests),
  and
  [`cargo-cgp-leaf/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-leaf/tests):
  the message of a failure over hand-built `Resolved` values, and the decisions on the model, with
  no compiler.

The tests of
[`cargo-cgp-rustc-resolver`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter/cargo-cgp-rustc-resolver/tests)
hold which diagnostics are candidates, over a context that answers in the anchors' place. The tests
of each part's crate are listed in the document on that part: [the walk](walk.md#tests),
[the anchors](anchors.md#tests), and [the call-site anchor](call-site.md#tests).

## Source

These are the parts of the resolver, from the choice of an anchor down:

- [`cargo-cgp-rustc-context/src/anchor_list.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-context/src/anchor_list.rs):
  the ordered anchor list, which `RustcCx` wires.
- [`cargo-cgp-rustc-anchors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-anchors):
  what an anchor is, and how a list of anchors is tried.
- [`cargo-cgp-rustc-check-anchors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-check-anchors),
  [`cargo-cgp-rustc-impl-anchors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-impl-anchors),
  and
  [`cargo-cgp-rustc-use-site-anchors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-use-site-anchors):
  the eight span-matching anchors.
- [`cargo-cgp-rustc-call-anchors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-call-anchors):
  the five anchors that re-read a call from HIR.
- [`cargo-cgp-rustc-seeds`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-seeds),
  [`cargo-cgp-rustc-method-calls`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-method-calls),
  and
  [`cargo-cgp-rustc-call-seeds`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-call-seeds):
  the building of a seed, from a check's parameters or from a call.
- [`cargo-cgp-rustc-walk`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-walk):
  where the walk starts, and what it alone asks of the compiler.
- [`cargo-cgp-walk`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-walk):
  the recursion, its guards, what it descends into, and the memo of its results, without the
  compiler.
- [`cargo-cgp-rustc-context/src/leaf.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-context/src/leaf.rs):
  the order of the cases that turn a terminal bound into a `Leaf`. The files beside it wire what the
  cases and the walk ask.
- [The reader crates](../architecture.md#the-reader-crates):
  the structural recognition of CGP's traits, the one impl match and the solver queries that the
  walk and the classifiers ask, the readers of a program's impls and bodies, the types of
  expressions, a partial value read back into its target, what the decision on each kind of cause
  asks, and each hop as a rustc-free `DepNode`. They decide no resolution.
- [`cargo-cgp-rustc-context/src/cache.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-context/src/cache.rs):
  the types of the walk's memo
  ([Cached dependency resolution](../cached-dependency-resolution.md)).
- [`cargo-cgp-rustc-overflow`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-overflow):
  the overflow walk the `E0275` wording reads.
- [`cargo-cgp-rustc-resolver/src/resolve.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-rustc-resolver/src/resolve.rs):
  the candidate gate, and the plan applied to the diagnostic.
- [`cargo-cgp-leaf`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-leaf) and
  [`cargo-cgp-diagnosis-plan`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-diagnosis-plan):
  the rustc-free model of a failure, and its message ([The transformed diagnostic](output.md)).
- [`crates/domain/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain):
  the causes that a leaf holds, with their wording ([Root causes](../causes/README.md)).
- [`cargo-cgp-cause`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-cause) and
  [`cargo-cgp-graph`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-graph):
  the causes with their chains, and the graph
  ([Dependency-graph rendering](../dependency-graph-rendering.md)).
- [`cargo-cgp-tree`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-tree):
  the `cargo tree`-style renderer.
- [`cargo-cgp-item-names`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-item-names):
  the crate and trait names the recognition anchors to.
