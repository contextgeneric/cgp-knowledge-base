# Rejected derives

The emitter drops a call's failure that only restates a rejected `#[derive(CgpData)]`'s error, so
the derive's error shows alone. The derive rejects a variant with named fields or several unnamed
fields, and its error names the variant and the fix, a payload struct. The enum then lacks
`HasFields` and the extractor traits, so a `#[cgp_auto_dispatch]` call on it fails too. That
failure's `[CGP-E003]` has a `help` that asks for the derives that already failed
(`tests/ui/data/extensible-data/auto_dispatch_struct_variant.rs`,
`tests/ui/data/extensible-data/auto_dispatch_two_field_variant.rs`). The fixtures cited here are
under [`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui).

**The derive's error is recognized by its text.** It is a `compile_error!` spanned on the
variant's own tokens, so its span names no expansion. The emitter records the primary span of each
code-less error that `is_rejected_variant_text` matches. The text is `cgp`'s own message, so a
rewording of that message would stop the drop. The derive's error arrives during expansion, before
any failure it causes.

**The drop is confirmed structurally,** in the crate of the resolver, whose causes it reads.
`rejected_enums` gives each local enum with a variant whose name a recorded span covers. A resolved
failure is dropped when `follows_rejected_derive` finds that each of its causes is a data trait
missing from one of those enums. A cause of any other kind keeps the whole failure
(`tests/ui/data/extensible-data/rejected_derive_beside_other_cause.rs`). A missing derive on another
enum keeps its own failure too, since no recorded span covers that enum's variants
(`tests/ui/data/extensible-data/auto_dispatch_rejected_derive_beside_missing_derive.rs`). The
follow-on arrives as an `E0599` on a method call or an `E0277` on a generic bound, and the drop
reads its causes in either form
(`tests/ui/data/extensible-data/auto_dispatch_struct_variant_generic_bound.rs`).

**An enum is matched by its whole path.** The reader gives the path that rustc prints for the enum,
and a cause has the type of its owner as rustc prints it, so the two agree up to the generic
arguments. Where two types share a name, both have their modules
(`tests/ui/data/extensible-data/auto_dispatch_struct_variant_shared_name.rs`), so a failure on
another enum of the name stays
(`tests/ui/data/extensible-data/auto_dispatch_rejected_derive_same_name.rs`,
`tests/ui/data/extensible-data/rejected_derive_same_name_in_checks.rs`). An enum in a function or a
method has the path of that function, which begins with `<App as CanRun>` in the impl of a trait
(`tests/ui/data/extensible-data/auto_dispatch_rejected_derive_shared_names.rs`).

**Two enums at one place count together.** The variants that a macro of the program writes for two
enums stand at one place, so the failure of the second is dropped with the first's
(`tests/ui/data/extensible-data/auto_dispatch_rejected_derive_by_macro.rs`). A macro that takes a
variant's name as an argument changes nothing, since the compiler then gives the whole variant, as
the macro writes it, for the place of its name. [The list of
issues](../../issues/usability.md#faults-on-local-mistakes) has the failures that are lost this way.
