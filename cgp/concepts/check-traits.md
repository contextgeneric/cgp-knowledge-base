# Check traits

Check traits are compile-time assertions that a context's CGP wiring is complete. They report a
missing dependency beside the wiring, and name it, where a method call on the same context can hide
it.

## Why CGP wiring is lazy

CGP wiring is lazy: recording that a context delegates a component to a provider does not verify
that the provider can actually satisfy that component. When a context's delegation table maps
`AreaCalculatorComponent` to some provider, the type system accepts the
[`DelegateComponent`](../reference/traits/delegate_component.md) entry on its own terms: it stores
"this key points to this provider" as an associated type and asks no further questions. Whether that
provider's own `where` bounds hold for this particular context is simply not checked at the point of
delegation. The check is deferred until something downstream tries to *use* the component, which is
the first moment the compiler is forced to evaluate the provider's bounds against the concrete
context.

This laziness is what makes CGP composable, but it has a cost: a context can look fully wired and
still be broken. Every entry compiles, the struct compiles, the whole module compiles, and then the
first call to a consumer trait method fails, often far from the wiring that caused it. A missing
`name` field, a missing abstract type, an unsatisfied transitive bound three providers deep: none of
these surface where the mistake was made.

## What a method call hides

**On stable Rust, a method call on a context with broken wiring does not say what is missing.** Take
a `GreetHello` provider that reads a `name` field, and a `Person` that has none. The call
`person.greet()` fails with an `E0599`. Its notes name `Person: CanGreet` and
`Person: Greeter<Person>`, and stop there, so the field does not appear at all. rustc looks up a
method here, and does not say which `where` bound of a blanket impl failed. The
[hidden unsatisfied dependency](../errors/hidden/unsatisfied-dependency.md) class describes the
output, and what the nightly that [`cargo-cgp`](../../cargo-cgp/reference/usage.md) pins adds to it.

## What a check adds

A check trait is a dummy trait whose supertrait is the requirement being asserted. The hand-written
form is plain Rust:

```rust
trait CanUsePerson: CanGreet {}
impl CanUsePerson for Person {}
```

The empty impl compiles exactly when `Person: CanGreet` holds. Otherwise, the error stands at this
line, which can be beside the wiring, and it names the missing `name` field. The compiler has to
prove a bound here instead of looking up a method, so it reports the requirement that failed. A
function with the bound `T: CanGreet` that is called with a `Person` gives the same detail.

**The error reaches the field because of
[`IsProviderFor`](../reference/traits/is_provider_for.md).** A provider trait has two impls that
could apply to a provider: the provider's own, and the generated one that reads a wiring table.
Where stable Rust cannot choose between them, it stops at the provider trait. `IsProviderFor` is a
supertrait of every provider trait, with one impl for each provider that repeats the provider's
`where` bounds. So the compiler follows it, and reports the bound that failed. Without the marker,
stable Rust loses the cause once one provider requires another.

The marker also travels with the wiring.
[`delegate_components!`](../reference/macros/delegate_components.md) writes an `IsProviderFor` impl
beside each table entry that forwards to the chosen provider's, which the generated impl that reads
the table requires. That is how a check on a context reaches the provider its entry names; [consumer
and provider traits](consumer-and-provider-traits.md) describes the requirement in the lookup's
blanket impl.

**[`CanUseComponent`](../reference/traits/can_use_component.md) is the bound that CGP's macros
assert.** It holds when the context delegates the component, and the chosen provider satisfies
`IsProviderFor` for the context. It names the component's key instead of the consumer trait, so one
check trait serves every component, and each error stands at the component's own line in the check.

## Writing checks with the macros

Rather than spell out check traits by hand,
[`check_components!`](../reference/macros/check_components.md) generates them from a short table of
components to verify. Given a context and a list of components, it emits a marker trait aliasing
`CanUseComponent` and one empty impl per component:

```rust
check_components! {
    Person {
        GreeterComponent,
    }
}
```

The generated impl compiles only if `Person: CanUseComponent<GreeterComponent, ()>`. A successful
build is the passing assertion, and the check leaves nothing at runtime. For a component with
generic parameters, the parameters to test follow a colon, since the check has to name them.

For basic wiring, and especially while getting started with CGP,
[`delegate_and_check_components!`](../reference/macros/delegate_and_check_components.md) wires
each entry and derives a check for it, so a newcomer cannot forget the check. It checks plain keys
alone, those of `type` statements included. An `@`-path key, an `open`, `namespace`, or `for`
statement, and a `=>` mapping are wired without a check. Larger codebases therefore keep
`delegate_components!` and a standalone `check_components!`, which can check those cases.

An [aggregate provider](aggregate-providers.md#checking-an-aggregate-as-a-context) is never checked
as a context, since the answer says nothing about its use. Check a real context that delegates to
it.

A provider that a context chooses at runtime needs the same kind of check. A context that wires a
component to [`UseDyn`](../reference/providers/use_dyn.md) calls whichever provider its field holds,
and checking that entry verifies only the field. A `#[check_providers]` block naming each provider
the field may hold verifies them against the context, as [choosing a provider at
runtime](runtime-choice.md#what-the-checks-cover) shows.

## Checking higher-order providers

For higher-order providers, the `#[check_providers(...)]` form of
[`check_components!`](../reference/macros/check_components.md) checks each provider layer
independently rather than checking the context as a whole. Instead of asserting `CanUseComponent` on
the context, it asserts [`IsProviderFor`](../reference/traits/is_provider_for.md) directly on each
named provider, so `RectangleAreaCalculator` and `ScaledAreaCalculator<RectangleAreaCalculator>` are
each verified on their own impl. This localizes failures: a dependency missing from the inner
`RectangleAreaCalculator` errors on both lines, while one missing only from the outer wrapper errors
on the wrapper alone, which narrows down where in a nested stack the gap lives. Provider-level
checks are the practical tool for debugging the composition described in
[higher-order providers](higher-order-providers.md).
