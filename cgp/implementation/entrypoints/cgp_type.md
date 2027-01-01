# `#[cgp_type]`: implementation

`#[cgp_type]` runs the [`#[cgp_component]`](cgp_component.md) pipeline over a trait with one
associated type, puts the key into a module with a short name, and adds two provider impls, for
`UseType` and for `WithProvider`. This document covers what the macro adds. The
[reference](../../reference/macros/cgp_type.md) has the syntax, the expansion, and the types that
the macro leaves out.

## The default name

Without a name in the attribute, `cgp_type` names the provider trait after the associated type, as
`ScalarTypeProvider`. It has to do so before the shared pipeline runs, which rejects a missing name
with "the `provider` key must be given". The arguments are therefore parsed in their raw form first.
The attribute's grammar and the names of the other items are those of `#[cgp_component]`.

## The module of the key

`type_key_items` writes what stands in place of the marker struct: [the module, the re-export, and
the marker's impl](../../reference/macros/cgp_type.md#the-module-of-the-key). Each part has a
reason:

- **An alias as the short name.** With a struct of its own, `Error: UseType<..>` and `open Error;`
  would compile, and mean another key than the full name.
- **The key declared inside the module.** An alias of `super::ErrorTypeProviderComponent` fails
  when the trait stands in the body of a function, which `super` does not reach. rustdoc puts the
  code of a doctest into one.
- **The re-export without the short name.** With a glob, a bare `Error` beside the trait would be
  the key, and would hide a forgotten `#[use_type]`.
- **A re-export and not an alias of the key.** The re-export has a cost: it clashes with [a glob
  import that brings in a module of the same
  name](../../reference/macros/cgp_type.md#the-key-and-its-short-name). An alias,
  `pub type ErrorTypeProviderComponent = ..;`, would avoid the clash. But rustc would then print
  the key of a local trait through its module, in the most common error of a new context, and the
  key would not work as a value. A path through `self` would avoid the clash as well, but it
  misses a trait in the body of a function.
- **No `#[doc(hidden)]`,** although each abstract type adds a module to the docs. rust-analyzer
  does not offer to import an item that another crate hides.
- **The marker's impl over the short name.** rustc then counts the alias as used. Otherwise it
  warns in a private module, and an `allow` would fail under `#![forbid(dead_code)]`.
- **The author's lint levels on the module,** those of the trait and of its type. The names in the
  module repeat the author's, outside an `#[allow(non_camel_case_types)]` on the trait. `expect`
  is left out, since it warns where the lint does not fire.
- **Two forms of doc links.** rustdoc resolves the link of the key inside the module, so it goes
  through `super`, and that of the module beside the trait.

`key_module_ident` makes the module's name from that of the provider trait, which is unique beside
the trait. An underscore stands in front of a capital that follows a lowercase letter or a digit,
and of the last capital of a run that a lowercase letter follows. A test compares the function with
a model on every short name.

**The names that clash get no special case,** since [the macros stay
simple](https://github.com/contextgeneric/cgp/blob/main/crates/macros/README.md#keep-the-macros-simple).
Only a name that is no identifier, as `move`, is an error of the macro. `syn` takes `gen` for an
identifier, so rustc reports that one.

**The places:** the module stands on the provider's name, where a clash is then reported. Its
tokens still count as the macro's, by `located_at`. With the author's own place, `unreachable_pub`
would report the module of a trait in a private module, and offer to replace the author's word.
The short name takes the place of the associated type. The path in the marker's impl keeps the
macro's place, since an editor would otherwise find it at the author's word.

## The two extra impls

`ItemCgpType` wraps the evaluated component. Its `to_items` emits the items of the component, by
`to_items_with_key`, then the two impls, each with [the matching `IsProviderFor`
impl](cgp_provider.md#the-markers-impl).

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
`?Sized` parameter and its bounds carry over. Lifetimes still come first in the output, as [the
document on the framework](../framework.md#the-order-of-lifetimes) explains.

`#[derive_dyn]` is rejected in `to_items`, before any item is emitted. The collector of attributes
is shared with `#[cgp_component]`, and accepts it.

## Gaps in the tests

No test has a trait with a lifetime parameter under this macro. The keyed form of the attribute is
tested, without a snapshot.
