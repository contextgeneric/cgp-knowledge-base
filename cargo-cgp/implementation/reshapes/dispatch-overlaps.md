# Dispatch overlaps

The reshape `[CGP-E023]` rewrites the `E0119` between a hand-written impl of a
`#[cgp_auto_dispatch]` trait and the macro's blanket impl. It names the macro and the type, keeps
both carets, replaces rustc's notes with one that says why the impl overlaps, and adds the fix for
that type. The macro implements its trait for every extensible type through the blanket impl, so an
impl of the trait for `Nil`, for a foreign payload such as `String`, or for the extensible enum
overlaps it. rustc's carets point at the trait's name, where the macro spans its blanket impl, and
at the program's impl. For `Nil` or a foreign type, rustc's notes say only that an upstream crate
may implement `HasFields` and `HasExtractorRef` for the type. For the enum, rustc gives no notes.
In every case, rustc names neither the macro nor a fix.

**Both impls are named by `DefId`.** The stage runs after the duplicate-key and orphan stages. Those
stages decline the conflict, since neither impl is a wiring entry or a namespace registration. The
decision, `classify_auto_dispatch_overlap`, takes the two local impls whose spans the carets cover.
One must be bounded by a dispatch walk, as the macro's blanket impl is. A program's own impl has no
use for the walk's reserved trait. The macro's name does not matter, so a renamed import changes
nothing (`tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_under_renamed_macro.rs`). The
decision does not depend on which impl comes first in source order
(`tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_before_trait.rs`). The macro writes a walk
for each method, so the blanket impl of a trait without a method has no such bound, and rustc's
error stays (`tests/ui/wiring/conflicting-wiring/auto_dispatch_trait_without_methods.rs`). It also
stays when the program's own impl beside the blanket one names the walk
(`tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_bounded_by_walk.rs`). Such an impl beside
another impl of the program is taken for the macro's, and the `[CGP-E023]` is then wrong. Two impls
the program wrote, such as its own blanket impl over `HasFields` beside an impl for an extensible
enum, keep rustc's error (`tests/ui/pass-through/plain_trait_overlap_beside_extensible_enum.rs`).

**The fix follows the impl's `Self`.** The decision takes that type, a struct, an enum, or a union,
in this order:

- **`Nil`,** by `DefId` in `cgp-base-types`: the payload of a fieldless variant, which takes a local
  payload struct (`tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_for_nil.rs`).
- **A type of the checked crate:** the extensible enum, which the macro already implements the trait
  for, so the help removes the impl
  (`tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_on_enum.rs`).
- **Any other type:** a foreign type, which the help holds in a local payload struct
  (`tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_for_foreign_payload.rs`).

Each help also offers `#[derive_dispatch]`, whose context can wire a provider for any payload. An
impl whose `Self` is another kind of type, such as a number, a reference, or a tuple, keeps rustc's
error (`tests/ui/wiring/conflicting-wiring/auto_dispatch_impls_for_other_types.rs`). The type is
read as the impl writes it, so an associated type that is the enum keeps it too
(`tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_for_projected_type.rs`). The decision needs
exactly two local impls at the carets. So an impl of another crate's trait keeps rustc's error
(`tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_of_foreign_trait.rs`), and so do several
impls that one macro call writes
(`tests/ui/wiring/conflicting-wiring/auto_dispatch_impls_by_one_macro.rs`). Two calls of a macro
that writes the trait with an impl keep it too, since the impls of both share their places
(`tests/ui/wiring/conflicting-wiring/auto_dispatch_traits_by_two_macro_calls.rs`). A provider impl
for `UseDispatch` beside the one that `#[derive_dispatch]` writes keeps it as well, since
`#[cgp_component]` puts more impls at that place
(`tests/ui/wiring/conflicting-wiring/derive_dispatch_impl_beside_use_dispatch.rs`).

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-dispatch-overlaps/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-dispatch-overlaps/tests):
  the wording for each kind of type. The decision runs over programs given as lists, and the stage
  over a diagnostic of the test's own.
- [`cargo-cgp-driver/tests/driver/dispatch_overlaps.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/dispatch_overlaps.rs):
  which impls have a bound on a walk, on the compiler.
- `tests/ui/wiring/conflicting-wiring/`: the `auto_dispatch` fixtures.

## Source

- [`detect/auto_dispatch_overlap.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/detect/auto_dispatch_overlap.rs):
  the provider of the fact on an impl's bounds.
- [`cargo-cgp-rustc-dispatch-walks`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-dispatch-walks):
  the reader of those bounds, and what makes a trait a walk.
- [`cargo-cgp-dispatch-overlaps`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-dispatch-overlaps):
  the class with its wording and its code, the decision on the two impls, and the stage.
