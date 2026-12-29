# Wiring cycle

A delegation chases its own tail (a component wired to a provider whose resolution routes back to
that same component) so when the wiring is forced through a check the trait solver overflows with
`E0275`.

## What triggers it

The classic cycle is delegating a component to
[`UseContext`](../../reference/providers/use_context.md) when the context's only implementation of
that component *is* that delegation. `UseContext` implements the provider trait by routing back
through the context's own consumer-trait impl, but that consumer impl exists only via this
delegation to `UseContext`, so resolving the provider trait requires resolving the consumer trait,
which requires the provider trait again.

```rust
#[cgp_component(Greeter)]
pub trait CanGreet {
    fn greet(&self);
}

#[derive(HasField)]
pub struct Person { pub name: String }

// Person's only source of CanGreet is this delegation to UseContext, which
// resolves back to CanGreet: a cycle with no terminating provider.
delegate_components! {
    Person {
        GreeterComponent: UseContext,
    }
}
```

CGP lowers the wiring faithfully and cannot see that the delegation is self-referential without a
whole-program view, so it accepts the entry and defers the failure to the compiler. A mutual cycle
between two components that each delegate through the other fails the same way, unless another
branch of the resolution also has a real missing dependency. Then plain `rustc` reports that
dependency's `E0277` instead of an overflow.

A lookup that grows without ever repeating overflows the same way, though no obligation recurs. A
provider of `CanShow<T>` that requires `CanShow<Vec<T>>` of its context asks for `CanShow<Vec<T>>`,
then `CanShow<Vec<Vec<T>>>`, and so on without end.

An enum holding itself through `Box` loops the same way under
[`UseDispatch`](../../reference/providers/use_dispatch.md) when its boxed payload's provider is
generic over the context. `EvalNegate` serves `Box<Expr>` for any context that can evaluate `Expr`.
`UseDispatch`'s bound for `Expr` therefore asks for itself again through the `Negate` variant.
Stable rustc reports
`` overflow evaluating the requirement `App: IsProviderFor<EvaluatorComponent, App, Expr>` ``. A
provider written for the concrete context ends the loop, as
[`#[derive_dispatch]`](../../reference/attributes/derive_dispatch.md#known-issues) records.

## The raw diagnostic

This section describes what plain `cargo check` prints, the fallback when `cargo-cgp` is not on
hand; [How cargo-cgp presents it](#how-cargo-cgp-presents-it) below covers the readable form. How
the cycle surfaces depends on how it is exercised, and the two shapes are very different. Forcing
the wiring through a [`check_components!`](../../reference/macros/check_components.md) drives the
solver directly into the loop, and it overflows with **`E0275`**, "overflow evaluating the
requirement `Person: IsProviderFor<GreeterComponent, Person>`", followed by a note chain that *names
the cycle*: `Person` to implement `Greeter<Person>`, then `CanGreet`, then `UseContext` to implement
`IsProviderFor<GreeterComponent, Person>`, then back into `CanUseComponent<GreeterComponent>`. The
loop is visible in the chain. That is stable's output: the nightly `cargo-cgp` pins overflows one
step earlier, on the check's `Person: CanUseComponent<GreeterComponent>`, and prints no chain.

Exercised instead by a plain method call on the context, the same cycle does *not* overflow: the
method probe treats the unresolvable requirement as simply unsatisfied and reports a
[hidden `E0599`](../hidden/unsatisfied-dependency.md) (`no method named` on stable) with no hint that
a cycle is the reason. So a wiring cycle is `E0275` when checked and a hidden `E0599` when called, and
only the checked form actually reveals the cause.

The [`E0275`](../error_codes/e0275.md) itself is ordinary `rustc` behavior. The trait solver follows
a requirement's supporting bounds only to a bounded depth (the
[default `recursion_limit` is 128](https://doc.rust-lang.org/reference/attributes/limits.html)) and
raises `E0275` when it exceeds that depth without resolving, appending its standard
`help: consider increasing the recursion limit`. That advice suits a merely *deep* obligation, but a
true cycle never terminates at any depth, so the limit here is only ever hit, never cleared; the
suggestion does not apply and should be read past. This is why the cycle must be exercised through a
check to surface at all: the overflow is computed only when the solver is driven into the loop, and
`#[cgp_component]`'s blanket impl otherwise lets the method probe abandon the requirement as
unsatisfied without ever entering it.

## Where the root cause is

The cause (the cycle) is **present in the checked (`E0275`) form** and readable from the note chain:
the requirement that overflows and the intervening `Greeter<Person>` / `CanGreet` / `UseContext`
notes together trace the loop, so the participants (the component, the consumer trait, and
`UseContext`) are all named. What the diagnostic does *not* state is the remedy. In the hidden
(`E0599`) form the cause is absent, exactly as for any
[hidden unsatisfied dependency](../hidden/unsatisfied-dependency.md), which is itself a reason to
reach for a check when a `UseContext` wiring is suspect.

## How cargo-cgp presents it

`cargo-cgp` recognizes the overflow and rewrites it by how the lookup never resolves, which it
learns by walking the consumer obligation of the check entry, or of the method call, at the caret. A walk that meets an obligation among its
own ancestors is a cycle. The headline keeps the `E0275` code but reads
``[CGP-E020] the wiring for the consumer trait `CanGreet` on context `Person` never resolves, because the lookup leads back to itself``.
The tool drops the `__CheckPerson` note and rustc's advice to raise the recursion limit, and keeps
the caret on the `GreeterComponent` entry inside the check block. A `help:` names the provider whose
requirement closes the loop:
``wire a provider in place of `UseContext`, which provides `Greeter` for `Person` by requiring `CanGreet` on `Person` again``.
Where raw `rustc` hands you an overflow depth and a chain to decode, the tool states that the lookup
loops and which provider closes it.

A check that carries a generic parameter keeps rustc's `E0275`, because the walk cannot read its
wiring under an empty parameter environment.

The `help:` names a provider only when a wiring entry chose it, on the context or through a
redirect. An `open` error route that raises its own `String` through `DebugError` reads as a cycle
that `DebugError` closes
([`debug_error_string_cycle`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/debug_error_string_cycle.rs)).
A loop that closes inside a higher-order provider has no such entry: a dispatcher wired as the entry
for the type it dispatches routes each variant back to the context through its inner `UseContext`,
so that block's `help:` says only to wire a provider that does not require the consumer trait it
provides
([`dispatcher_cycle`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/dispatcher_cycle.rs)).
A loop in the wiring of a context that a provider requires as `for<'a> View<'a>: CanGreet` gets the
same general `help:`
([`every_lifetime_context_cycle`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/every_lifetime_context_cycle.rs)).
In a loop through several entries, the `help:` names the provider whose requirement closes the loop
where the walk met it, and a change of another entry can end the loop too. The other block of
`dispatcher_cycle` names `EvalAdd`. A provider for `Plus<Expr>` that is written for `Interp` alone
ends the loop in its place, and so does a wrapper provider for the dispatched type's entry.

The growing `CanShow<Vec<T>>` lookup has its own code. The walk meets ever larger requirements and
no repeat, so the headline is `[CGP-E021]` and reads
``… never resolves, because the lookup grows at every step (`CanShow<Vec<u32>>`, …)``, naming the
first larger requirement, and the `help:` names `ShowNested` as the provider whose requirement
grows. The tool drops the recursion-limit advice here too, since no limit ends a lookup that grows.
The checked component need not be the one that grows. The headline then keeps the checked trait, and
the larger requirement and the `help:` are those of the lookup below it
([`growing_lookup_below_another_component`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_below_another_component.rs)).
A lookup can also grow in the type the consumer trait is required of: a provider of `CanShow` that
requires `Vec<Self>: CanShow`, wired for `u32` and every `Vec<T>`, asks for `Vec<u32>`, then
`Vec<Vec<u32>>`. The walk follows each `Vec<…>` as a context, since it carries wiring, so the same
`[CGP-E021]` names the first larger type, `` (`Vec<u32>`, …) ``, and the `help:` names the provider
that requires `CanShow` of it
([`divergent_self_wiring`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/divergent_self_wiring.rs)).

Where the provider of a growing lookup lacks something else, that comes first, as rustc's own error
does. The block states the missing field or bound for the first type alone, although every larger
type lacks it too, and a note says that
``the lookup also grows at every step (`CanShow<Vec<u8>>`, …)``
([`growing_lookup_lacks_a_trait_at_each_step`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_lacks_a_trait_at_each_step.rs)).
What does not grow with the lookup is listed too, such as a field that only the larger types read
([`growing_lookup_lacks_another_field_later`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_lacks_another_field_later.rs)).

What only leads to the loop is not named. If the provider of `CanShow<Pair>` requires a growing
`CanShow<Vec<u8>>`, the `help:` names the provider for `Vec<u8>`, whose requirement grows, and not
the one for `Pair`
([`growing_lookup_from_another_type`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_from_another_type.rs)).
Where one provider serves both types, the `help:` names it by its requirement for `Pair`
([`growing_lookup_of_one_provider`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_of_one_provider.rs)).
A context that forwards the component to an aggregate provider gets a `help:` that names no
provider, since its entry names the aggregate
([`growing_lookup_in_aggregate_provider`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_in_aggregate_provider.rs)).

Any overflow the walk does not cut keeps rustc's wording and notes. A walk that stops at a bound
instead of a cut means that bound's own evaluation overflowed, which no root cause states truly, so
the tool names none: in `cross_context_cycle_reuse_distinct` a cycle runs through a plain trait
bound on another context, whose blanket impl the walk does not follow. An overflow that follows from
an unresolved name in the context's wiring, rather than from the wiring itself, is the other case:
its walk ends with neither cut, and the earlier `E0425` stays the error to fix. A real cycle beside
such a name is still a cycle, since the walk does not descend the `{type error}` the name leaves
([`type_error_in_wiring`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/type_error_in_wiring.rs)).

The tool does more than restate the overflow when a cycle is tangled with a recoverable cause, and
this is where its cycle guard earns its keep. In `mutual_cycle_with_cause` (`ProviderA` depends on
`CanB`, `ProviderB` depends back on `CanA`, walked alongside a genuinely missing `width` field) the
resolver cuts the `CanA → CanB → CanA` loop and follows the other branch to the leaf, leading with
`` [CGP-E001] missing field `width` on `App` `` over a
`` root cause: [CGP-E110] missing field `width` on `App` `` dependency tree (`[CGP-E101]`
consumer-impl hop → `[CGP-E102]` provider-impl hop → `[CGP-E104]` `HasWidth` hop → the leaf). The
cycle is not the headline; the concrete cause reachable down the non-cyclic branch is.

Reached by a method call instead of a check, the cycle reads the same. On the nightly `cargo-cgp`
pins, the call overflows on the consumer trait itself (`Person: CanGreet`), where stable prints the
hidden `E0599`. The tool walks the call's consumer obligation as it walks a check entry's, so the
block is the same `[CGP-E020]`, with the caret on the method name and the same `help:`. A check
and a call of the same loop print one block, at the check, since the call's states the same cause. A growing lookup reached by a call is `[CGP-E021]` the same way. The codes are defined in
the [cargo-cgp error-code catalog](../../../cargo-cgp/error-code.md).

## Resolving it

Break the cycle by wiring the component to a concrete provider that terminates the lookup rather
than routing back to the context. `UseContext` is only safe as the *inner* provider of a
higher-order provider or where the context supplies the component through some other impl;
delegating a component's sole implementation to `UseContext` is always a cycle. A provider that
re-enters the context for the very type it provides, such as `DebugError` for `String`, needs a
replacement that produces the value itself, and a lookup that grows needs a provider whose
requirement stays at a fixed type. Raising `#![recursion_limit = "…"]` is the wrong fix, because
neither shape terminates at any depth, so no limit is high enough. It is the right fix only for a
lookup that ends, such as one that takes a long list apart item by item.

## Backing fixtures

- [`wiring/wiring-cycle/generic_check_cycle.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/generic_check_cycle.rs):
  a cycle under a check that carries a generic parameter, which keeps rustc's `E0275`.
- [`wiring/wiring-cycle/use_context_cycle.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/use_context_cycle.rs):
  a component wired to `UseContext` with no terminating provider, forced through a
  `check_components!`; its `.rust.stderr` pins the raw `E0275` overflow as the pinned nightly prints
  it, on `Person: CanUseComponent<GreeterComponent>` with no note chain (stable overflows on
  `Person: IsProviderFor<GreeterComponent, Person>` and prints the `Greeter<Person>` → `CanGreet` →
  `UseContext` chain), and its `.cgp.stderr` the `[CGP-E020]` "leads back to itself" rewrite with
  the chain dropped, the caret held on the `GreeterComponent` entry, and a `help:` naming
  `UseContext`.
- [`wiring/wiring-cycle/use_context_cycle_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/use_context_cycle_call.rs):
  the same wiring reached by a method call, an `E0275` on `Person: CanGreet` that the tool rewrites
  to the same `[CGP-E020]` with the `help:` naming `UseContext`, the caret on the method name.
- [`wiring/wiring-cycle/use_context_cycle_call_module_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/use_context_cycle_call_module_trait.rs):
  the same call where another module declares a trait of the same name, so the `E0275` is on
  `Person: greeting::CanGreet`; the tool prints the same `[CGP-E020]`, with the trait's module.
- [`wiring/wiring-cycle/same_named_component_cycle.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/same_named_component_cycle.rs):
  a cycle found by a check, in a component that shares its name with another one; the headline and
  the `help:` name both of its traits with their module.
- [`wiring/wiring-cycle/same_named_component_growing_lookup.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/same_named_component_growing_lookup.rs):
  a growing lookup in such a component; the `[CGP-E021]` names the larger requirement with its
  module too.
- [`wiring/wiring-cycle/use_context_cycle_check_and_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/use_context_cycle_check_and_call.rs):
  the same wiring reached by a check and a call; the compiler reports both overflows, and the tool
  prints one `[CGP-E020]` at the check entry, dropping the call's as a repeat of the same mistake.
- [`wiring/wiring-cycle/debug_error_string_cycle.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/debug_error_string_cycle.rs):
  an `open` error raiser routing `String` to `DebugError`, which raises through
  `CanRaiseError<String>` again; a `[CGP-E020]` whose `help:` names `DebugError`.
- [`wiring/wiring-cycle/type_error_in_wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/type_error_in_wiring.rs):
  the same cycle beside a wiring value naming an unresolved type; still a `[CGP-E020]` naming
  `DebugError`, beside the `E0433` for the type.
- [`wiring/wiring-cycle/dispatcher_cycle.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/dispatcher_cycle.rs):
  a dispatcher wired as the entry for the type it dispatches; two `[CGP-E020]` blocks, one whose
  `help:` names `EvalAdd` and one whose loop closes at the dispatcher's inner `UseContext`, so its
  `help:` names no provider.
- [`wiring/wiring-cycle/dispatch_self_containing_generic_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/dispatch_self_containing_generic_provider.rs):
  a self-containing enum dispatched through `UseDispatch`, whose boxed payload's provider is generic
  over the context; `[CGP-E020]`, whose `help:` names `EvalNegate`.
- [`wiring/wiring-cycle/mutual_cycle_with_cause.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/mutual_cycle_with_cause.rs):
  a two-component cycle (`ProviderA` ↔ `ProviderB`) walked alongside a genuinely missing `width`
  field; its `.rust.stderr` is not an overflow but a raw `E0277` on
  `DoA: IsProviderFor<ProviderAComponent, App>`, and its `.cgp.stderr` shows the resolver's cycle
  guard cutting the loop and leading with `[CGP-E001]` over a
  `` root cause: [CGP-E110] missing field `width` `` tree, the cause down the non-cyclic branch
  rather than the cycle.
- [`wiring/wiring-cycle/cycle_beside_mistyped_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/cycle_beside_mistyped_field.rs):
  a two-component cycle beside a field of the wrong type; rustc's `E0271` is about the field, and
  the tool states it as `[CGP-E004]` with the cycle cut.
- [`wiring/wiring-cycle/cycle_cut_rechecked.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/cycle_cut_rechecked.rs):
  the same cycle with both components checked, which merge into one `[CGP-E001]` block over the
  `width` tree; the check of `CanB` resolves only because the resolver does not reuse the subtree
  the first walk cut.
- [`wiring/wiring-cycle/cross_context_cycle_reuse.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/cross_context_cycle_reuse.rs):
  a cycle through two contexts (`Inner`'s provider needs `Outer: Linked`, which needs `Outer: CanM`,
  whose provider needs `Inner: CanN`) beside a missing `name` field; `Outer`'s tree keeps only the
  field, because the resolver does not reuse `Inner`'s cached subtree where it would repeat
  `Outer: Linked`.
- [`wiring/wiring-cycle/every_lifetime_context_cycle.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/every_lifetime_context_cycle.rs):
  a cycle in the wiring of `View`, which a provider requires as `for<'a> View<'a>: CanGreet`; the
  `help:` names no provider.
- [`wiring/wiring-cycle/divergent_wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/divergent_wiring.rs):
  the growing `CanShow<Vec<T>>` lookup above; its `.rust.stderr` pins the raw `E0275` and its
  `.cgp.stderr` the `[CGP-E021]` rewrite, with a `help:` naming
  `ShowNested`.
- [`wiring/wiring-cycle/divergent_wiring_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/divergent_wiring_call.rs):
  the same growing lookup reached by a method call, an `E0275` on `App: CanShow<u32>` that the tool
  rewrites to the same `[CGP-E021]`, dropping rustc's recursion-limit advice.
- [`wiring/wiring-cycle/cross_context_cycle_reuse_distinct.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/cross_context_cycle_reuse_distinct.rs):
  the two-context cycle with errors that share no cause, so `Outer`'s tree shows only its missing
  `name` field, pinning that the resolver does not reuse a cached subtree that would repeat an
  ancestor; `Inner`'s overflow, which the walk does not cut, keeps rustc's wording.
- [`wiring/wiring-cycle/cycle_beside_growing_lookup.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/cycle_beside_growing_lookup.rs):
  a provider whose requirements both grow and loop through `UseContext`, rewritten to the
  `[CGP-E020]` cycle, since a cycle explains the lookup more exactly than its growth.
- [`wiring/wiring-cycle/divergent_self_wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/divergent_self_wiring.rs):
  a lookup that grows in the type `CanShow` is required of (`Vec<u32>`, then `Vec<Vec<u32>>`),
  rewritten to `[CGP-E021]` naming the first larger type, with a `help:` naming `ShowWrapped`.
- [`wiring/wiring-cycle/growing_lookup_below_another_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_below_another_component.rs):
  the growing `CanShow<Vec<T>>` lookup required by another component's provider; the `help:` names
  `ShowNested`, whose requirement grows.
- [`wiring/wiring-cycle/growing_lookup_from_another_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_from_another_type.rs):
  a growing lookup that the provider of another type requires; the `help:` names the provider whose
  requirement grows, and not the one that leads to it.
- [`wiring/wiring-cycle/growing_lookup_of_one_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_of_one_provider.rs):
  the same where one provider serves both types; the `help:` names it by its requirement for the
  first type.
- [`wiring/wiring-cycle/growing_lookup_of_two_components.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_of_two_components.rs):
  a lookup that grows through two components below a third; the `help:` names the provider that
  requires the larger type.
- [`wiring/wiring-cycle/growing_lookup_along_a_path.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_along_a_path.rs):
  the growing lookup on a context that wires its components by the paths of a namespace.
- [`wiring/wiring-cycle/growing_lookup_in_aggregate_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_in_aggregate_provider.rs):
  the growing lookup wired through an aggregate provider; the `help:` names no provider, since the
  context's entry names the aggregate.
- [`wiring/wiring-cycle/growing_lookup_beside_missing_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_beside_missing_field.rs):
  the growing lookup whose provider also reads a field that the context lacks; the `[CGP-E001]`
  names the field once, and a note says that the lookup grows.
- [`wiring/wiring-cycle/growing_lookup_beside_mistyped_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_beside_mistyped_field.rs):
  the same with a field of another type, as `[CGP-E004]`.
- [`wiring/wiring-cycle/growing_lookup_in_two_branches.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_in_two_branches.rs):
  a provider that requires both `CanShow<Vec<T>>` and `CanShow<Option<T>>`; the `[CGP-E021]` names
  the first.
- [`wiring/wiring-cycle/growing_lookup_in_two_branches_beside_missing_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_in_two_branches_beside_missing_field.rs):
  the same provider, which also reads a missing field; the `[CGP-E001]` names the field.
- [`wiring/wiring-cycle/growing_lookup_beside_other_mistakes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_beside_other_mistakes.rs):
  the same growing lookup before a type without an entry and one whose provider lacks a field;
  both are reported, with the note on the growth.
- [`wiring/wiring-cycle/growing_lookup_through_shared_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_through_shared_provider.rs):
  the same, where one aggregate provider stands on the growing lookup and on the way to the
  missing field.
- [`wiring/wiring-cycle/divergent_self_wiring_in_two_branches.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/divergent_self_wiring_in_two_branches.rs):
  a lookup that grows in the type `CanShow` is required of, by a `Vec` and by an `Option` of it.
- [`wiring/wiring-cycle/growing_lookup_that_doubles.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_that_doubles.rs):
  a provider of `CanShow<T>` that requires `CanShow<(T, T)>`; the `[CGP-E021]` names
  `CanShow<(u8, u8)>`.
- [`wiring/wiring-cycle/growing_lookup_that_doubles_beside_missing_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_that_doubles_beside_missing_field.rs):
  the same, whose provider also reads a missing field; the `[CGP-E001]` names the field.
- [`wiring/wiring-cycle/growing_lookup_that_swaps.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_that_swaps.rs):
  a lookup in two branches that swaps the two parts of its type at every step, so that each
  requirement holds the one from two steps before.
- [`wiring/wiring-cycle/growing_lookup_that_ends.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_that_ends.rs):
  a lookup that grows while it uses up a list of sixty, and ends; rustc's `E0275` stays, with its
  advice to raise the recursion limit.
- [`wiring/wiring-cycle/long_lookup_beside_deep_requirement.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/long_lookup_beside_deep_requirement.rs):
  the same beside code that goes past the recursion limit itself; rustc's warning on that code
  stays.
- [`wiring/wiring-cycle/long_lookup_that_lacks_a_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/long_lookup_that_lacks_a_field.rs):
  a lookup that uses up a list of seventy and ends in a provider that lacks a field; rustc's `E0275`
  stays, and does not name the field (`hidden`).
- [`wiring/wiring-cycle/long_lookup_in_two_branches_lacks_a_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/long_lookup_in_two_branches_lacks_a_field.rs):
  the same where each step asks for the rest of the list in two branches; the field shows once the
  recursion limit is raised (`hidden`).
- [`wiring/wiring-cycle/long_lookup_that_doubles.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/long_lookup_that_doubles.rs):
  a lookup that uses up such a list while its state doubles, and ends; rustc's `E0275` stays, with
  its advice to raise the recursion limit.
- [`wiring/wiring-cycle/growing_lookup_lacks_a_trait_at_each_step.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_lacks_a_trait_at_each_step.rs):
  a growing lookup whose every larger type lacks a trait too; the output names the first type alone,
  with the note on the growth.
- [`wiring/wiring-cycle/growing_lookup_lacks_another_field_later.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_lacks_another_field_later.rs):
  a growing lookup whose first type reads one missing field, and whose larger types read another;
  the headline names both.
- [`wiring/wiring-cycle/growing_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_provider.rs):
  a higher-order provider that requires a larger one of its own kind; the first larger type is the
  provider `Repeat<Repeat<()>>`.
- [`wiring/wiring-cycle/glob_reexported_provider_cycle.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/glob_reexported_provider_cycle.rs):
  a provider reached through glob re-exports of private modules, named in a cycle's help.
- [`wiring/wiring-cycle/glob_reexported_provider_name_shared.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/glob_reexported_provider_name_shared.rs):
  two providers named `EvalAdd`, one glob-imported, each named in a cycle's help.

## Related

- [Unsatisfied dependency (hidden)](../hidden/unsatisfied-dependency.md): the `E0599` shape the same
  cycle takes when exercised by a method call instead of a check.
- [Namespace inheritance cycle](namespace-inheritance-cycle.md): the sibling `E0275` cycle through
  circular namespace inheritance rather than `UseContext` delegation. Stable `rustc` reports that
  one at the namespace definitions, where this one waits for a check.
- [Conflicting wiring](conflicting-wiring.md), [Orphan-rule violation](orphan-rule.md),
  [Unconstrained generic](unconstrained-generic.md): the sibling structural classes.
- [`UseContext`](../../reference/providers/use_context.md): the provider whose misuse most often
  causes the cycle.
- [Debugging CGP compile errors](../../guides/debugging.md): the `E0275` entry in the decoder.
