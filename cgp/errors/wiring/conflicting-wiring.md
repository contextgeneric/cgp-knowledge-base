# Conflicting wiring

The same component key or generated name is wired or declared twice, so the expansion emits two
overlapping impls and the compiler rejects them with a coherence error (`E0119`) or a
duplicate-definition error (`E0428`).

## What triggers it

CGP lowers each wiring block independently, with no view of any other block or of the surrounding
module, so a collision that only a whole-program view could catch is left to the compiler. The
mistake takes several forms, all reducing to "one key or name defined twice":

```rust
// Duplicate key — the same component mapped twice (E0119).
delegate_components! { Person { GreeterComponent: GreetHello } }
delegate_components! { Person { GreeterComponent: GreetGoodbye } }

// Overlapping generic — a generic table and a specific one collide (E0119).
delegate_components! { <T> Wrapper<T> { GreeterComponent: GreetHello } }
delegate_components! { Wrapper<u64>  { GreeterComponent: GreetHello } }

// Duplicate generated name — struct declared twice (E0428, plus E0119 on its impls).
#[cgp_impl(new GreetHello)] impl Greeter { /* … */ }
#[cgp_impl(new GreetHello)] impl Greeter { /* … */ }

// Overlapping path — one `@`-path key is a prefix of another (E0119).
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.error.ErrorTypeProviderComponent: UseType<String>,
        @cgp.core.error.ErrorTypeProviderComponent.String: UseType<String>,
    }
}
```

Two different path keys conflict when one covers the other. Every `@`-path key lowers to a
`DelegateComponent<PathCons<…, __Wildcard__>>` impl whose tail is a free parameter, so a key covers
every longer key beneath it: `@cgp.core.error.ErrorTypeProviderComponent` already claims
`@cgp.core.error.ErrorTypeProviderComponent.String`. A per-entry generic segment matches every value
in its position, so `@ComputerComponent.<Code> Code.u64` overlaps `@ComputerComponent.Eval` too, at
`Code = Eval`. Both forms are easy to write while converting nested `UseDelegate` and
`UseInputDelegate` tables to the
[`open` statement](../../reference/macros/delegate_components.md#statements),
by keying one code on its own beside keys for the same code, or for every code, per input.

The same shape appears with an `open` header colliding with an explicit mapping, a `@`-path
duplicated under a `namespace` header, a duplicate `cgp_namespace!` entry, a
`#[cgp_component]`-derived marker clashing with a hand-declared type, a duplicate `#[default_impl]`
key, or a duplicate `check_components!` entry. A hand-written impl of a `#[cgp_auto_dispatch]`
trait overlaps the macro's blanket impl in the same way, when the impl is for `Nil`, for a foreign
or built-in payload, or for the extensible enum itself. So does a provider impl for `UseDispatch`
beside the one that `#[derive_dispatch]` writes, when its dispatched type is one of these.

Two namespace collisions that also produce `E0119` are documented separately, because their mistake
is not a duplicate declaration but a namespace usage: two blanket forwardings that overlap (joining
two namespaces, or a namespace join plus a bare-key `for` loop) are the
[overlapping namespace forwarding](namespace-forwarding-conflict.md) class, and a specific entry
that overrides a key a namespace already claims (a context re-wiring a registered path, or a child
namespace redefining an inherited entry) is the
[namespace override conflict](namespace-override-conflict.md) class. This document covers the plain
duplicate-or-overlapping *declaration*.

## The raw diagnostic

This section describes what plain `cargo check` prints, the fallback when `cargo-cgp` is not on
hand; [How cargo-cgp presents it](#how-cargo-cgp-presents-it) below covers the readable form. There
are two error codes, by whether the collision is between *impls* or between *definitions*. A
duplicate key or overlapping generic produces **[`E0119`](../error_codes/e0119.md) conflicting
implementations**; a duplicate generated *name* produces **[`E0428`](../error_codes/e0428.md) "the
name … is defined multiple times"**. Both point precisely: `E0119` carries two carets ("first
implementation here" on the earlier entry and "conflicting implementation for `<Type>`" on the later
one, aimed at the offending keys rather than the whole block) and `E0428` carries "previous
definition here" / "redefined here".

How many `E0119`s one duplicate produces depends on how many impls the entry generates, and knowing
this lets a reader treat the pair as one logical conflict rather than two mistakes. A
**context-wiring** entry (a `delegate_components!` mapping, or a `namespace`/`open`/`for` header)
generates *both* a `DelegateComponent` table impl and an
[`IsProviderFor`](../../reference/traits/is_provider_for.md) forwarding impl (so dependency errors
stay diagnosable through checks), so a duplicate yields a **pair** of `E0119`s at the same caret,
one for each trait. An entry that generates only a single lookup impl yields a **single** `E0119`: a
duplicate [`#[default_impl]`](../../reference/attributes/default_impl.md) conflicts on its one
`DefaultImpls…` impl, and a duplicate [`cgp_namespace!`](../../reference/macros/cgp_namespace.md)
body entry (a `:` mapping or a `=>` redirect) conflicts on its one namespace-trait impl. A
duplicated provider *name* is the compound case: `E0428` on the struct, plus the `E0119` pair on the
provider's own provider-trait and `IsProviderFor` impls. The nightly that `cargo-cgp` pins prints
only the `E0428`, because it stops once name resolution finds a type defined twice, before coherence
checking runs.

When the key is a `@`-path, the conflicting trait's name expands into a long `PathCons<Symbol<…>>`
type, but the caret lands on the path leaf, so read the caret.

A collision in which one impl is a *blanket*, such as an `open` header colliding with a specific
mapping, often carries a "downstream crates may implement …" note. That note states coherence's reason
rather than a second problem: the blanket's applicability to a key hinges on a bound a downstream crate
could later satisfy, so the compiler cannot prove the impls never overlap
([RFC 2451](https://rust-lang.github.io/rfcs/2451-re-rebalancing-coherence.html)). The
[override conflict](namespace-override-conflict.md) carries this note, and the
[forwarding conflict](namespace-forwarding-conflict.md), a blanket-versus-blanket overlap, does not.

An overlapping path key prints the same `E0119` pair as a duplicated one, including the "downstream
crates may implement" note on the `IsProviderFor` half, and only the carets tell them apart. For a
duplicate both carets underline the same path. For an overlap the "first implementation here" caret
sits on the shorter key and the conflicting one on the longer, and the conflicting trait is named
with the longer key, its wildcard tail printed as `_`:
`DelegateComponent<PathCons<…, PathCons<ErrorTypeProviderComponent, PathCons<String, _>>>>`.

## Where the root cause is

The root cause is **present and precise**: the two carets name the two conflicting entries, and the
error code names the kind of collision.

## How cargo-cgp presents it

`cargo-cgp` keeps the `E0119` code but rewrites the headline to name the *kind* of collision and
de-duplicates the pair into one message. Because this is a structural class, there is no
`root cause:` tree: both `rustc` carets are preserved (they are already the answer), the redundant
`IsProviderFor` half of a generated pair is suppressed so one duplicate reads as one conflict, and
any `@`-path key is written as its entry wrote it, in bare `@a.b` notation, instead of the
`PathCons<Symbol<…>>` list.
The code it stamps distinguishes the shapes this class produces:

- A duplicate key or overlapping generic becomes **`[CGP-E010]` duplicate wiring**:
  `` [CGP-E010] conflicting wiring: `Person` wires component `GreeterComponent` twice `` (or, for a
  `@`-path,
  `` conflicting wiring: `App` wires `@cgp.core.error.ErrorTypeProviderComponent` twice ``). A
  collision inside a namespace reads the same way, with the lookup trait standing in for the context
  and an ordinary type key worded as a type: two `#[default_impl]`s on one per-type key give
  `` conflicting wiring: `DefaultImpls1<ShowImplComponent>` wires type `String` twice ``. Two
  bare-key `for` loops over one table in a `cgp_namespace!` body wire every key twice, which reads
  `` wires every key forwarded through `TableA` twice ``, and loops over two tables overlap instead.
- Two distinct keys that overlap become **`[CGP-E011]` overlapping wiring**. The key it names as the
  one that already covers is the one whose pattern matches the other's, whichever entry comes
  first, and a path key covers a longer one:
  `` [CGP-E011] conflicting wiring: `App` wires `@cgp.core.error.ErrorTypeProviderComponent.String`, which `@cgp.core.error.ErrorTypeProviderComponent` already covers ``.
  Each key ends in the wildcard tail the macro appends, which is why the first path covers the
  second; the message leaves the tail out, since the entries never wrote it. A generic segment is
  named by its parameter, and a generic key covers its instances, so `@DescriberComponent.Wrap<u64>`
  beside `@DescriberComponent.<T> Wrap<T>` reads, in either order,
  `` conflicting wiring: `App` wires `@DescriberComponent.Wrap<u64>`, which `@DescriberComponent.Wrap<T>` already covers ``.
  When neither key covers the other, the two share only some keys, and the message names the key
  they share as what the first entry already covers: `@ComputerComponent.<Code> Code.u64` beside
  `@ComputerComponent.Eval` reads
  `` conflicting wiring: `App` wires `@ComputerComponent.Eval.u64`, which `@ComputerComponent.Eval` already covers ``.
  The keys decide the shape, not what the entries map them to, so two redirects of overlapping
  paths are an overlap too, never a key redirected twice.
- An `open` header colliding with an explicit mapping becomes **`[CGP-E013]` redirect collision**:
  `` [CGP-E013] conflicting wiring: `Person` wires component `GreeterComponent` directly, but it is redirected to `@GreeterComponent` ``,
  carrying a `help:` that names the redirected key to wire the provider under
  (`` wire the provider `GreetHello` with the key `@GreeterComponent` ``). A registration that binds
  a *prefixed* component by its bare marker takes the same code, since the `#[prefix]` entry it
  collides with is itself a redirect, and the `help` then names the `@prefix.Component` path the
  registration should have used. For a generic component the `help` names a generic key
  (`@AreaCalculatorComponent.<Shape> Shape`), since the redirect appends the component's parameters
  to its path. The `help` is left out when the provider names a generic parameter of the context.
- The same key redirected twice (two `=>` mappings on a context, an `open` of a component the
  joined namespace already redirects through its `#[prefix]`, one `@`-path registered twice
  inside a `cgp_namespace!` block, or two `#[prefix]` attributes registering one component into one
  namespace) becomes **`[CGP-E014]` duplicate redirect**, naming both targets when they differ
  (`` conflicting wiring: `App` redirects component `FooComponent` twice, to `@app.foo` and to `@app.bar` ``).
  The two `#[prefix]` registrations carry the attribute's span, so both carets cover
  `#[cgp_component]`.
- A `check_components!` table that lists one entry twice generates two identical check impls,
  which become **`[CGP-E015]`**:
  `` [CGP-E015] `check_components!` checks `GreeterComponent` twice for `App` ``, with a `help:`
  to remove one of the two entries. An entry listed more often is counted, as in
  `` checks `GreeterComponent` 3 times for `App` ``. An entry with parameters is named with them
  (`` `ShowerComponent: u32` ``), and a type that the table writes by its path reads by its name. A
  `delegate_and_check_components!` table that lists an entry twice also wires it twice, so the
  `[CGP-E010]` for the wiring is the one report, and the check impls' `E0119` is dropped. When its
  `#[check_params(...)]` names one parameter twice, the entry is wired once, and the `[CGP-E015]`
  names the attribute in its `help:`.
- Two check entries that only overlap, such as `ShowerComponent: T` and `ShowerComponent: u8`, get a
  `[CGP-E015]` that says so:
  `` the check of `ShowerComponent: u8` for `App<T>` overlaps another one ``. Its `help:` asks to
  remove either.
- An impl that the program writes of a check trait that `#[check_trait(...)]` names conflicts with
  the table's own. The `[CGP-E015]` reads
  `` the check of `GreeterComponent` for `App` conflicts with an impl that the program writes ``,
  and its `help:` asks to remove the impl. A macro of the program can write that impl. The caret can
  then be on it, and rustc's `E0119` stays.
- The entries of a `#[check_providers(...)]` table get the same messages, once for all the providers
  that the attribute lists. A provider that it lists twice conflicts for each entry, and one
  `[CGP-E015]` says so:
  `` `check_components!` checks the provider `GreetHello` more than once for `App` ``. Both carets
  are on the attribute, where the macro puts every check of a provider.

Two check tables in one module whose check traits share a name produce an `E0428` on the generated
check trait, which becomes **`[CGP-E016]`**, naming the macro each table was written with:
`` [CGP-E016] two `check_components!` tables in one module check `App` `` for the derived
`__CheckApp`, `` two `delegate_and_check_components!` tables … `` for the derived `__CanUseApp`,
or `` … name their check trait `CheckApp` `` for a name two `#[check_trait(...)]` attributes gave,
which reads `` a `check_components!` table and a `delegate_and_check_components!` table … `` when
the tables come from different macros. The two carets are labelled as the first and the second
table, and a `help:` names the merge or the `#[check_trait(...)]` rename, and only the rename for
tables of different macros.

A hand-written impl of a `#[cgp_auto_dispatch]` trait beside the macro's blanket impl becomes
**`[CGP-E023]`**:
`` [CGP-E023] `#[cgp_auto_dispatch]` implements `HasArea` for every extensible type, so the impl for `Nil` overlaps it ``.
Both carets stay, and a `note:` says why the impl overlaps. For `Nil` or a foreign type such as
`String`, the note says that the type's own crate may make it extensible later, and for a built-in
type such as `f64`, that any other crate may. For the enum, it says that the macro already
implements the trait by calling each variant's payload. A `help:` names the fix for that type, as
[Resolving it](#resolving-it) lists. The tool knows the blanket impl by the macro that wrote it, so
two impls that the program wrote keep rustc's `E0119`
([`plain_trait_overlap_beside_extensible_enum`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/plain_trait_overlap_beside_extensible_enum.rs),
[`auto_dispatch_trait_implemented_twice`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/auto_dispatch_trait_implemented_twice.rs)).
An impl for a type parameter keeps it too.

Some conflicts between entries keep rustc's `E0119`, as the pass-through fixtures below show. An
`impl<Key> DelegateComponent<Key>` that a program writes without a bound on the key names no
namespace, so its conflict with a provider stays too. A provider that implements a component and
also delegates it conflicts on the provider trait and on `IsProviderFor`, and both errors stay,
because the two items share no other trait whose conflict would restate the second. Two providers of
a `#[check_providers]` table that only overlap, as `GreetWith<T>` and `GreetWith<u8>`, keep it too.
So does a check trait of the program's own that is implemented twice for one context, since no check
table is at fault
([`own_check_trait_implemented_twice`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/own_check_trait_implemented_twice.rs)).

Entries that a program's own macro writes share one caret. The headline then names the entry that
overlaps the one at rustc's other caret. When the macro wires one key of one context twice, rustc
marks the caret alone, and the two entries there that overlap are named. When several calls of the
macro each repeat an entry, each headline names the one of its own call.

One form in this class is a **pass-through** that `cargo-cgp` does not rewrite: the other `E0428`
name clashes (`duplicate_component_name`, `duplicate_provider_name`) keep `rustc`'s uncoded `E0428`,
because it already points precisely at the two definitions, and so does a check table whose derived
check trait collides with a trait the program declares itself
([`own_trait_named_like_check_trait`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/own_trait_named_like_check_trait.rs),
[`own_trait_after_check_table`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/own_trait_after_check_table.rs)).
Under the pinned nightly the `E0428` is the only error a name clash produces, since the compiler
stops before the conflicting impls reach coherence checking. Two `#[cgp_impl(P)]` blocks for one
provider struct declared once do reach coherence checking: `cargo-cgp` keeps the uncoded `E0119` on
the provider trait, whose carets cover the two blocks, and drops the duplicate `E0119` on the
`IsProviderFor` impls they generate. The codes are defined in the
[cargo-cgp error-code catalog](../../../cargo-cgp/error-code.md).

## Resolving it

Remove one of the two entries. For an overlapping path key, keep either the shorter key or the
longer ones: key the first segment on its own when one provider serves every later value, or key
each later value when they differ, since one table cannot do both. A table that dispatches on a
later parameter through a generic first segment therefore cannot also key any first-parameter value
on its own. In a check table, also name each parameter of `#[check_params(...)]` and each provider
of `#[check_providers(...)]` once, and remove an impl of the table's check trait by hand. For a
duplicate check-trait name from two tables over one context, merge the tables or add a
`#[check_trait(Name)]` to one. The namespace collisions split off above have their own
remedies (inheriting rather than joining several namespaces, or overriding only a path the namespace
leaves unbound) covered in [overlapping namespace forwarding](namespace-forwarding-conflict.md) and
[namespace override conflict](namespace-override-conflict.md).

For an impl beside a `#[cgp_auto_dispatch]` blanket impl, the fix follows the impl's type:

- **`Nil`:** give each fieldless variant a local payload struct, and implement the trait for that
  struct, or dispatch the enum with `#[derive_dispatch]`.
- **A foreign or built-in payload:** hold the type in a local payload struct, and implement the
  trait for that struct, or dispatch the enum with `#[derive_dispatch]`.
- **The enum:** remove the impl, since the macro already implements the trait for the enum, or use
  `#[derive_dispatch]` on a component for an enum whose behavior differs from its payloads'.

For a provider impl for `UseDispatch` beside `#[derive_dispatch]`'s, give the type a provider of its
own, and wire that provider to the type.

## Backing fixtures

The `.rust.stderr` snapshot pins the raw `E0119`/`E0428` shape and the `.cgp.stderr` the reshaped
headline. The conflicts `cargo-cgp` rewrites:

- [`wiring/conflicting-wiring/duplicate_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_key.rs)
  and
  [`wiring/conflicting-wiring/duplicate_key_same_block.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_key_same_block.rs):
  the same key mapped twice, across two blocks and within one; the `.rust.stderr` pins the
  `DelegateComponent` + `IsProviderFor` pair of carets, the `.cgp.stderr` the single `[CGP-E010]`
  headline.
- [`wiring/conflicting-wiring/overlapping_generic.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/overlapping_generic.rs):
  a generic `<T> Wrapper<T>` table overlapping a specific `Wrapper<u64>` table, also `[CGP-E010]`.
- [`wiring/conflicting-wiring/duplicate_open_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_open_key.rs):
  an `open` header colliding with an explicit mapping; the `.rust.stderr` carries the "downstream
  crates may implement" note, the `.cgp.stderr` the `[CGP-E013]` redirect-collision headline with
  its `help:` naming the `@GreeterComponent` key.
- [`wiring/conflicting-wiring/duplicate_redirect.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_redirect.rs):
  the same component redirected to two paths on one context, rewritten to `[CGP-E014]` naming both
  targets.
- [`wiring/conflicting-wiring/open_prefixed_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/open_prefixed_component.rs):
  an `open` of a component the joined namespace redirects through its `#[prefix]`, a `[CGP-E014]`
  naming the namespace's `@app.GreeterComponent` and the `open`'s `@GreeterComponent`.
- [`wiring/conflicting-wiring/open_and_use_delegate.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/open_and_use_delegate.rs):
  an `open` beside a direct `UseDelegate` entry for a generic component, a `[CGP-E013]` whose `help`
  names the generic key `@AreaCalculatorComponent.<Shape> Shape`.
- [`wiring/conflicting-wiring/delegate_duplicate_path_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/delegate_duplicate_path_key.rs):
  a duplicated `@`-path key whose raw conflicting trait name is a long `PathCons<Symbol<…>>` type;
  the `.cgp.stderr` resugars it to the bare `@cgp.core.error.ErrorTypeProviderComponent` path
  under `[CGP-E010]`.
- [`wiring/conflicting-wiring/namespace_duplicate_path_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/namespace_duplicate_path_key.rs):
  the same `@`-path redirected twice inside one `cgp_namespace!` block, a single `E0119` on the
  namespace trait rewritten to `[CGP-E014]`.
- [`wiring/conflicting-wiring/path_sub_key_overlap.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/path_sub_key_overlap.rs):
  `@cgp.core.error.ErrorTypeProviderComponent` beside
  `@cgp.core.error.ErrorTypeProviderComponent.String`, the prefix overlap; the `.rust.stderr` pins
  the `E0119` pair with carets on the two keys, the `.cgp.stderr` the `[CGP-E011]` headline naming
  both paths.
- [`wiring/conflicting-wiring/path_generic_segment_overlap.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/path_generic_segment_overlap.rs):
  `@ComputerComponent.<Code> Code.u64` beside `@ComputerComponent.Eval`, two keys that overlap in
  part through a generic first segment; the `.cgp.stderr` pins the `[CGP-E011]` headline naming the
  key they share, `@ComputerComponent.Eval.u64`.
- [`wiring/conflicting-wiring/qualified_path_segment.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/qualified_path_segment.rs):
  a duplicated key whose `std::io::Error` segment keeps its qualifier beside a local `Error`, `[CGP-E010]`.
- [`wiring/conflicting-wiring/partial_overlap_open_value.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/partial_overlap_open_value.rs):
  `@app.<X> Wrap<X>` beside `@app.<T> T.Bar`, a partial overlap whose shared key keeps a type the keys
  leave open, named `@app.Wrap<_>.Bar`.
- [`wiring/conflicting-wiring/specific_before_generic_overlap.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/specific_before_generic_overlap.rs):
  `@DescriberComponent.Wrap<u64>` written before `@DescriberComponent.<T> Wrap<T>`; the
  `[CGP-E011]` headline still names the generic key as the one that covers.
- [`wiring/conflicting-wiring/overlapping_redirects.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/overlapping_redirects.rs)
  and
  [`wiring/conflicting-wiring/namespace_overlapping_path_keys.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/namespace_overlapping_path_keys.rs):
  two overlapping paths that both redirect, on a context and inside a `cgp_namespace!` block, each a
  `[CGP-E011]` overlap rather than a `[CGP-E014]` duplicate redirect.
- [`wiring/conflicting-wiring/redirect_beside_overlapping_entry.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/redirect_beside_overlapping_entry.rs):
  a direct `@DescriberComponent.Wrap<u64>` beside a redirected `@DescriberComponent.<T> Wrap<T>`,
  a `[CGP-E011]` overlap rather than a `[CGP-E013]` redirect collision.
- [`wiring/conflicting-wiring/path_generic_type_segment_overlap.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/path_generic_type_segment_overlap.rs):
  `@DescriberComponent.<T> Wrap<T>` beside `@DescriberComponent.Wrap<u64>`, the overlap through a
  generic type segment; the `.cgp.stderr` pins the `[CGP-E011]` headline naming both keys with their
  arguments, which keeps it from reading as a duplicate.
- [`wiring/conflicting-wiring/generic_type_key_overlap.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/generic_type_key_overlap.rs)
  and
  [`wiring/conflicting-wiring/generic_type_key_shapes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/generic_type_key_shapes.rs):
  keys that are generic types, such as `<T> Wrap<T>` beside `Wrap<u64>`, in a context and in a
  namespace, repeated, redirected, over a lifetime, and with a part in common; each code names the
  key with its parameter.
- [`wiring/conflicting-wiring/duplicate_default_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_default_impl.rs):
  two `#[default_impl]` registering the same key, a *single* `E0119` on the one `DefaultImpls1`
  impl; the `.cgp.stderr` pins the `[CGP-E010]` rewrite naming the type key and its table.
- [`wiring/conflicting-wiring/default_impl_unprefixed_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/default_impl_unprefixed_key.rs):
  a `#[default_impl]` binding a prefixed component's *bare marker* in the namespace its `#[prefix]`
  registers into, so the registration collides with the prefix's own redirect; the `.cgp.stderr`
  pins the `[CGP-E013]` rewrite and the `help` naming the `@app.GreeterComponent` path to register
  under.
- [`wiring/conflicting-wiring/namespace_loops_over_tables.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/namespace_loops_over_tables.rs):
  bare-key `for` loops in a `cgp_namespace!` body, over one table twice (`[CGP-E010]`) and over two
  tables (`[CGP-E011]`).
- [`wiring/conflicting-wiring/generic_provider_beside_redirect.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/generic_provider_beside_redirect.rs):
  a generic context that opens a component and wires it to `GreetWith<T>`, a `[CGP-E013]` without a
  `help`.
- [`wiring/conflicting-wiring/namespace_provider_beside_open.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/namespace_provider_beside_open.rs):
  an `open` of a component that the joined namespace binds to a provider, a `[CGP-E013]` whose
  `help` names the namespace's provider.
- [`wiring/conflicting-wiring/duplicate_prefix.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_prefix.rs):
  two `#[prefix]` attributes registering one component into one namespace, a `[CGP-E014]` naming
  both paths, both carets on `#[cgp_component]`.
- [`wiring/conflicting-wiring/entries_wired_by_one_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/entries_wired_by_one_macro.rs):
  a macro that wires `App` twice, and a macro that wires `Shop` and `Mall`, whose `[CGP-E010]` names
  `Mall` for the entry that a block of its own repeats.
- [`wiring/conflicting-wiring/entries_that_share_a_place.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/entries_that_share_a_place.rs):
  the same for two instances of a generic context, two contexts of one name, a redirect, and two
  `@`-path keys of one table.
- [`wiring/conflicting-wiring/entries_wired_twice_at_one_place.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/entries_wired_twice_at_one_place.rs):
  two entries at one caret, and a provider that a macro implements twice, which keeps the `E0119` on
  the provider trait alone.
- [`wiring/conflicting-wiring/namespace_entries_that_share_a_place.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/namespace_entries_that_share_a_place.rs):
  a macro that registers keys in two namespaces, and one that registers a key twice.
- [`wiring/conflicting-wiring/conflicts_by_two_macro_calls.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/conflicts_by_two_macro_calls.rs):
  two calls of one macro that each repeat an entry, for one key in two namespaces and for two paths
  of one table; each `[CGP-E010]` names its own namespace or path.
- [`wiring/conflicting-wiring/conflicts_by_one_macro_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/conflicts_by_one_macro_call.rs):
  one call that repeats two paths of one table; the `[CGP-E010]` of the second shows once the first
  is fixed (`usability`).
- [`wiring/conflicting-wiring/table_of_types_key_twice.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/table_of_types_key_twice.rs):
  a key wired twice in a namespace that has entries for types alone, one `[CGP-E010]`.
- [`wiring/conflicting-wiring/check_duplicate_entry.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_duplicate_entry.rs)
  and
  [`wiring/conflicting-wiring/check_duplicate_entry_with_params.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_duplicate_entry_with_params.rs):
  one entry listed twice in a `check_components!` table, without and with parameters, rewritten to
  `[CGP-E015]` with the removal `help:`.
- [`wiring/conflicting-wiring/check_entry_three_times.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_entry_three_times.rs):
  one entry listed three times, two `E0119`s in `rustc`'s output that the tool reports as one
  `[CGP-E015]` with the count.
- [`wiring/conflicting-wiring/delegate_and_check_entry_twice.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/delegate_and_check_entry_twice.rs):
  one entry listed twice in a `delegate_and_check_components!` table, reported once as
  `[CGP-E010]`.
- [`wiring/conflicting-wiring/check_entry_twice_type_forms.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_entry_twice_type_forms.rs):
  one entry listed twice where the context or the parameters hold a lifetime, a path, or a list of
  types; each `[CGP-E015]` prints them with their lifetimes and the list as its macro.
- [`wiring/conflicting-wiring/check_entries_at_one_place.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_entries_at_one_place.rs):
  one entry listed twice, once in a list of parameters, and two tables that one macro of the
  program's own writes. Each `[CGP-E015]` names its own entry and context.
- [`wiring/conflicting-wiring/check_entries_repeated_at_one_place.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_entries_repeated_at_one_place.rs):
  a list of parameters that the table lists twice, and macros that write tables for contexts with a
  parameter, inside another type, or of one name, a `[CGP-E015]` for each.
- [`wiring/conflicting-wiring/check_entries_that_overlap.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_entries_that_overlap.rs):
  two entries of one table that overlap by a type parameter or a lifetime, each a `[CGP-E015]` that
  says that the check overlaps another one.
- [`wiring/conflicting-wiring/check_entry_beside_impl_by_hand.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_entry_beside_impl_by_hand.rs)
  and
  [`wiring/conflicting-wiring/check_entry_beside_impl_shapes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_entry_beside_impl_shapes.rs):
  a check entry beside an impl of the table's check trait that the program writes, as a copy of the
  table's or for more types, a `[CGP-E015]` that asks to remove the impl.
- [`wiring/conflicting-wiring/delegate_and_check_conflicts_alone.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/delegate_and_check_conflicts_alone.rs):
  checks of `delegate_and_check_components!` tables that conflict while each entry is wired once: a
  parameter named twice, two that overlap, and an impl by hand, each a `[CGP-E015]`.
- [`wiring/conflicting-wiring/delegate_and_check_keys_overlap.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/delegate_and_check_keys_overlap.rs):
  two entries of such a table whose keys overlap, a `[CGP-E010]` alone.
- [`wiring/conflicting-wiring/check_entry_twice_renamed_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_entry_twice_renamed_macro.rs):
  one entry listed twice under each check macro imported by another name; a `[CGP-E015]` for
  `check_components!`, and a `[CGP-E010]` alone for `delegate_and_check_components!`.
- [`wiring/conflicting-wiring/check_twice_same_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_twice_same_context.rs)
  and
  [`wiring/conflicting-wiring/check_trait_named_twice.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_trait_named_twice.rs):
  two `check_components!` tables whose check traits share a name, derived and given, rewritten from
  `E0428` to `[CGP-E016]` with the tables labelled;
  [`wiring/conflicting-wiring/check_twice_qualified_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_twice_qualified_call.rs)
  the same with the second table called as `cgp::prelude::check_components!`.
- [`wiring/conflicting-wiring/check_twice_delegate_and_check.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_twice_delegate_and_check.rs)
  and
  [`wiring/conflicting-wiring/check_trait_named_twice_across_macros.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_trait_named_twice_across_macros.rs):
  two `delegate_and_check_components!` tables for one context, and a table of each macro given one
  `#[check_trait]` name, each `[CGP-E016]` naming the macros the tables were written with.
- [`wiring/conflicting-wiring/check_trait_given_derived_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_trait_given_derived_names.rs):
  check traits given `__Check`, and the `__CanUseShop` that another table derives; each `[CGP-E016]`
  names the check trait, since neither pair is two tables of one macro over one context.
- [`wiring/conflicting-wiring/check_providers_entry_twice.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_providers_entry_twice.rs):
  an entry listed twice under `#[check_providers]`, a `[CGP-E015]` that names it.
- [`wiring/conflicting-wiring/check_providers_conflict_shapes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_providers_conflict_shapes.rs):
  the other conflicts of such a table, each one `[CGP-E015]`: an entry listed twice for two
  providers, a provider named twice, entries that overlap, and an impl by hand.

- [`wiring/conflicting-wiring/auto_dispatch_impl_for_nil.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_for_nil.rs):
  a `#[cgp_auto_dispatch]` trait implemented for `Nil`, the payload of a fieldless variant;
  `[CGP-E023]` with the payload-struct help.
- [`wiring/conflicting-wiring/auto_dispatch_impl_for_foreign_payload.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_for_foreign_payload.rs):
  the same conflict for a foreign payload, `String`; `[CGP-E023]` with the local-payload help.
- [`wiring/conflicting-wiring/auto_dispatch_impl_on_enum.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_on_enum.rs) and
  [`wiring/conflicting-wiring/auto_dispatch_impl_before_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_before_trait.rs):
  a hand-written impl of the trait on the enum, which the macro already implements, after the trait
  and before it in source order; `[CGP-E023]` with the help to remove the impl.
- [`wiring/conflicting-wiring/auto_dispatch_impl_for_nil_two_methods.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_for_nil_two_methods.rs):
  the impl for `Nil` of a trait with two methods, whose walks do not add impls at the carets;
  `[CGP-E023]` as for one method.
- [`wiring/conflicting-wiring/auto_dispatch_impls_for_generic_types.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impls_for_generic_types.rs):
  impls for `Vec<T>`, `Cow<'a, str>`, and other types with arguments; each `[CGP-E023]` writes the
  arguments.
- [`wiring/conflicting-wiring/auto_dispatch_impls_for_own_enums.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impls_for_own_enums.rs):
  an impl for the program's own enum `Nil`, and for an enum with a type parameter; `[CGP-E023]` with
  the help to remove the impl.
- [`wiring/conflicting-wiring/auto_dispatch_impl_under_renamed_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_under_renamed_macro.rs):
  the macro under a renamed import; `[CGP-E023]`.
- [`wiring/conflicting-wiring/auto_dispatch_impl_for_union.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_for_union.rs):
  an impl for a union of another crate; `[CGP-E023]` with the help for a foreign type.
- [`wiring/conflicting-wiring/auto_dispatch_impls_for_other_types.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impls_for_other_types.rs):
  impls for a number, a tuple, and two references; `[CGP-E023]` with the help for a payload.
- [`wiring/conflicting-wiring/auto_dispatch_impl_for_type_parameter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_for_type_parameter.rs):
  an impl for every type with a bound; rustc's `E0119` stays (`usability`).
- [`wiring/conflicting-wiring/auto_dispatch_impl_of_foreign_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_of_foreign_trait.rs):
  an impl of another crate's trait for an extensible enum; `[CGP-E023]` with the help to remove the
  impl.
- [`wiring/conflicting-wiring/auto_dispatch_impls_by_one_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impls_by_one_macro.rs):
  impls that the program's macros write, two of them at one place; `[CGP-E023]` for each.
- [`wiring/conflicting-wiring/auto_dispatch_traits_by_two_macro_calls.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_traits_by_two_macro_calls.rs):
  a trait and an impl for `String` by one macro of the program, called twice; each
  `[CGP-E023]` names its trait by a path.
- [`wiring/conflicting-wiring/auto_dispatch_impl_for_projected_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_for_projected_type.rs):
  impls for the extensible enum and for `String` through associated types; `[CGP-E023]` names the
  types that these stand for.
- [`wiring/conflicting-wiring/auto_dispatch_trait_without_methods.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_trait_without_methods.rs):
  an impl of a `#[cgp_auto_dispatch]` trait that declares no method; `[CGP-E023]`.
- [`wiring/conflicting-wiring/auto_dispatch_impl_bounded_by_walk.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_bounded_by_walk.rs):
  an impl whose own `where` clause names the macro's hidden walk; `[CGP-E023]` names the program's
  impl.
- [`wiring/conflicting-wiring/auto_dispatch_program_impls_with_walk.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_program_impls_with_walk.rs):
  two impls of the program that conflict, one with such a clause; rustc's `E0119` marks both.
- [`wiring/conflicting-wiring/derive_dispatch_impl_beside_use_dispatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/derive_dispatch_impl_beside_use_dispatch.rs):
  a provider impl for `UseDispatch` beside the one that `#[derive_dispatch]` writes; rustc's `E0119`
  on the provider trait stays, and the one on `IsProviderFor` is dropped (`usability`).

The two namespace collisions that are *not* duplicate declarations live with their own classes:
`override_registered_path.rs`, `inherited_override_conflict.rs`, and `for_loop_prefixed_key.rs`
under [namespace override conflict](namespace-override-conflict.md), and `for_loop_bare_key.rs` and
`two_namespaces_joined.rs` under
[overlapping namespace forwarding](namespace-forwarding-conflict.md).

The pass-through conflicts `cargo-cgp` leaves uncoded:

- [`wiring/conflicting-wiring/duplicate_component_name.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_component_name.rs):
  a derived `…Component` marker clashing with a hand-declared type; `E0428` kept verbatim.
- [`wiring/conflicting-wiring/duplicate_provider_name.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_provider_name.rs):
  two `#[cgp_impl(new …)]` declaring the same provider struct; both snapshots hold the lone uncoded
  `E0428`, since the pinned nightly stops before the provider impls conflict.
- [`wiring/conflicting-wiring/duplicate_provider_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_provider_impl.rs):
  two `#[cgp_impl(GreetHello)]` blocks for one declared provider struct; the tool keeps the
  provider-trait `E0119` and drops its `IsProviderFor` twin.
- [`wiring/conflicting-wiring/is_provider_for_conflict_without_companion.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/is_provider_for_conflict_without_companion.rs):
  a provider that implements a component and delegates it, and a hand-written `IsProviderFor` impl
  repeated; every `E0119` is kept.
- [`wiring/conflicting-wiring/hand_written_entry_for_every_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/hand_written_entry_for_every_key.rs):
  an `impl<Key> DelegateComponent<Key>` that the program writes, beside an `open` of a component and
  beside a provider of one, and such an impl of a namespace; the `[CGP-E013]` at a redirect has no
  `help`, and the `E0119` beside a provider keeps rustc's text.
- [`wiring/conflicting-wiring/check_providers_that_overlap.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_providers_that_overlap.rs)
  and
  [`wiring/conflicting-wiring/check_providers_by_one_argument.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/check_providers_by_one_argument.rs):
  two providers that some types make equal, which keep rustc's `E0119`, and one that a macro names
  twice by one argument, whose `[CGP-E015]` blames a repeated entry (both `usability`).
- [`wiring/conflicting-wiring/upstream_namespace_join_overlap.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/upstream_namespace_join_overlap.rs):
  a local entry on an upstream context that joins a namespace, for a key the crate also registers
  into that namespace; rustc names the upstream impl only in a note, so both `E0119`s stay as rustc
  wrote them.
- [`wiring/conflicting-wiring/consumer_impl_and_wired.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/consumer_impl_and_wired.rs):
  a consumer trait implemented by hand on a context that also wires the component.
- [`wiring/conflicting-wiring/deref_has_field_conflict.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/deref_has_field_conflict.rs):
  a struct deriving `HasField` for a field its `Deref` target also has.
- [`wiring/conflicting-wiring/for_loop_direct_overlap.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/for_loop_direct_overlap.rs):
  a direct entry overlapping a `for` loop over a `DefaultImpls1` registry.
- [`wiring/conflicting-wiring/from_variant_conflicting_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/from_variant_conflicting_impl.rs):
  a hand-written `FromVariant` impl beside the derived one.
- [`wiring/conflicting-wiring/dispatch_handler_key_without_code_segment.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/dispatch_handler_key_without_code_segment.rs):
  an enum input of a computer keyed as `@ComputerComponent.Shape`, without its `Code` segment;
  rustc's `E0119` against `@ComputerComponent.<Code> Code.Square` is kept, and the check's help says
  that the short key lacks a segment for `Code`, naming the generic key
  `@ComputerComponent.<Code> Code.Shape`.
- [`wiring/conflicting-wiring/dispatch_handler_key_without_code_segment_beside_concrete_code.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/dispatch_handler_key_without_code_segment_beside_concrete_code.rs):
  the same short key beside `@ComputerComponent.Draw.Shape`, which the generic key would overlap;
  the help names the short key as a near miss instead.
- [`wiring/conflicting-wiring/dispatch_handler_key_without_code_segment_beside_generic_input.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/dispatch_handler_key_without_code_segment_beside_generic_input.rs):
  the same short key beside `@ComputerComponent.Draw.<Input> Input`, which the generic key would
  overlap where `Code` is `Draw`; the help names the short key as a near miss, and the entry's own
  overlap reads as `[CGP-E011]`.

## Related

- [Orphan-rule violation](orphan-rule.md), [Wiring cycle](wiring-cycle.md),
  [Unconstrained generic](unconstrained-generic.md): the sibling structural classes.
- [Overlapping namespace forwarding](namespace-forwarding-conflict.md) and
  [Namespace override conflict](namespace-override-conflict.md): the two namespace `E0119`
  collisions split off from this class, by usage rather than by error code.
- [`delegate_components!`](../../reference/macros/delegate_components.md),
  [`cgp_namespace!`](../../reference/macros/cgp_namespace.md), and
  [`DelegateComponent`](../../reference/traits/delegate_component.md).
- [Debugging CGP compile errors](../../guides/debugging.md): the `E0119`/`E0428` entries in the
  decoder.
