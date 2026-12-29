# Wiring conflicts

Colliding wiring entries, and a registration that the orphan rule rejects, are coherence errors on
traits the program never wrote. These reshapes reword them over the entries' keys.

## Duplicate keys

A duplicate `delegate_components!` key emits two overlapping `DelegateComponent` impls, and each
entry's `IsProviderFor` forwarding impl overlaps too. The compiler therefore reports one mistake
twice, on two traits the user never wrote. The reshape **drops** the `IsProviderFor` half and
**rewrites** the other into a coded headline, which names the colliding keys. rustc's two carets
stay.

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

**The entries are read from the impls at the carets.** The macro re-spans each entry onto its key
token, so the caret finds the impl. The impl is matched by source range, since the pair's two halves
differ in syntax context. rustc labels the other impl only when it is local. With an upstream one,
the decision cannot say what the entry collides with, and declines
(`tests/ui/wiring/conflicting-wiring/upstream_namespace_join_overlap.rs`).

Each shape has its own code:

| Code | Shape |
| --- | --- |
| `CGP-E010` | A duplicate: the two keys render equal |
| `CGP-E011` | An overlap: distinct keys that collide, a generic over a specific or a path prefixing another |
| `CGP-E012` | Multiple namespaces: both keys are blanket forwardings of one context |
| `CGP-E013` | A redirect collision: an entry and a redirect over one key |
| `CGP-E014` | A duplicate redirect: both entries redirect |

These points need care:

- **An overlap's covering key is found by unification,** with the impl's parameters fresh, whichever
  entry comes first. When neither covers the other, the key they share is named
  (`tests/ui/wiring/conflicting-wiring/specific_before_generic_overlap.rs`,
  `tests/ui/wiring/conflicting-wiring/path_generic_segment_overlap.rs`). That key has no wording
  when the earlier entry is the longer path, so the error keeps rustc's text
  (`tests/ui/wiring/conflicting-wiring/dispatch_handler_key_without_code_segment.rs`). A constant
  parameter that both entries leave open reads as `_` in it, as in `[u8; _]`.
- **A blanket forwarding's target needs the solver.** A `namespace` join has a generic `Delegate`,
  so its target is recovered by normalizing `<key as Namespace<Ctx>>::Delegate` for the other
  entry's key. The generic parameter is never named as a provider
  (`tests/ui/wiring/conflicting-wiring/open_prefixed_component.rs`). An entry for every key that a
  program writes as an impl, without a bound on the key, has no namespace to look the key up in. It
  collides with a redirect all the same, and beside a provider the error keeps rustc's text
  (`tests/ui/wiring/conflicting-wiring/hand_written_entry_for_every_key.rs`).
- **Two blanket forwardings inside a namespace are no `CGP-E012`,** which is about the joins of a
  context. Two bare-key `for` loops there are a duplicate over one table and an overlap over two
  (`tests/ui/wiring/conflicting-wiring/namespace_loops_over_tables.rs`).
- **A parameter in a key reads by its name,** in a path and in an ordinary type alike, as in
  `Wrap<T>`. A part of the shared key that only the earlier entry leaves open reads as `_`
  (`tests/ui/wiring/conflicting-wiring/generic_type_key_overlap.rs`,
  `tests/ui/wiring/conflicting-wiring/generic_type_key_shapes.rs`).
- **Of several entries at one place, the two that overlap are taken.** Entries that one macro of the
  program writes share a range, so the caret alone does not tell the context, the namespace, or the
  key. The compiler unifies the headers of each two impls, one from each place, and the pair that
  unifies is the one in conflict
  (`tests/ui/wiring/conflicting-wiring/entries_that_share_a_place.rs`,
  `tests/ui/wiring/conflicting-wiring/namespace_entries_that_share_a_place.rs`). When several pairs
  unify, the one whose later entry comes from the macro call of the caret is taken, which the
  expansion of its span tells
  (`tests/ui/wiring/conflicting-wiring/conflicts_by_two_macro_calls.rs`).
- **Two conflicts by one call are told apart by the type in rustc's message alone.** For two
  contexts that is enough. For two repeated paths of one context, the type is the same, and the
  message cuts both paths short to `Chars<..>`. Both errors are then worded as the first conflict,
  the second one is dropped as a repeat, and it shows once the first is fixed
  (`tests/ui/wiring/conflicting-wiring/conflicts_by_one_macro_call.rs`).
- **Two entries at the caret are a pair when rustc marks no other place,** and only when they
  overlap. A macro that wires one context twice, or a key that it repeats, gives such a pair
  (`tests/ui/wiring/conflicting-wiring/entries_wired_by_one_macro.rs`,
  `tests/ui/wiring/conflicting-wiring/entries_wired_twice_at_one_place.rs`).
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
trait, so the decision recognizes it by the impls at the carets. Four constructs emit such an impl:
a `cgp_namespace!` entry, a `#[prefix]` route, a `#[default_impl]` registration, and an inheritance
blanket (`tests/ui/wiring/conflicting-wiring/namespace_duplicate_path_key.rs`,
`tests/ui/wiring/conflicting-wiring/duplicate_default_impl.rs`,
`tests/ui/wiring/namespace-override-conflict/inherited_override_conflict.rs`). A doubled
`#[prefix]` is a duplicate redirect too, with a caret on each path.

**Binding a prefixed component by its bare marker has its own message,** a `[CGP-E013]` whose
headline names the path to write. The path comes from the `#[prefix]` route's `Delegate`, or from
normalizing the parent's for an inheritance blanket
(`tests/ui/wiring/conflicting-wiring/default_impl_unprefixed_key.rs`,
`tests/ui/wiring/namespace-override-conflict/namespace_inherited_unprefixed_key.rs`).

## Orphan registrations

Registering wiring into a namespace lowers to `impl<Param> Namespace<Param> for Key`. A crate that
owns neither the namespace nor the key therefore gets an `E0210` or `E0117`. The `E0210` names a
generated parameter (`__Components__`, `__Table__`), and both errors present a wiring decision as a
bare coherence rule. The reshape `[CGP-E022]` names the namespace and the key, keeps rustc's caret
without its labels, and adds the ownership fix.

An `E0210` must name the generated parameter before the impl scan runs. The rarer `E0117` names none
and goes to the scan directly, so a plain Rust orphan reaches the scan too. An impl that a program
writes by hand, with a foreign type in place of the generated parameter, gets the `E0117`
(`tests/ui/wiring/orphan-rule/hand_written_orphan_registrations.rs`). rustc emits these errors only
for a genuine orphan. The confirmation is therefore a caret on a local impl of a foreign namespace
trait for a foreign key, without a local type among the trait's arguments. `DelegateComponent` has a
namespace trait's shape, but its `Self` is a wiring table rather than a key. `delegate_components!`
on a foreign type therefore keeps rustc's errors
(`tests/ui/wiring/orphan-rule/orphan_registration_beside_foreign_table.rs`).

A `#[default_impl]`'s caret is the `#[cgp_impl]` attribute while its impl is spanned on the key. The
range match therefore misses, and a lone candidate is used instead. That fallback needs a caret that
a `cgp_`-named macro of CGP's proc-macro crate generated. The name is read from the macro's
definition, so a renaming import keeps the code, and a program's own similarly named macro does not
take it (`tests/ui/wiring/orphan-rule/orphan_registration_under_renamed_macro.rs`). Without that
condition, an unrelated `impl Display for Vec<u8>` would read as the registration beside it
(`tests/ui/wiring/orphan-rule/orphan_registration_beside_plain_orphan.rs`,
`tests/ui/pass-through/plain_orphan_beside_type_registration.rs`). Two orphan registrations in one
crate leave the choice ambiguous, so both keep rustc's `E0210`
(`tests/ui/wiring/orphan-rule/two_orphan_registrations.rs`). A legal registration is no candidate.
The scan takes a type as local where the orphan rule does, which counts the object of a local trait
and looks through references, `Box`, and `Pin`
(`tests/ui/wiring/orphan-rule/orphan_registration_beside_legal_keys.rs`). It does not replace an
associated type by the one that it stands for, so a legal impl whose key is written as
`<u8 as HasOut>::Out` still counts as a candidate.

Registrations that a macro of the program writes stand at one place. The one that comes from the
macro call of the caret is taken, as for a conflict
(`tests/ui/wiring/orphan-rule/orphan_registrations_by_two_macro_calls.rs`). Of two that one call
writes, both errors name the first, and the second error is dropped as a repeat
(`tests/ui/wiring/orphan-rule/orphan_registrations_by_one_macro_call.rs`).

The key prints by its own name, for the reason [the `E0207` decisions](entry-generics.md) do: an
`E0210` holds no type in its message, so nothing has printed one with trimmed paths yet. The impl's
own generated parameter decides which fix is worded, and an impl without one gets the fix of a
registration. A type with a parameter inside it, such as `Vec<T>`, reads by the parameter's name
(`tests/ui/wiring/orphan-rule/orphan_registrations_of_generic_types.rs`).

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-wiring-conflicts/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-wiring-conflicts/tests):
  each class's wording, how each kind of key is worded in a conflict, when a redirect collision has
  a `help`, and the rustc phrasing of an orphan-rule error. The choice of the conflict or the
  registration that an error is about runs over programs given as lists, and each stage over a
  diagnostic of the test's own.
- [`cargo-cgp-rustc-keys/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-keys/tests):
  how the compiler's context describes a key, with each type by its own name or by its shortest
  path, and how a namespace reads, over types that the compiler built.
- [`cargo-cgp-rustc-wiring-entries/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-wiring-entries/tests):
  what an entry maps its key to, and what the join of a namespace maps one key to.
- [`cargo-cgp-rustc-wiring-conflicts/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-wiring-conflicts/tests):
  how a namespace reads, which of two keys covers the other, which impls overlap, which macro
  call wrote an impl, which orphan registrations a program has, and which construct or macro wrote
  one.
- [`cargo-cgp-rustc-handle/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-handle/tests):
  which types the orphan rule takes as local.
- [`cargo-cgp-rustc-impls/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-impls/tests):
  which impls share a place, and in which order.
- `tests/ui/wiring/conflicting-wiring/`, `tests/ui/wiring/namespace-override-conflict/`, and
  `tests/ui/wiring/orphan-rule/`: the classes, end to end.
- `tests/ui/wiring/namespace-forwarding-conflict/`: the `[CGP-E012]` of two namespaces.

## Source

- [`cargo-cgp-rustc-wiring-conflicts`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-wiring-conflicts):
  the readers of the facts that the decisions on a conflict and on an orphan registration ask for.
- [`cargo-cgp-wiring-key`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-wiring-key):
  `WiringKey`, the key that a conflict names.
- [`cargo-cgp-rustc-keys`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-keys)
  and [`cargo-cgp-rustc-wiring-entries`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-wiring-entries):
  the description of a key, and the entries of a table with what each maps its key to.
- [`cargo-cgp-wiring-conflicts`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-wiring-conflicts):
  the classes, their wording, and their codes, with the match of each error's message, the
  decisions, and the stages.
