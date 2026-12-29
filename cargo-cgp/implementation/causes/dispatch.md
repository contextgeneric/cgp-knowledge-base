# Dispatched payloads

A `#[cgp_auto_dispatch]` or `#[derive_dispatch]` walk reaches each variant's payload, and the cause
is a payload that lacks the trait or gives another associated type.

## Leaves

`payload_cause` in `cargo-cgp-dispatch` names a payload's leaf. It asks its context for
[each fact](../architecture.md#the-compilers-context), so it needs no compiler. A bound is on a
payload when a `#[cgp_auto_dispatch]` walk's step is directly above it, under these conditions:

- **The step:** the parent is a dispatch walk's step, and the bound's trait is a
  `#[cgp_auto_dispatch]` trait.
- **The payload:** the bound's `Self` is the step's payload, which has no impl of the trait beside
  the macro's blanket impl. An impl counts for the kind of its type: one for the payload's struct
  with other arguments counts, and so does one for another shared reference where the payload is a
  shared reference.

The leaf is then `[CGP-E130]`, which names the variant and its payload, or the fieldless variant
whose payload is `Nil`
(`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_missing_variant_impl.rs`,
`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_fieldless_variant.rs`). A `#[derive_dispatch]`
walk puts a provider hop below its step, so its payload's missing wiring keeps its own leaf
(`tests/ui/checks/check-trait-failure/dispatch/dispatch_receiver_payload_impl_missing.rs`). A
payload with an impl of its own is no such leaf, since implementing the trait is then not the fix.
[The walk](../typed-resolution/walk.md#which-obligations-the-walk-follows) goes on to what that impl
lacks
(`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_payload_impl_fails_deeper.rs`). The leaf
carries the enum when the walk's context is the enum that declares the variant, and the local
payloads' `help` names it. That `help` needs the payload to be local to the orphan rule, so that an
impl of the trait for it cannot conflict with the blanket impl. A type of the checked crate is, also
behind a reference and in a `#[fundamental]` struct such as `Box`, and so is a trait object of one
of the crate's traits
(`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_recursive_box_variant.rs`,
`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_borrowed_payload_missing_impl.rs`,
`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_boxed_trait_object_payload.rs`,
`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_foreign_payload_missing_impl.rs`).

A payload that is a dispatched enum itself is no cause where its own variants are known. The walk
[goes on into its dispatch](../typed-resolution/walk.md#which-obligations-the-walk-follows), and the
leaf names the payload there that lacks the trait
(`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_nested_enum_missing_payload_impl.rs`). An
enum without the data derive is the cause itself
(`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_nested_enum_missing_derive.rs`).

The hop above an associated type's mismatch says what gives the type. The mismatch is a projection
that fails directly below a dispatch walk's step, and the kind of dispatch decides the case:

- **Provider dispatch, under `#[derive_dispatch]`:** the leaf names the provider the context wires
  for the payload, in place of `UseDispatch`'s inner `UseContext`. The search follows the impls'
  clauses of the provider trait or its consumer. It passes what looks the next provider up in a
  table: an aggregate provider, which has no impl of the trait of its own, and `RedirectLookup` and
  `UseDelegate`, whose impls require `DelegateComponent`. It ends at the first other provider, since
  that one gives the type itself. So a combinator such as `ComposeHandlers` is named as a whole, and
  not by its first stage, which can give the right type
  (`tests/ui/checks/check-trait-failure/dispatch/dispatch_piped_provider_associated_type_mismatch.rs`).
  The same holds for an adapter such as `Promote`, whose impl asks for another component
  (`tests/ui/checks/check-trait-failure/dispatch/dispatch_promoted_provider_associated_type_mismatch.rs`).
  A provider of the program always ends the search
  (`tests/ui/checks/check-trait-failure/dispatch/dispatch_associated_type_mismatch.rs`,
  `tests/ui/checks/check-trait-failure/dispatch/dispatch_inner_provider_associated_type_mismatch.rs`,
  `tests/ui/checks/check-trait-failure/dispatch/dispatch_aggregate_provider_associated_type_mismatch.rs`).
- **Receiver dispatch, under `#[derive_dispatch]`:** the search ends at the payload's own impl of
  the consumer trait, which the leaf names
  (`tests/ui/checks/check-trait-failure/dispatch/dispatch_receiver_associated_type_mismatch.rs`).
- **`#[cgp_auto_dispatch]`:** the payload's impl of the dispatched trait gives the type. The macro
  writes that impl for a payload that is a dispatched enum itself, and takes the type from its first
  variant. So `type_giver` goes on to the payload there, until it is at a type with an impl of the
  program's own
  (`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_nested_enum_associated_type_mismatch.rs`,
  `tests/ui/hidden/unsatisfied-dependency/auto_dispatch_payload_enum_with_own_impl.rs`).

The provider `SearchDispatchedOwner` in `cargo-cgp-dispatch` decides the case, and `wired_owner`
follows the search, which ends after eight impls, or where the wiring leads back to `UseContext`.
The [decision on the mismatch](bounds.md#leaves) asks for the result through
`CanFindDispatchedOwner`. A failed search keeps `UseContext` without a `help`. For a payload that is
wired to `UseDispatch` itself, the search ends there, and does not go on to the payloads of the
inner enum. The message names `UseDispatch` then, and has no `help`, since no program can change the
type that `UseDispatch` gives
(`tests/ui/checks/check-trait-failure/dispatch/dispatch_nested_enum_associated_type_mismatch.rs`).
Any other trait's type comes from the enum, such as a payload's `HasErrorType` under receiver
dispatch, so it gets no dispatch `help`
(`tests/ui/checks/check-trait-failure/dispatch/dispatch_receiver_imported_type_mismatch.rs`).

## Leads

The leads read as follows:

| Leaf | Code | Reads as |
| --- | --- | --- |
| Dispatched payload without its trait | `CGP-E130` | `` the payload `Square` of the variant `Square` does not implement `HasArea` `` |
| Fieldless variant | `CGP-E130` | `` the fieldless variant `Empty` has no payload that implements `HasArea` `` |

## Helps

The `help`s read as follows:

| Case | `help` |
| --- | --- |
| Payloads of the checked crate (`CGP-E130`) | `` implement `HasArea` for `Square` and `Triangle`: `#[cgp_auto_dispatch]` implements it for `Shape` by calling each variant's payload `` |
| A foreign payload | `` hold `String` in a payload struct, as `Named(Named)` with `pub struct Named(pub String);`, and implement `HasArea` for `Named`; an impl for `String` conflicts with the macro's blanket impl `` |
| A fieldless variant | `` give the variant `Empty` a payload, as `Empty(Empty)` with `pub struct Empty;`, and implement `HasArea` for `Empty`, or dispatch the enum with `#[derive_dispatch]`; an impl for `Nil` conflicts with the macro's blanket impl `` |
| A provider's associated type (`CGP-E116`) | `` dispatch takes `Summary` from the first variant, so make `SummarizePen` give `String` `` |
| A payload impl's associated type | `` dispatch takes `Unit` from the first variant, so make `Square`'s impl of `HasUnit` give `&str` `` |

The payloads of the checked crate share one `help`. A foreign payload and a fieldless variant each
get a payload struct named after the variant instead, since an impl for the foreign type or for
`Nil` would conflict with the macro's blanket impl.

The payload struct for a foreign type has to compile, which two kinds of payload affect. One that
names a type like its variant, as `String(String)`, gets a struct with a longer name,
`StringPayload`, since `pub struct String(pub String);` would hold itself
(`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_payload_named_like_its_variant.rs`). For one
that is printed without its lifetime, as `&str` or `Cow<'_, str>`, the `help` asks for a struct and
does not write it
(`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_foreign_payload_with_lifetime.rs`).

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- [`helps.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/domain/cargo-cgp-dispatch/tests/dispatch/helps.rs):
  the `help`s of local and of foreign payloads, over the domain alone.
- [`dispatch_owner.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/domain/cargo-cgp-dispatch/tests/dispatch/dispatch_owner.rs):
  the owner of a dispatched variant's associated type, and the search for it, over a program given
  as lists.
- [`payload_cause.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/domain/cargo-cgp-dispatch/tests/dispatch/payload_cause.rs):
  the cause of a payload without its trait, and each bound that is passed on, over such lists.
- [`cargo-cgp-rustc-context/tests/rustc_context/dispatch_causes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-context/tests/rustc_context/dispatch_causes.rs):
  the cause of a payload without its trait, and the search for that owner, over walks and wiring
  that the compiler built.
- [`cargo-cgp-rustc-dispatch/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-dispatch/tests):
  what the compiler answers about a payload.
- [`cargo-cgp-rustc-dispatch-walks/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-dispatch-walks/tests):
  which traits are dispatched, and what a walk and its steps are read as.
- [`cargo-cgp-rustc-handle/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-handle/tests)
  and [`cargo-cgp-rustc-solver/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-solver/tests):
  in the `bounds.rs` of each, what it answers about a bound and a provider's context, which the walk
  asks too. The one of the solver's crate has the bounds over a lifetime.
- `tests/ui/hidden/unsatisfied-dependency/` and `tests/ui/checks/check-trait-failure/dispatch/`: the
  domain's causes.

## Source

- [`cargo-cgp-rustc-dispatch`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-dispatch):
  what the compiler answers about a payload, and which provider stands for the context.
- [`cargo-cgp-rustc-handle`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-handle):
  in `bound.rs`, what it answers about a bound, from which the search for a variant's type starts.
- [`cargo-cgp-dispatch`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-dispatch):
  the causes with their sentences, `help`s, and code, the decision on a payload in
  `payload_cause.rs`, and the one on what gives a variant's type in `dispatch_owner.rs`,
  `type_giver.rs`, and `wired_owner.rs`.
- [`cargo-cgp-bounds`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-bounds):
  the question of what gives a dispatched variant's associated type, and the `help` on it.
