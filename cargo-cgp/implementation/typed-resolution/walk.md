# Typed resolution: walking to the root cause

The walk descends from the consumer obligation an [anchor](anchors.md) seeds, along
the wiring's trait obligations, to every terminal unmet bound. [Root
causes](../causes/README.md) covers what ends a branch and how it is worded. This document
explains the decisions in the descent that a simpler walk would get wrong.

## Walking the dependency graph downward

For a failing obligation the walk finds the impl that would satisfy it and recurses into each of
that impl's `where` clauses that does not hold. It follows *every* unmet clause because the
next-generation solver stops at the first unmet bound of a conjunction, so a provider needing two
absent fields would otherwise hide one.

The chain it descends is `Ctx: Consumer`, then the routing `Ctx: Provider<Ctx>` (whose label the
tree drops), then `Provider: ProviderTrait<Ctx>`, then that provider impl's own bounds. A provider's
bounds come from its concrete impl, never from `IsProviderFor`. An `IsProviderFor` or
`CanUseComponent` bound beside the real one in a generated blanket only copies those bounds, so it
is dropped before recursion (`is_workaround_plumbing`).

Causes come out in the order the program wrote the clauses, which takes work to recover. The
compiler moves each associated-type constraint (the `Value = u64` of
`HasField<Symbol!("f"), Value = u64>`) to the front by swapping, which changes the order of the
trait clauses. Source positions cannot restore it, because every bound a getter or `#[implicit]`
argument generates carries the macro's call site. `written_order` gives each constrained trait
clause its constraint's place. The order is exact for an impl with no constraint and for one where
every bound has one. An impl mixing the two (a `#[uses]` bound beside implicit arguments) lists its
constrained bounds first.

## Finding the impl that satisfies an obligation

These rules matter past a flat wiring:

- **Of several impls that match, the one with the most special header is read,** whatever the order
  of their definitions (`matched_impl`). One header is more special than another when it is an
  instance of it. Rust accepts two impls that match one type only when a bound of one of them fails
  for it. For `impl<T: Copy> Shower<T>` beside `impl Shower<Local>`, that is `Local: Copy`, which is
  no cause, because meeting it would make the two impls overlap
  (`tests/ui/checks/check-trait-failure/providers/provider_impls_apart_by_a_bound.rs`). A provider's
  own impl comes before the delegation blanket `impl<P: DelegateComponent> Trait<…> for P` by the
  same rule. The blanket is read only when it is the sole match, as for an obligation whose `Self`
  is the context.
- **Headers that cannot be compared keep a fixed order.** One with a concrete `Self` comes before a
  blanket one, and otherwise the order of the definitions decides. An example is
  `Shower<(T, Local)>` beside `Shower<(Other, T)>`, for the type `(Other, Local)`. The bound that
  keeps the two apart can then stand among the causes.
- **An impl the type can never use is skipped.** Such an impl has an unmet clause on a data trait
  that only a derive implements, and that derive cannot give the obligation's `Self` the trait. A
  struct, for example, can never gain `HasExtractorRef`, since only an enum's
  `#[derive(ExtractField)]` implements it. The obligation then ends as the leaf
  (`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_trait_required_of_struct_context.rs`). At
  the walk's root, the seed is that leaf. The walk then finds no cause, and rustc's diagnostic stays
  (`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_payload_passed_to_generic_bound.rs`). A
  clause the type can still gain, such as `HasFields` on an enum without `#[derive(CgpData)]`, keeps
  the impl and its derive help (`tests/ui/data/extensible-data/auto_dispatch_missing_derive.rs`). A
  data operation keeps its own impl, because its data traits name what the value lacks. `upcast`
  from `Option<u64>`, for example, names the missing `HasExtractor` and `HasFields`
  (`tests/ui/data/extensible-data/derive_help_kinds.rs`).
- **The impl's satisfiable clauses are solved first.** A parameter fixed only by an associated-type
  clause (a record deserializer's `Builder`, pinned by
  `Record: HasOptionalBuilder<Builder = Builder>`) stays a free variable after the trait ref
  unifies. Solving binds it, so the sibling clause that leads to the cause is not dropped as
  inference-laden.

## Recovering a later pipeline stage

A later stage of a pipeline is the case most likely to lose a real cause. A composition such as
`ComposeHandlers<A, B>` requires `B: Handler<Ctx, Code, A::Output>`, so the later stage's input is a
projection through the earlier stage. When a call leaves the pipeline's input unwritten, the walk
holds a [rigid placeholder](expression-typer.md#unknown-parameters), which falsifies `A`'s
`Input: Send`-style bound. So `A`'s impl is rejected, `A::Output` does not normalize, and the clause
reads `Handler<Ctx, Code, _>`. Dropping it would discard every root cause past the first stage.

The walk handles this in two steps:

- **Recover:** `resolve_fixed_projections` re-normalizes each stalled projection with the
  placeholders turned back into inference variables. The blocking bound is then deferrable rather
  than false. An output type a provider declares independently of its input then comes out concrete,
  and the later stage's bound becomes the reported cause
  (`tests/ui/hidden/unsatisfied-dependency/cascade_later_stage_input.rs`). The result is kept only
  when fully concrete, so an output that depends on the input falls through.
- **Fold:** otherwise each stray inference variable becomes a rigid placeholder and the walk
  descends anyway, reaching the stage's context-side needs. The placeholder-leaf filter then keeps a
  leaf that depends on the unknown (`_: Send`) from being reported.

The recovery matches on the projection kind alone, never on an associated-type name or a trait, so
it is not specific to handlers and `Output`. Keep it that way, since a pipeline is not the only
shape that stalls. Both steps are no-ops on a concrete-input walk.

## Re-rooting at another context

A consumer obligation whose `Self` is a *different* context (`Inner: CanCompute` reached while
resolving `Outer`) is re-rooted at that context. A type from another crate counts when it carries
wiring, as an exported context or a `Vec<T>` the checked crate wires does. Without this the subtree
would be labeled and classified against `Outer`, which turns its routing hop into a false step and
its getter leaf into an opaque foreign bound. Re-rooting also lets the node share its
[cache](../cached-dependency-resolution.md) entry with `Inner`'s own walk.

A context that is required over every lifetime, as in `for<'a> View<'a>: CanGreet`, is followed like
any other. The walk erases that lifetime when it takes the context from the requirement, at its
start as well as at a later step. The requirements below have their lifetimes erased too, so the
comparisons with the context hold
(`tests/ui/checks/check-trait-failure/resolution/every_lifetime_context_missing_field.rs`,
`tests/ui/hidden/unsatisfied-dependency/every_lifetime_context_open_entry_unknown.rs`).

A partial value forwards every component to the struct or enum it builds or matches, so the walk
re-roots there too. A consumer call on a builder or an extractor looks its provider up in the
target's wiring. The lookup yields a provider-trait obligation on the target, with the partial value
as its context, and `is_forwarded_to_target` recognizes it. The walk continues that obligation with
the target as its context. The target's missing entry then reads as missing wiring on the target,
rather than the target as "not a provider". The forwarding hop drops out as routing
(`tests/ui/data/extensible-data/builder_step_missing_wiring.rs`,
`tests/ui/data/extensible-data/extractor_consumer_missing_wiring.rs`).

## Which obligations the walk follows

The walk descends provider traits, `DelegateComponent`, and any obligation whose `Self` is the
context. It also descends [the steps of a dispatch walk](#descending-a-dispatch-walk), and CGP's
extensible-data traits (those of `cgp-field` and `cgp-field-extra`), whose blanket impls lead to the
presence marker at fault.

A clause that changes a field, `HasFieldMut<Tag>`, is taken as `HasField<Tag>` where the type does
not give the field (`change_or_read`). Its blanket impl for `DerefMut` fits every type, and would
otherwise make `DerefMut` the cause for a context that lacks the field
(`tests/ui/checks/check-trait-failure/fields/changed_field_missing.rs`).

Everything else is a foreign bound. What the walk follows there depends on the header of the impl
that the bound is read through (`is_met_by_impl_for_type`):

- **An impl for types of one form,** such as `impl<T: Serialize> IntoResponse for Json<T>`, says
  what such a type needs. The walk follows each clause that fails, on whatever type it is
  (`tests/ui/checks/ordinary-trait-bound/bound_behind_impl_of_wrapper.rs`), and leads to a field of
  the context where the wrapped type holds the context
  (`tests/ui/checks/check-trait-failure/fields/missing_field_behind_wrapper_impls.rs`). An
  associated type that the impl requires to be another one is a cause beside those clauses
  (`tests/ui/checks/ordinary-trait-bound/several_needs_of_wrapper_impl.rs`).
- **A blanket impl,** whose `Self` is a bare parameter, takes any type, so it can match by chance.
  An ordinary bound such as `f64: Eq` must stay the leaf, because `impl<F: FnPtr> Eq for F` would
  otherwise fabricate an `f64: FnPtr` step. Only the clauses below are followed. Where rustc's own
  headline names what such a bound needs,
  [it is kept](output.md#the-coded-headline).
- **An impl without a clause that fails, or no impl,** leaves the bound as the
  [terminal leaf](../causes/README.md#the-leaf-shapes). The negative impl behind `Rc<u8>: Send` is
  one.

A namespace's entry is an impl for its key, and says nothing of what the key needs. A look-up that
fails there lacks an entry, also where the entry comes from a loop over another namespace, so the
first rule leaves namespaces out
(`tests/ui/checks/unregistered-namespace-path/loop_type_unregistered.rs`).

These clauses of a blanket impl are followed, because their cause is only deeper:

- **A getter or blanket trait on a non-context type whose impl depends on the context**, such as
  `LoginRequest: HasCredential<App>` in
  `tests/ui/checks/check-trait-failure/resolution/foreign_getter_missing_wiring.rs`. The walk
  follows only context-side dependencies (`is_context_side`), so the real cause surfaces instead of
  the opaque bound as a second cause. A provider step for another context is not followed, nor is a
  data operation on the foreign type: a `#[cgp_auto_dispatch]` payload lacking its own impl stops at
  `Square: HasArea`, the [`[CGP-E130]` leaf](../causes/dispatch.md), rather than descending the
  trait's blanket impl into extractor bounds a plain struct cannot meet
  (`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_missing_variant_impl.rs`).
- **A field of the type itself,** as the getter `Login: HasUser` reads one. The walk follows a
  `HasField` clause that fails there, and looks for a field of another type
  (`tests/ui/checks/check-trait-failure/fields/getter_on_request_type.rs`). It does so beside the
  clauses on the context, so one block can name both
  (`tests/ui/checks/check-trait-failure/fields/getter_on_request_with_context_type.rs`). `HasField`
  is CGP's own trait, so no `std` impl leads there. Only a struct, or a reference to one, can have a
  field (`can_have_fields`), so an enum or a `u8` keeps the bound as its leaf. A field that is
  [behind a second trait](../../issues/usability.md#checks) with a blanket impl is not
  followed.
- **A same-trait recursion over a type-level list:** a record's `Cons<…>: HandleMapEntry<…>` handles
  later fields through a same-trait bound on its tail. Following only the *same* trait keeps the
  `f64: Eq` guarantee, since a foreign leaf's impl dependency is a different trait.
- **A dispatched trait on an enum of extensible data**, such as a payload that is a dispatched enum
  itself. Its blanket impl asks for a dispatch walk over the enum's variants, which leads to the
  payload that lacks the trait
  (`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_nested_enum_missing_payload_impl.rs`). The
  walk's first step has to name a variant. An enum without the data derive has none that resolves,
  so it stays the leaf
  (`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_nested_enum_missing_derive.rs`).

## Descending a dispatch walk

The walk descends every step of a [dispatch walk](recognizers.md#dispatch-walks), as it descends a
provider-trait impl. `#[derive_dispatch]` and `#[cgp_auto_dispatch]` reach each variant through a
hidden walk trait, whose `Either` impl tries one variant and whose `Void` impl ends the list. A
step's `Self` is the variant list, not the context. Without this rule the walk would stop at the
step as a foreign bound and drop the variant's own requirement:

- **The descent:** a step's unmet clauses are the next step and the variant's own bound. The next
  step is list plumbing, which the tree drops, and the variant's bound is followed. Under
  `#[derive_dispatch]`, that bound is the inner provider for the payload, which re-roots at a
  payload that is a context. Under `#[cgp_auto_dispatch]`, it is the payload's own impl of the
  trait, which is a leaf when it is missing.
- **The hop:** the step reads ``[CGP-E105] the dispatch of `area` to the variant `Square` ``, with
  the variant decoded from the step's `Field` tag. A step whose trait clauses all hold carries the
  failure in an associated type, so its projection leaf takes the same hop
  (`tests/ui/checks/check-trait-failure/dispatch/dispatch_associated_type_mismatch.rs`).

A fieldless variant's payload is `Nil`. Every hop renders a standalone `Nil` as the `Product![]` a
program writes, so the walk rewrites that marker as `Nil` in each hop below a step to a fieldless
variant. The walk also names the variant on a missing redirect path that ends in `Nil`, for that
leaf's `help`. The rewrite runs at the step, on the hops' rendered text, so the cache keeps each
subtree as it rendered
(`tests/ui/checks/check-trait-failure/dispatch/dispatch_fieldless_variant_unwired.rs`,
`tests/ui/checks/check-trait-failure/dispatch/dispatch_fieldless_variant_provider_missing_entry.rs`).

A payload context whose provider lacks a field then ends at the field
(`tests/ui/checks/check-trait-failure/dispatch/dispatch_payload_context_missing_field.rs`), and a
payload without the consumer trait at the payload's missing wiring
(`tests/ui/checks/check-trait-failure/dispatch/dispatch_receiver_payload_impl_missing.rs`).

## An associated type of another type

An impl can fail on an associated type, whatever its trait clauses do. `Self: Trait<Assoc = T>`
desugars into two predicates, and the walk follows only the trait half. The resolver therefore
searches each impl that it follows for an unmet projection (`projection_mismatch`), and ends a
branch there. Where the impl's trait clauses fail too, that branch comes after theirs, so a provider
that lacks one field and reads another as the wrong type reports both
(`tests/ui/checks/check-trait-failure/field-types/mistyped_field_beside_missing_field.rs`). A
provider whose header names the consumer trait is searched in the same way
(`tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_two_needs.rs`), and so is a
step of a dispatch
(`tests/ui/checks/check-trait-failure/dispatch/dispatch_associated_type_mismatch_beside_unwired_variant.rs`).

**A projection counts only where the traits that it rests on hold,** its own and that of each
associated type inside it. Where one does not hold, the comparison fails for that trait, which the
trait clauses lead to
(`tests/ui/checks/check-trait-failure/types/assoc_type_of_failing_provider.rs`). A projection with a
[placeholder](expression-typer.md#unknown-parameters) is passed over too, since the walk cannot tell
which type is wanted.

One impl gives one mismatch. A `HasField` value is the
[field-type mismatch](../causes/fields.md), and any other is the
[abstract-type mismatch](../causes/bounds.md). `HasField` wins when an impl carries both, because
its leaf names a field to fix. Among several of one kind, the first that the program wrote is
reported, and the next one shows once it is fixed
(`tests/ui/checks/check-trait-failure/field-types/two_mistyped_fields.rs`).

This search reads the same impl as the walk, and so does the reader of the type that a missing field
needs. The cause, its mismatch, and the type in its `help` therefore belong together. For a getter
trait, that impl is a blanket, the only one there is, and it carries the projection. A branch with
no projection yields nothing, unless the failing scaffolding is itself the cause, the
[wiring-without-`IsProviderFor` leaf](../causes/providers.md#wiring-without-isproviderfor).

An associated type that is required over every lifetime, as in
`Self: for<'a> HasPart<&'a str, Part = u8>`, is found like any other. The search erases that
lifetime in what it finds, because an obligation made of a type that keeps it [would
panic](../panic-hazards.md#feeding-escaping-bound-variables-to-inference-has_escaping_bound_vars)
(`tests/ui/checks/check-trait-failure/types/assoc_type_mismatch_every_lifetime.rs`).

## A provider whose header names the consumer trait

A provider whose `#[cgp_impl]` header names the consumer trait (`[CGP-E032]`) has no provider-trait
impl. It would therefore end at the not-a-provider leaf, which is only the header's consequence. But
its impl still states what it needs, and a need that fails outlives the header fix. So
`misdirected_impl_clauses` reads that impl's clauses with the obligation's context in place of
`__Context__`, when the provider is local, has no provider-trait impl, and has exactly one such
impl. The walk then reports the cause the program gives once the header is fixed, and the emitter
keeps it beside the `[CGP-E032]`. The impl's own parameters come from the provider's type, so an
impl for another instance of that type does not count. A parameter that the header writes alone as
an argument, as `T` in `CanShow<T>`, takes the type that the obligation has there. A clause on any
other parameter is left out. When every clause holds, the emitter
[drops the not-a-provider leaf](../reshapes/trait-misuse.md#a-wrong-component-half). An impl whose
header plainly writes other arguments than the obligation has does not count, as one of
`CanShow<u8>` for `CanShow<u16>`. A provider can therefore have several such impls, and each
obligation reads the needs of its own.
`tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl.rs` and its siblings pin a
missing field, a call with no check, a wrong field type, and the header alone.
`tests/ui/lowering/wrong-component-half/consumer_trait_in_generic_provider_impl_with_other_mistakes.rs`
pins the needs of providers with parameters, and
`tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_for_other_arguments.rs`
those of a provider with two impls.

## The class of a walk

**`class_for` decides the class that heads a walk's diagnostic, from the seed's trait.** The
by-consumer, by-blanket-trait, call-site, dispatch-call, data-call, and bound-call anchors call it:

| The seed's trait | Class |
| --- | --- |
| A data operation | `[CGP-E050]` |
| [A builder step](recognizers.md#builder-steps) | `[CGP-E051]` |
| A consumer trait | `[CGP-E001]` |
| Any other trait, such as a blanket trait | `[CGP-E003]` |

A consumer trait called on a builder stays `[CGP-E001]`. A program's own trait with a `BuildField`
bound is no builder step, so it stays `[CGP-E003]`. The `Self` of a consumer trait is always named
as a context, and any other trait's only when it carries wiring. The impl-site and wrapper-chain
anchors choose a class from the trait of the impl they start at instead. They call the type of a
plain trait's impl a context by the same rule
(`tests/ui/checks/check-trait-failure/duplication/wrapper_chain_on_context_two_causes.rs`).

## Ending a branch early

The walk does not descend an obligation holding a `{type error}`. Such a type unifies with anything,
so following it could only invent a cause or a loop, and the earlier error is the one to fix
(`tests/ui/wiring/wiring-cycle/type_error_in_wiring.rs`).

**A look-up without an answer ends its branch without a cause.** An entry whose key does not resolve
has a `{type error}` for its key, which can stand for any key. The solver then finds two entries for
a component that the context wires, and answers neither yes nor no. The walk reports a missing entry
only where the answer is a no, so rustc's own error on the call stays beside the one on the key
(`tests/ui/wiring/unresolved-wiring-name/wired_component_beside_unresolved_key.rs`). A component
without an entry holds there by the unresolved one, and the walk does not reach its look-up
(`tests/ui/wiring/unresolved-wiring-name/unwired_component_beside_unresolved_key.rs`).

Guards bound the descent. A **cycle guard** stops a branch when an obligation reappears among its
ancestors. The others are for a *divergent* wiring, whose obligations grow without repeating
(`tests/ui/wiring/wiring-cycle/divergent_wiring.rs`):

- **The growth guard** stops at a requirement that holds three earlier ones of its stage whole, once
  the trait solver gives up on it or it has gained more than `MAX_GROWTH` parts. Two requirements
  are of one stage when they have the same trait on the same definition, whatever the arguments are.
- **`MAX_SIZE`** stops at any requirement of more parts, whose label would fill the memory.
- **`MAX_DEPTH`** is the backstop. Do not lower the cap casually: one logical hop expands to
  several frames, so a deeply nested data type reaches its cause tens of frames down. Do not raise
  it casually either: the solver runs at every frame.

**A requirement holds an earlier one** when parts of it can be left out so that the earlier one
remains, as `Vec<(u8, u8)>` holds `(u8, u8)`. In any endless row of types, one holds an earlier one
(Kruskal's tree theorem), so a lookup without an end shows this sign. A chain that uses up a list
does not, however much its other parts grow, since the list gets shorter. Its size alone would make
it look endless: the walk would lose the cause at its end, or the report would say that it never
resolves where rustc rightly asks for a higher recursion limit
(`tests/ui/wiring/wiring-cycle/growing_lookup_that_ends.rs`). The guard reads the last
`GROWTH_WINDOW` requirements of the stage, because a lookup whose parts take turns holds only the
one that is a whole turn back (`tests/ui/wiring/wiring-cycle/growing_lookup_that_swaps.rs`).

**The sign is not enough alone.** A chain that wraps its value at each step and then ends holds the
earlier requirements too, and the solver answers for it. Asking the solver costs little, because the
walk has just asked it whether the requirement holds. Each further round would cost another search
to the solver's limit, which takes more than a second for some lookups that grow in two branches.

**The size of the type matters where a requirement beside the larger one fails.** The solver then
finds that failure and does not give up. A type that holds itself twice at each step, as
`CanShow<(T, T)>` does, would double in the label of every step up to the depth cap
(`tests/ui/wiring/wiring-cycle/growing_lookup_that_doubles_beside_missing_field.rs`).

**A stop at `MAX_DEPTH` or `MAX_SIZE` is a cut only with the sign.** A lookup that uses up a long
list reaches these limits too. The walk therefore says that a lookup grows only when the requirement
at the limit holds an earlier one of its stage. Otherwise it gives the lookup up
(`WalkEnd::GivenUp`) and says nothing of it, so rustc's error stays with its advice to raise the
recursion limit (`tests/ui/wiring/wiring-cycle/long_lookup_that_doubles.rs`,
[a limit](../../issues/hidden-root-cause.md#open-cases)). An endless lookup need not show the sign
at its last step, and then keeps rustc's error as well.

**After such a stop, the walk goes through the loop no third time in a later branch.** A subtree
with a stop is never kept, so a lookup that goes on in two branches would double the walk at each
step, whether it grows (`tests/ui/wiring/wiring-cycle/growing_lookup_in_two_branches.rs`) or was
given up (`tests/ui/wiring/wiring-cycle/long_lookup_in_two_branches_lacks_a_field.rs`). `KnownLoops`
therefore remembers the providers that the end of the path goes through round after round, and which
of the two ends it had. A later node ends in the same way when it is one of them and the path above
holds each of them twice. These points follow from that rule:

- The path has to hold the whole loop, and not one provider of it. An aggregate provider can be a
  part of the loop and also stand on every step to another mistake
  (`tests/ui/wiring/wiring-cycle/growing_lookup_through_shared_provider.rs`).
- The causes in a branch without the loop stay, before the growing one and after it
  (`tests/ui/wiring/wiring-cycle/growing_lookup_beside_other_mistakes.rs`).
- A cause that only a third round of a later branch has is
  [left out](../../issues/usability.md#cycles-and-long-lookups)
  until the growth is fixed.
- The cache is asked first, since a result that is kept costs nothing.
- Such a cut names no lookup. A walk always meets a named cut before it, and keeps the first.
- A loop that was given up once and seen to grow in another branch counts as one that grows.

Each result records how the walk ended (`SubResult.end`), a cut with its reason, and the driver
words an `E0275` wiring overflow from that reason
([The text rewrite](../reshapes/text-rewrite.md#wiring-overflows)). An overflow whose walk is not
cut keeps rustc's wording. These points are worth attention:

- A provider step is named only when a wiring entry chose that provider, so a provider inside a
  higher-order provider is never named.
- A lookup can grow in its `Self` type (`Vec<u32>: CanShow`, then `Vec<Vec<u32>>: CanShow`), which
  the walk follows by re-rooting (`tests/ui/wiring/wiring-cycle/divergent_self_wiring.rs`,
  `tests/ui/wiring/wiring-cycle/divergent_self_wiring_in_two_branches.rs`).
- Where two branches are cut differently the cycle wins, since it explains the failure more exactly
  (`tests/ui/wiring/wiring-cycle/cycle_beside_growing_lookup.rs`).
- The cycle guard compares obligations with their `for<'a>`. When a cycle starts at
  `for<'a> View<'a>: CanGreet`, the obligation that closes it lacks the `for<'a>`, so the guard cuts
  one step later. That step is the context's routing, and no provider is named
  (`tests/ui/wiring/wiring-cycle/every_lifetime_context_cycle.rs`).
- A growing lookup is named inside its loop. The end of the path to the cut goes through the same
  traits and providers round after round, and `repeating_tail` finds where that part starts. The
  first obligation there that a later one repeats with other types is the one that grows. A
  component or a type that only leads to the loop is therefore not named
  (`tests/ui/wiring/wiring-cycle/growing_lookup_below_another_component.rs`,
  `tests/ui/wiring/wiring-cycle/growing_lookup_from_another_type.rs`).
- A provider trait is met on the context, on a redirect, and then on the provider. That is the
  routing of one lookup, and no growth.
- What the provider of a growing lookup lacks fails again for every larger type. Where a lookup
  below a node grows or was given up, the walk keeps the shortest route to each cause, so the tree
  shows the first step alone (`tests/ui/wiring/wiring-cycle/growing_lookup_beside_missing_field.rs`,
  `tests/ui/wiring/wiring-cycle/growing_lookup_beside_mistyped_field.rs`).
- The steps are told apart by their provider and not by its impl. A provider with an impl for the
  type that leads to the loop therefore counts from that type
  (`tests/ui/wiring/wiring-cycle/growing_lookup_of_one_provider.rs`).

**A growing lookup shows what its first types lack, and says that it grows.** A bound such as
`T: IsNamed` fails for each larger type, and each failure is another cause. The seed of the walk
therefore leaves a cause out where an earlier round of the lookup has one on the same trait
(`first_round_causes`, `tests/ui/wiring/wiring-cycle/growing_lookup_lacks_a_trait_at_each_step.rs`).
These points follow from that rule:

- Each cause keeps the trait that it is about and the stages of its route, since the types are gone
  after the walk. The rounds are counted at the seed, because the walk learns a loop only where it
  stops, after it has found the causes above.
- A cause that comes back unchanged in another round does not grow, so it stays. A field that only
  the larger types read would otherwise pass for a repeat of the first field, since both are about
  `HasField` (`tests/ui/wiring/wiring-cycle/growing_lookup_lacks_another_field_later.rs`).
- A lookup that was given up keeps all its causes, since each can be about another item of a list.
- What is left out can still be
  [another mistake](../../issues/usability.md#cycles-and-long-lookups), so the block says that the
  lookup grows. `SubResult.growing` holds the first larger requirement for that note. It is
  apart from the end of the walk, because a cycle in another branch wins there
  (`tests/ui/wiring/wiring-cycle/growing_lookup_beside_other_mistakes.rs`). Without a name for what
  grows, there is no note, and nothing is left out.

The guards also decide what may be cached: a subtree they cut is never stored, as
[Cached dependency resolution](../cached-dependency-resolution.md) explains.

## What the walk asks the compiler

**The walk asks the compiler only through facts, so it links no compiler.** `resolve_node`,
`select_children`, and what they call are modules of `cargo-cgp-walk` over any context that answers
their questions. In the driver it is the
[compiler's context](../architecture.md#the-compilers-context), whose types they pass on without
looking inside. The entry points are in `cargo-cgp-rustc-walk`, since they read a class and a name
off the seed. A question that another decision asks too, such as whether a requirement holds, is a
component of `cargo-cgp-facts`, and so is which trait looks a key up in a table. One that the walk
alone asks is in `cargo-cgp-walk`:

- which traits are CGP's own machinery: a check of a provider and an access to a field, and which
  read stands behind a change of a field,
- whether an impl is written for types of one form, and whether a type can have a field,
- when two nodes are the same one, and by which key a result is kept,
- whether an obligation holds a type that the call leaves open, or a `{type error}`,
- whether a type can be a context,
- by which key the program would write an entry that is missing,
- which associated type keeps an impl from applying, and what a provider needs whose header names
  the consumer trait,
- which definition a type is an instance of, how large a requirement is, whether it holds an
  earlier one, and whether the solver leaves it without an answer,
- what a node reads as in the chain, and how a trait with its arguments reads.

The context also sets the depth at which the walk gives up, and `RustcCx` takes `MAX_DEPTH` from
`cargo-cgp-walk`. It keeps the [results of the nodes](../cached-dependency-resolution.md) too. Which
cause a node ends in is the question of [the cases](../causes/README.md#the-order-of-the-cases) and
of the two components beside them. A requirement for which none of these has a cause is left out.

**A question to the trait solver is one fact, however much it does inside,** because no inference
variable may leave [the context that made
it](../panic-hazards.md#contaminating-one-inference-context-with-anothers-variables). Two rules
bind the caller:

- **Drop `CanUseComponent` first.** Its impl has the shape of a provider trait's, so
  `component_key_of` answers for it as well.
- **Ask for an associated type last.** The search runs the solver for each associated type that the
  impl requires, so the walk asks only at an impl that it follows.

## Further reading

- [Typed root-cause resolution](overview.md): the pipeline overview, with the tests and source.
- [Panic hazards](../panic-hazards.md#contaminating-one-inference-context-with-anothers-variables): the
  rules the walk keeps when an obligation crosses inference contexts.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [The resolver's fixture directories](overview.md#tests), which pin the walk.
- [`cargo-cgp-walk/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-walk/tests):
  each rule of the walk over a context that answers from a small program without a compiler: the
  guards, the loops that it remembers, what is kept, which causes of a growing lookup are left out,
  the context of a node, the requirements that it follows and the order in which it looks for its
  cause, the variant that a dispatch walk's step names, and the step that a cut names.
- [`cargo-cgp-rustc-context/tests/rustc_context/walk_guards.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-context/tests/rustc_context/walk_guards.rs):
  a walk to each guard and to a cause, on the whole `RustcCx` over programs that the compiler
  collected.
- [`cargo-cgp-rustc-labels/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-labels/tests):
  the hop that each requirement reads as.
- [`cargo-cgp-rustc-walk/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-walk/tests):
  what the compiler answers to the walk's own questions, the entry that a missing look-up names, the
  class that heads what a walk finds, and where a walk starts.
- [`cargo-cgp-rustc-solver/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-solver/tests):
  when a requirement holds, with and without the bounds of a definition, and when it could hold for
  a type that a call leaves open; what an associated type resolves to, and which one is another type
  than an impl requires; and the bounds of the impl behind a requirement, with their order and a
  parameter that stays open.
- [`cargo-cgp-rustc-wired-types/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-wired-types/tests):
  which types can be a context, and which are providers.
- [`cargo-cgp-rustc-misdirected-impls/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-misdirected-impls/tests):
  what a provider needs whose impl names the consumer trait.

## Source

- [`cargo-cgp-rustc-walk`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-walk):
  the entry points, and the readers of the facts that the walk alone asks, apart from those of the
  crates below. `cargo-cgp-rustc-context` wires them all.
- [`cargo-cgp-walk`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-walk):
  the recursion in `node.rs`, the choice of what a node goes into in `children.rs`, the guard
  on growth in `growth.rs` with the loops in `known_loops.rs`, the rules that both share in
  `vocabulary.rs`, and the components of those facts, with what each one promises.
- [`cargo-cgp-rustc-solver`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-solver):
  the solver queries the walk and the classifiers share, and the associated type that keeps an impl
  from applying.
- [`cargo-cgp-rustc-wired-types`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-wired-types)
  and [`cargo-cgp-rustc-misdirected-impls`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-misdirected-impls):
  which types can be a context, and what a provider needs whose impl names the consumer trait.
- [`cargo-cgp-rustc-labels`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-labels):
  the wording of each hop, apart from a dispatch walk's step, which `dispatch_step.rs` in the walk's
  crate names.
