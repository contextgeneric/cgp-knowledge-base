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
[`open` statement](../../reference/macros/delegate_components.md#dispatching-per-type-with-open),
by keying one code on its own beside keys for the same code, or for every code, per input.

The same shape appears with an `open` header colliding with an explicit mapping, a `@`-path
duplicated under a `namespace` header, a duplicate `cgp_namespace!` entry, a
`#[cgp_component]`-derived marker clashing with a hand-declared type, a duplicate
`#[default_impl]` key, or a duplicate `check_components!` entry. A hand-written impl of a
`#[cgp_auto_dispatch]` trait overlaps the macro's blanket impl in the same way, when the impl is
for `Nil`, for a foreign or built-in payload, or for the extensible enum itself. So does a
provider impl for `UseDispatch` beside the one that `#[derive_dispatch]` writes, when its
dispatched type is one of these. A consumer trait that a context implements by hand and also wires
overlaps the blanket impl of `#[cgp_component]`. A derived `HasField` impl overlaps the one
through the context's own `Deref` impl, when the target has the same field or [is a type of
another crate](../../reference/traits/has_field.md#reading-through-a-pointer), such as `String`.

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
duplicate key or overlapping generic produces **`E0119` conflicting implementations**; a duplicate
generated *name* produces **`E0428` "the name … is defined multiple times"**. Both point precisely:
`E0119` carries two carets ("first implementation here" on the earlier entry and "conflicting
implementation for `<Type>`" on the later one, aimed at the offending keys rather than the whole
block) and `E0428` carries "previous definition here" / "redefined here".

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

A key that leaves out a segment, as `@ComputerComponent.Shape` without its `Code`, can overlap
another entry in this way. It also leaves the key that it was meant for without an entry. A check
of the component then adds an `E0277` on `App: CanUseComponent<…>`, whose `help:` names the full
path. `cargo-cgp` says there which parameter the short key lacks a segment for, and how to write
the key
([`dispatch_handler_key_without_code_segment`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/dispatch_handler_key_without_code_segment.rs)).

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
- Two distinct keys that overlap become **`[CGP-E011]` overlapping wiring**. The key it names as
  the one that already covers is the one whose pattern matches the other's, whichever entry comes
  first, and a path key covers a longer one:
  `` [CGP-E011] conflicting wiring: `App` wires `@cgp.core.error.ErrorTypeProviderComponent.String`, which `@cgp.core.error.ErrorTypeProviderComponent` already covers ``.
  Each key ends in the wildcard tail the macro appends, which is why the first path covers the
  second; the message leaves the tail out, since the entries never wrote it. A generic segment is
  named by its parameter, and a generic key covers its instances, so
  `@DescriberComponent.Wrap<u64>` beside `@DescriberComponent.<T> Wrap<T>` reads, in either order,
  `` conflicting wiring: `App` wires `@DescriberComponent.Wrap<u64>`, which `@DescriberComponent.Wrap<T>` already covers ``.
  When neither key covers the other, the two share only some keys, and the message names the key
  they share as what the first entry already covers: `@ComputerComponent.<Code> Code.u64` beside
  `@ComputerComponent.Eval` reads
  `` conflicting wiring: `App` wires `@ComputerComponent.Eval.u64`, which `@ComputerComponent.Eval` already covers ``.
  A part that the keys leave open reads as `_`, as in `@app.Wrap<_>.Bar`. The shared key has no
  wording where the earlier entry is the longer path, and rustc's text then stays. The keys decide
  the shape, not what the entries map them to, so two redirects of overlapping paths are an overlap
  too, never a key redirected twice.
- An `open` header colliding with an explicit mapping, or with a provider that the joined namespace
  binds, becomes **`[CGP-E013]` redirect collision**:
  `` [CGP-E013] conflicting wiring: `Person` wires component `GreeterComponent` directly, but it is redirected to `@GreeterComponent` ``,
  naming the key that the redirect looks up. A registration that binds a *prefixed* component by
  its bare marker takes the same code, since the `#[prefix]` entry it collides with is itself a
  redirect, and the message then names the `@prefix.Component` path the registration should have
  used. For a generic component it names a generic key (`@AreaCalculatorComponent.<Shape> Shape`),
  since the redirect appends the component's parameters to its path. Another entry can hold that
  key already, so the message gives no advice to move the provider there.
- The same key redirected twice (two `=>` mappings on a context, an `open` of a component the
  joined namespace already redirects through its `#[prefix]`, one `@`-path registered twice inside
  a `cgp_namespace!` block, or two `#[prefix]` attributes registering one component into one
  namespace) becomes **`[CGP-E014]` duplicate redirect**, naming both targets when they differ
  (`` conflicting wiring: `App` redirects component `FooComponent` twice, to `@app.foo` and to `@app.bar` ``).
  For two `#[prefix]` attributes, each caret stands on the path of one.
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

Some conflicts keep rustc's `E0119`. An `impl<Key> DelegateComponent<Key>` that a program writes
without a bound on the key names no namespace, so its conflict with a provider stays too. A
provider that implements a component and also delegates it conflicts on the provider trait and on
`IsProviderFor`, and both errors stay, because the two items share no other trait whose conflict
would restate the second. Two providers of a `#[check_providers]` table that only overlap, as
`GreetWith<T>` and `GreetWith<u8>`, keep it too. So does a check trait of the program's own that is
implemented twice for one context, since no check table is at fault
([`own_check_trait_implemented_twice`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/own_check_trait_implemented_twice.rs)).

Entries that a program's own macro writes share one caret. The headline then names the entry that
overlaps the one at rustc's other caret. When the macro wires one key of one context twice, rustc
marks the caret alone, and the two entries there that overlap are named. When several calls of the
macro each repeat an entry, each headline names the one of its own call.

These conflicts keep it as well:

- **A consumer trait that is implemented by hand and wired:** one caret is on `#[cgp_component]`
  and the other on the impl, and nothing names the wiring entry that causes the overlap
  ([`consumer_impl_and_wired`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/consumer_impl_and_wired.rs)).
- **A provider impl for `UseDispatch` beside `#[derive_dispatch]`'s:** the error on the provider
  trait stays, and the one on `IsProviderFor` is dropped.
- **An overlap with an impl that a derive writes,** as that of `HasField` with the `Deref`
  forwarding impl, or of [`FromVariant`](../../reference/traits/from_variant.md) with an impl by
  hand: it is no conflict of wiring.
- **An entry on a context of another crate that joins a namespace,** for a key that the program
  also registers into that namespace: rustc names the other crate's impl in a note alone
  ([`upstream_namespace_join_overlap`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/upstream_namespace_join_overlap.rs)).

One form in this class is a **pass-through** that `cargo-cgp` does not rewrite: the other `E0428`
name clashes
([`duplicate_component_name`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_component_name.rs),
[`duplicate_provider_name`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_provider_name.rs))
keep `rustc`'s uncoded `E0428`, because it already points precisely at the two definitions, and so
does a check table whose derived check trait collides with a trait the program declares itself
([`own_trait_named_like_check_trait`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/own_trait_named_like_check_trait.rs),
[`own_trait_after_check_table`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/own_trait_after_check_table.rs)).
Under the pinned nightly the `E0428` is the only error a name clash produces, since the compiler
stops before the conflicting impls reach coherence checking. Two `#[cgp_impl(P)]` blocks for one
provider struct declared once do reach coherence checking: `cargo-cgp` keeps the uncoded `E0119` on
the provider trait, whose carets cover the two blocks, and drops the duplicate `E0119` on the
`IsProviderFor` impls they generate. The codes are defined in the [cargo-cgp error-code
catalog](../../../cargo-cgp/error-code.md).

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

## Related

- [Orphan-rule violation](orphan-rule.md), [Wiring cycle](wiring-cycle.md),
  [Unconstrained generic](unconstrained-generic.md): the sibling structural classes.
- [Overlapping namespace forwarding](namespace-forwarding-conflict.md) and
  [Namespace override conflict](namespace-override-conflict.md): the two namespace `E0119`
  collisions split off from this class, by usage rather than by error code.
- [`delegate_components!`](../../reference/macros/delegate_components.md),
  [`cgp_namespace!`](../../reference/macros/cgp_namespace.md), and
  [`DelegateComponent`](../../reference/traits/delegate_component.md).
