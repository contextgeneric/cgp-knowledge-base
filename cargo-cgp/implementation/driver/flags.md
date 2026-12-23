# The injected flags

The driver injects two flags that change how the compiler produces a diagnostic, and leaves the
front end's thread count as the invocation set it.

## Choosing the trait solver

**`-Znext-solver=globally` un-hides a cause the default solver does not report, with no parsing.**
On stable, a consumer method call's failure stops at the provider trait (`Person: Greeter<Person>`)
and never reaches the missing bound. The pinned nightly names the bound in a note, but with the
field name elided and under method-probe advice. The next solver names
`Person: HasField<Symbol!("name")>`
([`unsatisfied_dependency`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/unsatisfied_dependency.rs)).
Only workspace crates go through the driver, so dependencies still build with the default solver.

**The two solvers are not fully compatible, an accepted cost of using this one as the diagnostic
engine**
([significant changes and quirks](https://rustc-dev-guide.rust-lang.org/solve/significant-changes.html)).
A crate could fail under `cargo cgp check` and compile under `cargo check`, or the reverse. The
reverse is real: two namespaces that inherit from each other are rejected by stable `rustc` with an
`E0275`, but compile clean here, and under the pinned nightly's default solver too. That is a
missing error, not a hidden cause
([`namespace_inheritance_cycle`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/namespace-inheritance-cycle/namespace_inheritance_cycle.rs),
which has two empty snapshots).

## Un-eliding the diagnostic

**`--verbose` targets a cause the compiler computes and then elides while printing.** rustc
compresses long types, and each compression destroys a CGP error, whose types are deep `Symbol` and
`Cons` lists:

- **Similar-impl hints** replace every generic argument the two traits share with `_`. For `height`
  beside `width`, the shared `'h'` collapses in both names, so the field cannot be read back
  ([`base_area_1`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/base_area_1.rs)).
- **Long types** are truncated, with the full form written to a `long-type-*.txt` file.
- **Long impl lists** collapse to "and N others".

All three are gated on `opts.verbose`. It is not `-Zverbose-internals`, so the compiler's internal
debug printing stays off and the diagnostics keep their shape
([the suppression points](../rustc-diagnostic-internals.md#the-suppression-points)). The emitter undoes
one of the three: it cuts a failed bound's implementors back to rustc's eight and "and N others",
because a CGP crate implements `IsProviderFor` hundreds of times
([`many_implementors`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/many_implementors.rs)).

**The flag reaches every diagnostic, a known limitation kept because both alternatives cost more.**
`opts.verbose` is fixed once the session is built, so a diagnostic the tool leaves alone also prints
un-elided: a `#[cgp_impl]` signature mismatch names `__Context__` where rustc prints `_`
([`provider_wrong_signature`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/provider_wrong_signature.rs)),
and a crate's own `Symbol<1, Chars<'a', Nil>>` prints in full
([`lookalike_cgp_names`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/lookalike_cgp_names.rs)).
Without the flag, a diagnostic the resolver declines loses its field names. Re-eliding the text
afterward cannot work, because the text does not record which arguments the two compared types
shared.

## Running the front end on threads

**The driver sets no thread count, so a check type-checks on as many threads as plain `cargo check`
would.** From `nightly-2026-11-14`, rustc runs its front end on several threads unless `-Zthreads`
or `--jobs-frontend` says otherwise, and a user's own count, such as a `-Z threads=8` set in a cargo
configuration, reaches rustc unchanged. Errors from different items then arrive in a different
order on each run, and the output stays the same for three reasons:

- **One order:** the emitter decides and prints in one
  [canonical order](program.md#deciding-and-emitting-in-one-order), so no choice follows rustc's.
- **Order-free rules:** the rules that relate two diagnostics collect over the whole queue before
  they decide ([diagnostic reshapes](../reshapes/README.md)).
- **One thread for the transforms:** the diagnostics of the analysis are transformed once it ends,
  after every thread has joined
  ([transforming at the end of the analysis](program.md#transforming-at-the-end-of-the-analysis)).

The UI suite checks the claim in each mode: every snapshot must hold on one thread, with eight,
and with rustc's default ([parallel runs](../testing.md#parallel-runs)).

**The streaming path keeps the lock hazards, in a form that hangs.** Once the compiler runs
thread-safe, rustc's diagnostic lock blocks on re-entry instead of panicking, so a
[re-entry](../rustc-diagnostic-internals.md#re-entering-the-diagnostic-context-lock-was-already-held)
from a diagnostic transformed as it arrives, outside the analysis, would hang the compilation where
one thread would end it with a contained panic. The resolver's rules against forcing a query that
emits apply to that path as before, and the suite's timeout check fails a fixture that hangs.

## Tests

- [`tests/ui/pass-through/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/pass-through):
  diagnostics the tool leaves alone matching plain `cargo check`, and the `--verbose` limitation,
  marked `//@rewrites-falsely:`.

## Source

- [`src/config/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/config):
  the injected flags, whose reasons [the argument levers](program.md#the-drivers-diagnostic-transformations)
  give, and the names the recognition anchors to.
