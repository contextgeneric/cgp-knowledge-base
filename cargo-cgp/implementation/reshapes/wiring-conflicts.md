# Wiring conflicts

Two wiring entries that collide, and a registration that the orphan rule rejects, are both coherence
errors on traits the program never wrote, which these reshapes reword over the entries' keys.

## Reshaping a duplicate-key conflict

A duplicate `delegate_components!` key emits two overlapping `DelegateComponent` impls, and each
entry's `IsProviderFor` forwarding impl overlaps too, so the compiler reports one mistake twice, on
two traits the user never wrote. The reshape **drops** the `IsProviderFor` half and **rewrites** the
other into a coded headline naming the colliding keys, keeping rustc's two carets.

**The drop needs its companion confirmed, because suppressing a lone `E0119` could leave a failing
build with no error.** It fires only when a genuine local `IsProviderFor` impl sits at the caret and
the two colliding sites each carry a local impl of one common other trait, whose own `E0119` rustc
reports. A delegation entry colliding with a provider impl has no common trait, so it is left alone.
Two `#[cgp_impl(P)]` blocks for one struct keep the provider-trait error
([`duplicate_provider_impl`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_provider_impl.rs)),
and two `#[cgp_impl(new P)]` blocks never reach this, since rustc stops at the `E0428`
([`duplicate_provider_name`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_provider_name.rs)).

**The entries are read off the impls at the carets.** The macro re-spans each entry onto its key
token, so the caret finds the impl, matched by source range, since the pair's two halves differ in
syntax context. rustc labels the other impl only when it is local, so an upstream one means the
classifier cannot say what the entry collides with, and declines
([`upstream_namespace_join_overlap`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/upstream_namespace_join_overlap.rs)).

Each shape has its own code:

| Code | Shape |
| --- | --- |
| `CGP-E010` | A duplicate: the two keys render equal |
| `CGP-E011` | An overlap: distinct keys that collide, a generic over a specific or a path prefixing another |
| `CGP-E012` | Multiple namespaces: both keys are blanket forwardings |
| `CGP-E013` | A redirect collision: an entry and a redirect over one key |
| `CGP-E014` | A duplicate redirect: both entries redirect |

These points need care:

- **An overlap's covering key is found by unification,** with the impl's parameters fresh, whichever
  entry comes first. When neither covers the other, the key they share is named
  ([`specific_before_generic_overlap`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/specific_before_generic_overlap.rs),
  [`path_generic_segment_overlap`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/path_generic_segment_overlap.rs)).
- **A blanket forwarding's target needs the solver.** A `namespace` join has a generic `Delegate`,
  so its target is recovered by normalizing `<key as Namespace<Ctx>>::Delegate` for the other
  entry's key, and the generic parameter is never named as a provider
  ([`open_prefixed_component`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/open_prefixed_component.rs)).
- **A redirect collision's fix rides in a `help`,** so the headline stays one sentence. A redirect
  appends a generic component's parameters to its path, so the `help` names a generic key rather
  than the bare path the lookup never reads
  ([`open_and_use_delegate`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/open_and_use_delegate.rs)).
  It is omitted when the direct entry names no provider a reader wrote.
- **Keys render as the entry wrote them.** A marker is told from an ordinary type by whether a
  provider trait's blanket keys on it, so a per-type default's `String` reads as a type.

**A conflict inside a namespace names neither trait,** landing on the namespace's own lookup trait,
so the classifier recognizes it by the impls at the carets. Four constructs emit such an impl: a
`cgp_namespace!` entry, a `#[prefix]` route, a `#[default_impl]` registration, and an inheritance
blanket
([`namespace_duplicate_path_key`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/namespace_duplicate_path_key.rs),
[`duplicate_default_impl`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_default_impl.rs),
[`inherited_override_conflict`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/namespace-override-conflict/inherited_override_conflict.rs)).
A doubled `#[prefix]` is a duplicate redirect, its two entries paired at one span.

**Binding a prefixed component by its bare marker earns its own message,** a `[CGP-E013]` whose
`help` names the entry to write. The path comes from the `#[prefix]` route's `Delegate`, or from
normalizing the parent's for an inheritance blanket
([`default_impl_unprefixed_key`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/default_impl_unprefixed_key.rs),
[`namespace_inherited_unprefixed_key`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/namespace-override-conflict/namespace_inherited_unprefixed_key.rs)).

## Reshaping an orphan-rule namespace registration

Registering wiring into a namespace lowers to `impl<Param> Namespace<Param> for Key`, so a crate
that owns neither end gets an `E0210` or `E0117` naming a machinery parameter (`__Components__`,
`__Table__`) and framing a wiring decision as a bare coherence rule. The reshape `[CGP-E022]` names
the namespace and the key, keeps the caret on the macro alone, and adds the ownership fix.

An `E0210` must name the machinery parameter before the impl scan runs, while the rarer `E0117`,
which names none, goes to the scan directly, so a plain Rust orphan reaches it too. rustc emits these
errors only for a genuine orphan, so a caret on a local impl of a foreign namespace trait for a foreign
key, with no local type among the trait's arguments, is the whole confirmation. `DelegateComponent` has
a namespace trait's shape, but its `Self` is a wiring table rather than a key, so `delegate_components!`
on a foreign type keeps rustc's errors
([`orphan_registration_beside_foreign_table`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/orphan_registration_beside_foreign_table.rs)).

A `#[default_impl]`'s caret is the `#[cgp_impl]` attribute while its impl is spanned on the key, so the
range match misses, and a lone candidate is used instead. That fallback needs a caret a `cgp_`-named
macro of CGP's proc-macro crate generated, read from the macro's definition so that a renaming import
keeps the code and a program's own similarly named macro does not take it
([`orphan_registration_under_renamed_macro`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/orphan_registration_under_renamed_macro.rs)),
or an unrelated `impl Display for Vec<u8>` would read as the registration beside it
([`orphan_registration_beside_plain_orphan`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/orphan_registration_beside_plain_orphan.rs),
[`plain_orphan_beside_type_registration`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/plain_orphan_beside_type_registration.rs)).
Two orphan registrations in one crate leave the choice ambiguous, so both keep rustc's `E0210`
([`two_orphan_registrations`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/two_orphan_registrations.rs)).

The key prints by its own name, for the reason the `E0207` detectors do: an `E0210` holds no type
in its message, so nothing has printed one with trimmed paths yet. The impl's own machinery parameter
says which fix to word
([`wiring/orphan-rule/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/wiring/orphan-rule)).

## Tests

- [`tests/ui/wiring/conflicting-wiring/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/wiring/conflicting-wiring),
  [`tests/ui/wiring/namespace-override-conflict/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/wiring/namespace-override-conflict),
  and [`tests/ui/wiring/orphan-rule/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/wiring/orphan-rule):
  the classes, end to end.

## Source

- [`detect/conflict/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/detect/conflict) and
  [`detect/orphan.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/detect/orphan.rs):
  the detectors.
