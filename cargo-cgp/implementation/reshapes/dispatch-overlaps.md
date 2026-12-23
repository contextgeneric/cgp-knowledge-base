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

**Both impls are named by `DefId`.** The stage runs after the duplicate-key and orphan stages.
Those stages decline the conflict, since neither impl is a wiring entry or a namespace registration.
The detector, `classify_auto_dispatch_overlap`, takes the two local impls whose spans the carets
cover. One must be bounded by a dispatch walk, as the macro's blanket impl is. A program's own impl
does not name the walk's reserved trait. The detector does not depend on which impl comes first in
source order
([`auto_dispatch_impl_before_trait`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_before_trait.rs)).
Two impls the program wrote, such as its own blanket impl over `HasFields` beside an impl for an
extensible enum, keep rustc's error
([`plain_trait_overlap_beside_extensible_enum`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/plain_trait_overlap_beside_extensible_enum.rs)).

**The fix follows the impl's `Self`.** The detector reads that type, a struct, an enum, or a union,
in this order:

- **`Nil`,** by `DefId` in `cgp-base-types`: the payload of a fieldless variant, which takes a local
  payload struct
  ([`auto_dispatch_impl_for_nil`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_for_nil.rs)).
- **A type of the checked crate:** the extensible enum, which the macro already implements the trait
  for, so the help removes the impl
  ([`auto_dispatch_impl_on_enum`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_on_enum.rs)).
- **Any other type:** a foreign type, which the help holds in a local payload struct
  ([`auto_dispatch_impl_for_foreign_payload`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_for_foreign_payload.rs)).

Each help also offers `#[derive_dispatch]`, whose context can wire a provider for any payload. An
impl whose `Self` is another kind of type, such as a reference or a tuple, keeps rustc's error.

## Tests

- [`tests/ui/wiring/conflicting-wiring/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/wiring/conflicting-wiring):
  the `auto_dispatch` fixtures.

## Source

- [`detect/auto_dispatch_overlap.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/detect/auto_dispatch_overlap.rs):
  the detector.
