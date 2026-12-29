# `#[cgp_type]`: implementation

`#[cgp_type]` runs the [`#[cgp_component]`](cgp_component.md) pipeline over a trait with one
associated type, and adds two provider impls, for `UseType` and for `WithProvider`. This document
covers what the macro adds. The [reference](../../reference/macros/cgp_type.md) has the syntax, the
expansion, and the types that the macro leaves out.

## The default name

Without a name in the attribute, `cgp_type` names the provider trait after the associated type, as
`ScalarTypeProvider`. It has to do so before the shared pipeline runs, which rejects a missing name
with "the `provider` key must be given". The arguments are therefore parsed in their raw form first.
The attribute's grammar and the names of the other items are those of `#[cgp_component]`.

## The two extra impls

`ItemCgpType` wraps the evaluated component. Its `to_items` emits the items of the component, then
the two impls, each with [the matching `IsProviderFor` impl](cgp_provider.md#the-markers-impl).

`AssocTypeParam` gives both impls their parameter `__Type__`, with the bound of the associated type
as its predicate. It reads the item of the *provider* trait, and not of the trait that the user
wrote:

- **`Self` as the context.** In the two impls, `Self` is `UseType<…>` or `WithProvider<…>`. The
  provider trait has `__Context__` in its place already, so a bound on `Self`, on a supertrait's
  type, or on an imported type keeps its meaning.
- **`Self::Scalar` as the type itself.** This one stays in the provider trait, where it is the
  provider's own type, and `AssocTypeParam` replaces it by the parameter. So
  `type Scalar: Mul<Output = Self::Scalar>` gives `__Type__: Mul<Output = __Type__>`.
- **The reserved name.** A parameter named after the type would hide a trait of that name in the
  bound, as in `type Error: Error`.

The impls copy the generics of the provider trait and put their own parameters in front, so a
`?Sized` parameter and its bounds carry over. Lifetimes still come first in the output, as
[the overview](../README.md#generic-parameter-insertion-and-lifetime-ordering) explains.

`#[derive_dyn]` is rejected in `to_items`, before any item is emitted. The collector of attributes
is shared with `#[cgp_component]`, and accepts it.

## Gaps in the tests

No test has a trait with a lifetime parameter under this macro. The keyed form of the attribute is
tested, without a snapshot.
