# Lookups that never end

A wiring lookup can lead back to itself, or on to ever larger types. The [walk](walk.md) has to
stop in both, and the tool says which of the two it met. This document explains the guards that
stop the walk, how they tell a lookup that never ends from a long one, and what is said of each.
The rules are functions of `cargo-cgp-walk` over the walk's facts, so its tests run them without a
compiler. The class document on the [wiring cycle](../../../cgp/errors/wiring/wiring-cycle.md) has
the messages from the reader's side. The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui).

## How a walk ends

Each result records how the walk below its node ended (`SubResult.end`):

| `WalkEnd` | What the walk met | What the tool says of an `E0275` |
| --- | --- | --- |
| `Complete` | each branch ran to a cause, or to nothing that it can report | rustc's error stays, or goes when it [follows from another error](#an-overflow-at-a-caret) |
| `GivenUp` | a limit of the walk, without a sign that the lookup grows | rustc's error stays, with its advice to raise the recursion limit |
| `Cut`, `Growing` | requirements that only get larger | `[CGP-E021]` |
| `Cut`, `Cycle` | a requirement that it is already below | `[CGP-E020]` |

**Where two branches end differently, the later row of the table wins** (`WalkEnd::joined_with`).
A cycle explains the failure more exactly than growth does
(`tests/ui/wiring/wiring-cycle/cycle_beside_growing_lookup.rs`). Every end but the first keeps the
node and its ancestors out of [the cache](../cached-dependency-resolution.md#population).

## The guards

These guards stop the walk before it enters a node (`guard_cut`):

- **The cycle guard** stops at a requirement that is among its own ancestors.
- **The growth guard** (`grows_without_end`) stops at a requirement that holds three earlier ones
  of its stage whole, once the trait solver gives up on it or it has gained more than `MAX_GROWTH`
  parts. [The signs of growth](#the-signs-of-growth) explains both conditions.
- **`MAX_SIZE`** stops at any requirement of more parts, whose label would fill the memory.
- **`MAX_DEPTH`** is the backstop, at 256 nodes. Each component of a plain chain takes three of
  them, and a redirect takes one more, so a cause more than about eighty components down [is not
  reached](../../issues/hidden-root-cause.md#open-cases), whatever the recursion limit of the
  crate is. Do not lower the cap casually, since a deeply nested data type reaches its cause tens
  of nodes down. Do not raise it casually either, since the solver runs at every node.

The cycle guard erases lifetimes, and still compares requirements with their `for<'a>`. When a
cycle starts at `for<'a> View<'a>: CanGreet`, the requirement that closes it lacks the `for<'a>`,
so the guard cuts one step later. That step is the context's routing, and no provider is named
(`tests/ui/wiring/wiring-cycle/every_lifetime_context_cycle.rs`).

## The signs of growth

**A requirement holds an earlier one** when parts of it can be left out so that the earlier one
remains, as `Vec<(u8, u8)>` holds `(u8, u8)`. In any endless row of types, one holds an earlier
one (Kruskal's tree theorem), so a lookup without an end shows this sign. The comparison takes a
trait object as a whole, and
[misses growth inside one](../../issues/usability.md#cycles-and-long-lookups). A chain that uses
up a list does not show the sign, however much its other parts grow, since the list gets shorter.
By its size alone it would look endless. The walk would then lose the cause at its end, or the
report would say that it never resolves where rustc rightly asks for a higher recursion limit
(`tests/ui/wiring/wiring-cycle/growing_lookup_that_ends.rs`).

The guard reads the last `GROWTH_WINDOW` requirements of the stage, because a lookup whose parts
take turns holds only the one that is a whole turn back
(`tests/ui/wiring/wiring-cycle/growing_lookup_that_swaps.rs`).

**The sign is not enough alone.** A chain that wraps its value at each step and then ends holds
the earlier requirements too, and the solver answers for it. Asking the solver costs little,
because the walk has just asked it whether the requirement holds. Each further round would cost
another search to the solver's limit, which takes more than a second for some lookups that grow in
two branches.

**The size matters where a requirement beside the larger one fails.** The solver then finds that
failure and does not give up. A type that holds itself twice at each step, as `CanShow<(T, T)>`
does, would double in the label of every step up to the depth cap
(`tests/ui/wiring/wiring-cycle/growing_lookup_that_doubles_beside_missing_field.rs`).

**A stop at `MAX_DEPTH` or `MAX_SIZE` is a cut only with the sign.** A lookup that uses up a long
list reaches these limits too. The walk therefore says that a lookup grows only when the
requirement at the limit holds an earlier one of its stage. Otherwise it gives the lookup up, and
rustc's error stays (`tests/ui/wiring/wiring-cycle/long_lookup_that_doubles.rs`). An endless
lookup need not show the sign at its last step, and then keeps rustc's error as well.

## The rounds of a loop

**A stage tells a requirement from the others of one round** (`Stage`). It is the trait, the
definition of the type that the trait is required of, and whether that type is a provider. The
arguments are left out, since they are what grows.

**Once a guard has stopped in a loop, the walk goes through that loop no third time in a later
branch.** A subtree with a stop is never kept, so a lookup that goes on in two branches would
double the walk at each step, whether it grows
(`tests/ui/wiring/wiring-cycle/growing_lookup_in_two_branches.rs`) or was given up
(`tests/ui/wiring/wiring-cycle/long_lookup_in_two_branches_lacks_a_field.rs`). `KnownLoops`
therefore remembers the providers that the end of the path goes through round after round, and
which of the two ends it had. Where the path has no regular round, the stages that it holds many
times count as the loop. A later node ends in the same way when it is one of these providers and
the path above holds each of them twice. These points follow from that rule:

- The path has to hold the whole loop, and not one provider of it. An aggregate provider can be a
  part of the loop and also stand on every step to another mistake
  (`tests/ui/wiring/wiring-cycle/growing_lookup_through_shared_provider.rs`).
- The causes in a branch without the loop stay, before the growing one and after it
  (`tests/ui/wiring/wiring-cycle/growing_lookup_beside_other_mistakes.rs`).
- A cause that only a third round of a later branch has is
  [left out](../../issues/usability.md#cycles-and-long-lookups) until the growth is fixed.
- The cache is asked first, since a result that is kept costs nothing.
- Such a cut names no lookup. A walk always meets a named cut before it, and keeps the first.
- A loop that was given up once and seen to grow in another branch counts as one that grows.

## The provider that the help names

**The `help` names a provider only when a wiring entry chose it** (`provider_step`): the
requirement above it is the same provider trait on the context, or on a redirect. A provider
inside a higher-order provider is therefore not named
(`tests/ui/wiring/wiring-cycle/dispatcher_cycle.rs`), nor is one behind an aggregate provider,
whose entry names the aggregate
(`tests/ui/wiring/wiring-cycle/growing_lookup_in_aggregate_provider.rs`).

For a cycle, it is the provider whose requirement the cycle guard stopped at. For a lookup that
grows, `growing_lookup` looks for it inside the loop:

- The end of the path to the cut goes through the same traits and providers round after round, and
  `repeating_tail` finds where that part starts. The first requirement there that a later one
  repeats with other types is the one that grows, and the provider just above the later one is
  named. A component or a type that only leads to the loop is therefore not named
  (`tests/ui/wiring/wiring-cycle/growing_lookup_below_another_component.rs`,
  `tests/ui/wiring/wiring-cycle/growing_lookup_from_another_type.rs`).
- The providers of a round are told apart by their whole type here, and not by their stage. A
  provider that itself grows is another one in each round, so the search starts at the first
  requirement of the walk, and
  [can blame a provider above the loop](../../issues/usability.md#cycles-and-long-lookups).
- A provider trait is met on the context, on a redirect, and then on the provider. That is the
  routing of one lookup, and no growth.
- A lookup can grow in its `Self` type (`Vec<u32>: CanShow`, then `Vec<Vec<u32>>: CanShow`), which
  the walk follows by [re-rooting](walk.md#re-rooting-at-another-context). The message then has
  the larger type in place of the requirement
  (`tests/ui/wiring/wiring-cycle/divergent_self_wiring.rs`,
  `tests/ui/wiring/wiring-cycle/divergent_self_wiring_in_two_branches.rs`).
- The impl of a provider is no part of a round. A provider with an impl for the type that leads to
  the loop therefore counts from that type
  (`tests/ui/wiring/wiring-cycle/growing_lookup_of_one_provider.rs`).

## The causes beside a loop

**A cause that the walk finds in another branch comes first, as in rustc's own error.** The error
is then no overflow, and the tool states those causes. A cycle beside it is not mentioned
(`tests/ui/wiring/wiring-cycle/mutual_cycle_with_cause.rs`). Growth gets a note without a code,
``the lookup also grows at every step (`<Larger>`, …)``, since the reader would meet it only once
the causes are fixed
(`tests/ui/wiring/wiring-cycle/growing_lookup_that_doubles_beside_missing_field.rs`).

What the provider of a growing lookup lacks fails again for every larger type. Two rules keep the
first of these alone:

- **The shortest route:** where a lookup below a node grows or was given up, the walk keeps the
  shortest route to each cause, so the tree shows the first step alone
  (`tests/ui/wiring/wiring-cycle/growing_lookup_beside_missing_field.rs`,
  `tests/ui/wiring/wiring-cycle/growing_lookup_beside_mistyped_field.rs`).
- **The first round:** a bound such as `T: IsNamed` fails for each larger type, and each failure
  is another cause. The seed of the walk leaves a cause out where an earlier round of the lookup
  has one on the same trait (`first_round_causes`,
  `tests/ui/wiring/wiring-cycle/growing_lookup_lacks_a_trait_at_each_step.rs`).

These points belong to the second rule:

- Each cause keeps the trait that it is about and the stages of its route, since the types are
  gone after the walk. The rounds are counted at the seed, because the walk learns a loop only
  where it stops, after it has found the causes above.
- A cause that comes back unchanged in another round does not grow, so it stays. A field that only
  the larger types read would otherwise pass for a repeat of the first field, since both are about
  `HasField` (`tests/ui/wiring/wiring-cycle/growing_lookup_lacks_another_field_later.rs`).
- A lookup that was given up keeps all its causes, since each can be about another item of a list.
- What is left out can still be
  [another mistake](../../issues/usability.md#cycles-and-long-lookups), so the block says that the
  lookup grows. `SubResult.growing` holds the first larger requirement for that note. It is apart
  from the end of the walk, because a cycle in another branch wins there. Without a name for what
  grows, there is no note, and nothing is left out.

## An overflow at a caret

**The reason of an `E0275` decides what the tool does with it, and its text does not say it.** With
the next-generation solver, rustc writes the same message for a lookup that loops and for one that
has two possible answers, as beside a key that does not resolve. `explain_overflow` therefore finds
the requirement that the overflow is about, and walks it for the reason alone.

### The requirement behind an overflow

**The walk starts at the requirement that rustc's message is about, whatever the use is.** The first
of these that gives one decides:

1. **The `check_components!` entry at the caret.** The message names its component by the key alone.
2. **The `#[check_providers]` entry at the caret whose bound the message has,** as
   `GreetHello: IsProviderFor<GreeterComponent, App>`. All entries of one attribute are at one
   place, and two of them can be for one component with other parameters, so the whole bound is
   compared (`tests/ui/wiring/unresolved-wiring-name/checked_providers_beside_misspelled_key.rs`).
3. **The bound in the message** (`named_obligation`), for a consumer trait, or the trait of a
   `#[cgp_fn]` or a `#[cgp_module]`. It has no parameters, and its type has a table of its own. This
   covers every use that gives such a bound, as an argument
   (`tests/ui/wiring/wiring-cycle/use_context_cycle_function_argument.rs`) or a `where` clause
   (`tests/ui/wiring/wiring-cycle/use_context_cycle_where_clause.rs`). The message on an abstract
   type counts as well, as `<App as HasErrorType>::Error == _`
   (`tests/ui/wiring/unresolved-wiring-name/type_statement_not_imported_called.rs`).
4. **The method call at the caret,** for a trait with parameters or an instance of a generic table,
   which no list of candidates holds. The call's trait has to be the one in the message, which can
   also be on an associated type of it, as `<App as CanMake<u8>>::Output == _`
   (`tests/ui/wiring/unresolved-wiring-name/generic_output_called_beside_misspelled_key.rs`). Its
   context comes from the message where a table prints so, since the receiver can be a pointer to it
   (`tests/ui/wiring/wiring-cycle/use_context_cycle_call_through_pointer.rs`).

These rules keep the start from being a guess:

- **Texts are compared as rustc prints them.** rustc writes the module where two items share a name,
  so the text tells them apart
  (`tests/ui/wiring/wiring-cycle/cycle_of_one_of_two_same_named_traits.rs`). When several candidates
  print alike, none counts.
- **Lifetimes are erased first,** since they do not choose the wiring
  (`tests/ui/wiring/wiring-cycle/use_context_cycle_check_with_lifetime.rs`). A type with `'static`
  in the message prints in another way than the erased type, and is not found.

### The reason of an overflow

`SubResult::overflow_reason` gives the reason, and the first that applies decides:

1. **A cut: the lookup never resolves** (`OverflowReason::NeverResolves`). This comes first, so a
   real cycle beside an unresolved name keeps its message
   (`tests/ui/wiring/wiring-cycle/cycle_beside_unresolved_key.rs`).
2. **A complete walk that found no cause and ended at a `{type error}`: the overflow follows from
   that error** (`OverflowReason::FollowsFromError`). [One branch](walk.md#ending-a-branch-early)
   with such an end is enough. The resolver drops the overflow, since the compiler makes such a type
   only once it has an error to report
   (`tests/ui/wiring/unresolved-wiring-name/required_component_key_misspelled.rs`). A mistake behind
   that type shows once the name is right.
3. **Anything else gives no reason.** The resolver then asks [the record of
   names](../reshapes/wiring-names.md#what-an-entry-leaves-open), which can still drop the overflow.
   Otherwise, rustc's words stay.

### The message of an endless lookup

A cut changes the diagnostic in these places:

- **The headline** names the consumer trait. At a check, this is the trait of the entry. At any
  other use, it is the trait as rustc wrote it, which can know more of the arguments, as
  `CanShow<i32>` for `app.show(5)`. The `help` names each trait of the loop with its own module
  where another item has its name (`tests/ui/wiring/wiring-cycle/same_named_component_cycle.rs`).
- **The note on the generated `__Check…` trait goes,** and so does rustc's advice to raise the
  recursion limit, which no limit satisfies.

**Only a consumer trait gets the headline,** by its definition and not by its name, so a component
that is named like one of CGP's own is explained as well
(`tests/ui/wiring/wiring-cycle/use_context_cycle_check_of_shared_name.rs`). For a requirement on the
trait of a `#[cgp_fn]` or a `#[cgp_module]`, on an associated type, or at an entry of
`#[check_providers]`, an endless lookup [keeps rustc's
words](../../issues/usability.md#cycles-and-long-lookups).

**rustc's words also stay in these cases:**

- The walk was given up, or ran to its end at a cause. Where it ended at a bound, the evaluation of
  the bound overflowed itself, and a root cause cannot state that truly
  (`tests/ui/wiring/wiring-cycle/cross_context_cycle_reuse_distinct.rs`). For that reason the
  resolver takes no `E0275`.
- The requirement holds a type parameter, whose wiring the walk cannot read
  (`tests/ui/wiring/wiring-cycle/generic_check_cycle.rs`).
- [The message names no requirement that the tool
  reads](../../issues/usability.md#cycles-and-long-lookups), such as one on a whole type.

## Known issues

- **A provider that grows in two branches takes the tool many seconds.** Severity: low.
  Confidence: confirmed. For a `Wrap<P>` that requires both `Wrap<(P, L)>` and `Wrap<(P, R)>` to
  provide the same trait, the report is right and takes 16 seconds. Each question to the solver
  goes to its limit there. A fix starts with a measurement of the questions in
  `grows_without_end`. No fixture shows it.
