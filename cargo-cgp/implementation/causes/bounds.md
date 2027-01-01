# Unmet bounds

An ordinary trait bound that fails is itself the cause, and so is an associated type that is another
type than the one required. The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui).

## Leaves

Three bounds look like an ordinary one and have a cause of their own, which the trait or the hop
above tells. The classifier asks first whether a bound is on [a dispatched
payload](dispatch.md#leaves), then whether an abstract type asks for it, and then whether it asks
for [an error kind](errors.md#leaves). A bound that is none of these is an ordinary one,
`[CGP-E117]`.

**A bound of an abstract type, `[CGP-E134]`,** stands directly below `UseType<T>` as the provider
of the type, and is on that `T`. A bound further down, as `T: Copy` below `Option<T>: Copy`, is on
another type than the context binds, so it stays an ordinary one. The cause does not need a short
name, so it serves `cgp` 0.8.0 too
(`tests/ui/checks/check-trait-failure/types/abstract_type_misses_bound.rs`). When `T` is the key
of that abstract type itself, the sentence says so
(`tests/ui/checks/check-trait-failure/types/abstract_type_bound_to_own_key.rs`).

**At a check, the cause decides the headline before rustc's text is read.** A trait such as
`Debug` has a message of its own, which does not say "the trait bound". Where the bound is the
only cause, its sentence is the headline, as `[CGP-E006]`. Beside other causes, the headline
counts them for the trait that fails.

The causes `[CGP-E116]`, `[CGP-E117]`, and `[CGP-E134]` are named without the compiler.
`ordinary_bound`, `assoc_type_mismatch`, and `abstract_type_bound` in `cargo-cgp-bounds` ask their
context for [each fact](../architecture.md#the-compilers-context). This domain alone asks how a
bound prints, which type `UseType` gives a context, what an obligation on `UseDyn` holds, whether
`#[derive_dyn]` generated a trait, and what gives the associated type of a dispatched variant.

**An associated type other than a field's `Value` is read by normalizing the projection,** so one
query covers a `UseType<T>` wiring and a hand-written impl alike. The `abstract type` wording
needs all three things [`#[cgp_type]`](../../../cgp/reference/macros/cgp_type.md) generates. The
`Delegate` of an entry can mismatch in any table, the context's or a provider's own. The walk
reports a mismatch only where the trait of the associated type holds. The entry is then there, and
the lookup is no [dead-end](providers.md#leaves)
(`tests/ui/checks/check-trait-failure/types/delegate_type_mismatch.rs`,
`tests/ui/checks/check-trait-failure/types/provider_table_type_mismatch.rs`). An associated type
that does not normalize reads as `_`. A required type that itself names an associated type keeps
that form in the sentence, with what it normalizes to beside it where the program settles that
(`tests/ui/checks/check-trait-failure/types/abstract_type_mismatch_projected.rs`).

[The call-site anchor](../typed-resolution/call-site.md#the-receiver-and-the-candidate-traits) reports an
unbounded type parameter, `[CGP-E129]`, without a walk. The leaf holds the bound to add only where
the item can write it, and has no `help` otherwise.

An ordinary bound under `UseDyn<Tag>`'s impl, whose trait has an impl for `AsDyn`, is the field's
value lacking the trait that `#[derive_dyn]` generates. The hop above the leaf gives the `help` that
names the field and that trait. The impl's other bounds, such as the value's `Deref`, get none, and
neither does a field that `Tag` gives by its position, as `Index<0>` does
(`tests/ui/checks/check-trait-failure/field-types/use_dyn_field_of_consumer_trait.rs`,
`tests/ui/checks/check-trait-failure/field-types/use_dyn_field_without_deref.rs`,
`tests/ui/checks/check-trait-failure/field-types/use_dyn_tuple_field_of_consumer_trait.rs`).
On a partial value's context, the `help` says that dyn providers are not supported there, since the
field's trait object is over the struct
(`tests/ui/data/extensible-data/builder_step_use_dyn_on_partial.rs`).

## Leads

The leads read as follows:

| Leaf | Code | Reads as |
| --- | --- | --- |
| Abstract-type mismatch | `CGP-E116` | `` abstract type `Scalar` of `HasScalarType` on `Rectangle` is `u32`, but `f64` is required `` |
| Ordinary bound | `CGP-E117` | `` the trait bound `f64: Eq` is not satisfied `` |
| Unbounded type parameter | `CGP-E129` | `` the type parameter `Context` of `run` is not bounded by `CanGreet` `` |
| Bound of an abstract type | `CGP-E134` | `` the abstract type `Scalar` of `HasScalarType` is bound to `String` on `App`, but it requires `Copy` `` |
| The same with its own key | `CGP-E134` | `` the abstract type `Scalar` of `HasScalarType` is bound to its own key `ScalarTypeProviderComponent` on `App`, but it requires `Copy` `` |

An associated type outside CGP reads `associated type`
(`tests/ui/checks/check-trait-failure/types/plain_assoc_type_mismatch.rs`).

## Helps

A type parameter's `help` names the bound to add. Of the ordinary bounds, only a `UseDyn` field's
value has a `help`:

| Case | `help` |
| --- | --- |
| `UseDyn` field's value (`CGP-E117`) | `` the field `greeter` must hold `dyn DynGreeter<App>`, the trait `#[derive_dyn]` generates for `CanGreet` `` |
| The same on a partial context | `` dyn providers are not supported on a partial context, such as the builder of `Service` with `greeter` set `` |
| Unbounded type parameter (`CGP-E129`) | `` add the bound `Context: CanGreet` to `run` `` |

The cause of a bound that an abstract type asks for has none, since its sentence states the type
and the bound. A mismatch of an abstract type has no `help` either, since its sentence states both
types. A `help` that names the component's key would be wrong where a namespace redirects that
key, because an entry by the key then conflicts
(`tests/ui/checks/check-trait-failure/types/abstract_type_mismatch_wired_by_path.rs`). [Dispatched
payloads](dispatch.md#helps) gives the `help` of a dispatched variant's associated type.
