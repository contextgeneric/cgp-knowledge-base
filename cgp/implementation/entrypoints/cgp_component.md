# `#[cgp_component]`: implementation

`#[cgp_component]` derives a provider trait from the trait that it stands on, and writes a set of
impls that only forward calls between the two. The
[reference](../../reference/macros/cgp_component.md) has the syntax, the accepted traits, and the
expansion.

## Pipeline

The macro has three stages in `cgp-macro-core/src/types/cgp_component/`, each a plain struct that
holds what the next one needs:

- **`ItemCgpComponent`** holds the arguments and the trait as written. Its `preprocess` takes the
  [companion attributes](../asts/attributes/README.md) off the trait, so the later stages see a
  trait with foreign attributes alone.
- **`PreprocessedCgpComponent`** derives the key, the provider trait, and the two impls that
  connect the traits.
- **`EvaluatedCgpComponent`** holds these items. Its `to_items` adds the provider impls and what
  each companion attribute generates. `to_items_with_key` does the same with other items in place
  of the key's struct, which `#[cgp_type]` uses to put the key into [a
  module](cgp_type.md#the-modules-of-the-key).

[`#[cgp_type]`](cgp_type.md) and [`#[cgp_getter]`](cgp_getter.md) run the same stages, and add
their own impls to the evaluated component. They are also why the arguments have two types.
`CgpComponentRawArgs` holds what the user wrote, and `CgpComponentArgs` the names after the
defaults. The two macros fill their own default provider name in between, before the conversion
refuses a missing one.

**The parameters of `name:` are checked first.** The key's struct is declared with the parameters
of `name:`, while the impls use them as parameters of the trait. A name that the trait lacks would
be unbound in the impls, and give `E0425` in generated code. `check_component_name_params`
therefore looks each one up by its name and its kind, and reports it where it stands.

## Forwarding impls

Every impl that connects the traits has one shape: each of its items is the same item of another
type. `ForwardingImpl` in `functions/delegated_impls/` describes such an impl, and its
`into_item_impl` renders it, so a rule for all of them is written once. The name, the parameters,
the attributes, and the `unsafe` come from the trait that the impl is for. A builder gives the
rest:

| Impl for | Calls | Through | Added parameters | Added bounds |
| --- | --- | --- | --- | --- |
| the context, of the consumer trait | the context | the provider trait | the context, in front | the supertraits, and the provider trait on the context |
| `__Provider__` | the entry's `Delegate` | the provider trait | `__Provider__`, in front | the entry and `IsProviderFor` on the provider, and the provider trait on the `Delegate` |
| `UseContext` | the context | the consumer trait | none | the consumer trait on the context |
| `RedirectLookup<__Components__, __Path__>` | the `Delegate` at the path | the provider trait | `__Components__` and `__Path__`, behind | the entry at the path, and the provider trait on the `Delegate` |
| the wrapper of a `#[derive_delegate]` | `__Delegate__` | the provider trait | `__Components__` and `__Delegate__`, behind | the entry at the parameter, and the provider trait on `__Delegate__` |

`to_provider_impls` returns the last three with the impls for `UseDyn` and `UseDispatch`. Those
two do not forward one for one, so their attributes build them:
[`#[derive_dyn]`](../asts/attributes/derive_dyn.md) puts the value from a field in front of the
arguments, and [`#[derive_dispatch]`](../asts/attributes/derive_dispatch.md) starts a walk over
the variants. `ItemProviderImpls` then writes an `IsProviderFor` impl beside each of the five,
with [the bound that it adds](../../reference/traits/is_provider_for.md#behavior). The impls that
[`#[prefix]`](cgp_namespace.md#prefix) and `AsDyn` need implement other traits, and have none.

### The items

`signature_to_qualified_call_impl_item_fn` writes each call, also for `#[derive_dyn]`. A method
`load` with the parameters `T` and `N` calls `<Callee as Trait>::load::<T, N>(…)`, followed by
`.await` for an `async fn`:

- **The call names its trait.** A call such as `__Provider__::into(…)` is ambiguous (`E0034`) when
  another trait in scope has a method of that name for every type. The prelude alone has `into`
  and `from`, and a supertrait can add others.
- **The call passes the method's type and const parameters on,** since rustc cannot infer one that
  no argument mentions. It leaves lifetimes out. rustc infers them, and refuses an argument for
  one that the call binds late.
- **Associated types and consts name the callee's trait too,** and not the trait of the impl. The
  consumer impl reads its type from the provider trait, where the provider chose it.
- **The signature loses the `mut` of a parameter,** which only a default body can use, and which
  rustc would report as `unused_mut`. In `&mut self`, the `mut` belongs to the type and stays.

The arguments are forwarded by name. `arg_to_ident` therefore refuses a parameter without a name
of its own, at its pattern.

## The provider trait

`to_provider_trait` clones the consumer trait and changes the clone. So a default body, an
attribute, and a bound on an associated type stand in both traits, and a provider that leaves a
method out takes the default. The clone differs in three points:

- **`self` and `Self` become the context,** through [the visitors that `#[cgp_impl]` uses
  too](cgp_impl.md#the-rewrite-of-self-and-self). An own associated type or const keeps its
  `Self`, since each provider chooses it. The visitors get the names of these items for that.
- **The supertraits become a bound on the context.** The provider trait is implemented for a
  provider, which does not have them. rustc does not imply a trait's `where` clause for its impls,
  so each generated impl repeats the bound, and so must each provider.
- **`IsProviderFor` becomes the only supertrait.** `parse_is_provider_params` writes the
  component's parameters into its last argument.

**A parameter goes to two places, and they differ.** The last argument of `IsProviderFor` holds
every parameter, a lifetime as `Life<'a>`. The path of `RedirectLookup` holds the type parameters
alone, since a table's keys are types. So `HasReference<'a, T>` has the parameters `(Life<'a>, T)`
and the path segment `T`. `generic_params_to_path` puts all type parameters into one `ConcatPath`
bound, which is why an `open` entry can choose by a later parameter.

A const parameter has no form in either place. `parse_is_provider_params` refuses it for every
macro that builds a provider trait. The alternative would be a generated trait that uses the const
as a type.

**The line of the doc that names the key is added at the end.** `to_documented_provider_trait`
writes it when the trait is emitted, after an empty doc line when the user's doc comes before it.
The stored `provider_trait` lacks the line, because the impls and the dyn-compatible trait copy
its attributes. The line is there for the editor. A hover on the provider trait in a `use` shows
that trait alone, and a provider has to import the key beside it.

## The wrapper of `#[derive_delegate]`

`DeriveDelegateAttribute` takes any name as the wrapper, and not only `UseDelegate`, since a
component with two tables needs two types. It writes the parameters in parentheses as the key,
whatever their number: `(Shape)` is the type `Shape`, `(A, B)` is a tuple, and `(A,)` keeps its
comma and is a tuple of one.

New code dispatches with `open`, but the attribute is not dead code. CGP's error and handler
components are declared with it.

## Error spans

**The key's name stands at the provider's name.** Without `name:`, the key `GreeterComponent`
takes the span of `Greeter` in the attribute. With the span of the whole attribute,
go-to-definition on the key would also offer the macro, whose path lies in the same range. That
shows only from another crate, where the editor reads the recorded definition, so no test inside a
crate can find it. [The document on spans](../spans.md) has the background.

A test can see the place of an error, though. A module that declares its own `GreeterComponent`
beside the generated one gets an `E0428`, whose note points at `Greeter`. The fixture
[`duplicate_component_name.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_component_name.rs)
of `cargo-cgp` pins it. The class [conflicting wiring](../../errors/wiring/conflicting-wiring.md)
has the error itself.
