# rustc diagnostic internals

This document holds what an agent cannot learn from this repository: where rustc deliberately
**drops** information while building a diagnostic, and what panics when compiler code runs inside
the emitter. CGP errors are unusually exposed to the first, because their types are enormous nested
lists and rustc compresses those on the assumption that a human does not want them in full, which
can erase the one fact that matters.

Every path here points into the read-only checkout at [`../external/rust`](../../../external/rust),
kept at the nightly the driver embeds. These internals move between nightlies, so this document
names **functions**, not lines. When a reference has drifted, grep for the function's name.

## Where diagnostics are built

Three areas of the compiler produce the text of a CGP error, and knowing which one owns a given
piece of output tells you where to look when that piece is wrong.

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
(`DiagStyledString`, whose parts are "normal" or "highlighted"); the reporting code above pushes
strings into that structure, and the emitter later renders it to the terminal. When a suppression
replaces text with `_` or `...`, it is doing so at the point the string is pushed, not at emission,
so the elided information never reaches the diagnostic at all, which is exactly why a text-only
post-processor cannot recover it.

## The verbosity switches

rustc has two distinct verbosity flags, and one is the lever `cargo-cgp` wants while the other is
not.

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

So **`--verbose` defeats the elisions without the internal debug noise, while `-Zverbose-internals`
does both.** Its disambiguators and region ids make a type like `Symbol<6/#0, …>` harder to read, so
the driver [injects the stable flag](driver/flags.md#un-eliding-the-diagnostic).

## The suppression points

Each suppression below drops information from a CGP diagnostic. For each, this section names the
function, says what it erases and under what condition, and states whether the driver's `--verbose`
injection defeats it. The first three are text elisions gated on `opts.verbose`, so `--verbose`
closes all three, and the emitter then cuts the third's candidate list back to rustc's length; the
fourth is left deliberately on.

### Elided generic arguments

The similar-impl hint diffs the two traits it names and replaces every generic argument they *share*
with `_`. This elision is the main reason for the `--verbose` injection. The diffing is done by
`cmp` and `cmp_traits` in `infer/mod.rs`, and the culprit is `maybe_highlight`, the helper method
`cmp` calls for each position. Given two values at the same position, it highlights them if they
differ, but if they are equal it pushes the literal string `"_"` for both, unless `opts.verbose` is
set. The type and lifetime arms of `cmp` do the same, pushing `"_"` or `"'_"` for arguments that
compare equal.

For ordinary types this is a readable shorthand: `Foo<_, Bar>` says "the first argument is the same
in both, look at the second". For a CGP `Symbol` it is destructive. The
[`checks/check-trait-failure/fields/base_area_1`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/base_area_1.rs)
fixture asks for a `height` field on a `Rectangle` that only has `width`, so rustc diffs
`HasField<Symbol!("height")>` against `HasField<Symbol!("width")>`. The two symbols share the
character `'h'` (fifth in `height`, last in `width`), so `maybe_highlight` collapses that shared
`'h'` to `_` in *both* names, printing `h,e,i,g,_,t` and `w,i,d,t,_`, and the field name cannot be
read back from the text at all. Under `--verbose` the same hint prints both symbols in full, which
is what the fixture's blessed
[`.cgp.stderr`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/base_area_1.cgp.stderr)
records.

### Truncated long types

When a type's printed form grows long, rustc does not print it inline; it writes the full form to a
`long-type-<hash>.txt` file and shows a length-limited version in the diagnostic, ending the note
with a pointer to the file. The decision is made by `short_string_namespace` in
[`rustc_middle/src/ty/error.rs`](../../../external/rust/compiler/rustc_middle/src/ty/error.rs): it
truncates when `write_long_types_to_disk` is on (the default) *and* `opts.verbose` is off, and when
the regular rendering exceeds a fraction of the diagnostic width. Reporting code opts a type into
this treatment by calling `tcx.short_string(ty, diag.long_ty_path())` rather than printing the type
directly, which is common in the `E0277` builders.

For CGP this truncation lands routinely, because a `Symbol` for a normal field name or a `Product!`
list is already long enough to trip the width test. It shows up as the `...` inside a nested type,
for instance a similar-impl *candidate list* that reads
`HasField<Symbol<4, Chars<'m', Chars<'a', Chars<'s', ...>>>>>`, where the tail of the name is
replaced by `...` and moved to the file. `--verbose` sets `opts.verbose`, so
`short_string_namespace` returns the full type inline and the field name is never sent to a temp
file. (When the type *is* diverted to a file, the UI-test harness normalizes the hash-named path
away; see [Testing](testing/README.md).)

### Collapsed impl candidates

When more than nine impls could satisfy a bound, rustc prints a few and summarizes the rest. The
cutoff is in `report_similar_impl_candidates` in `fulfillment_errors.rs`: the number of candidates
it shows is the full count when `candidates.len() <= 9 || opts.verbose`, and otherwise a truncated
head with an "and N others" tail. `--verbose` shows every candidate, which is the one elision the
tool does not want lifted: a CGP crate implements `IsProviderFor` hundreds of times, so the help
would list them all. The primary "not implemented for" line carries the failing bound anyway, so the
driver's emitter cuts the list back to rustc's eight and the count (`bound_candidate_list`, see
[The injected flags](driver/flags.md#un-eliding-the-diagnostic)), restoring the text plain rustc prints.

### Internal debug printing

The `should_print_verbose` branches in `pretty.rs` are gated on `verbose_internals`, so `--verbose`
leaves them off. They add disambiguator suffixes, region and inference-variable ids, and explicit
binders without recovering any field name. Turning them on would change the shape of nearly every
type and re-bless the whole UI suite, so make it a considered choice.

## The trait solver

Not every hidden cause is a printing elision. The default solver may never compute a consumer call's
real missing bound, and then no verbosity flag recovers it. The rule of thumb: if the cause is
*present but compressed* in the text, `--verbose` is the lever; if it is *absent* because the solver
stopped short, [`-Znext-solver`](driver/flags.md#choosing-the-trait-solver) is.

## Finding these again

Two grep patterns relocate the elision sites when a nightly bump moves them. Searching the compiler
for `opts.verbose` (excluding `verbose_internals`) enumerates every elision gate. On the pinned
nightly the trait-error gates are `maybe_highlight`, the lifetime, type, and alias arms of `cmp`,
and the expected/found shortening in `expected_found_str_term`, all in `infer/mod.rs`;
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

## Tests

- [`checks/check-trait-failure/fields/base_area_1`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/base_area_1.rs):
  the `_` elision defeated. A `_` returning inside its `Symbol` is a regression.
- [`pass-through/many_implementors`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/many_implementors.rs):
  the implementor list cut back to rustc's length.

## Source

- [`config/rustc_flags.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/config/rustc_flags.rs):
  the injected flags.
