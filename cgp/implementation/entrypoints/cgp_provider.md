# `#[cgp_provider]` and `#[cgp_new_provider]`: implementation

Both macros leave an impl of a provider trait as it is, and derive the impl of
[`IsProviderFor`](../../reference/traits/is_provider_for.md) from it. `#[cgp_new_provider]` also
declares the provider's struct. The [reference](../../reference/macros/cgp_provider.md) has the
syntax, the refused inputs, and the expansion.

## Pipeline

`ItemCgpProvider::lower`, in `cgp-macro-core/src/types/cgp_provider/`, is the only stage. It is
also the last stage of [`#[cgp_impl]`](cgp_impl.md), and the macros for handler functions build an
`ItemCgpProvider` themselves. The struct is declared when `ProviderArgs::new` is set. No attribute
of the two macros can set it. `#[cgp_new_provider]` does so after parsing, and `#[cgp_impl]`
passes its own `new` on.

## The marker's impl

`ItemProviderImpl` in `types/provider_impl.rs` pairs a provider impl with the component's key, and
derives the second impl. It copies the first one, removes the items and attributes, and changes
the trait. The bounds are therefore the same by construction, and an error on the marker names
what the provider lacks. [`#[cgp_component]`](cgp_component.md#forwarding-impls),
[`#[cgp_type]`](cgp_type.md), and [`#[cgp_getter]`](cgp_getter.md) use it for the provider impls
that they generate.

**The arguments are split by kind.** `ProviderImplArgs` takes the first type argument of the
provider trait as the context, and puts all others into the tuple of parameters, a lifetime as
`Life<'a>`. Lifetimes stand in front of the context in Rust's order, so the first argument alone
would not do. A const argument is refused, since the tuple holds types.

**One bound is added.** `visitors/replace_provider.rs` puts an `IsProviderFor` bound in front of
each bound on the component's own provider trait, and leaves the bound itself in place.
[The reference](../../reference/traits/is_provider_for.md#behavior) has the rule and its reason.
The visitor does not use `ProviderImplArgs`. It takes the first argument as the context, finds a
lifetime there for a component that has one, and adds nothing, without an error. That is
[the known issue](../../reference/traits/is_provider_for.md#known-issues) on lifetimes, and the
snapshot in
[`lifetime_inner_provider.rs`](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/higher_order_providers/lifetime_inner_provider.rs)
shows it.

### The key

Without a key in the attribute, `component_type` takes the trait's path from the header and adds
`Component` to its last name. It keeps the rest of the path, so
`impl crate::components::Greeter<…>` finds `crate::components::GreeterComponent` without an
import.

**The key stands at the trait's name.** It is the token that rustc cannot resolve when the import
is missing, so the `E0425` marks the name in the header, and not the attribute. In rust-analyzer,
a hover on the trait's name shows the key as well. Go-to-definition still has one target, since
[the key's struct](cgp_component.md#error-spans) stands at the same name as the trait in
`#[cgp_component]`.

## The provider struct

`EmptyStruct` declares the struct, and also the keys of components and the tables that a `new`
opens in [`delegate_components!`](delegate_components.md).
[The reference](../../reference/macros/cgp_provider.md#cgp_new_provider) has the shapes. The code
has reasons for these points:

- **One parameter stands alone,** as `PhantomData<Inner>`. With parentheses, rustc's lint
  `unused_parens` would fire in the user's crate, since the tokens have the user's span.
- **A lifetime is held as `Life<'a>`,** which makes the struct invariant in it. Nobody constructs
  a provider, so this matters only where two of its types have to agree.
- **A const parameter stays on the struct** and out of the `PhantomData`, which takes types. A
  table can have one. A provider behind `new` cannot, by
  [a known issue](../../reference/macros/cgp_impl.md#known-issues).
- **All tokens have the span of the struct's name,** so a name that is declared twice is reported
  there (`E0428`).
