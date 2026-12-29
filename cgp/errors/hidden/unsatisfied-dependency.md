# Unsatisfied dependency (hidden)

A provider is wired onto a context that cannot satisfy the provider's impl-side dependency, and the
failure is triggered by calling the consumer-trait method directly, so the compiler reports only
that the method's trait bounds are unsatisfied (`E0599`) and hides the dependency that failed.

## What triggers it

This class arises because [wiring](../../reference/macros/delegate_components.md) is lazy and the mistake is
exercised through a method call rather than a check. A provider carries an impl-side dependency, a context
wired to it does not meet the dependency, and `delegate_components!` accepts the entry without verifying it.
The failure appears when the consumer method is called. The leaf can be any bound the provider names (a
missing `HasField`, a CGP trait like `HasName`, or an [ordinary trait bound](../checks/ordinary-trait-bound.md)
such as `Scalar: Eq`), since the method probe drops the nested bound without inspecting it.

```rust
#[cgp_component(Greeter)]
pub trait CanGreet {
    fn greet(&self);
}

#[cgp_auto_getter]
pub trait HasName {
    fn name(&self) -> &str;
}

#[cgp_impl(new GreetHello)]
impl Greeter
where
    Self: HasName, // impl-side dependency
{
    fn greet(&self) {
        let _ = self.name();
    }
}

#[derive(HasField)]
pub struct Person {
    pub age: u8, // no `name` field, so Person does not implement HasName
}

// Accepted even though Person cannot satisfy GreetHello's `Self: HasName`.
delegate_components! {
    Person {
        GreeterComponent: GreetHello,
    }
}

fn main() {
    Person { age: 0 }.greet(); // fails here, at the call site
}
```

Using the consumer trait as a bound (`fn use_it<C: CanGreet>(c: &C)` called on a `Person`) is a different
proof: the solver must prove the bound directly, so stable's `E0277` does carry the leaf, as
[the raw diagnostic](#the-raw-diagnostic) describes.

## The raw diagnostic

This section describes plain `cargo check`, the fallback when `cargo-cgp` is not on hand. This is a **hidden**
class: stable prints an `E0599`, "the method `greet` exists for struct `Person`, but its trait bounds were not
satisfied", whose notes name `Person: CanGreet` and `Person: Greeter<Person>`, say the trait `Greeter` must be
implemented, and stop. The output does not mention `HasName` or the missing `HasField`, so the cause is absent
rather than buried.

The form also misdirects. It adds "this is an associated function, not a method" and suggests the call
`Person::greet()`, because the provider trait's `greet(context: &Context)` has no `self` receiver. The
suggestion drops the required context argument and says nothing about the dependency.

The absence comes from a compiler heuristic. `#[cgp_component]` emits a blanket impl of the consumer trait, so
checking `Person: CanGreet` finds it, sees that `Person: Greeter<Person>` is unmet, and declines to expand the
nested bound. rustc does not in general report which `where` bound of an inapplicable blanket impl failed, a
limitation of `E0599` tracked upstream in [rust-lang/rust#61661](https://github.com/rust-lang/rust/issues/61661)
and [#75222](https://github.com/rust-lang/rust/issues/75222). CGP's
[`IsProviderFor`](../../reference/traits/is_provider_for.md) supertrait defeats it only where a bound requires it
directly.

**A consumer-trait bound on a called function is not hidden.** Its stable `E0277` opens with an intermediate
block, `GreetHello: Greeter<Person>` with the "conditionally implemented" hint, then `Person: CanGreet`, whose
`help:` names the missing `HasField<Symbol<4, Chars<'n', …>>>` and whose chain runs through `HasName` and
`IsProviderFor`. Read it as a [check-trait failure](../checks/check-trait-failure.md).

**A payload under [`#[cgp_auto_dispatch]`](../../reference/macros/cgp_auto_dispatch.md) gets a wrong
lead.** When an enum is passed to a function with the bound `T: HasArea`, and its payload `Square`
lacks an impl of `HasArea`, stable reports `Square: HasFields` and `Square: HasExtractorRef`. These
are the bounds of the macro's impl for every extensible enum, which could also apply to `Square`.
The fix is the missing impl of `HasArea`, and not a derive.

The same `E0599` also arises when the wiring is missing rather than unmet: a component never wired, or an
[unregistered namespace path](../checks/unregistered-namespace-path.md). Only a check tells the two apart.

## Where the root cause is

On stable, the root cause is **not present in the `E0599` output**, so a reader or tool must not scan it for the
failing dependency. The most specific thing it names is the provider trait (`Person: Greeter<Person>`) or the
consumer trait (`Person: CanGreet`).

**The nightly `cargo-cgp` pins descends further, and usually reaches the leaf.** It prints the same
`E0599` with a note on a trait bound that was not satisfied:

- **For most dependencies,** the note names the leaf, as `Person: HasField<Symbol<4, Chars<..>>>` in
  the example above, or `f64: Eq` for an ordinary bound. The chain between the consumer trait and
  the leaf is still missing.
- **For an [`#[implicit]`](../../reference/attributes/implicit.md) argument of type `&str` or
  `&[T]`,** whose bounds also ask that the field gives text or a slice, the note names
  `GreetHello: IsProviderFor<GreeterComponent, Person>`, and the missing field stands nowhere. The
  marker is not the cause. It says only that a bound of `GreetHello` is unmet.

The fixtures' `.rust.stderr` snapshots come from that nightly. A
[check](../../concepts/check-traits.md#what-a-check-adds) names the leaf on both compilers.

## How cargo-cgp presents it

This is the one class where the tool does more than reshape text: the next-generation solver of its
pinned nightly **recovers the cause that the raw `E0599` of stable Rust discarded.** It keeps the
Rust code and rewrites the headline to the cause, `` [CGP-E001] missing field `name` on `Person` ``,
over a `root cause:` note and a tree the raw output never held: `[CGP-E101]` consumer hop,
`[CGP-E102]` provider hop, `[CGP-E104]` for `HasName`, then the `[CGP-E110]` leaf. The method-probe
advice is dropped. The [cargo-cgp error-code catalog](../../../cargo-cgp/error-code.md) defines the
codes.

The leaf names the mistake, and the result reads as a [check-trait failure](../checks/check-trait-failure.md) for the
same mistake does. Beyond the leaves that class lists, these shapes are specific to a call:

- **A `#[cgp_auto_dispatch]` call** whose enum has a payload without the trait, recovered through
  the walk's step for the variant:
  ``[CGP-E003] the payload `Square` of the variant `Square` does not implement `HasArea` ``, which
  the `[CGP-E130]` leaf states. Its help implements the trait for a local payload, holds a foreign
  payload in a payload struct, or gives a fieldless variant a payload struct. A payload with another
  associated type ends at a `[CGP-E116]` leaf behind the same step. Its help says that dispatch
  takes the type from the first variant, so the payload's impl must give it. For a payload that is
  a dispatched enum itself, the macro writes that impl, so the leaf names the payload of that enum's
  first variant.
- **A provider's own method called through its path** (`Add::try_compute(&App, …)`), classed as a
  `#[check_providers]` entry is: ``[CGP-E002] missing wiring for `ErrorTypeProviderComponent` on `App` ``.
- **A hand-written `DelegateComponent` impl** without `IsProviderFor` beside it, which passes a check but fails every
  call: ``[CGP-E128] the wiring of `GreeterComponent` on `App` has no `IsProviderFor` impl ``.
- **A consumer method on an unbounded type parameter,** which is a missing bound rather than missing wiring:
  ``[CGP-E129] the type parameter `Context` of `run` is not bounded by `CanGreet` ``.
  rustc's `E0599` stays when the consumer trait takes a parameter, which the bound would have to
  name ([`generic_fn_missing_bound_on_generic_consumer`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_fn_missing_bound_on_generic_consumer.rs)),
  and when two consumer traits in scope declare the method
  ([`generic_fn_two_consumers_one_method`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_fn_two_consumers_one_method.rs)).

A component that one of `cgp`'s adapters or filters serves reads as missing wiring, with a help to
wire it and none that names a provider. `RaiseErrorWithoutContext` and `WrapErrorWithoutContext`
serve the error components with a context through the context's own raisers and wrappers, and so
does each raiser and wrapper of `cgp::extra::error` and of an error backend. `LogWithoutContext`
serves a logger with a context, and `EnableLog` or `IgnoreLog` serves a level's filter. Entries
that the context wires where no lookup reaches them get a help first that adds the missing
statement: `namespace DefaultNamespace;`, the inheritance of `DefaultNamespace` for the namespace
the context joins, or the component's `open` statement.

These calls stay as rustc wrote them:

- **A generic consumer called on a field access**
  ([`generic_consumer_field_access_receiver`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_consumer_field_access_receiver.rs)).
- **A consumer called on a field access, in a module that imports the consumer trait and not the
  provider trait.** The nightly then says that no method is found, and nothing names the missing
  field
  ([`field_call_provider_trait_not_in_scope`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/field_call_provider_trait_not_in_scope.rs)).
  On a local variable, the same call gets its cause.
- **A consumer called on a type that dereferences to the context,** as a guard. The provider
  trait is not imported here either, and the `E0599` finds no method on the guard and does not name
  the field that the context lacks
  ([`call_through_deref_provider_trait_not_in_scope`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/call_through_deref_provider_trait_not_in_scope.rs)).
- **A bound of a struct that is only named in a type,** as `pub holder: Holder<App>` for a
  `Holder<T: GetName>`. The `E0277` says that `App` lacks `GetName`, and does not name the field
  ([`cgp_fn_struct_bound_in_type`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cgp_fn_struct_bound_in_type.rs)).
- **A type of another crate passed to a bound on a `#[cgp_auto_dispatch]` trait,** as
  `Option<u64>`. The `E0277` names the missing trait
  ([`auto_dispatch_foreign_enum_passed_to_generic_bound`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_foreign_enum_passed_to_generic_bound.rs)).
- **A call by the trait's path whose provider reads a field of another type.** The `E0271` names
  the getter `CopyField` and both types
  ([`path_call_mistyped_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/path_call_mistyped_field.rs)).
- **A [`#[cgp_module]`](../../reference/macros/cgp_module.md) function on a context that does not
  meet the `#[bounds]` of a module type.** rustc's note names the bound, as `NotClone: Clone`
  ([`cgp_module_bounds_unsatisfied`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cgp_module_bounds_unsatisfied.rs)).

A method's own `where` bound classifies from the provider's trait instead, leading with
`` [CGP-E002] the provider trait `Loader<u32>` with context `App` is not implemented for provider `LoadName` ``
([`method_own_bound_call`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/method_own_bound_call.rs)).

## Resolving it

Give the context what the provider needs: add the `name` field, or wire the getter component to an existing field.
The difficulty is finding it, so **promote the hidden error** with a
[`check_components!`](../../reference/macros/check_components.md) at the wiring site:

```rust
check_components! {
    Person {
        GreeterComponent,
    }
}
```

The check requires `GreetHello: IsProviderFor<GreeterComponent, Person>` as a direct bound, so the compiler reports the
chain down to the missing field: the [check-trait failure](../checks/check-trait-failure.md) class. The
[debugging guide](../../guides/debugging.md) prescribes this move.

## Notes for tooling

A text-only post-processor cannot recover the cause, since the text never held it. It can recognize the class: an
`E0599` "method exists but its trait bounds were not satisfied" whose unmet bound is `Context: SomeProvider<Context>`.
Only re-driving the solver, or promoting to a check, finds the cause.

## Related

- [Check-trait failure (surfaced)](../checks/check-trait-failure.md): the same unmet dependency
  forced through a check, where the cause *is* reported; the two are the two halves of one
  phenomenon.
- [Unsatisfied ordinary trait bound (surfaced)](../checks/ordinary-trait-bound.md): the surfaced
  class for the ordinary-trait-bound flavor of this hidden failure.
- [Debugging CGP compile errors](../../guides/debugging.md): the playbook: read the error's shape,
  then move the error to the wiring site with a check to surface a hidden cause.
- [`IsProviderFor`](../../reference/traits/is_provider_for.md) and
  [`DelegateComponent`](../../reference/traits/delegate_component.md): the traits every wiring error
  is ultimately about; `IsProviderFor` is the supertrait a check uses to defeat the suppression
  heuristic.
- [`check_components!`](../../reference/macros/check_components.md) and the
  [check-traits concept](../../concepts/check-traits.md): why wiring is lazy and how a check forces
  a readable error at the wiring site.
