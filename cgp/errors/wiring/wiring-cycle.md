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
[`#[derive_dispatch]`](../../reference/attributes/derive_dispatch.md#known-limitations) records.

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

rustc stops at this cycle when it meets the same requirement again. A lookup that grows runs to the
recursion limit instead, and so do some cycles, such as that of a dispatcher wired for the type
that it dispatches. These come with a `help:` to raise the limit, which does not apply, since
neither ends at any depth. [Overflows](../rust-codes.md#overflows) tells them from a long lookup,
which does end.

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
learns by walking the consumer obligation of the check entry, or of the method call, at the caret.
A walk that meets an obligation among its own ancestors is a cycle. The headline keeps the `E0275`
code but reads
``[CGP-E020] the wiring for the consumer trait `CanGreet` on context `Person` never resolves, because the lookup leads back to itself``.
The tool drops the `__CheckPerson` note, and any advice of rustc to raise the recursion limit, and
keeps the caret on the `GreeterComponent` entry inside the check block. A `help:` names the
provider whose requirement closes the loop:
``wire a provider in place of `UseContext`, which provides `Greeter` for `Person` by requiring `CanGreet` on `Person` again``.
Where raw `rustc` hands you an overflow depth and a chain to decode, the tool states that the
lookup loops and which provider closes it.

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

Any overflow the walk does not cut keeps rustc's wording and notes. One is that of a long lookup
which ends, where rustc's advice to raise the recursion limit is right
([`growing_lookup_that_ends`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/growing_lookup_that_ends.rs)).
When the last provider of such a lookup lacks a field, nothing in the output names the field
([`long_lookup_that_lacks_a_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/long_lookup_that_lacks_a_field.rs)).
A walk that stops at a bound instead of a cut means that bound's own evaluation overflowed, which
no root cause states truly, so the tool names none: in
[`cross_context_cycle_reuse_distinct`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/cross_context_cycle_reuse_distinct.rs)
a cycle runs through a plain trait bound on another context, whose blanket impl the walk does not
follow. An overflow that follows from an unresolved name in the context's wiring, rather than from
the wiring itself, is the other case: its walk ends with neither cut, and the earlier error on the
name stays the one to fix. It is an `E0425`, or an `E0433` for a module or a crate in a path. A
real cycle beside such a name is still a cycle, since the walk does not descend the `{type error}`
the name leaves
([`type_error_in_wiring`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/type_error_in_wiring.rs)).

The tool does more than restate the overflow when a cycle is tangled with a recoverable cause, and
this is where its cycle guard earns its keep. In
[`mutual_cycle_with_cause`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/mutual_cycle_with_cause.rs)
(`ProviderA` depends on `CanB`, `ProviderB` depends back on `CanA`, walked alongside a genuinely
missing `width` field) the resolver cuts the `CanA → CanB → CanA` loop and follows the other branch
to the leaf, leading with `` [CGP-E001] missing field `width` on `App` `` over a
`` root cause: [CGP-E110] missing field `width` on `App` `` dependency tree (`[CGP-E101]`
consumer-impl hop → `[CGP-E102]` provider-impl hop → `[CGP-E104]` `HasWidth` hop → the leaf). The
cycle is not the headline; the concrete cause reachable down the non-cyclic branch is. Beside a
field of the wrong type, rustc reports the field and not the overflow, as an `E0271`. The tool
states it as `[CGP-E004]`, and neither output mentions the cycle
([`cycle_beside_mistyped_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/cycle_beside_mistyped_field.rs)).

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
