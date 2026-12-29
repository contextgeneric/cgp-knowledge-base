# Orphan-rule violation

A generated impl registers a component into a *foreign* namespace with no local type anywhere in the
impl, which Rust's orphan rule forbids, so the expansion fails with `E0210` (or `E0117`), the
failure a crate hits when it tries to add namespace wiring for a namespace, component, or path it
does not own.

## What triggers it

The mistake is registering into a namespace whose *trait* the crate does not own, keyed on a type
the crate also does not own: an impl of a foreign trait for a foreign type. A namespace registration
lowers to `impl<Param> Namespace<Param> for Key`, and Rust accepts a foreign-trait impl only when a
local type covers its parameters. When both the namespace and the key are foreign, nothing is local,
so the orphan rule rejects it. Three constructs register into a namespace, and each hits the rule
the same way when nothing local is in reach.

The first is a **prefixed `#[default_impl]`**, where the component carries `#[prefix(@app in …)]` so
its namespace key is a path built from the `cgp`-owned `PathCons`/`Symbol` list and the upstream
component marker, every element foreign to a downstream crate:

```rust
// In a downstream crate, for an upstream prefixed component `Announcer`:
#[cgp_impl(new AnnounceQuietly)]
#[default_impl(@app.AnnouncerComponent in AppNamespace)] // AppNamespace + path all foreign
impl Announcer
where
    Self: HasName,
{
    fn announce(&self) -> String { format!("(psst, {})", self.name()) }
}
```

The second is an **unprefixed `#[default_impl]` keyed on a foreign component marker**, which shows
the restriction is not about prefixes: `#[default_impl(GreeterComponent in AppNamespace)]` for a
foreign, unprefixed `GreeterComponent` expands to
`impl<Components> AppNamespace<Components> for GreeterComponent`: a bare foreign marker as the key,
still foreign trait for foreign type. A per-type default reaches the same impl with an ordinary type
as the key: `#[default_impl(String in DefaultImpls1<ErrorRaiserComponent>)]` names a foreign
component's table and a type the crate does not own, and a primitive such as `u64` is foreign too.

The third is a **`cgp_namespace!` block without `new`** that re-opens a foreign namespace to add an
entry. Omitting `new` tells the macro the namespace trait exists elsewhere and to emit only the
entry impls, so `cgp_namespace! { AppNamespace { GreeterComponent => @foo } }` for a foreign
`AppNamespace` emits `impl<Table> AppNamespace<Table> for GreeterComponent { type Delegate = … }`,
again foreign trait for foreign key.

Every form reduces to the same fact: a foreign namespace trait implemented for a foreign key, with
no local type to satisfy the orphan rule. This is a whole-program coherence fact CGP cannot see from
the macro invocation, so it lowers the impl faithfully and defers to the compiler. The orphan-*safe*
counterpart is owning *either* end: a crate may register a *local* component's marker into a foreign
namespace (the key is local), or add entries to a namespace whose trait it owns; only when both are
foreign does the impl become an orphan.

A wiring table on a type of another crate meets the same rule through the traits of the table.
`delegate_components! { Vec<u8> { … } }` compiles for a component of the program's own. For a
component of another crate, it fails with both codes.

## The raw diagnostic

This section describes what plain `cargo check` prints; `cargo-cgp` reshapes this class into a
CGP-framed message (see [How cargo-cgp presents it](#how-cargo-cgp-presents-it)), so what follows is
the raw baseline the tool starts from. The compiler reports **`E0210`**, "type parameter `…` must be
used as an argument to some local type", naming the impl's uncovered table parameter, with two
explanatory notes: "implementing a foreign trait is only possible if at least one of the types for
which it is implemented is local," and "only traits defined in the current crate can be implemented
for a type parameter." Which parameter is named, and where the caret lands, follows the construct
that generated the impl: a `#[default_impl]` names **`__Components__`**, lands the caret on the
`#[cgp_impl]` attribute, and attributes the error to the `cgp_impl` macro; a `cgp_namespace!`
re-open names **`__Table__`** (the namespace table parameter), lands the caret on the whole
`cgp_namespace!` block, and attributes the error to the `cgp_namespace` macro. The parameter differs
only because the two constructs name their table parameter differently; the violation is identical.
An impl that a program writes by hand can name a foreign type in place of the table parameter, as
`impl AppNamespace<()> for GreeterComponent` does. It has no uncovered parameter, so it gets the
sibling orphan error **`E0117`** ("only traits defined in the current crate can be implemented for
types defined outside of the crate"), with the caret on the impl. Both are the orphan rule rejecting
the same foreign-trait-for-foreign-type impl.

The rule the compiler is enforcing here is coherence, and understanding it explains why the error
frames the fix as a matter of *ownership*. Coherence requires that for any trait and type there is
at most one impl, and the orphan rule preserves that across crates by forbidding an impl of a
foreign trait unless a local type appears in it before any uncovered type parameter. Were an orphan
impl allowed, two unrelated crates could each implement the foreign trait for the foreign type in
incompatible ways, and adding a dependency could silently break a build; the orphan rule rejects
the impl up front precisely so that can never happen. `E0210` is the specific form of this rule for
an impl whose only "type" in the covering position is a bare type parameter (`__Components__`),
which no local type covers. The current rule and its wording come from [RFC 2451 (re-rebalancing
coherence)](https://rust-lang.github.io/rfcs/2451-re-rebalancing-coherence.html). [The orphan
rule](../rust-codes.md#the-orphan-rule) says when each of the two codes comes.

## Where the root cause is

The mechanical cause is **present** (the error names the foreign trait and the offending type
parameter) but the *actionable* cause is CGP-specific and the diagnostic does not state it. What the
compiler cannot say is that the impl is foreign because a namespace registration landed on a
namespace and key the crate does not own, nor that the remedy is a matter of crate ownership. So
while this is not a hidden class, reading the raw `E0210` leaves a user who does not know CGP's
namespace mechanics without the fix; the gap is knowledge, not information the compiler withheld.

## How cargo-cgp presents it

`cargo-cgp` reshapes this class into a `[CGP-E022]` message that names the foreign namespace and key
rather than the machinery parameter. The header reads
`` cannot register the foreign <key> into the foreign namespace `<Namespace>` ``, where `<key>` is
`` component `GreeterComponent` `` for a bare marker, `` type `String` `` for a per-type default, or
`` path `@app.AnnouncerComponent` `` for a prefix path (resugared from its `PathCons<Symbol<…>>`
list), and the raw coherence notes are replaced by one `help` carrying the ownership-based fix from
[Resolving it](#resolving-it) below. The caret still points at the offending `#[cgp_impl]`
attribute, `cgp_namespace!` block, or hand-written impl, and the Rust code stays `E0210`/`E0117`,
kept alongside the `[CGP-E022]` tag.

The tool recovers what it names from the compiler, not the error text: it finds the offending impl
at the caret, confirms it is a foreign namespace trait (recognized by the single-`Delegate`
fingerprint every `cgp_namespace!` trait and the built-in `DefaultNamespace`/`DefaultImpls…` share)
implemented for a foreign key, and reads the trigger off the impl's own parameter (`__Table__` for a
`cgp_namespace!` re-open, `__Components__` for a `#[default_impl]`/`#[prefix]` registration) so the
`help` names the fix that fits: keying the registration on a local component (or registering it from
the namespace's crate) for a registration, and inheriting the namespace into a new local one for a
re-open. An impl written by hand has neither parameter, and gets the `help` of a registration. The
triggers and key shapes are pinned by the fixtures under
[`wiring/orphan-rule/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/wiring/orphan-rule);
`[CGP-E022]` is catalogued in the [cargo-cgp error-code catalog](../../../cargo-cgp/error-code.md).

## Resolving it

Own one end of the impl. Register the default from the crate that owns the namespace, or key it on a
**local** component whose marker the registering crate owns
(`#[default_impl(LocalComponent in Namespace)]`), which satisfies the orphan rule because a local
type is present. When the wiring genuinely must live downstream of the namespace, use a namespace
*body* entry rather than a per-component `#[default_impl]`, per the
[namespaces guide](../../guides/namespaces-and-prefixes.md). To *extend* a foreign namespace, do not
re-open it with a bare `cgp_namespace!` block; define a **new local namespace that inherits it**
(`cgp_namespace! { new Local: ForeignNamespace { … } }`), which is orphan-safe because every emitted
impl is for the local namespace trait. See
[`DefaultNamespace`](../../reference/traits/default_namespace.md) for the orphan-safe registration
patterns.

## Notes for tooling

`cargo-cgp` reshapes this class, as [How cargo-cgp presents it](#how-cargo-cgp-presents-it)
describes: it recognizes the shape, a namespace trait (a `cgp_namespace!` trait, `DefaultNamespace`,
or a `DefaultImpls…`, told apart by their single-`Delegate` fingerprint) implemented for a foreign
component marker, type, or `PathCons<Symbol<…>>` list, and translates the generic orphan message into the
CGP remedy: own one end, by keying the registration on a local component, registering it from the
namespace's own crate, or (for a `cgp_namespace!` re-open) inheriting the namespace into a new local
one. The raw diagnostic was accurate but framed a CGP wiring decision as a bare coherence rule, so
the value the rewrite adds is the translation, not the extraction.

## Backing fixtures

Each fixture sits under `wiring/orphan-rule/`, where its `.cgp.stderr` pins the output of
`cargo-cgp` and its `.rust.stderr` the raw baseline, an `E0210` unless its entry says otherwise.

- [`wiring/orphan-rule/default_impl_foreign_prefix_path.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/default_impl_foreign_prefix_path.rs):
  a downstream crate registering a `#[default_impl]` for an upstream *prefixed* component into the
  upstream namespace, so the key is a foreign `PathCons<Symbol<…>>` path; the reshaped snapshot
  names the `` path `@app.AnnouncerComponent` `` and the foreign namespace.
- [`wiring/orphan-rule/default_impl_foreign_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/default_impl_foreign_component.rs):
  the same `#[default_impl]` orphan keyed on a foreign *unprefixed* component marker rather than a
  path, showing the restriction is not specific to prefixes; the snapshot names the
  `` component `GreeterComponent` `` instead.
- [`wiring/orphan-rule/default_impl_foreign_type_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/default_impl_foreign_type_key.rs)
  and
  [`default_impl_foreign_primitive_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/default_impl_foreign_primitive_key.rs):
  a per-type default keyed on a foreign struct and on a primitive; the snapshots name the
  `` type `String` `` and `` type `u64` ``.
- [`wiring/orphan-rule/orphan_registration_beside_plain_orphan.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/orphan_registration_beside_plain_orphan.rs):
  an orphan registration beside plain orphan impls, one written by a `macro_rules!` macro, which keep
  rustc's `E0117`. Its pass-through counterpart,
  [`pass-through/plain_orphan_beside_type_registration.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/plain_orphan_beside_type_registration.rs),
  has legal registrations beside the plain impl.
- [`wiring/orphan-rule/orphan_registration_under_renamed_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/orphan_registration_under_renamed_macro.rs):
  a registration through `#[cgp_impl]` imported under another name, still `[CGP-E022]`.
- [`wiring/orphan-rule/orphan_registration_beside_foreign_table.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/orphan_registration_beside_foreign_table.rs):
  a registration beside `delegate_components!` on a foreign type, whose impls keep rustc's `E0210` and
  `E0117`.
- [`wiring/orphan-rule/two_orphan_registrations.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/two_orphan_registrations.rs):
  two registrations in one crate, which both keep rustc's `E0210`.
- [`wiring/orphan-rule/orphan_registration_beside_boxed_registration.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/orphan_registration_beside_boxed_registration.rs):
  a registration beside a legal one for `Box<Local>`, still `[CGP-E022]`.
- [`wiring/orphan-rule/orphan_registration_beside_legal_keys.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/orphan_registration_beside_legal_keys.rs):
  a registration beside other legal ones, whose key or argument the orphan rule takes as local: a
  local trait's object, and a local type behind `Pin`, `Box`, and a reference.
- [`wiring/orphan-rule/reopen_foreign_namespace.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/reopen_foreign_namespace.rs):
  a `cgp_namespace!` block without `new` re-opening a foreign namespace; its `__Table__` trigger
  selects the inherit-a-new-namespace `help`, with the caret on the whole `cgp_namespace!` block.
- [`wiring/orphan-rule/orphan_registration_in_table_of_types.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/orphan_registration_in_table_of_types.rs):
  the same into a foreign namespace that has an entry for a type alone.
- [`wiring/orphan-rule/hand_written_orphan_registrations.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/hand_written_orphan_registrations.rs):
  three impls written by hand, whose raw error is `E0117`. Each is reshaped at its own caret.
- [`wiring/orphan-rule/orphan_registrations_by_two_macro_calls.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/orphan_registrations_by_two_macro_calls.rs):
  two impls that one macro of the program writes in two calls; each `[CGP-E022]` names its own key.
- [`wiring/orphan-rule/orphan_registrations_by_one_macro_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/orphan_registrations_by_one_macro_call.rs):
  two such impls by one call; the `[CGP-E022]` of the second shows once the first is fixed
  (`usability`).
- [`wiring/orphan-rule/orphan_registrations_of_generic_types.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/orphan_registrations_of_generic_types.rs):
  keys with a type, a constant, or a lifetime as their parameter, by `cgp_namespace!` and by hand.
  Each is named with the parameter, apart from the lifetime of a reference.

The orphan-*safe* counterpart is the positive fixture
[`ok/cross_crate_wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/ok/cross_crate_wiring.rs),
which compiles clean: its auxiliary crates (`cgp-test-crate-a` upstream, `cgp-test-crate-b`
downstream) wire a foreign component to a foreign provider, join an upstream namespace, and register
a *local* component into the upstream namespace with `#[default_impl]`, every cross-crate impl
coherent because one end is always local.

## Related

- [Conflicting wiring](conflicting-wiring.md), [Wiring cycle](wiring-cycle.md),
  [Unconstrained generic](unconstrained-generic.md): the sibling structural classes.
- [Overlapping namespace forwarding](namespace-forwarding-conflict.md),
  [Namespace override conflict](namespace-override-conflict.md),
  [Namespace inheritance cycle](namespace-inheritance-cycle.md),
  [Unregistered namespace path](../checks/unregistered-namespace-path.md): the other
  namespace-specific failure classes.
- [`DefaultNamespace`](../../reference/traits/default_namespace.md) and
  [`cgp_namespace!`](../../reference/macros/cgp_namespace.md): the namespace mechanics behind the
  restriction.
- [Debugging CGP compile errors](../../guides/debugging.md): the `E0210`/`E0117` entry in the
  decoder.
