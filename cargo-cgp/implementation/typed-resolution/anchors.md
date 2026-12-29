# Typed resolution: anchoring the starting obligation

An anchor recovers from a failing diagnostic the **real trait obligation** that seeds the
[walk](walk.md): a consumer obligation `Ctx: ConsumerTrait<Params…>`, or the provider obligation a
`#[check_providers]` entry or a provider's own method call asserts. Thirteen anchors each read one
failure shape, in [a fixed order](#the-order-of-the-anchors). This document covers that order and
the eight anchors that match spans. The other five re-read the call and have
[their own document](call-site.md).

Three rules protect the anchors from a false result:

- **The requirement does not hold.** An anchor that chooses among candidates seeds only an
  obligation that the solver finds unmet.
- **Something at the failure names the requirement.** The first rule proves little by itself. Wiring
  is lazy, so a correct program can wire a component that fails and that nothing uses. Taken for the
  cause, it replaces the real error, and beside a failing check of that component the real error is
  dropped as a repeat. [The table](#the-order-of-the-anchors) has what each anchor asks for.
- **A place inside code comes from the primary spans.** An anchor that re-anchors a diagnostic onto
  code it sits inside reads these alone, because rustc points a secondary label or a note at any
  code the failure passed through.

## The order of the anchors

The anchors are tried in this order and the first success wins, so the order is behavior. The third
column says what at the failure names the requirement. A blank gate takes any candidate:

| Anchor | The failure it reads | What names the requirement | Gate |
| --- | --- | --- | --- |
| Check entry | A `check_components!` entry at the caret | the entry | |
| Provider check | A `#[check_providers]` entry at the caret | the entry | |
| Impl site | A hand-written `impl Trait for Context`, or a bound of an impl's own `where` clause | the impl's supertraits, or the bound | |
| Wrapper chain | An `impl … for Foreign` whose `where` clauses reach a consumer | the impl's supertraits | |
| [Call site](call-site.md) | The call's HIR: a consumer call whose receiver types, a `Code`-dispatched pipeline, or a `#[cgp_fn]` method | the called method | |
| Use site, by component | A consumer call the call-site anchor cannot type, or a bound on the context in the spans | the called method, or without one a span on one of the component's traits | |
| Use site, by consumer | A local non-generic consumer, reaching a namespace-joined context | a span on the trait, and at a call the called method too | |
| Dispatch call | A method that the probe did not find, of a `#[cgp_auto_dispatch]` trait or of a trait in scope | the called method | The "no method named" `E0599` only |
| Data call | A call to an extensible-data operation | the called operation | Also the data-call shapes |
| Provider call | A provider trait's method called through the provider's own path | the called function | |
| Bound call | A bound of a generic function or of a tuple struct that the context fails | the function's bounds | `E0277` and `E0271` only |
| By blanket trait | A blanket trait required as a bound elsewhere, or called on a receiver that the call-site anchor cannot type | a span on the trait, and for a call the called method too | `E0277` and `E0599` only |
| Forwarding entry | A `Key -> Table` entry whose forwarding bound fails | the entry | `E0277` only |

**The order is a type-level list, `Anchors`, which `GatedAnchors` tries on the compiler's context.**
Each anchor is a provider of `AnchorResolver` with a rule beside it. The rule gives the anchor's
gate. It also says whether the resolution plans as
[a use-site failure](output.md#emitting-the-transformed-diagnostic) whatever its rustc code, apart
from an `E0271`. The five anchors at a call plan so, and the forwarding entry, which fails as the
consumer that it wires. The list passes over an anchor whose gate is shut, and over one that
resolves nothing.

The check, impl, and wrapper anchors come first because each recovers a more exact obligation than
re-reading the call. The call-site anchor comes next, ahead of the two use-site anchors, because a
call names the obligation its expression needs, with the types of its arguments. [The use-site
anchors](#the-use-site-anchors) take the context from the spans instead. The by-blanket-trait anchor
comes after the anchors at a call, so that a method call leads with the trait the programmer
invoked.

## The check anchors

**A `check_components!` entry is matched by span, so its own text is never read.** The entry expands
to `impl __CheckRectangle<AreaCalculatorComponent, ()> for Rectangle {}`, and the macro re-spans the
impl's `Self` type onto the entry the user wrote. So the anchor picks the check impl whose `Self`
span equals the caret. It reads the impl's `CanUseComponent<Marker, Params>` assertion only to learn
which component the entry names, then maps the marker to its consumer trait and walks that
obligation.

**The `Params` slot is ungrouped by the consumer's own generics, never by the slot's shape.** The
slot holds parameters as all-types data: none as `()`, one bare, several as a tuple, and a lifetime
lifted into `Life<'a>`. So the parameter count decides whether a tuple is one tuple-typed parameter
or several to spread, and a lifetime takes its region back out of the lift. Trusting the shape would
hand the solver a malformed obligation, and a `Life<'a>` type where a region belongs aborts the
compiler. Any mismatch declines
(`tests/ui/checks/check-trait-failure/generic/lifetime_component.rs`,
`tests/ui/checks/check-trait-failure/generic/tuple_param_component.rs`).

**A `#[check_providers]` entry seeds the provider it lists, whatever the context wires.** Its check
impl has the provider as `Self` and `IsProviderFor<Component, Context, Params>` as the check trait's
supertrait. A component's own provider trait carries `IsProviderFor` too, so a check trait is told
apart by that supertrait's component being one of the trait's own parameters. The result is the
provider class `[CGP-E002]`, and its tree starts at the listed layer
(`tests/ui/checks/higher-order-provider-layer/check_providers_layer.rs`,
`tests/ui/checks/check-trait-failure/providers/check_providers_unwired_provider.rs`). One attribute
over several components generates impls whose errors share a caret. Their spans differ only in
syntax context, which the compiler reuses when it does not compile incrementally, so the caret alone
cannot tell them apart. The anchor therefore reads the diagnostic's own message for the
`IsProviderFor<Component, …>` bound it names, and takes that entry's impl. When the message names no
entry whose walk finds a cause, the first entry with one is taken
(`tests/ui/checks/check-trait-failure/providers/check_providers_two_components.rs`).
rustc writes a component's marker with its module when another type shares the marker's name, so the
match accepts any ending of the marker's path
(`tests/ui/checks/check-trait-failure/providers/check_providers_module_components.rs`).

## The impl anchors

**A failure inside a hand-written impl is recovered from the impl.** A wrapper trait that adds a
bound the component cannot express is the common case
(`tests/ui/hidden/unsatisfied-dependency/manual_supertrait_impl.rs`):

```rust
pub trait CanCalculateAreaChecked<Shape>: CanCalculateArea<Shape> {
    fn area_checked(&self, shape: PhantomData<Shape>) -> f64;
}

impl CanCalculateAreaChecked<Rectangle> for App {
    fn area_checked(&self, shape: PhantomData<Rectangle>) -> f64 {
        self.area(shape)
    }
}
```

The caret lands on this impl, never on `App`'s definition, so a use-site anchor cannot find the
context. The impl-site anchor takes the impl's `Self` as the context and walks each unmet supertrait
that is a CGP consumer or a [blanket trait](recognizers.md#blanket-traits), with its concrete
parameter intact. A plain supertrait such as `Send` is left alone. This also reshapes the idiom for
asserting that a `#[cgp_fn]` trait holds, `pub trait CheckFormatName: FormatName {}` with
`impl CheckFormatName for App {}`, where rustc says only that `App` does not implement the trait
(`tests/ui/checks/check-trait-failure/fields/cgp_fn_missing_field.rs`).

**The impl counts only when the caret is about it,** or an unrelated error would be replaced by the
CGP tree and then de-duplicated away. `is_about_impl` accepts a primary span outside every method
body. It also accepts one inside a body, on a call to a method that the impl's trait or a supertrait
declares. Such a call forwards to the supertrait, and fails because the supertrait does. An error
strictly inside that call's argument keeps its own diagnostic
(`tests/ui/hidden/unsatisfied-dependency/unrelated_error_in_wrapper_impl.rs`,
`tests/ui/hidden/unsatisfied-dependency/unrelated_error_in_forwarding_argument.rs`).

**A bound of the impl's own `where` clause reads as itself.** The compiler reports a concrete bound
that fails (`where Inner: CanCompute` on a provider) at the bound, and it can fail for its own cause
beside the impl's supertrait. So before the supertrait recovery, the anchor walks an unmet CGP
consumer bound on a context at the caret, which de-duplicates into that context's own check
(`tests/ui/hidden/unsatisfied-dependency/wrapper_impl_with_failing_bound.rs`). A bound that looks up
an entry in a context's table reads as itself too, as `where Bundle: DelegateComponent<Spare>` on a
hand-written entry
(`tests/ui/checks/check-trait-failure/missing-wiring/entry_bound_without_parameter.rs`). An entry
that asks another table for its own key is left to the forwarding-entry anchor, which names the
component. A bound on a plain Rust trait keeps rustc's diagnostic
(`tests/ui/pass-through/impl_bound_on_plain_trait.rs`).

**The tree is headed by the impl's own trait,** so it points at the code the programmer wrote. A
wrapper that is itself a CGP consumer takes `[CGP-E001]`, and a plain one takes `[CGP-E003]`. A
wrapper is a distinct trait from its supertrait, so its error does not repeat the check for that
supertrait. When the two share a root cause, they [coalesce at the flush](../emitter/merging.md).
[As for the other anchors](walk.md#the-class-of-a-walk), the class sentence of a plain wrapper calls
the type a context only where it carries wiring
(`tests/ui/hidden/unsatisfied-dependency/wrapper_impl_on_struct_without_wiring.rs`).

These limits keep the anchor to impls that it can explain:

- **Only an impl on a context gets the supertrait recovery:** a local struct or enum, or a foreign
  type that carries its own wiring (`is_context_adt`,
  `tests/ui/hidden/unsatisfied-dependency/foreign_context_wrapper_impl.rs`).
- **An impl on a context can fall to the wrapper-chain anchor,** when only a further impl leads from
  its supertrait to the CGP trait.
- **A provider-trait impl is skipped,** because its only supertrait is `IsProviderFor`. Routing
  through it would print `__Context__` in the tree.
- **A check impl is skipped,** because it is the check anchor's, and heading a tree with it would
  present the generated `__CanUseApp` as a trait the programmer wrote.

**A wrapper on a foreign type descends to the context.** In
`tests/ui/checks/check-trait-failure/duplication/foreign_wrapper_chain.rs`,
`impl CanAddAppRoutes for Box<App>` reaches `App: CanHandleApi<GreetApi>` through
`Box<App>: CanAddRoute<App, GreetApi>`, so `App` appears only as a type argument. The wrapper-chain
anchor descends the impl's unmet supertrait through each impl's `where` clauses until one lands on a
CGP consumer on a context, and every ordinary hop becomes a node, outermost first
(`tests/ui/hidden/unsatisfied-dependency/foreign_wrapper_two_route_hops.rs`). Where a general impl
covers the wrapper too, the wrapper's own impl is read, by
[the walk's choice](walk.md#finding-the-impl-that-satisfies-an-obligation)
(`tests/ui/hidden/unsatisfied-dependency/wrapper_impl_beside_general_impl.rs`). A descent into
unrelated clauses contributes nothing, since only a CGP consumer is reported, and
`MAX_WRAPPER_DEPTH` bounds it.

The descent must re-evaluate each obligation and read predicates **un-normalized**. The direct
`App: CanHandleApiSend<GreetApi>` bound is assumed to hold off its own ill-formed impl, so the
consumer is reached through the base trait of a projection clause: `Ctx::Response: Send` over the
broken `CanHandleApi`. Normalizing would lose that base. A clause can also hold over every lifetime,
as `for<'a> <C as CanView<'a>>::Out: Send` does. Its base trait is then followed with the lifetime
erased (`tests/ui/hidden/unsatisfied-dependency/wrapper_impl_bound_every_lifetime.rs`).

Because `Self` here is a foreign wrapper, the class sentence names it without the `context`
qualifier (`subject_is_context` is false).

**A wrapper whose supertraits fail for different causes gets one block with each cause.** On a
context, the anchor walks each unmet supertrait that is a CGP consumer or a blanket trait. On a
foreign type, it descends each unmet supertrait. Either way it merges what it finds, so the note
lists each cause and its tree branches below the wrapper
(`tests/ui/hidden/unsatisfied-dependency/wrapper_impl_two_failing_supertraits.rs`,
`tests/ui/hidden/unsatisfied-dependency/foreign_wrapper_two_failing_supertraits.rs`).

## The use-site anchors

**The use-site anchors run after the call-site anchor.** The [call-site anchor](call-site.md) reads
the obligation from the failing call itself whenever [the expression typer](expression-typer.md)
types its receiver. A use-site anchor takes the context from the spans and does not know the
component's parameters. In
`tests/ui/hidden/unsatisfied-dependency/raiser_with_context_unwired_beside_partial_raiser.rs`, the
`open` entry `@ErrorRaiserComponent.ParseIntError: DebugError` fails on its own, because
`DebugError` needs a `String` raiser. The call needs the missing raiser with a context instead. The
use-site anchors keep the failures that the typer cannot read, such as a call on a field access
(`tests/ui/hidden/unsatisfied-dependency/field_access_receiver_call.rs`).

**By wired component, the context comes from the diagnostic's spans.** CGP wiring is lazy, so a
broken dependency often surfaces at a call, as an `E0599` with no check impl behind it. rustc's
"method not found for this struct" span lands on the context's definition, so this anchor takes each
local struct or enum a span lands in. A span on a generic context's definition gives `App<T>`, whose
seed declines. The anchor takes a table without parameters for a context too, where a note or a
`help` points at its definition.

**The failing code names the component.** At the call of a method that consumer or blanket traits
have, the anchor re-checks the component whose trait [the call
means](call-site.md#the-receiver-and-the-candidate-traits), whatever the notes point at. Without
such a call, it re-checks each component with a span on its consumer or provider trait. A second
component that fails is no cause of the call
(`tests/ui/hidden/unsatisfied-dependency/use_site_names_called_component.rs`). rustc also points at
the definition of a type for each trait that the type lacks, as `Display` in `show(&app)`. Such an
error names no component, so rustc's text stays
(`tests/ui/pass-through/ordinary_bounds_on_a_context.rs`), and it shows beside a failing check
(`tests/ui/hidden/unsatisfied-dependency/unrelated_bound_beside_failing_check.rs`).

Three corners matter here:

- **The candidates exclude what only looks like a context.** A provider struct is never one, nor a
  component marker, whose definition sits under the macro attribute rustc's notes point at
  (`tests/ui/hidden/unsatisfied-dependency/getter_unwired_call.rs`), nor a struct whose generics a
  span lands on, since `Holder<T: Trait>` only passes the requirement on.
- **Several entries can be re-checked at once,** such as those of an `open` component for two types,
  or two components that the notes name. A cause that they share is named once, and each keeps its
  own chain.
- **A wiring key is one of several shapes, and most are not re-checkable.** A bare marker of a
  component without type parameters maps to `Ctx: Consumer`. A two-segment `open` path yields
  `Ctx: Consumer<Value>`, with the value the context really wired
  (`tests/ui/hidden/unsatisfied-dependency/open_dispatch_use_site.rs`). The rest are skipped,
  because each would assert something nothing in the program asks for: a generic component's bare
  marker (`CanRaiseError<()>`,
  `tests/ui/checks/check-trait-failure/handlers/question_mark_after_failed_handle.rs`), a bare
  marker that is also `open`-dispatched, a longer path, a catch-all whose value holds a type
  parameter, and the `__Key__` a namespace join writes.

**By consumer trait, the anchor reaches a namespace-joined context.** A join gives the context only
a blanket `DelegateComponent<__Key__>`, so the previous anchor finds no target. An `E0599` note such
as `` `CanGreet` defines an item `greet` `` puts a span on the trait, so this anchor seeds
`Ctx: CanGreet` directly. The solver then resolves the delegate through the namespace when the walk
normalizes it (`tests/ui/hidden/unsatisfied-dependency/namespace_join_use_site.rs`). It takes only a
local consumer whose one generic is `Self`, since a use site does not carry a component's
parameters. It also reaches a supertrait bound in a trait definition
(`tests/ui/checks/check-trait-failure/use-type/`).

**By blanket trait, the anchor reads a local blanket trait required as a bound elsewhere,** an
`E0277` with no method call to read. The value whose type fails can be marked where its type is not,
so the context comes from the failing expression too, read off its binding (`contexts_at_spans`).
The expressions at the primary spans are tried innermost first, since an expression around the
failing value, such as `Holder(app)` for `struct Holder<T: CanGreet>`, only passes the requirement
on (`tests/ui/hidden/unsatisfied-dependency/consumer_struct_bound.rs`). The result takes
`[CGP-E003]`, or `[CGP-E051]` for a builder step. A struct's bound with no expression to read keeps
rustc's diagnostic (`tests/ui/hidden/unsatisfied-dependency/cgp_fn_struct_bound_in_type.rs`).

**A called blanket trait has to have the method and a span.** For an `E0599`, the same anchor reads
the method of a `#[cgp_fn]` called on a receiver that the call-site anchor cannot type
(`tests/ui/hidden/unsatisfied-dependency/cgp_fn_called_on_field_access.rs`). The trait can come from
any crate, and the context comes from the definitions alone. A span on the trait is not enough here.
rustc also notes the traits further down, and a generic consumer whose parameter is unrecoverable
must stay declined rather than be read as the failure of one of those
(`tests/ui/checks/check-trait-failure/use-site/generic_consumer_unwritten_arg.rs`). A trait with a
parameter declines too. A builder step is left out, because its receiver is a partial record, whose
definition has the same place as the full record
(`tests/ui/data/extensible-data/builder_chains_diverge.rs`).

**A bound of the called method is about its argument.** In `host.visit(guest)`, the method can ask
for a trait itself, as `fn visit<Other: CanGreet>(&self, guest: &Other)` does. rustc then notes that
bound, and the guest is what fails, not the receiver. The three use-site anchors leave out the call
and the places that rustc marks for the bound, so `CanGreet` names the requirement
(`tests/ui/hidden/unsatisfied-dependency/bound_of_component_method_on_argument.rs`). A bound on the
trait of a `#[cgp_fn]` keeps rustc's text there, because no span is on that trait.

**Both trait anchors take the value from the primary spans alone,** while the trait and the
definitions come from every span. rustc's notes point at the provider's impl, whose body can hold a
shorter expression than the argument, such as the value that its method returns. That value would
otherwise be taken for the context
(`tests/ui/hidden/unsatisfied-dependency/path_call_long_argument_name.rs`,
`tests/ui/hidden/unsatisfied-dependency/bound_call_long_argument_name.rs`).

**A builder step called through its trait path comes first.** Such a call names both the step's
trait and its source function's trait in its spans, and the step's blanket impl requires the
source's trait. The anchor therefore tries a builder step's trait before the other traits. A step
runs on its call's value, so its contexts come from the expressions first. The structs whose
definitions a note or help points at, such as the builder's target, come after them
(`tests/ui/data/extensible-data/builder_step_before_its_field_qualified.rs`).

## The forwarding-entry anchor

A `Key -> Table` entry lowers to
`impl DelegateComponent<Key> for Context where Table: DelegateComponent<Key>`, with the bound
spanned onto the entry's `->`. So when the table lacks the key, the compiler reports that bound
before any check or call uses the entry. This anchor finds the local entry whose forwarding bound
lies inside the caret, and seeds the consumer obligation it wires. The walk then ends at the table's
missing entry, as a check of the component does
(`tests/ui/checks/check-trait-failure/missing-wiring/direct_delegation_missing_key.rs`). A later
report of the same failure de-duplicates against it.

It takes only an error whose caret holds the bound
(`tests/ui/checks/check-trait-failure/missing-wiring/unrelated_error_beside_forwarding_entry.rs`).
It declines an entry on a generic context or for a component with type parameters, whose obligation
needs values the entry does not name
(`tests/ui/checks/check-trait-failure/missing-wiring/generic_component_forwarding_missing_key.rs`).

## Further reading

- [Typed root-cause resolution](overview.md): the pipeline overview, and the boundaries.
- [The call-site anchor](call-site.md): the fifth anchor, and the eighth to eleventh.
- [Walking to the root cause](walk.md): the descent every seed feeds.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [The resolver's fixture directories](overview.md#tests), which pin the anchors.
- [`cargo-cgp-rustc-context/tests/rustc_context/anchors.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-context/tests/rustc_context/anchors.rs):
  the list's order and gates, and which anchors read a call.
- [`cargo-cgp-rustc-anchors/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-anchors/tests):
  how a list is tried, on anchors of the test's own.
- [`cargo-cgp-rustc-check-anchors/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-check-anchors/tests),
  [`cargo-cgp-rustc-impl-anchors/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-impl-anchors/tests),
  and
  [`cargo-cgp-rustc-use-site-anchors/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-use-site-anchors/tests):
  the requirement that each anchor reads from an entry, an impl, or an item, over programs that need
  not type-check. A test's own walk tells only from which requirement it would start, so it holds
  the anchor's choice apart from what the walk finds.
- [`cargo-cgp-rustc-seeds/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-seeds/tests):
  the requirement that grouped parameters give, and the groups that do not fit.
- [`cargo-cgp-signals/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-signals/tests):
  which component a message names.

## Source

- [`cargo-cgp-rustc-anchors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-anchors):
  what an anchor reads from a diagnostic, its rule, and how a list of anchors is tried.
- [`cargo-cgp-rustc-context/src/anchor_list.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-context/src/anchor_list.rs):
  the ordered list, with its wiring.
- [`cargo-cgp-rustc-check-anchors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-check-anchors),
  [`cargo-cgp-rustc-impl-anchors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-impl-anchors),
  and
  [`cargo-cgp-rustc-use-site-anchors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-use-site-anchors):
  one file per anchor, except `use_site_consumer.rs`, which holds the by-consumer anchor and the
  by-blanket-trait one. `enclosing_impls.rs` and `context_candidates.rs` find the items that a
  diagnostic's spans land on.
- [`cargo-cgp-rustc-seeds`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-seeds):
  the building of the obligations.
- [`cargo-cgp-rustc-check-impls`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-check-impls)
  and [`cargo-cgp-rustc-wiring-entries`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-wiring-entries):
  the search for the check at a place, and the entries of a wiring table.
