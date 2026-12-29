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

A component that one of `cgp`'s adapters or filters serves reads as missing wiring, with a help to
wire it and none that names a provider. `RaiseErrorWithoutContext` and `WrapErrorWithoutContext`
serve the error components with a context through the context's own raisers and wrappers, and so
does each raiser and wrapper of `cgp::extra::error` and of an error backend. `LogWithoutContext`
serves a logger with a context, and `EnableLog` or `IgnoreLog` serves a level's filter. Entries
that the context wires where no lookup reaches them get a help first that adds the missing
statement: `namespace DefaultNamespace;`, the inheritance of `DefaultNamespace` for the namespace
the context joins, or the component's `open` statement.

One call shape stays as rustc wrote it, because no anchor reads it: a generic consumer called on a
field access
([`generic_consumer_field_access_receiver`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_consumer_field_access_receiver.rs)).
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

## Backing fixtures

- [`hidden/unsatisfied-dependency/missing_dependency_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/missing_dependency_call.rs):
  `GreetHello` requires `Self: HasName`, `Person` lacks `name`, and the method is called directly. Its checked
  counterpart is
  [`checks/check-trait-failure/fields/missing_dependency.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/missing_dependency.rs).
- [`hidden/unsatisfied-dependency/ordinary_bound_unsatisfied_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/ordinary_bound_unsatisfied_call.rs):
  the same `E0599` where the leaf is an ordinary bound (`Scalar: Eq`, with `f64` wired), recovered under
  `[CGP-E001]` over `[CGP-E117]`.
- [`hidden/unsatisfied-dependency/provider_for_other_context_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/provider_for_other_context_call.rs):
  `GreetPerson` implements `Greeter` for `Person` and `Robot` wires it, ending at `[CGP-E127]`. Its checked
  counterpart is
  [`checks/check-trait-failure/providers/provider_for_other_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/provider_for_other_context.rs).
- [`hidden/unsatisfied-dependency/provider_called_directly_without_error_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/provider_called_directly_without_error_type.rs):
  a `#[cgp_computer]` provider's `try_compute` called through its path on a context without an error type:
  `[CGP-E002]`. Its sibling
  [`provider_called_directly.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/provider_called_directly.rs)
  calls a `PipeHandlers` pipeline whose second stage takes the first stage's input type, ending at `[CGP-E127]`.
- [`hidden/unsatisfied-dependency/cgp_fn_output_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cgp_fn_output_bound.rs):
  a `#[cgp_fn]` whose generic output a provider bound pins, reached by the call-site anchor.
- [`hidden/unsatisfied-dependency/field_access_receiver_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/field_access_receiver_call.rs):
  a consumer called on a field access, recovered by the use-site anchor.
- [`hidden/unsatisfied-dependency/use_site_beside_another_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/use_site_beside_another_context.rs):
  the same call beside a context that wires another component, which the anchor does not re-check.
- [`hidden/unsatisfied-dependency/generic_consumer_field_access_receiver.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_consumer_field_access_receiver.rs):
  a generic consumer called on a field access, which declines.
- [`hidden/unsatisfied-dependency/method_own_bound_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/method_own_bound_call.rs):
  a method's own `where` bound, which no anchor reads.
- [`hidden/unsatisfied-dependency/method_own_bound_output_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/method_own_bound_output_mismatch.rs):
  the same bound failing on its associated type, left as rustc's `E0271`.
- [`hidden/unsatisfied-dependency/consumer_bound_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/consumer_bound_call.rs):
  the consumer trait as a bound, `fn greet_twice<Context: CanGreet>(…)` called with a `Person` lacking `name`,
  whose stable `E0277` carries the leaf. Its sibling
  [`raise_error_unwired_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/raise_error_unwired_call.rs)
  bounds a function on `CanRaiseError<String>` on a context with no error raiser wired.
- [`hidden/unsatisfied-dependency/generic_fn_missing_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_fn_missing_bound.rs):
  `context.greet()` in `fn run<Context>(context: &Context)` without the bound: `[CGP-E129]`.
- [`hidden/unsatisfied-dependency/generic_fn_impl_trait_argument.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_fn_impl_trait_argument.rs):
  the same for `context: &impl HasPort`, a parameter without a name; `[CGP-E129]` without a help.
- [`hidden/unsatisfied-dependency/generic_fn_renamed_consumer.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_fn_renamed_consumer.rs):
  the same in a module that imports the trait under another name; `[CGP-E129]` without a help.
- [`hidden/unsatisfied-dependency/generic_fn_same_named_consumer.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_fn_same_named_consumer.rs):
  the same beside another trait of the consumer's name; `[CGP-E129]` and its help name the bound
  with its module.
- [`hidden/unsatisfied-dependency/consumer_call_provider_trait_not_in_scope.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/consumer_call_provider_trait_not_in_scope.rs):
  a consumer method called where only the consumer trait is imported. rustc finds no method, and the
  `[CGP-E001]` names the missing field.
- [`hidden/unsatisfied-dependency/unwired_consumer_call_provider_trait_not_in_scope.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/unwired_consumer_call_provider_trait_not_in_scope.rs):
  the same call on a context that wires nothing; the `[CGP-E001]` names the missing wiring.
- [`hidden/unsatisfied-dependency/field_call_provider_trait_not_in_scope.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/field_call_provider_trait_not_in_scope.rs):
  the same call on a field that holds the context; rustc's `E0599` stays, and does not name the
  missing field (`hidden`).
- [`hidden/unsatisfied-dependency/call_through_deref_provider_trait_not_in_scope.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/call_through_deref_provider_trait_not_in_scope.rs):
  the same call on a type that dereferences to a context; rustc's `E0599` stays, and does not name
  the field that the context lacks (`hidden`).
- [`hidden/unsatisfied-dependency/method_call_with_one_of_two_traits_in_scope.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/method_call_with_one_of_two_traits_in_scope.rs):
  a method that two traits have, called where one of them is imported; the `[CGP-E003]` names the
  field that the imported trait's method reads.
- [`hidden/unsatisfied-dependency/hand_delegate_without_is_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/hand_delegate_without_is_provider.rs):
  `App` wired by a hand-written `impl DelegateComponent<GreeterComponent> for App` and called: `[CGP-E128]`.
- [`hidden/unsatisfied-dependency/hand_delegate_of_borrowing_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/hand_delegate_of_borrowing_context.rs):
  such an impl for `View<'a>`: `[CGP-E128]`, whose help writes the context as `View<'_>`.
- [`hidden/unsatisfied-dependency/hand_delegate_written_by_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/hand_delegate_written_by_macro.rs):
  such an impl that the program's own macro writes: `[CGP-E128]` without the help to replace it.
- [`hidden/unsatisfied-dependency/hand_delegates_in_several_contexts.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/hand_delegates_in_several_contexts.rs):
  such impls on several contexts; each help names the context's own delegate, also for one of two
  instances of `Service`.
- [`hidden/unsatisfied-dependency/hand_delegates_beside_macro_wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/hand_delegates_beside_macro_wiring.rs):
  such impls beside entries that `delegate_components!` writes: `[CGP-E128]` for `App`, and for
  `Service<u16>`, where the macro wires `Service<u8>`.
- [`hidden/unsatisfied-dependency/auto_dispatch_missing_variant_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_missing_variant_impl.rs):
  a [`#[cgp_auto_dispatch]`](../../reference/macros/cgp_auto_dispatch.md) call where one of an enum's payloads
  lacks the trait, leading with `[CGP-E003]` over the walk's `[CGP-E105]` step for the variant and
  the `[CGP-E130]` payload, with a help to implement the trait for it.
- [`hidden/unsatisfied-dependency/auto_dispatch_associated_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_associated_type_mismatch.rs):
  a `#[cgp_auto_dispatch]` call where two payloads give the trait's associated type different types,
  leading with `[CGP-E003]` over the `[CGP-E116]` mismatch for the second payload, with a help that
  dispatch takes the type from the first variant.
- [`hidden/unsatisfied-dependency/auto_dispatch_nested_enum_associated_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_nested_enum_associated_type_mismatch.rs):
  the same mismatch on a payload that is a dispatched enum itself; the cause and the help name the
  payload of that enum's first variant, whose impl gives the type.
- [`hidden/unsatisfied-dependency/auto_dispatch_deeply_nested_enum_associated_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_deeply_nested_enum_associated_type_mismatch.rs):
  the same through two more enums, one of them generic; the payload at the end is named.
- [`hidden/unsatisfied-dependency/auto_dispatch_payload_enum_with_own_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_payload_enum_with_own_impl.rs):
  the same mismatch on a payload that is an enum with an impl of its own, which is named.
- [`hidden/unsatisfied-dependency/auto_dispatch_nested_enum_inner_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_nested_enum_inner_type_mismatch.rs):
  a payload that is a dispatched enum itself, whose own payloads give different types; the tree goes
  through both dispatches to the mismatch in the inner enum.
- [`hidden/unsatisfied-dependency/auto_dispatch_first_payload_missing_impl_associated_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_first_payload_missing_impl_associated_type.rs):
  a trait with an associated type that the first variant's payload lacks; the same missing trait
  stands as `[CGP-E117]` and as `[CGP-E130]`, by way of the macro's hidden helper and of the walk
  (`usability`).
- [`hidden/unsatisfied-dependency/auto_dispatch_nested_enum_missing_payload_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_nested_enum_missing_payload_impl.rs):
  a payload that is a dispatched enum itself, one of whose payloads lacks the trait; the tree goes
  through both dispatches to the `[CGP-E130]` payload of the inner enum.
- [`hidden/unsatisfied-dependency/auto_dispatch_nested_enum_missing_derive.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_nested_enum_missing_derive.rs):
  the same without the data derive on the inner enum, which is then the payload without the trait.
- [`hidden/unsatisfied-dependency/auto_dispatch_two_payloads_missing_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_two_payloads_missing_impl.rs):
  a `#[cgp_auto_dispatch]` call whose enum has two payloads without the trait; one `[CGP-E003]`
  headline over both `[CGP-E130]` causes, each behind its variant's `[CGP-E105]` step, and one
  help for both.
- [`hidden/unsatisfied-dependency/auto_dispatch_shared_payload_missing_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_shared_payload_missing_impl.rs):
  two variants that hold one payload type without the trait; two `[CGP-E130]` causes under the
  class sentence with their count, since a merged headline would name the payload twice.
- [`hidden/unsatisfied-dependency/auto_dispatch_same_named_traits.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_same_named_traits.rs):
  two dispatched traits of one name, of which the payload implements one; `[CGP-E130]` names the
  other one with its module.
- [`hidden/unsatisfied-dependency/auto_dispatch_payload_missing_two_methods.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_payload_missing_two_methods.rs):
  a payload without a trait of two methods, called through both; one `[CGP-E130]` cause behind
  each method's step, and a help that names the payload once.
- [`hidden/unsatisfied-dependency/auto_dispatch_foreign_payload_missing_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_foreign_payload_missing_impl.rs):
  a `String` payload without the trait; `[CGP-E130]`, with the help that holds the string in a
  payload struct, since an impl for `String` would conflict with the blanket impl.
- [`hidden/unsatisfied-dependency/auto_dispatch_payload_named_like_its_variant.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_payload_named_like_its_variant.rs):
  foreign payloads that name a type like their variant, as `String(String)`; the help gives the
  payload structs a longer name.
- [`hidden/unsatisfied-dependency/auto_dispatch_foreign_payload_with_lifetime.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_foreign_payload_with_lifetime.rs):
  foreign payloads with a lifetime, as `&'static str`; the help asks for a payload struct without
  writing it, since the type is printed without its lifetime.
- [`hidden/unsatisfied-dependency/auto_dispatch_borrowed_payload_missing_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_borrowed_payload_missing_impl.rs):
  a `&'static Square` payload without the trait; `[CGP-E130]`, with a help to implement the trait
  for `&Square`, which counts as a type of the crate.
- [`hidden/unsatisfied-dependency/auto_dispatch_boxed_trait_object_payload.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_boxed_trait_object_payload.rs):
  a `Box<dyn Draw>` payload over a trait of the crate, with the same help for the box.
- [`hidden/unsatisfied-dependency/auto_dispatch_payload_impl_fails_deeper.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_payload_impl_fails_deeper.rs):
  a payload whose own impl of the trait needs a bound its argument lacks; the leaf is that bound,
  `Opaque: Display`, as `[CGP-E117]` behind the payload's impl, without a help.
- [`hidden/unsatisfied-dependency/auto_dispatch_fieldless_variant.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_fieldless_variant.rs):
  a fieldless variant, whose `Nil` payload lacks the trait, with the method called on another
  variant; `[CGP-E003]` names the fieldless variant `Empty` as the `[CGP-E130]` leaf, with a help to
  give it a payload struct.
- [`hidden/unsatisfied-dependency/auto_dispatch_fieldless_variant_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_fieldless_variant_call.rs):
  the same enum with the method called on the fieldless variant; `[CGP-E003]` names the
  fieldless variant behind its step, with the same help.
- [`hidden/unsatisfied-dependency/auto_dispatch_recursive_box_variant.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_recursive_box_variant.rs):
  a recursive variant holding `Box<Expr>`; `[CGP-E003]` names the `[CGP-E130]` payload `Box<Expr>`
  behind the variant's step, with a help to implement `CanEval` for it, which `Box`, a fundamental
  type, allows.
- [`hidden/unsatisfied-dependency/auto_dispatch_supertrait_missing_on_enum.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_supertrait_missing_on_enum.rs):
  a trait whose supertrait the enum lacks; `[CGP-E003]` names `Shape: HasName`, which the macro does
  not dispatch.
- [`hidden/unsatisfied-dependency/auto_dispatch_payload_missing_impl_generic_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_payload_missing_impl_generic_bound.rs):
  a payload without the trait, reached through a generic bound; `[CGP-E003]` names the
  `[CGP-E130]` payload over the tree through the variant's step, as the method-call form does.
- [`hidden/unsatisfied-dependency/auto_dispatch_payload_passed_to_generic_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_payload_passed_to_generic_bound.rs):
  the payload itself passed to a generic bound; rustc's diagnostic, which names `Square: HasArea`,
  kept whole.
- [`hidden/unsatisfied-dependency/auto_dispatch_foreign_enum_passed_to_generic_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_foreign_enum_passed_to_generic_bound.rs):
  a foreign enum passed to a generic bound; rustc's diagnostic, which names `Option<u64>: HasArea`,
  kept whole.
- [`hidden/unsatisfied-dependency/auto_dispatch_trait_required_of_struct_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_trait_required_of_struct_context.rs):
  a provider that requires the trait of a struct context; the chain ends at `[CGP-E117]` on
  `App: HasArea`, without the enum impl's data traits.
- [`hidden/unsatisfied-dependency/auto_dispatch_associated_type_mismatch_generic_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_associated_type_mismatch_generic_bound.rs):
  a payload that gives the associated type differently, reached through a generic bound;
  `[CGP-E005]` over the method-call form's tree, with its help.
- [`hidden/unsatisfied-dependency/auto_dispatch_fieldless_variant_generic_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_fieldless_variant_generic_bound.rs):
  a fieldless variant reached through a generic bound; `[CGP-E003]` names the fieldless variant,
  as the method-call form does.
- [`hidden/unsatisfied-dependency/call_site_annotated_receiver.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/call_site_annotated_receiver.rs):
  a failing call whose receiver is a `let` with a type annotation.
- [`hidden/unsatisfied-dependency/call_site_tuple_input.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/call_site_tuple_input.rs):
  a call-site `E0277` whose failing provider destructures a tuple input, so the cause is reachable only once that shape is recovered.
- [`hidden/unsatisfied-dependency/call_site_written_shapes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/call_site_written_shapes.rs):
  a call-site `E0277` whose input writes its type in every shape the call-site anchor reads.
- [`hidden/unsatisfied-dependency/cascade_after_use_site.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cascade_after_use_site.rs):
  a use-site `E0277` on a `Code`-dispatched handler pipeline, resolved from the call expression itself.
- [`hidden/unsatisfied-dependency/question_mark_beside_use_site.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/question_mark_beside_use_site.rs):
  a consumer call that fails beside a `?` in a function that returns `()`; the `?` error is a
  mistake of its own, so it stays beside the `[CGP-E001]`.
- [`hidden/unsatisfied-dependency/cascade_later_stage.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cascade_later_stage.rs):
  a use-site `E0277` on a `Code`-dispatched handler pipeline whose root cause lives in a *later* stage, the shape `cascade_after_use_site` does not cover.
- [`hidden/unsatisfied-dependency/cascade_later_stage_input.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cascade_later_stage_input.rs):
  a use-site `E0277` on a `Code`-dispatched handler pipeline whose root cause is a *later* stage's requirement on its **input type**, where that input is an earlier stage's fixed output, threaded through a forwarding `Call` handler.
- [`hidden/unsatisfied-dependency/cascade_nested_projection.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cascade_nested_projection.rs):
  a use-site `E0277` on a `Code`-dispatched handler pipeline whose root cause is a missing **input-dispatch entry**: the third stage dispatches its provider on the *input type* through [`UseInputDelegate`](https://github.com/contextgeneric/cgp-knowledge-base/blob/main/cgp/reference/providers/use_delegate.md), and no entry matches the type the second stage produces.
- [`hidden/unsatisfied-dependency/cgp_fn_call_mixed_causes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cgp_fn_call_mixed_causes.rs):
  a direct call to a `#[cgp_fn]` trait method on a type without wiring, whose blanket impl fails for two kinds of cause.
- [`hidden/unsatisfied-dependency/cgp_fn_struct_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cgp_fn_struct_bound.rs):
  a `#[cgp_fn]` trait required by a **struct's** bound, built with a context missing the field the trait reads.
- [`hidden/unsatisfied-dependency/call_with_two_failing_bounds.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/call_with_two_failing_bounds.rs):
  such a bound beside one on `Clone`, on a function and on a struct; the `[CGP-E003]` names the
  field, and rustc's `E0277` on `Clone` stays beside it.
- [`hidden/unsatisfied-dependency/path_call_mistyped_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/path_call_mistyped_field.rs):
  a call by path, `<App as CanShow<u8>>::show(…)`, whose provider reads a field of another type;
  rustc's `E0271` stays (`usability`).
- [`hidden/unsatisfied-dependency/path_call_borrowed_struct_literal.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/path_call_borrowed_struct_literal.rs):
  a call by path on a borrowed struct literal, `CanGreet::greet(&App { … })`; the `[CGP-E001]` names
  the missing field, and not the type that the method returns.
- [`hidden/unsatisfied-dependency/path_call_long_argument_name.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/path_call_long_argument_name.rs):
  the same call on a variable with a longer name than that type.
- [`hidden/unsatisfied-dependency/bound_call_long_argument_name.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/bound_call_long_argument_name.rs):
  the same for a generic function with a bound on the consumer trait.
- [`hidden/unsatisfied-dependency/failing_call_result_unmet_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/failing_call_result_unmet_bound.rs):
  a provider's method and a generic function whose result lacks a trait too; the `[CGP-E002]` names
  the missing field, and the error on the result of the provider's method is dropped (`usability`).
- [`hidden/unsatisfied-dependency/built_value_unmet_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/built_value_unmet_bound.rs):
  a tuple struct whose bound fails, built where it needs a trait that it lacks; the `[CGP-E003]`
  names the field, and rustc's `E0277` on the built value stays beside it.
- [`hidden/unsatisfied-dependency/cgp_fn_struct_bound_in_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cgp_fn_struct_bound_in_type.rs):
  a `#[cgp_fn]` trait required by a struct's bound, where the struct is only named in a type, so no expression carries the context.
- [`hidden/unsatisfied-dependency/cgp_fn_struct_where_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cgp_fn_struct_where_bound.rs):
  a `#[cgp_fn]` trait required by a struct's `where` clause, built with a context missing the field the trait reads.
- [`hidden/unsatisfied-dependency/cgp_fn_use_site.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cgp_fn_use_site.rs):
  a `#[cgp_fn]` trait called at a **use site**, on a context that cannot satisfy it.
- [`hidden/unsatisfied-dependency/cgp_fn_where_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cgp_fn_where_bound.rs):
  a `#[cgp_fn]` trait required through a `where` **bound**, not called as a method.
- [`hidden/unsatisfied-dependency/cgp_module_bounds_unsatisfied.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cgp_module_bounds_unsatisfied.rs):
  a [`#[cgp_module]`](../../reference/macros/cgp_module.md) builder called on a context whose
  currency fails the module type's `#[bounds(Clone)]`; rustc's `E0599` names `NotClone: Clone`
  through the type's derive, and the tool passes it through (`acceptable`).
- [`hidden/unsatisfied-dependency/cgp_module_missing_dependency.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cgp_module_missing_dependency.rs):
  a `#[cgp_module]` function called on a context without the field its implicit argument reads; the
  tool surfaces the missing field through the module's trait (`[CGP-E003]`).
- [`hidden/unsatisfied-dependency/message_without_raiser.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/message_without_raiser.rs):
  a [`#[handle_error]`](../../reference/attributes/handle_error.md) function with a receiver whose
  `raise_error!` message the context's opened raiser has no entry for, called directly on a context
  that forwards `ErrorRaiserWithContextComponent` to that raiser through `RaiseErrorWithoutContext`;
  the call-site anchor walks the forwarding provider and the redirect to
  ``[CGP-E003] missing wiring for `@ErrorRaiserComponent.FormattedArguments<'_>` on `App` ``.
- [`hidden/unsatisfied-dependency/logger_without_filter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/logger_without_filter.rs):
  a [`#[handle_log]`](../../reference/attributes/handle_log.md) function called on a context that joins
  `DefaultNamespace` and wires `@cgp.core.log.logger` but not `@cgp.core.log.filter`; the call-site anchor walks
  the filter's redirect to
  ``[CGP-E003] missing wiring for `@cgp.core.log.filter.LogFilterComponent.LevelInfo` on `App` ``.
- [`hidden/unsatisfied-dependency/raiser_with_context_unwired.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/raiser_with_context_unwired.rs):
  a `#[handle_error]` method on a context with complete plain raisers and no
  `ErrorRaiserWithContextComponent`; `[CGP-E003]` names the missing component, with a help that
  names no adapter.
- [`hidden/unsatisfied-dependency/raiser_with_context_unwired_beside_partial_raiser.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/raiser_with_context_unwired_beside_partial_raiser.rs):
  the same context with an incomplete plain raiser; `[CGP-E003]` names the missing component with a
  context, which the call needs, and leaves the plain raiser out.
- [`hidden/unsatisfied-dependency/raiser_entries_without_open.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/raiser_entries_without_open.rs):
  per-type raiser entries without `open ErrorRaiserComponent;`; `[CGP-E003]` reports the component
  as unwired, with a help to add the `open` statement before its entries.
- [`hidden/unsatisfied-dependency/logger_without_context_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/logger_without_context_provider.rs):
  a logger that implements only `Logger`, reached through a call with a receiver; `[CGP-E115]` says
  it is not a provider of `LoggerWithContext`.
- [`hidden/unsatisfied-dependency/log_paths_without_default_namespace.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/log_paths_without_default_namespace.rs):
  `@cgp.core.log` entries on a context that joins no namespace; the logging components read as
  unwired, with a help to add `namespace DefaultNamespace;`.
- [`hidden/unsatisfied-dependency/log_paths_in_namespace_without_default.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/log_paths_in_namespace_without_default.rs):
  the same entries on a context whose own namespace does not inherit `DefaultNamespace`; the help
  says to make that namespace inherit it, since a context joins one namespace.
- [`hidden/unsatisfied-dependency/log_paths_beside_default_impls_loop.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/log_paths_beside_default_impls_loop.rs):
  the same entries beside a bare-key `for` loop over `DefaultImpls1<GreeterComponent>`, whose
  blanket entry a namespace join would overlap; the components read as unwired, without a namespace
  help (`usability`).
- [`hidden/unsatisfied-dependency/implicit_copy_field_string_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/implicit_copy_field_string_call.rs):
  a bare owned `#[implicit]` `String` argument reached by a method call; `[CGP-E003]` leads with
  the `[CGP-E131]` copied field, with a help to borrow it as `&str` or clone it.
- [`hidden/unsatisfied-dependency/implicit_source_field_not_copy_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/implicit_source_field_not_copy_call.rs):
  the same mistake on a `String` field of another argument, read through `#[implicit(in request)]`;
  the help's clone keeps the `in`.
- [`hidden/unsatisfied-dependency/error_backend_path_without_namespace.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/error_backend_path_without_namespace.rs):
  an error backend's aggregate provider wired at `@cgp.core.error` on a context that joins no
  namespace; the error components read as unwired, with a help to add `namespace DefaultNamespace;`.
- [`hidden/unsatisfied-dependency/error_backend_wired_by_key_without_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/error_backend_wired_by_key_without_context.rs):
  an error backend wired by key in the v0.8.0 form, reached by a `#[handle_error]` method;
  `[CGP-E003]` names the missing `ErrorRaiserWithContextComponent`, with a help that names no
  adapter.
- [`hidden/unsatisfied-dependency/user_error_raised_through_generic_source.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/user_error_raised_through_generic_source.rs):
  a `#[handle_error]` function generic over its source, called with an error type that lacks
  `ErrorImplKind`; `[CGP-E003]` leads with the `[CGP-E132]` cause below the raise provider, with
  the helps of its checked counterpart.
- [`hidden/unsatisfied-dependency/implicit_copy_field_missing_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/implicit_copy_field_missing_call.rs):
  a bare owned `#[implicit]` argument of a `Copy` type whose field the context lacks, reached by a
  method call; `[CGP-E003]` ends at the `[CGP-E110]` missing field through `CopyField`.
- [`hidden/unsatisfied-dependency/shared_method_name_feeds_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/shared_method_name_feeds_call.rs):
  a call on the result of a method whose name another trait in scope shares; `[CGP-E003]` names the
  missing field, through the one trait the receiver implements.
- [`hidden/unsatisfied-dependency/call_site_deref_receiver.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/call_site_deref_receiver.rs):
  a `#[cgp_fn]` method called on a dereferenced reference to the context; `[CGP-E003]` names the
  missing field.
- [`hidden/unsatisfied-dependency/call_site_boxed_receiver.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/call_site_boxed_receiver.rs):
  the same on a dereferenced `Box` of the context; and
  [`call_site_inherent_constructor_receiver.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/call_site_inherent_constructor_receiver.rs),
  on the result of the context's inherent `new`.
- [`hidden/unsatisfied-dependency/call_site_generic_struct_literal_receiver.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/call_site_generic_struct_literal_receiver.rs):
  a literal of a generic context whose path writes no arguments; `[CGP-E003]` names the missing
  field on `App<u32>`, the argument taken from the field's value; and
  [`call_site_defaulted_struct_literal_receiver.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/call_site_defaulted_struct_literal_receiver.rs),
  whose parameter's default the literal's field overrides, as `App<u64>`.
- [`hidden/unsatisfied-dependency/call_site_projection_output_receiver.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/call_site_projection_output_receiver.rs):
  a call on a generic function's result whose output is a projection; `[CGP-E003]` names the missing
  field on `App`, the projection normalized.
- [`hidden/unsatisfied-dependency/call_site_written_variant_and_ctor_shapes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/call_site_written_variant_and_ctor_shapes.rs):
  a handler call whose tuple input holds a unit variant, signed literals, and a tuple-struct
  constructor's call; `[CGP-E001]` names the missing field behind the branch.
- [`hidden/unsatisfied-dependency/consumer_struct_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/consumer_struct_bound.rs):
  a consumer trait required by a struct's bound, built with a context whose wiring misses the field the provider reads.
- [`hidden/unsatisfied-dependency/empty_dispatch_table.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/empty_dispatch_table.rs):
  a use-site `E0277` on a handler pipeline whose root cause is an *empty* input-dispatch table: the second stage dispatches its provider on the input type through `UseInputDelegate<EmptySink>`, and that table wires no entries at all.
- [`hidden/unsatisfied-dependency/enum_hasfields_lock.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/enum_hasfields_lock.rs):
  a resolution-class `E0599` near CGP wiring, which must not crash the resolver.
- [`hidden/unsatisfied-dependency/foreign_context_error_route.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/foreign_context_error_route.rs):
  a handler pipeline run on a context defined in another crate, with one error type unrouted.
- [`hidden/unsatisfied-dependency/foreign_context_where_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/foreign_context_where_bound.rs):
  a hand-written impl whose own `where` clause names a context defined in another crate, with one error type unrouted.
- [`hidden/unsatisfied-dependency/foreign_context_wrapper_chain.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/foreign_context_wrapper_chain.rs):
  a local wrapper trait implemented on a foreign type that holds a context defined in another crate, with one error type unrouted.
- [`hidden/unsatisfied-dependency/foreign_context_wrapper_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/foreign_context_wrapper_impl.rs):
  a local wrapper trait implemented on a context defined in another crate, with one error type unrouted.
- [`hidden/unsatisfied-dependency/wrapper_impl_on_struct_without_wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/wrapper_impl_on_struct_without_wiring.rs):
  a local wrapper trait implemented on a struct without wiring, with two causes; the `[CGP-E003]`
  headline names the struct plainly.
- [`hidden/unsatisfied-dependency/foreign_wrapper_two_failing_supertraits.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/foreign_wrapper_two_failing_supertraits.rs):
  a wrapper impl on a foreign type whose two supertraits each reach another failing consumer trait.
- [`hidden/unsatisfied-dependency/foreign_wrapper_two_route_hops.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/foreign_wrapper_two_route_hops.rs):
  a wrapper impl on a foreign type that reaches the failing consumer trait through two impls.
- [`hidden/unsatisfied-dependency/generic_consumer_bound_reference_binding.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_consumer_bound_reference_binding.rs):
  a generic function's bound on a generic consumer trait, its context from a binding of reference type.
- [`hidden/unsatisfied-dependency/generic_consumer_use_site.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_consumer_use_site.rs):
  a *generic* consumer failing at its call site, its parameter recovered from a plain value argument.
- [`hidden/unsatisfied-dependency/generic_fn_consumer_not_in_scope.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_fn_consumer_not_in_scope.rs):
  a consumer method called on an unbounded type parameter, where the consumer trait is not in scope.
- [`hidden/unsatisfied-dependency/generic_fn_missing_bound_on_generic_consumer.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_fn_missing_bound_on_generic_consumer.rs):
  a method of a consumer trait with a parameter, called on an unbounded type parameter.
- [`hidden/unsatisfied-dependency/generic_fn_two_consumers_one_method.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_fn_two_consumers_one_method.rs):
  a method two consumer traits declare, called on an unbounded type parameter.
- [`hidden/unsatisfied-dependency/getter_unwired_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/getter_unwired_call.rs):
  calling a `#[cgp_getter]` method on a context that does not wire the getter.
- [`hidden/unsatisfied-dependency/manual_supertrait_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/manual_supertrait_impl.rs):
  a wiring gap surfaced inside a *hand-written* `impl Trait for Context` block, where the caret sits on the impl, never on the context's own type definition.
- [`hidden/unsatisfied-dependency/missing_wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/missing_wiring.rs):
  a missing wiring surfaced at the *use site* rather than at a check.
- [`hidden/unsatisfied-dependency/namespace_join_use_site.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/namespace_join_use_site.rs):
  a use-site failure on a namespace-joined context, resolved to its root cause *through* the namespace.
- [`hidden/unsatisfied-dependency/open_dispatch_use_site.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/open_dispatch_use_site.rs):
  a use-site failure on an `open`-dispatched context, resolved to the real missing wiring.
- [`hidden/unsatisfied-dependency/placeholder_error_route_leaf.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/placeholder_error_route_leaf.rs):
  a pipeline call whose first stage raises its input's error type, with the input left to inference.
- [`hidden/unsatisfied-dependency/provider_called_directly_name_shared.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/provider_called_directly_name_shared.rs):
  a provider's own method called through its path, where a provider trait of another module declares a function of the same name.
- [`hidden/unsatisfied-dependency/unrelated_error_before_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/unrelated_error_before_call.rs):
  a plain Rust error in a function that also calls a consumer method whose wiring fails.
- [`hidden/unsatisfied-dependency/unrelated_error_in_awaited_argument.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/unrelated_error_in_awaited_argument.rs):
  a plain Rust error inside an argument of an awaited consumer method call whose wiring fails.
- [`hidden/unsatisfied-dependency/unrelated_error_in_call_argument.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/unrelated_error_in_call_argument.rs):
  a plain Rust error inside an argument of a consumer method call whose wiring fails.
- [`hidden/unsatisfied-dependency/unrelated_error_in_forwarding_argument.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/unrelated_error_in_forwarding_argument.rs):
  a plain Rust error inside an argument of a hand-written impl's forwarding call, whose CGP supertrait also fails.
- [`hidden/unsatisfied-dependency/unrelated_error_in_wrapper_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/unrelated_error_in_wrapper_impl.rs):
  a plain Rust error inside a hand-written impl whose CGP supertrait also fails.
- [`hidden/unsatisfied-dependency/unrelated_error_noted_on_foreign_wrapper_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/unrelated_error_noted_on_foreign_wrapper_impl.rs):
  a plain Rust error whose note points at a wrapper impl on a foreign type whose chain reaches a failing CGP consumer.
- [`hidden/unsatisfied-dependency/unrelated_error_noted_on_wrapper_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/unrelated_error_noted_on_wrapper_impl.rs):
  a plain Rust error whose note points at a hand-written impl whose CGP supertrait also fails.
- [`hidden/unsatisfied-dependency/unsatisfied_dependency.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/unsatisfied_dependency.rs):
  a hidden-class error whose cause the tool surfaces.
- [`hidden/unsatisfied-dependency/upstream_blanket_trait_use_site.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/upstream_blanket_trait_use_site.rs):
  a `#[cgp_fn]` trait defined **upstream**, called on a context that cannot satisfy it.
- [`hidden/unsatisfied-dependency/use_site_names_called_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/use_site_names_called_component.rs):
  a consumer called on a field access, beside a second component that fails and that the call does
  not need.
- [`hidden/unsatisfied-dependency/every_lifetime_context_call_missing_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/every_lifetime_context_call_missing_field.rs):
  a call of a function that requires `for<'a> View<'a>: CanGreet`, where the provider that `View`
  wires reads a field that `View` lacks.
- [`hidden/unsatisfied-dependency/every_lifetime_context_call_unwired.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/every_lifetime_context_call_unwired.rs):
  the same call, where `View` has no wiring for the component.
- [`hidden/unsatisfied-dependency/every_lifetime_context_generic_call_unwired.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/every_lifetime_context_generic_call_unwired.rs):
  the same without the wiring, for a function with a type parameter of its own.
- [`hidden/unsatisfied-dependency/every_lifetime_context_open_entry_missing.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/every_lifetime_context_open_entry_missing.rs):
  a call that requires `for<'a> View<'a>: CanShow<u8>`, where the `open` statement of `View` has no
  entry for `u8`.
- [`hidden/unsatisfied-dependency/every_lifetime_context_open_entry_unknown.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/every_lifetime_context_open_entry_unknown.rs):
  the same call with a type that nothing settles; the tool names the opened component alone.
- [`hidden/unsatisfied-dependency/every_lifetime_context_open_parameter_unwired.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/every_lifetime_context_open_parameter_unwired.rs):
  the same call with a type that nothing settles, where `View` has no wiring for the component.
- [`hidden/unsatisfied-dependency/wrapper_impl_bound_every_lifetime.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/wrapper_impl_bound_every_lifetime.rs):
  an impl on a wrapper that bounds an associated type of its context over every lifetime, where the
  provider of that type reads a field that the context lacks.
- [`hidden/unsatisfied-dependency/wrapper_impl_with_failing_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/wrapper_impl_with_failing_bound.rs):
  a wrapper impl on a context whose supertrait and own `where` bound fail for different causes.
- [`hidden/unsatisfied-dependency/wrapper_impl_two_failing_supertraits.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/wrapper_impl_two_failing_supertraits.rs):
  a wrapper impl on the context whose two consumer supertraits fail for different causes.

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
