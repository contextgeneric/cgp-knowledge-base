# The injected flags

The driver injects one flag that changes how the compiler produces a diagnostic, `--verbose`. It
leaves the choice of the trait solver to the pinned nightly, and the front end's thread count as the
invocation set it.

## Choosing the trait solver

**The pinned nightly uses the next-generation trait solver by default, so the driver passes no flag
for it.** The nightly uses it for every crate and command, dependencies and plain `cargo check`
included. A test of the driver reads the compiler's default, so a bump to a nightly with another one
fails there.

**That solver finds a cause that stable Rust does not report.** On stable, a consumer method call's
failure stops at the provider trait (`Person: Greeter<Person>`) and never reaches the missing bound.
That nightly names the bound in a note, with the field name elided and under method-probe advice,
unless the provider reads the field [through an `#[implicit]` argument of type
`&str`](../../../cgp/errors/hidden/unsatisfied-dependency.md#where-the-root-cause-is). With
`--verbose`, the name is whole: `Person: HasField<Symbol!("name")>`
(`tests/ui/hidden/unsatisfied-dependency/unsatisfied_dependency.rs`).

**The next-generation solver and the old one of stable Rust are not fully compatible, an accepted
cost of using this one as the diagnostic engine** ([significant changes and
quirks](https://rustc-dev-guide.rust-lang.org/solve/significant-changes.html)). A crate could fail
under `cargo cgp check` and compile under the project's own `cargo check`, or the reverse. The
reverse happens: stable `rustc` rejects two namespaces that inherit from each other with an `E0275`,
and the pinned nightly accepts them until a context that joins one is checked or called. That is a
missing error, not a hidden cause
(`tests/ui/wiring/namespace-inheritance-cycle/namespace_inheritance_cycle.rs`, which has two empty
snapshots).

A user who passes `-Znext-solver=no` gets the old solver, and the tool's questions to the compiler
are not tested under it.

## Un-eliding the diagnostic

**`--verbose` targets a cause the compiler computes and then elides while printing.** rustc
compresses long types, and each compression destroys a CGP error, whose types are deep `Symbol` and
`Cons` lists:

- **Similar-impl hints** replace every generic argument the two traits share with `_`. For `height`
  beside `width`, the shared `'h'` collapses in both names, so the field cannot be read back
  (`tests/ui/checks/check-trait-failure/fields/base_area_1.rs`).
- **Long types** are truncated, with the full form written to a `long-type-*.txt` file.
- **Long impl lists** collapse to "and N others".

All three are gated on `opts.verbose`. It is not `-Zverbose-internals`, so the compiler's internal
debug printing stays off and the diagnostics keep their shape
([the suppression points](../rustc-diagnostic-internals.md#the-suppression-points)). The emitter
undoes one of the three. It cuts a failed bound's implementors back to rustc's eight and "and N
others", because a CGP crate implements `IsProviderFor` hundreds of times
(`tests/ui/pass-through/many_implementors.rs`).

**The flag reaches every diagnostic, a known limitation kept because both alternatives cost more.**
`opts.verbose` is fixed once the session is built, so a diagnostic the tool leaves alone also prints
un-elided: a `#[cgp_impl]` signature mismatch names `__Context__` where rustc prints `_`
(`tests/ui/pass-through/provider_wrong_signature.rs`), and a crate's own
`Symbol<1, Chars<'a', Nil>>` prints in full (`tests/ui/pass-through/lookalike_cgp_names.rs`).
Without the flag, a diagnostic the resolver declines loses its field names. Re-eliding the text
afterward cannot work, because the text does not record which arguments the two compared types
shared.

## Running the front end on threads

**The driver sets no thread count, so a check type-checks on as many threads as plain `cargo check`
would.** From `nightly-2026-11-14`, rustc runs its front end on several threads unless `-Zthreads`
or `--jobs-frontend` says otherwise. A user's own count, such as a `-Z threads=8` set in a cargo
configuration, reaches rustc unchanged. Errors from different items then arrive in a different order
on each run, but the output stays the same for these reasons:

- **One order:** the emitter decides and prints in one [canonical order](../emitter/order.md), so no
  choice follows rustc's.
- **Order-free rules:** the rules that relate two diagnostics collect over the whole queue before
  they decide ([diagnostic reshapes](../reshapes/README.md)).
- **One thread for the transforms:** the diagnostics of the analysis are transformed once it ends,
  after every thread has joined ([transforming at the end of the analysis](../emitter/deferral.md)).

The UI suite checks the claim in each mode: every snapshot must hold on one thread, with eight, and
with rustc's default ([parallel runs](../testing/harness.md#parallel-runs)).

## Further reading

- [Next-gen trait solving, in the Rust Compiler Development Guide](https://rustc-dev-guide.rust-lang.org/solve/trait-solving.html),
  explains how the solver evaluates goals.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- `tests/ui/pass-through/`: diagnostics the tool leaves alone matching plain `cargo check`, and the
  `--verbose` limitation, marked `//@rewrites-falsely:`. [The driver's tests](program.md#tests)
  cover the injection itself, and the compiler's default solver.

## Source

- [`src/config/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/config):
  the injected flag in `rustc_flags.rs`, beside the address of a crash report.
