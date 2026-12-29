# rustc diagnostic internals

rustc drops information while it builds a diagnostic, and this document says where, and which switch
restores it. CGP errors lose more than most, because their types are long nested lists. rustc
shortens those for a human reader, which can remove the one fact that matters. What panics when
compiler code runs inside the emitter is in [Panic hazards](panic-hazards.md).

Every path here points into the read-only checkout at [`../external/rust`](../../../external/rust).
When that checkout is at another version than the driver's pinned nightly, read the same path in the
nightly's `rustc-dev` component. This document names **functions** instead of lines, because these
internals move between nightlies. When a reference is out of date, search for the function's name.
The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui).

## Where diagnostics are built

Three areas of the compiler produce the text of a CGP error. The area that owns a piece of output is
where to look when that piece is wrong.

**Type and const printing lives in
[`rustc_middle/src/ty/print/pretty.rs`](../../../external/rust/compiler/rustc_middle/src/ty/print/pretty.rs).**
This turns a `ty::Ty` into a string, through the `PrettyPrinter` trait and the `FmtPrinter` that
backs `Ty`'s `Display`. It is where a `Symbol` or a `Chars` chain becomes the characters you see,
and where the `pretty_print_const_scalar_int` function renders a `char` const literal such as `'h'`.
It also holds `should_print_verbose`, the gate on the compiler's *internal* debug printing,
discussed under
[the two verbosity switches](#the-verbosity-switches)
below.

**Trait-error reporting lives in
[`rustc_trait_selection/src/error_reporting/`](../../../external/rust/compiler/rustc_trait_selection/src/error_reporting).**
The `traits/fulfillment_errors.rs` module builds the `E0277` "trait bound is not satisfied" errors
that dominate CGP output, including the two-line *similar impl* hint ("the trait `X` is not
implemented … but trait `Y` is"). The `infer/mod.rs` module holds the type-diffing helpers `cmp` and
`cmp_traits`, which the similar-impl hint calls to render two related types side by side with their
differences highlighted. Most of the suppression this document catalogs lives in these two files.

**Diagnostic structure lives in `rustc_errors`.** A built diagnostic is a tree of styled strings
(`DiagStyledString`, whose parts are "normal" or "highlighted"). The reporting code above pushes
strings into it, and the emitter later renders it. A suppression that writes `_` or `...` does so
when the string is pushed, not at emission. The dropped information therefore never reaches the
diagnostic, and a pass over its text cannot recover it.

## The verbosity switches

rustc has two verbosity flags, and `cargo-cgp` uses only the first.

**`opts.verbose` is the broad switch, and it gates every *elision* suppression below.** It
is set in
[`rustc_session/src/config.rs`](../../../external/rust/compiler/rustc_session/src/config.rs) (in
`build_session_options`) by `matches.opt_present("verbose") || unstable_opts.verbose_internals`, so
either the stable `--verbose` / `-v` flag *or* the unstable `-Zverbose-internals` turns it on. The
elision sites read it as `tcx.sess.opts.verbose`.

**`verbose_internals` is the narrow switch, and it gates the compiler's internal debug printing.**
It is the `-Zverbose-internals` unstable option, read through `Session::verbose_internals()`, and it
is what `should_print_verbose` in `pretty.rs` returns. Turning it on makes the pretty-printer emit
debug detail meant for compiler developers: disambiguator suffixes on paths, region and
inference-variable identifiers, explicit `for<…>` binders, and more.

So **`--verbose` turns the elisions off without the internal debug text, while `-Zverbose-internals`
turns the elisions off and adds that text.** Its disambiguators and region ids make a type like
`Symbol<6/#0, …>` harder to read, so the driver
[injects the stable flag](driver/flags.md#un-eliding-the-diagnostic).

## The suppression points

Each suppression below drops information from a CGP diagnostic. The first three shorten text and are
gated on `opts.verbose`, so the driver's `--verbose` turns all three off. The emitter then cuts the
third one's list of candidates back to rustc's length. The fourth is left on deliberately.

### Elided generic arguments

The similar-impl hint diffs the two traits it names and replaces every generic argument they *share*
with `_`. This elision is the main reason for the `--verbose` injection. `cmp` and `cmp_traits` in
`infer/mod.rs` do the diffing, and `cmp` calls the helper `maybe_highlight` for each position. Given
two values at the same position, it highlights them if they differ, but if they are equal it pushes
the literal string `"_"` for both, unless `opts.verbose` is set. The type and lifetime arms of `cmp`
do the same, pushing `"_"` or `"'_"` for arguments that compare equal.

For ordinary types this is a readable shorthand: `Foo<_, Bar>` says "the first argument is the
same in both, look at the second". A type that is an argument of the trait itself keeps its name,
so two traits that share `A`, `u8`, and `Wrap<A, B>` print as `T<A, _, Wrap<_, _>, C>`. For a CGP
`Symbol`, the elision removes the name. The
`tests/ui/checks/check-trait-failure/fields/base_area_1.rs` fixture asks for a `height` field on a
`Rectangle` that only has `width`, so rustc diffs `HasField<Symbol!("height")>` against
`HasField<Symbol!("width")>`. The two symbols share the character `'h'` (fifth in `height`, last
in `width`), so `maybe_highlight` collapses that shared `'h'` to `_` in *both* names, printing
`h,e,i,g,_,t` and `w,i,d,t,_`, and the field name cannot be read back from the text at all. Under
`--verbose` the same hint prints both symbols in full.

**One snapshot guards this switch,**
`tests/ui/robustness/ice_after_buffered_diagnostic.cgp.stderr`. It keeps the hint as rustc built
it, because the compiler crashes before the tool transforms it, so a `_` inside a `Symbol` there
is a regression. Most others cannot show one: the tool's own text replaces the hint, and in a
baseline [the harness](testing/harness.md#normalization) writes each list as `Chars<..>`.

### Truncated long types

When a type's printed form grows long, rustc writes the full form to a `long-type-<hash>.txt` file
and prints a shortened version, with a note that names the file. `short_string_namespace` decides
this in
[`rustc_middle/src/ty/error.rs`](../../../external/rust/compiler/rustc_middle/src/ty/error.rs): it
truncates when `write_long_types_to_disk` is on (the default) *and* `opts.verbose` is off, and when
the regular rendering exceeds a fraction of the diagnostic width. Reporting code opts a type into
this treatment by calling `tcx.short_string(ty, diag.long_ty_path())` rather than printing the type
directly, which is common in the `E0277` builders.

For CGP this truncation is common, because a `Symbol` for a normal field name or a `Product!` list
is already long enough to exceed that width. It shows up inside a nested type, for instance in a
similar-impl *candidate list* that reads
`HasField<Symbol<18, Chars<'m', Chars<'e', Chars<'s', _>>>>>`, where the tail of the name is
replaced and moved to the file. The pinned nightly writes `_` there, and stable Rust `...`.
`--verbose` sets `opts.verbose`, so `short_string_namespace` returns the full type inline and the
field name is never sent to a temp file. (When the type *is* diverted to a file, the UI-test
harness normalizes the hash-named path away; see
[Normalization](testing/harness.md#normalization).)

### Collapsed impl candidates

When more than nine impls could satisfy a bound, rustc prints eight and counts the rest as "and N
others". The cutoff is in `report_similar_impl_candidates` in `fulfillment_errors.rs`, which prints
them all when `opts.verbose` is on. The tool wants to keep this one elision: a CGP crate implements
`IsProviderFor` hundreds of times, so the help would list them all. The primary "not implemented
for" line carries the failing bound anyway, so the driver's emitter cuts the list back to rustc's
eight and the count (`bound_candidate_list`, see [The injected
flags](driver/flags.md#un-eliding-the-diagnostic)), restoring the text plain rustc prints
(`tests/ui/pass-through/many_implementors.rs`).

### Internal debug printing

The `should_print_verbose` branches in `pretty.rs` are gated on `verbose_internals`, so `--verbose`
leaves them off. They add disambiguator suffixes, region and inference-variable ids, and explicit
binders without recovering any field name. Turning them on would change the shape of nearly every
type and re-bless the whole UI suite, so make it a considered choice.

## The trait solver

A cause can also be missing because the solver never computed it, as stable Rust's does not for a
consumer call's real missing bound. No verbosity flag recovers that. The pinned nightly's
[next-generation solver](driver/flags.md#choosing-the-trait-solver) computes it, and `--verbose`
recovers a cause that is *present but shortened* in the text.

## Finding these again

Two searches find the elision sites again when a new nightly moves them. Searching the compiler for
`opts.verbose` (excluding `verbose_internals`) enumerates every elision gate. On the pinned nightly
the trait-error gates are `maybe_highlight`, the lifetime, type, and alias arms of `cmp`, and the
expected/found shortening in `expected_found_str_term`, all in `infer/mod.rs`;
`short_string_namespace` in `ty/error.rs`; and both candidate cutoffs in
`report_similar_impl_candidates` in `fulfillment_errors.rs`. Other diagnostics have gates too: the
"...and N other places" cutoff of a borrow-checker move error (`move_errors.rs`), the
elided-lifetime note limit in `trait_impl_difference.rs`, and the long region-highlighted types in
`placeholder_error.rs`. (The codegen crates also read the flag, which a check never reaches.)
Searching `pretty.rs` for `should_print_verbose` enumerates the internal-debug branches `--verbose`
intentionally leaves off.

The flag is a session option, so each of these gates opens for every diagnostic in the compilation,
including the ones the tool leaves alone. [The injected flags](driver/flags.md#un-eliding-the-diagnostic) records
that as a known limitation.

## Further reading

- [Diagnostic and subdiagnostic structs, in the Rust Compiler Development Guide](https://rustc-dev-guide.rust-lang.org/diagnostics/diagnostic-structs.html):
  how a diagnostic is assembled, the level above the string-pushing this document describes.
- [Errors and lints, in the Rust Compiler Development Guide](https://rustc-dev-guide.rust-lang.org/diagnostics.html):
  the emission pipeline and the crates involved.
