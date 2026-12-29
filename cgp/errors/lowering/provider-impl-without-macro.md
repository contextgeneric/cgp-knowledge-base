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
`cargo-cgp` is not on hand. This is a **surfaced** class: one `E0277`
``the trait bound `GreetHello: IsProviderFor<GreeterComponent, Context>` is not satisfied``, with
its caret on the provider struct in the impl header. A `help:` lists the types that do implement
`IsProviderFor`, eight and a count, which are unrelated to the mistake, and a note says the bound
is required by the provider trait.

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
struct and component) and drops the check's `E0277` as its consequence when the macro would make
the check pass. A check of the provider for another component, another context, or other arguments
than the impl's stays, and so does one whose provider needs something else that the context lacks,
such as a field, with that need as its cause. A check entry that names no parameters for a
component that takes some has a mistake of its own, which keeps its `[CGP-E060]`. A call of the
component on such a context keeps rustc's `E0599`, which names the missing `IsProviderFor`
([`provider_impl_without_macro_called`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_called.rs)).

An impl that a `macro_rules!` macro writes, or one for a tuple, a primitive, or an alias, gets a
`[CGP-E002]` with rustc's list of implementors in place of this message, as a [known fault of the
tool](../../../cargo-cgp/issues/usability.md#faults-on-local-mistakes). The codes are in the
[cargo-cgp error-code catalog](../../../cargo-cgp/error-code.md).

## Resolving it

Add `#[cgp_provider]` to the impl, or write the provider with `#[cgp_impl]`, the idiomatic form, which
declares the provider struct with `new` and keeps `self` for the context.

## Related

- [`IsProviderFor`](../../reference/traits/is_provider_for.md): the marker trait the macro's second
  impl provides.
- [`#[cgp_provider]`](../../reference/macros/cgp_provider.md) and
  [`#[cgp_impl]`](../../reference/macros/cgp_impl.md): the macros that write the pair.
- [Wrong component half](wrong-component-half.md): the sibling class, where the header names the
  wrong trait.
