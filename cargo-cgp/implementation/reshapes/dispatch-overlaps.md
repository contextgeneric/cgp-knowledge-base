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

**The carets give the impls.** The stage runs after the duplicate-key and orphan stages. Those
stages decline the conflict, since neither impl is a wiring entry or a namespace registration. The
decision, `classify_auto_dispatch_overlap`, takes the local impls whose spans the carets cover, in
any order (`tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_before_trait.rs`).

**The macro's impl is known by its definition.** The macro spans its blanket impl on the trait's
name, which the program wrote, so the type of the impl tells who wrote it. A renamed import changes
nothing (`tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_under_renamed_macro.rs`), and
neither does a trait without a method
(`tests/ui/wiring/conflicting-wiring/auto_dispatch_trait_without_methods.rs`). An impl of the
program that names the macro's hidden walk is still the program's
(`tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_bounded_by_walk.rs`). So two impls that
the program wrote keep rustc's error
(`tests/ui/wiring/conflicting-wiring/auto_dispatch_program_impls_with_walk.rs`,
`tests/ui/pass-through/plain_trait_overlap_beside_extensible_enum.rs`).

**The fix follows the impl's `Self`.** The decision takes that type in this order:

- **A built-in type,** such as a number, a tuple, or a reference: no crate defines it, so any other
  crate may make it extensible, and the help holds it in a local payload struct
  (`tests/ui/wiring/conflicting-wiring/auto_dispatch_impls_for_other_types.rs`).
- **`Nil`,** by `DefId` in `cgp-base-types`: the payload of a fieldless variant, which takes a local
  payload struct (`tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_for_nil.rs`).
- **A type of the checked crate:** the extensible enum, which the macro already implements the trait
  for, so the help removes the impl
  (`tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_on_enum.rs`).
- **Another struct, enum, or union:** a foreign type, which the help holds in a local payload struct
  (`tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_for_foreign_payload.rs`).
- **An associated type:** the type that it stands for, read off rustc's message
  (`tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_for_projected_type.rs`). When a note
  says that another crate may add an impl, the help holds the type in a payload struct. Otherwise
  the type is the program's own.

Each help also offers `#[derive_dispatch]`, whose context can wire a provider for any payload. An
impl for a type parameter keeps rustc's error
([a usability issue](../../issues/usability.md#dispatch)).

**The compiler is not asked what an associated type stands for.** It reports the error while it
compares the impls of a trait. A question about another impl there could lead back to the same
comparison, which ends in a cycle.

**Several overlaps can share their carets,** since the impls that one macro of the program writes
stand at one place. The report is on the impl for the type that rustc's message names
(`tests/ui/wiring/conflicting-wiring/auto_dispatch_impls_by_one_macro.rs`). An impl for an
associated type comes last, since only the message says what it stands for. A macro that writes the
trait too gives several blanket impls
(`tests/ui/wiring/conflicting-wiring/auto_dispatch_traits_by_two_macro_calls.rs`). Of several
overlaps, the report names the trait and the type as rustc's message does, as `first::HasArea`. Two
errors at one place that read alike would be [merged as repeats](../emitter/merging.md), and one
of them would be lost.

**The blanket impl of another crate's trait stands at no caret.** An impl alone there is reported
when the trait has a blanket impl over a dispatch walk and the impl is for a type of the checked
crate (`tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_of_foreign_trait.rs`). No other
impl of that crate can cover such a type. The walk is the sign here, since the reader of the macro
looks at local impls alone, so another crate's trait without a method keeps rustc's error.

A provider impl for `UseDispatch` beside the one that `#[derive_dispatch]` writes keeps rustc's
error, since the class covers `#[cgp_auto_dispatch]` alone
(`tests/ui/wiring/conflicting-wiring/derive_dispatch_impl_beside_use_dispatch.rs`).

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-dispatch-overlaps/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-dispatch-overlaps/tests):
  the wording for each kind of type, and the notes on another crate's impls. The decision runs over
  programs given as lists, and the stage over a diagnostic of the test's own.
- [`cargo-cgp-rustc-dispatch-overlaps/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-dispatch-overlaps/tests):
  which impls the macro wrote, and which types are built in, on the compiler.
- [`cargo-cgp-rustc-macro-impls/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-macro-impls/tests):
  the recognition of the macro by its definition.
- `tests/ui/wiring/conflicting-wiring/`: the `auto_dispatch` fixtures.

## Source

- [`cargo-cgp-rustc-dispatch-overlaps`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-dispatch-overlaps):
  the providers of the facts on an impl's author and on a built-in type.
- [`cargo-cgp-rustc-macro-impls`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-macro-impls):
  the reader that knows an impl by its macro.
- [`cargo-cgp-rustc-dispatch-walks`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-dispatch-walks):
  what makes a trait a walk, and a trait dispatched.
- [`cargo-cgp-dispatch-overlaps`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-dispatch-overlaps):
  the class with its wording and its code, the decision on the impls, and the stage.
