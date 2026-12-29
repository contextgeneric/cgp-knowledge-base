# Wiring conflicts

Colliding wiring entries, and a registration that the orphan rule rejects, are coherence errors on
traits the program never wrote. These reshapes reword them over the entries' keys. The class
documents have what a user sees:
[conflicting wiring](../../../cgp/errors/wiring/conflicting-wiring.md),
[overlapping namespace forwarding](../../../cgp/errors/wiring/namespace-forwarding-conflict.md),
[namespace override](../../../cgp/errors/wiring/namespace-override-conflict.md), and
[the orphan rule](../../../cgp/errors/wiring/orphan-rule.md). The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui).

## The places of the impls

Each decision starts from the impls at the carets, since the traits in the message are generated.
The macros put each impl on a place in the source, and that place decides whether a caret finds
its impl:

| Construct | Its impls | Their place, and the caret of an `E0119` | The caret of an orphan error |
| --- | --- | --- | --- |
| an entry of a wiring table | `DelegateComponent` and `IsProviderFor` | the key | [left to rustc](#orphan-registrations) |
| `namespace N;`, or a `for` loop with a bare key | the same two, for every key | the namespace's name, or the loop's key | [left to rustc](#orphan-registrations) |
| an entry of `cgp_namespace!` | the namespace's trait | the key | the whole call, around the key |
| `#[prefix(@path in N)]` | the namespace's trait | the path | – |
| `#[default_impl(@path in N)]` | the namespace's trait | the `#[cgp_impl]` attribute | the same attribute |
| `#[default_impl(Type in N)]` or a component's key | the namespace's trait | the key | the `#[cgp_impl]` attribute, away from the impl |

An impl is matched by its source range, since the halves of a pair differ in syntax context. rustc
labels the other impl only when it is local. With an upstream one, the decision cannot say what
the entry collides with, and declines
([the limits on conflicts](../../issues/usability.md#wiring-conflicts)).

## Duplicate keys

A duplicate `delegate_components!` key emits two overlapping `DelegateComponent` impls, and each
entry's `IsProviderFor` forwarding impl overlaps too. The compiler therefore reports one mistake
twice. The reshape **drops** the `IsProviderFor` half and **rewrites** the other into a coded
headline, which names the colliding keys. rustc's two carets stay.

**The drop needs its companion confirmed, because suppressing a lone `E0119` could leave a failing
build with no error.** It fires only when a genuine local `IsProviderFor` impl sits at the caret
and the two colliding sites carry two local impls of one common other trait that overlap. rustc
reports that trait's own `E0119`. The whole name of the trait tells the two errors apart, since a
context such as `IsProviderForApp` puts a similar name into the message on `DelegateComponent`
(`tests/ui/wiring/conflicting-wiring/duplicate_keys_named_like_cgp_traits.rs`). A delegation entry
colliding with a provider impl lacks a common trait, so it is left alone. Two `#[cgp_impl(P)]`
blocks for one struct keep the provider-trait error
(`tests/ui/wiring/conflicting-wiring/duplicate_provider_impl.rs`), and two `#[cgp_impl(new P)]`
blocks never reach this, since rustc stops at the `E0428`
(`tests/ui/wiring/conflicting-wiring/duplicate_provider_name.rs`).

Each shape has its own code:

| Code | Shape |
| --- | --- |
| `CGP-E010` | A duplicate: the two keys render equal |
| `CGP-E011` | An overlap: distinct keys that collide, a generic over a specific or a path prefixing another |
| `CGP-E012` | Multiple namespaces: both keys are blanket forwardings of one context |
| `CGP-E013` | A redirect collision: an entry and a redirect over one key |
| `CGP-E014` | A duplicate redirect: both entries redirect |

These rules choose the two entries:

- **Of several entries at one place, the two that overlap are taken.** Entries that one macro of
  the program writes share a range, so the caret alone does not tell the context, the namespace,
  or the key. The compiler unifies the headers of each two impls, one from each place, and the
  pair that unifies is the one in conflict
  (`tests/ui/wiring/conflicting-wiring/entries_that_share_a_place.rs`,
  `tests/ui/wiring/conflicting-wiring/namespace_entries_that_share_a_place.rs`).
- **When several pairs unify,** the one whose later entry comes from the macro call of the caret
  is taken, which the expansion of its span tells
  (`tests/ui/wiring/conflicting-wiring/conflicts_by_two_macro_calls.rs`). After that, only the
  type in rustc's message is left to compare. It tells two contexts apart, and not two repeated
  paths of one context, which the message cuts short to `Chars<..>`
  ([the limits on conflicts](../../issues/usability.md#wiring-conflicts)).
- **Two entries at the caret are a pair when rustc marks no other place,** and only when they
  overlap. A macro that wires one context twice, or a key that it repeats, gives such a pair
  (`tests/ui/wiring/conflicting-wiring/entries_wired_by_one_macro.rs`,
  `tests/ui/wiring/conflicting-wiring/entries_wired_twice_at_one_place.rs`).

These rules word the conflict:

- **An overlap's covering key is found by unification,** with the impl's parameters fresh,
  whichever entry comes first. When neither covers the other, the key they share is named
  (`tests/ui/wiring/conflicting-wiring/specific_before_generic_overlap.rs`,
  `tests/ui/wiring/conflicting-wiring/path_generic_segment_overlap.rs`). That key has no wording
  when the earlier entry is the longer path, whose open end stays without a name, so the error
  keeps rustc's text
  (`tests/ui/wiring/conflicting-wiring/dispatch_handler_key_without_code_segment.rs`).
- **A parameter in a key reads by its name,** in a path and in an ordinary type alike, as in
  `Wrap<T>`. A part of the shared key that only the earlier entry leaves open reads as `_`, and so
  does a constant parameter that both leave open, as in `[u8; _]`
  (`tests/ui/wiring/conflicting-wiring/generic_type_key_overlap.rs`,
  `tests/ui/wiring/conflicting-wiring/generic_type_key_shapes.rs`).
- **A blanket forwarding's target needs the solver.** A `namespace` join has a generic `Delegate`,
  so its target is recovered by normalizing `<key as Namespace<Ctx>>::Delegate` for the other
  entry's key. The generic parameter is never named as a provider
  (`tests/ui/wiring/conflicting-wiring/open_prefixed_component.rs`). An entry for every key that a
  program writes as an impl, without a bound on the key, has no namespace to look the key up in.
  It collides with a redirect all the same, and beside a provider the error keeps rustc's text
  (`tests/ui/wiring/conflicting-wiring/hand_written_entry_for_every_key.rs`).
- **A redirect collision names the whole key that the redirect looks up.** A redirect appends a
  generic component's parameters to its path, so the headline has a generic segment for each, and
  not the bare path that the lookup never reads
  (`tests/ui/wiring/conflicting-wiring/open_and_use_delegate.rs`).
- **No collision has a `help`.** Advice to wire the provider of the direct entry at the redirected
  key fails where an entry for one type, a loop, or the joined namespace holds that key. Telling
  these cases apart would need a search of the other entries, and the headline is true in all of
  them.
- **Keys render as the entry wrote them.** A marker is told from an ordinary type by whether a
  provider trait's blanket keys on it, so a per-type default's `String` reads as a type.

**A conflict inside a namespace names neither trait.** It falls on the namespace's own lookup
trait, so the decision recognizes it by the impls at the carets, which an entry, a `#[prefix]`, a
`#[default_impl]`, or an inheritance writes
(`tests/ui/wiring/conflicting-wiring/namespace_duplicate_path_key.rs`,
`tests/ui/wiring/conflicting-wiring/duplicate_default_impl.rs`,
`tests/ui/wiring/namespace-override-conflict/inherited_override_conflict.rs`). A doubled
`#[prefix]` is a duplicate redirect too. Two bare-key `for` loops are no `CGP-E012` there, which
is about a context: they are a duplicate over one table and an overlap over two
(`tests/ui/wiring/conflicting-wiring/namespace_loops_over_tables.rs`).

**Binding a prefixed component by its bare marker has its own message,** a `[CGP-E013]` whose
headline names the path to write. The path comes from the `#[prefix]` route's `Delegate`, or from
normalizing the parent's for an inheritance blanket
(`tests/ui/wiring/conflicting-wiring/default_impl_unprefixed_key.rs`,
`tests/ui/wiring/namespace-override-conflict/namespace_inherited_unprefixed_key.rs`).

## Orphan registrations

Registering wiring into a namespace lowers to `impl<Param> Namespace<Param> for Key`. A crate that
owns neither the namespace nor the key therefore gets an `E0210` or `E0117`. The reshape
`[CGP-E022]` names the namespace and the key, keeps rustc's caret without its labels, and adds the
ownership fix. The impl's own generated parameter decides which fix is worded, `__Table__` for a
re-opened namespace and `__Components__` for a registration. An impl with neither gets the fix of
a registration.

**The gate:** an `E0210` must name a generated parameter before the impl scan runs. The rarer
`E0117` names none and goes to the scan directly, so a plain Rust orphan reaches the scan too. An
impl that a program writes by hand, with a foreign type in place of the generated parameter, gets
the `E0117` (`tests/ui/wiring/orphan-rule/hand_written_orphan_registrations.rs`).

**The candidates** are the local impls of a foreign namespace trait for a foreign key, without a
local type among the trait's arguments:

- **A namespace trait** is known by its single `Delegate`. `DelegateComponent` has that shape too,
  but its `Self` is a wiring table rather than a key, so `delegate_components!` on a foreign type
  keeps rustc's errors
  (`tests/ui/wiring/orphan-rule/orphan_registration_beside_foreign_table.rs`).
- **A type is local where the orphan rule has it so,** which counts the object of a local trait
  and looks through references, `Box`, and `Pin`
  (`tests/ui/wiring/orphan-rule/orphan_registration_beside_legal_keys.rs`). An associated type is
  not replaced by the one that it stands for, so a legal impl whose key is written as
  `<u8 as HasOut>::Out` still counts as a candidate.

**The candidate at the caret is taken.** An entry of a re-opened namespace and a registration by a
path are found so, and two of them in one crate are both worded. Registrations that a macro of the
program writes stand at one place. The one that comes from the macro call of the caret is taken,
as for a conflict (`tests/ui/wiring/orphan-rule/orphan_registrations_by_two_macro_calls.rs`).

**A registration by a type or a component's key stands on that key,** where the caret never is. It
is found only when it is the one candidate of the crate, so beside any other one it keeps rustc's
`E0210` (`tests/ui/wiring/orphan-rule/two_orphan_registrations.rs`). This fallback needs a caret
that a `cgp_`-named macro of CGP's proc-macro crate generated, or an unrelated
`impl Display for Vec<u8>` would read as the registration beside it
(`tests/ui/wiring/orphan-rule/orphan_registration_beside_plain_orphan.rs`,
`tests/ui/pass-through/plain_orphan_beside_type_registration.rs`). The name is read from the
macro's definition, so a renaming import keeps the code, and a program's own similarly named macro
does not take it (`tests/ui/wiring/orphan-rule/orphan_registration_under_renamed_macro.rs`).
Another orphan that a macro of CGP's writes still passes the condition
([the limits on conflicts](../../issues/usability.md#wiring-conflicts)).

The key prints by its own name, for the reason [the `E0207` decisions](entry-generics.md) do: an
`E0210` holds no type in its message, so nothing has printed one with trimmed paths yet. A type
with a parameter inside it, such as `Vec<T>`, reads by the parameter's name
(`tests/ui/wiring/orphan-rule/orphan_registrations_of_generic_types.rs`).
