# Provider impl without the macro

A provider trait is implemented for a provider struct by a plain `impl`, without `#[cgp_provider]` or
`#[cgp_impl]`, so the compiler rejects the impl on the provider trait's own `IsProviderFor`
supertrait with an `E0277`.

## What triggers it

A provider trait has [`IsProviderFor`](../../reference/traits/is_provider_for.md) as a supertrait, so
the impl of the provider trait for a provider struct must come with an impl of `IsProviderFor` for
the same struct and component. [`#[cgp_provider]`](../../reference/macros/cgp_provider.md) writes
both, and so does [`#[cgp_impl]`](../../reference/macros/cgp_impl.md), which lowers to it. An impl
written by hand has no marker impl:

```rust
#[cgp_component(Greeter)]
pub trait CanGreet {
    fn greet(&self) -> String;
}

pub struct GreetHello;

impl<Context> Greeter<Context> for GreetHello { // no `#[cgp_provider]`
    fn greet(_context: &Context) -> String {
        "hello".to_owned()
    }
}
```

The macros cannot catch it, because nothing marks the plain impl as a provider impl until the
compiler checks its supertraits, so the mistake reaches the compiler as an
[acceptable failure](../../implementation/writing-guide.md#documenting-failure-modes).

## The raw diagnostic

This section describes what plain `cargo check` prints on stable `rustc`, the fallback when
`cargo-cgp` is not on hand. This is a **surfaced** class: one [`E0277`](../error_codes/e0277.md)
``the trait bound `GreetHello: IsProviderFor<GreeterComponent, Context>` is not satisfied``, with its
caret on the provider struct in the impl header. A `help:` lists the types that do implement
`IsProviderFor`, eight and a count, which are unrelated to the mistake, and a note says the bound is
required by the provider trait.

A wiring and check of the provider adds a second `E0277` on the context's check, naming the same
unmet `IsProviderFor`.

## Where the root cause is

The root cause is **present and is the headline**: the provider has no `IsProviderFor` impl, and the
caret sits on its name in the impl the user wrote. The output does not say that a macro writes the
impl, and its implementor list points at nothing the reader can use.

## How cargo-cgp presents it

`cargo-cgp` words the `E0277` as `[CGP-E039]`, with the headline
``the impl of `Greeter` for `GreetHello` is written without `#[cgp_provider]` ``, adds a `help` to
add `#[cgp_provider]` to the impl or write the provider with `#[cgp_impl]`, and drops the
implementor list. The tool recognizes it structurally (the failing span is the `Self` type of a
local impl the user wrote of a CGP provider trait, and no `IsProviderFor` impl exists for that
struct and component) and drops the check's `E0277` as its consequence when the macro would make the
check pass. A check of the provider for another component, another context, or other arguments than
the impl's stays, and so does one whose provider needs something else that the context lacks, such
as a field, with that need as its cause. A check entry that names no parameters for a component that
takes some has a mistake of its own, which keeps its `[CGP-E060]`. The codes are in the
[cargo-cgp error-code catalog](../../../cargo-cgp/error-code.md).

## Resolving it

Add `#[cgp_provider]` to the impl, or write the provider with `#[cgp_impl]`, the idiomatic form, which
declares the provider struct with `new` and keeps `self` for the context.

## Backing fixtures

- [`lowering/provider-impl-without-macro/provider_impl_without_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro.rs):
  the impl alone; one `[CGP-E039]`.
- [`lowering/provider-impl-without-macro/provider_impl_without_macro_wired.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_wired.rs):
  the same wired and checked; the check's `E0277` is dropped as the mistake's consequence.
- [`lowering/provider-impl-without-macro/provider_impl_without_macro_called.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_called.rs):
  the same wired by an entry and through a namespace, and called on each context; each call keeps
  rustc's `E0599`, which names the provider's missing `IsProviderFor`.
- [`lowering/provider-impl-without-macro/provider_impl_without_macro_beside_wrong_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_beside_wrong_provider.rs):
  the impl beside a check that fails on another provider; the check keeps a `[CGP-E002]` of its own.
- [`lowering/provider-impl-without-macro/provider_impl_without_macro_unit_check.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_unit_check.rs):
  the impl beside a check entry of a component with a parameter that names none; the check becomes
  `[CGP-E060]`.
- [`lowering/provider-impl-without-macro/provider_impl_with_partial_marker.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_with_partial_marker.rs):
  a provider with an `IsProviderFor` impl for one context and a provider-trait impl for every
  context; not `[CGP-E039]`, since the provider has a marker impl, so the error falls to the
  `[CGP-E002]` text rewrite (`usability`).
- [`lowering/provider-impl-without-macro/provider_impl_from_macro_rules.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_from_macro_rules.rs):
  the impl written by a `macro_rules!` macro, which the tool does not take; the error falls to the
  `[CGP-E002]` text rewrite over rustc's implementor list (`usability`).
- [`lowering/provider-impl-without-macro/provider_impl_without_macro_self_types.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_self_types.rs):
  the impl for an enum and for a provider of another component, which are `[CGP-E039]`, and for a
  tuple, `u32`, and an alias, which fall to `[CGP-E002]`, as does an ordinary trait with
  `IsProviderFor` as its supertrait (`usability`).
- [`lowering/provider-impl-without-macro/provider_impl_without_macro_generic_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_generic_provider.rs):
  a provider with a parameter, wired and checked as `GreetWith<u32>`; one `[CGP-E039]`.
- [`lowering/provider-impl-without-macro/provider_impl_without_macro_instances.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_instances.rs):
  providers in a module, with a lifetime and a constant, with a default argument, inside another
  provider, and for a component with parameters; one `[CGP-E039]` for each impl.
- [`lowering/provider-impl-without-macro/provider_impl_without_macro_beside_near_failures.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_beside_near_failures.rs):
  such providers wired for another component, another context, and other arguments than their impls
  take; each check stays, two of them as the `[CGP-E002]` text rewrite (`usability`).
- [`lowering/provider-impl-without-macro/provider_impl_without_macro_default_argument.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_default_argument.rs):
  a provider wired without its default argument, and checked for the default type and for another
  one; both checks stay as the `[CGP-E002]` text rewrite (`usability`).
- [`lowering/provider-impl-without-macro/provider_impl_without_macro_with_other_mistakes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_with_other_mistakes.rs):
  such providers on a context that lacks a field for one and a bound for another; a `[CGP-E001]` for
  each need beside the `[CGP-E039]`s, and no report for the check that lacks only the macro.

## Related

- [`IsProviderFor`](../../reference/traits/is_provider_for.md): the marker trait the macro's second
  impl provides.
- [`#[cgp_provider]`](../../reference/macros/cgp_provider.md) and
  [`#[cgp_impl]`](../../reference/macros/cgp_impl.md): the macros that write the pair.
- [Wrong component half](wrong-component-half.md): the sibling class, where the header names the
  wrong trait.
- [`E0277`](../error_codes/e0277.md): the Rust error code this class is reported under.
