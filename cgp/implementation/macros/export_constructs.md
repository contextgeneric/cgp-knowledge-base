# `export_construct!` / `export_constructs!`

`export_construct!` and `export_constructs!` declare the hygienic markers that let generated code
refer to CGP library items by a short name that always expands to a fully-qualified path. Every CGP
item the macros emit, such as `IsProviderFor`, `DelegateComponent`, `UseField`, or `HasField`, is
represented in the codegen by a zero-sized marker struct whose `ToTokens` emits
`::cgp::macro_prelude::<Name>`, so a user only needs `cgp` in scope for the expansion to resolve.

`export_construct!(Name)` declares `pub struct Name;` and an impl of `quote::ToTokens` that emits
`::cgp::macro_prelude::Name`. It names `quote` and `proc-macro2` through `cgp_macro_core::vendor`,
so a crate that calls it needs neither for it. The two-argument form
`export_construct!(From => To)` emits a different target path than the marker's own name, for the
case where the codegen name and the exported item name differ. `export_constructs!` is the plural
convenience wrapper: it takes a comma-separated list of `Name` or `From => To` entries and expands
each through `export_construct!`, which is how
[`exports.rs`](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/exports.rs)
declares the whole set in one block.

The point of the indirection is hygiene. Generated code interpolates the marker
(`#is_provider_for`) rather than a literal `::cgp::...` path, so the emitted tokens carry the
fully-qualified path without the macro author writing it out and without depending on what the user
has imported. To emit a new CGP item from a macro, add it to the `export_constructs!` list in
`exports.rs` and interpolate its marker; do not write `::cgp::...` path literals inline. Add its
name to `cgp::macro_prelude` too, a module apart from `cgp::prelude` that joins the `macro_prelude`
modules of `cgp-core` and `cgp-extra`. These modules hold the names of the markers and no others,
so a marker that goes takes its name away.
