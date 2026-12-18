# The driver

`cargo-cgp-driver` is the `rustc` replacement cargo runs for each workspace crate. It runs the real
compiler in-process through `rustc_driver`, which is the whole reason it exists: only in-process can
it install the callbacks and the emitter that read and rewrite diagnostics. Aside from the injected
flags, that emitter, and expand mode, it compiles exactly as `rustc` would. The front-end that
invokes it and the environment contract between them are in
[Executable structure](../executable-structure.md), and the flow its transformations sit within is in
[Architecture](../architecture.md).

## How cargo invokes the driver

Cargo runs the driver as `RUSTC_WORKSPACE_WRAPPER` prescribes: the wrapper, the real compiler's
path, then the rustc arguments.

```text
cargo-cgp-driver  /path/to/rustc  --edition=2024  --crate-name foo  src/lib.rs  ...
```

**A direct invocation answers the tool's own queries first.** `--help`, `-h`, or no arguments prints
the help, and `--version` or `-V` prints the handshake the front-end's preflight reads. This is
gated on not being in wrapper mode, because there the same flags belong to the compiler cargo is
probing.

## Preparing the argument vector

The steps run in an order that matters:

1. **Read with rustc's `raw_args`,** which reports a non-Unicode argument as a fatal error where
   `env::args` would panic. This comes before the panic hooks are installed, because rustc's ICE
   hook reads `env::args` itself when `RUST_BACKTRACE` is unset. The direct-query checks use a lossy
   copy, in which such an argument matches no flag.
2. **Expand `@file` arguments before reading any flag.** Cargo moves a long command line into a
   file, so `--cgp-expand=` and a user's `-Znext-solver`, `--verbose`, or `--sysroot` may sit
   inside it. An unreadable file ends the compilation with rustc's own fatal error.
3. **Take out the expand request,** since it is no rustc flag. Expand mode also leaves the
   diagnostic flags off, because it stops before analysis.
4. **Drop the compiler path in wrapper mode** (the second argument's file stem is `rustc`).
   `compiler_entrypoint` ignores the first element and reads the rest as flags, so the path would
   become an input file.
5. **Inject flags, each only when absent, so an explicit choice always wins:** `--sysroot` from
   [`CARGO_CGP_SYSROOT`](../executable-structure.md#the-environment-contract), since a driver outside a
   toolchain cannot find `std`, then [`-Znext-solver=globally`](#choosing-the-trait-solver) and
   [`--verbose`](#un-eliding-the-diagnostic). Absence is checked in every spelling rustc accepts:
   `key`, `key=value`, `-Z key=value` as two arguments, and `-v` for `--verbose`.

**A thread count is left as the invocation set it** ([running the front end on
threads](#running-the-front-end-on-threads)).

**The diagnostic flags are skipped for cargo's info queries,** `-vV` and
`--print`. `-vV` already implies `-v`, so a second one makes rustc reject the invocation, and a
query carrying unexpected flags also poisons cargo's cache
([rust-lang/cargo#14385](https://github.com/rust-lang/cargo/issues/14385)).

## Running the compiler

`catch_with_exit_code` runs the compiler and returns what plain `rustc` would. `CgpCallbacks` adds
three hooks:

- **`config`** installs the emitter, wraps the `required_analysis` query in a check
  ([transforming at the end of the analysis](#transforming-at-the-end-of-the-analysis)), and turns on
  `trimmed_def_paths`, as rustc's own driver does. A
  compiler run through `rustc_driver` leaves it off, so every diagnostic the tool leaves alone would
  print paths plain rustc shortens, suggestions included
  ([`suggestion_full_paths`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/suggestion_full_paths.rs)).
- **`after_expansion`,** called once name resolution is over, reshapes in a check
  [an unresolved wiring name](diagnostic-reshapes.md#reshaping-an-unresolved-wiring-name) and
  [a misspelled `#[use_type]` import](diagnostic-reshapes.md#replacing-the-help-on-a-misspelled-use_type-import),
  and
  [drops a suggestion that names a generated identifier](diagnostic-reshapes.md#dropping-a-suggestion-that-names-a-generated-identifier).
  In [expand mode](../expand-command.md) it prints the crate and stops the compilation instead.
- **`after_analysis`,** called once the analysis of a crate that type-checks returns, transforms the
  diagnostics the analysis queued
  ([transforming at the end of the analysis](#transforming-at-the-end-of-the-analysis)).

## Accessing the Rust compiler API

The driver links the compiler's internal crates through `rustc_private`, and three facts shape the
crate:

- **The compiler crates come through `extern crate` in `lib.rs`,** never `[dependencies]`. The only
  Cargo dependencies are the rustc-free `cargo-cgp-error-processing` and `cargo-cgp-expand`.
- **The feature gate sits on both the library and the binary,** because the binary links the
  compiler dylib, and that link needs the linking crate to opt in.
- **The API ships only with a nightly carrying `rustc-dev`,** so `rust-toolchain.toml` pins an exact
  nightly ([the bump](../distribution/pinned-nightly-bump.md)). That nightly is the compiler the driver embeds, and
  the sysroot must belong to it, or the driver loads the wrong `librustc_driver`. Verify each use of
  the API against [`../external/rust`](../../../../external/rust), since it moves between nightlies.

## The driver's diagnostic transformations

The driver changes diagnostics in two ways. Two **argument levers**, the trait solver and
`--verbose`, change how the compiler produces them and need no parsing; the front end's thread count
is left as the invocation set it. Everything else runs in a **custom emitter**, on diagnostics
already built, using facts only the live compiler holds. Its stages run in order, as
[Architecture](../architecture.md#the-flow-of-a-diagnostic) describes, and
[Diagnostic reshapes](diagnostic-reshapes.md) covers each. A diagnostic no stage claims goes to the
[typed resolver](../typed-resolution/overview.md), then to the
[text rewrite](diagnostic-reshapes.md#naming-the-traits-behind-a-component-marker) if it declines.
[Post-processing](../error-processing.md) then cleans up every rewritten diagnostic, and changes an
untransformed one only where it recovers a CGP encoding.

**The emitter wraps the one the compiler would have built.** `CgpEmitter` is generic over an inner
emitter, and `install` rebuilds the compiler's `default_emitter` for the active format, since
`DiagCtxt::set_emitter` replaces the session's emitter with no way to recover it. Only
`emit_diagnostic` differs. It edits the `DiagInner` in place, so the change reaches a JSON
diagnostic's `children` and regenerated `rendered` field and a human diagnostic's text alike.

### Choosing the trait solver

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

### Un-eliding the diagnostic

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

### Running the front end on threads

**The driver sets no thread count, so a check type-checks on as many threads as plain `cargo check`
would.** From `nightly-2026-11-14`, rustc runs its front end on several threads unless `-Zthreads`
or `--jobs-frontend` says otherwise, and a user's own count, such as a `-Z threads=8` set in a cargo
configuration, reaches rustc unchanged. Errors from different items then arrive in a different
order on each run, and the output stays the same for three reasons:

- **One order:** the emitter decides and prints in one
  [canonical order](#deciding-and-emitting-in-one-order), so no choice follows rustc's.
- **Order-free rules:** the rules that relate two diagnostics collect over the whole queue before
  they decide ([diagnostic reshapes](diagnostic-reshapes.md)).
- **One thread for the transforms:** the diagnostics of the analysis are transformed once it ends,
  after every thread has joined
  ([transforming at the end of the analysis](#transforming-at-the-end-of-the-analysis)).

The UI suite checks the claim in each mode: every snapshot must hold on one thread, with eight,
and with rustc's default ([parallel runs](../testing.md#parallel-runs)).

**The streaming path keeps the lock hazards, in a form that hangs.** Once the compiler runs
thread-safe, rustc's diagnostic lock blocks on re-entry instead of panicking, so a
[re-entry](../rustc-diagnostic-internals.md#re-entering-the-diagnostic-context-lock-was-already-held)
from a diagnostic transformed as it arrives, outside the analysis, would hang the compilation where
one thread would end it with a contained panic. The resolver's rules against forcing a query that
emits apply to that path as before, and the suite's timeout check fails a fixture that hangs.

## Transforming at the end of the analysis

**The emitter transforms the diagnostics of rustc's analysis once the analysis ends, outside the
diagnostic lock.** rustc emits each diagnostic while it holds its `DiagCtxt`'s lock, and a
transform forces queries, so a query that emits would re-enter that lock
([the hazard](../rustc-diagnostic-internals.md#re-entering-the-diagnostic-context-lock-was-already-held)).
The crate is type-checked during the analysis, and nearly every diagnostic the tool rewrites
arrives then. rustc's `full_analysis` runs the analysis in two parts: the `required_analysis` query,
which type-checks the crate, and then, for a crate whose type checking reported at most lint errors,
the lint, dead-code, and privacy passes. So the `config` hook replaces the query's provider through
`Config::override_queries`, and the session's emitter, a `DeferringEmitter`, queues every diagnostic
that arrives from the moment the wrapper runs the original provider until the queue is transformed.

**The wrapper transforms the queue of a failing crate, and the `after_analysis` callback the queue
of a crate that type-checks.** `full_analysis` stops a crate whose required analysis reported an
error other than a lint's by raising a `FatalErrorMarker` right after the query, so the
`after_analysis` callback never sees a failing crate. When the query raises a fatal error or reports
such an error, the wrapper therefore transforms the queue in the
[canonical order](#deciding-and-emitting-in-one-order) with the compiler still usable. It then
resumes the fatal error, or returns for `full_analysis` to raise one. A crate that type-checks keeps
queueing through the passes after the query, and the `after_analysis` callback transforms the queue
once they return. Any other unwind out of the query is a crash, which the panic hook has already
handled. The wrapper resumes that unwind at once.

**The processing runs in batches.** A query a transform forces may emit; that diagnostic finds the
emitter locked, is queued, and is transformed in the next batch. After eight batches (`MAX_ROUNDS`)
the rest is buffered untransformed, so a transform whose queries keep emitting cannot loop. An
unwind out of a transform, such as a fatal error from a query it forced, stops the transforms: that
diagnostic and everything after it are buffered as rustc built them, and the unwind resumes once the
queue is buffered. A fatal error from a query forced outside the transforms, by the check-entry
lookup or the first batch's read, is kept and stops them the same way, before the next diagnostic.

**Outside the analysis, diagnostics stream.** Name resolution's errors, which the
`after_expansion` passes reshape, and anything after the analysis are transformed as they arrive,
under rustc's lock, so the lock hazards still bind them. A diagnostic left in the queue still
prints: the panic hook and the emitter's `Drop` buffer the queue untransformed before they flush.
The `Drop` also buffers it when a fatal error in the passes after the query stops the crate before
`after_analysis`.

## Deciding and emitting in one order

**The emitter decides and prints in one canonical order, whatever order rustc produced the
diagnostics in.** Under threads, errors from different items arrive in a different order on each
run, and several choices keep the first of several reports: which copy of a re-reported failure the
ledger keeps, which block a repeat merges into, and which subtrees a note elides against the blocks
before it. The order is
[`OrderKey`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/order.rs),
read off each diagnostic's primary span:

- **An inner span first:** of two overlapping spans, the one inside the other leads, because it is
  the more specific report, such as the failing call inside the expression that uses it.
- **Otherwise the source:** the file's name, then the offset within that file. The offsets are the
  file's own, never the source map's global positions, because a dependency's file enters the source
  map whenever a span from it is first decoded, which under threads happens in any order.
- **Then the code, then the message,** for reports at one span, and then every other part the
  diagnostic prints: its labels, notes, suggestions, arguments, level, and message styles, each span
  read within its file
  (the driver's
  [`emitter/order.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/order.rs)
  lists them). Two reports at one span with one code and message, such as two `E0207`s of which only
  one carries the macro's span label, then still have one order, and only reports that print the
  same tie.
- **No span last:** a diagnostic without a span comes after those with one. Within a batch of the
  queue, where rustc's threads produce such diagnostics in any order, they are ordered by their
  code, message, and the rest of their content; the flush keeps the order they reached its buffer
  in, so rustc's closing lines, such as the "For more information" footer, stay last in theirs.

**The order applies twice.** Each batch of the queue is sorted before it is transformed, and the
diagnostics at a `check_components!` entry are then moved ahead of the rest, each part keeping its
order ([`preferred_first`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/order.rs)).
So of the copies of one mistake, the ledger keeps the check entry's when there is one, since the
check is where the user declared what the context must support, and otherwise the one the order puts
first; being a check entry is a fact about the diagnostic, so the choice is the same in every run.
The flush then sorts its whole
buffer, the diagnostics transformed as they arrived included, so the blocks, the elision across
them, and the merged repeats follow it too. The cost is that the tool's output can list the same
untouched errors in another order than plain `cargo check` does.

## De-duplicating and coalescing

One mistake surfaces at many sites because CGP wiring is lazy, so the emitter removes repeats in two
steps: de-duplication as each diagnostic is transformed, and coalescing at the flush. **No trait's failure is ever
hidden:** the first step removes only re-reports of one failure, and the second states a shared
cause once while naming every site.

**The
[`DedupLedger`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/dedup.rs)
suppresses a transformed diagnostic whose span-independent signature it has seen,** and it has three
keys:

- **Recovered cause:** the context, the consumer traits, and each leaf. Two distinct consumers that
  share a cause keep separate signatures, so both survive to be coalesced.
- **Rendered text:** for a diagnostic the resolver declined and the text rewrite changed.
- **Coded class headline, in one direction only:** a resolved report records it but never consults
  it, and a declined report is suppressed when a resolved one recorded its headline. So a declined
  fallback that arrived first never hides the resolved tree, and two resolved reports with different
  causes both reach the flush. A resolved report records its class headline rather than the cause it
  displays, since the text rewrite words only the class. A declined report that arrived first is held,
  and the flush drops it once a resolved report recorded its headline, so the two show one block in
  either order.

A headline counts as a key only with a `[CGP-E0` prefix, a main-message code, so a header rustc kept
is never a key. The rendered-text key is computed only for a report with no recovered cause.

**The emitter holds every diagnostic and flushes from `Drop`,** because stating a shared cause needs
all its sites and the `Emitter` trait has no end-of-compilation hook. `Drop` runs in the
`DiagCtxt`'s teardown, while the inner emitter is still alive. The diagnostics were counted as they
arrived, so cargo's summary and the visible blocks agree. An untouched `rustc` error stays a plain
entry, emitted at its place in the [canonical order](#deciding-and-emitting-in-one-order) beside the
CGP blocks.

**Failures group by sharing any root cause, transitively, not by an equal cause set.** The depths
one mistake surfaces at see different subsets: a check entry stops at the first unmet leaf on its
branch, while a use-site call walks every wired component. Those subsets overlap without being
equal, so an exact key would group none, and the block holding their union would have every root
already drawn. Transitivity makes this a partition, with the invariant that **no two coalesced
blocks share a root cause**. Each cause is keyed on its `Leaf` structurally, so rewording a lead
shifts nothing. A leaf names its owner, so failures on different contexts can group, while an
ordinary bound names none and is keyed with its context. Only a failure whose rewritten headline
gives way to its cause coalesces, so a type mismatch does not. Grouping keeps the order the flush's
sort gave the failures, ordering the groups by their first members, and a failure with no causes
forms a group alone.

**A group of several becomes one block.** Its members are in source order, the first entry takes the
one caret, and the others are labelled "also required here". Its headline states the shared cause
under the first member's class code, or every member's class sentence with a count when the causes
are mixed. Its causes pass through `Causes::union`
first, because members grouped for sharing a cause hold one copy each, and would otherwise state the
mistake once per member. The [dependency graph](../dependency-graph-rendering.md) then does the
merging, so the chain that subsumes another leads
([`density_3`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/verbose-cascade/density_3.rs),
[`dependency_cascade`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/verbose-cascade/dependency_cascade.rs)),
and independent chains render side by side
([`parallel_consumers`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/verbose-cascade/parallel_consumers.rs)).
Every resolution's note is rendered at the flush, even one that does not coalesce, because only then
is the emission order known for
[eliding against earlier blocks](../dependency-graph-rendering.md#eliding-across-blocks).

**An untouched error is merged only when rustc reports it twice.** In a crate that uses CGP,
`merge_repeats` merges two diagnostics with the same level, code, and message, and a primary caret
on the same line, into one block at the earlier one's position, written as the block with more
notes, the earlier on a tie, so the fuller notes survive whichever arrived first. rustc repeats an
error that way when it checks one requirement per generated item, or a call's bound for the call and
an argument
([`implicit_conflicting_types`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/implicit-arguments/implicit_conflicting_types.rs),
[`transform_map_fields_missing_marker`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/transform_map_fields_missing_marker.rs)).
A caret the earlier block does not cover is kept, labelled, so no location is lost. A crate without
CGP keeps both
([`repeated_bound_without_cgp`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/repeated_bound_without_cgp.rs)).

## Containing the driver's own panics

**A panic in the driver's own code never costs the user their diagnostics.** The emitter runs
compiler code as a diagnostic arrives or at the end of the analysis, and renders from `Drop`, while
the thread unwinds from rustc's fatal-error abort, so a bug in either would lose the output or abort
the process. So both run under `catch_unwind`:

- **A panic in a transform** buffers that diagnostic as rustc built it, with a note naming the panic
  and the issue tracker, and the compilation goes on.
- **A panic in the flush** emits every buffered diagnostic as rustc built it, each resolution with
  the same note, in the canonical order.
- **A `FatalErrorMarker` unwind** is rustc aborting rather than a panic of the driver's, so
  containment lets it continue
  ([`fatal_after_buffered_diagnostic`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/robustness/fatal_after_buffered_diagnostic.rs)).

**A crash elsewhere in the compiler keeps rustc's output order.** Plain rustc prints errors before a
later ICE report, and the emitter's buffer would put them after it. So the driver wraps rustc's ICE
hook, installed with cargo-cgp's tracker as the bug-report URL: a panic the emitter is containing is
recorded for the note and printed nowhere, and any other first has the emitter emit its buffer, and
the diagnostics still queued during the analysis after it, untransformed, then hands over. They go
out untransformed because a second panic inside a panic hook aborts the process, so a crash is no
time to run the flush's rendering
([`ice_after_buffered_diagnostic`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/robustness/ice_after_buffered_diagnostic.rs)).

**The hook finds the buffer from whichever thread crashes.** Under the parallel front end, a crash
can come on any of rustc's threads, while the emitter is installed on one. So the emitter registers
its output, and the transforming half that processes the analysis's queue, in a
[`Registry`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/registry.rs):
process-wide while rustc runs thread-safe, through rustc's `FromDyn`, which makes a value its
threads share sendable only in that mode, and in a thread-local slot otherwise, when the compiler
runs on the one thread that registered it.

**A closed stdout ends the driver quietly, with rustc's code for a failed print.** Some of rustc's
output goes through `println!`, such as the LLVM line of `-vV`, which panics when stdout's reader is
gone, as in `cargo-cgp-driver <rustc> -vV | head -1`. rustc's own build keeps the default `SIGPIPE`
action (`-Zon-broken-pipe=kill`), so the closed pipe ends rustc before any panic, but the driver is
an ordinary cargo binary, whose runtime ignores `SIGPIPE`. So the wrapped hook recognizes std's
"failed printing to stdout" panic with a broken pipe, emits the buffer as before a crash, and exits
with code 1 and no report, the code rustc's `safe_print` gives a print it cannot finish. The
driver's own answers in direct mode, `--help` and `--version`, end successfully on a closed stdout
instead, as the front-end's `expand` does.

**No input is known to make the emitter panic, so the fallback is tested through its own
functions.** `transform_or_original` and `render_or_untransformed` take the step as a closure, and
the unit tests pass one that panics. The shipped driver carries no switch that makes it panic, and
must not gain one.

## Comparison with Clippy

The driver follows `clippy-driver` in its skeleton: both detect wrapper mode the same way, inject
`--sysroot` only when absent, and run `compiler_entrypoint` inside `catch_with_exit_code`
([`external/rust/src/tools/clippy/src/driver.rs`](../../../../external/rust/src/tools/clippy/src/driver.rs)).

The transformations diverge where the purpose does. Clippy's `config` callback calls
`register_lints` to add lint passes that emit *new* diagnostics; `cargo-cgp`'s `config` callback
installs a diagnostic *emitter* that *rewrites* the compiler's existing notes. That is the same
`Callbacks` lever put to the opposite end (adding versus clarifying), and it is why the driver reads
the `TyCtxt` from a custom emitter where Clippy reads it from a lint pass. The `--sysroot` handling
also diverges structurally, because `cargo-cgp-driver` is out-of-tree while `clippy-driver` ships
inside the toolchain; that difference belongs to the shared environment contract and is covered in
[Executable structure](../executable-structure.md#comparison-with-clippy).

The remaining differences are where the driver is simpler than Clippy, or does more:

- **Argument reading.** Both read `rustc_driver::args::raw_args`, but the driver then expands
  `@file` arguments before reading its flags, where Clippy reads them unexpanded and peeks inside an
  argument file only for `--sysroot`. The driver needs the full expansion because its own
  `--cgp-expand=` flag can sit in the file.
- **Driver front-matter.** Both drivers install rustc's logger (`init_rustc_env_logger`) and its
  ICE hook (`install_ice_hook`) with their own bug-report URL, and both answer `--version` and
  `--help`. `cargo-cgp` additionally wraps the ICE hook, so a panic its emitter contains is not
  reported and a real crash prints the buffered diagnostics first (see
  [Containing the driver's own panics](#containing-the-drivers-own-panics)); Clippy emits as it
  goes and needs neither. Clippy also has a `--rustc` passthrough, which `cargo-cgp` lacks.
- **Info-query handling.** Clippy detects cargo's info queries (`-vV`, `--print`) and its
  `--cap-lints=allow` / `--no-deps` cases to *skip* running its lints for them. The driver already
  skips *flag injection* for `-vV` and `--print` (above), and its emitter rewrite is a no-op on the
  diagnostic-free output of an info query, so it needs no further guard.
- **Callbacks.** Clippy carries three `Callbacks` implementations (default, rustc-only, and
  lint-registering) and selects among them per invocation. `cargo-cgp` has one `CgpCallbacks`, which
  varies by its fields rather than by type. Its `config` hook always installs the rewriting emitter.
  Its `after_expansion` hook reshapes the name-resolution errors, replaces the help on a misspelled
  `#[use_type]` import, and drops the suggestions that name a generated identifier in a check, and
  prints the expansion when the invocation carried an expansion request. The `after_analysis` hook
  transforms the diagnostics the analysis queued.

## Further reading

- [rustc_driver and rustc_interface, in the Rust Compiler Development Guide](https://rustc-dev-guide.rust-lang.org/rustc-driver/intro.html),
  describes `rustc_driver::compiler_entrypoint` and the `Callbacks` trait: the entry point the
  driver calls and the hook `CgpCallbacks` implements.
- [Example: Getting diagnostics, in the Rust Compiler Development Guide](https://rustc-dev-guide.rust-lang.org/rustc-driver/getting-diagnostics.html),
  walks a minimal `rustc_driver` program that installs a custom emitter through `psess_created`, the
  same hook the driver uses. The guide shows a `Translate`-based emitter API the pinned nightly
  lacks.
- [Tracking issue for crates that are compiler dependencies (#27812), rust-lang/rust](https://github.com/rust-lang/rust/issues/27812),
  is the `rustc_private` feature's tracking issue, the background for why linking the compiler
  crates needs a nightly toolchain with the `rustc-dev` component.
- [Next-gen trait solving, in the Rust Compiler Development Guide](https://rustc-dev-guide.rust-lang.org/solve/trait-solving.html),
  explains what `-Znext-solver` selects and how it evaluates goals.

## Tests

- [`tests/driver/args.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/args.rs):
  wrapper-mode stripping, flag injection in each spelling, the info-query skips, `@file`
  expansion, and a thread count kept in each spelling.
- [`tests/driver/run.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/run.rs):
  a non-Unicode argument exits with rustc's error rather than a panic, and a closed stdout ends
  the driver without a panic or an ICE file.
- [`tests/driver/help.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/help.rs):
  the help flags and text.
- [`tests/driver/registry.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/registry.rs):
  a registration found from another thread while rustc runs thread-safe, replaced by a later one,
  and gone once its owner drops it.
- [`tests/driver/containment.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/containment.rs):
  `contain`, both fallbacks with a panicking step, and the recognition of a closed stdout's
  panic.
- [`tests/driver/deferred.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/deferred.rs):
  the processing of the queue: the order taken, the next batch, the cap, an unwind out of a
  transform, a fatal error kept outside the transforms, which stops them, and the check-entry
  lookup and the first batch's read, whose panic is contained and whose fatal error is kept until
  the queue is buffered.
- [`tests/driver/order.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/order.rs)
  and
  [`tests/error_processing/order.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/order.rs):
  the canonical order's key, read within a span's file, the detail that breaks a tie, in either
  arrival order, the comparison, exhaustively over small spans, the diagnostics without a span
  ordered by content in a batch and kept in their order at the flush, and the check entries moved
  ahead of the rest.
- [`tests/driver/footers.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/footers.rs):
  the `rustc --explain` footer naming only the codes still shown.
- [`tests/driver/pending.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/pending.rs):
  the flush's drop of a `?` cascade and of a declined report, in either arrival order.
- [`tests/driver/pipeline.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/pipeline.rs):
  `apply_reshape`'s span policies, and a verdict ending the stage chain.
- [`tests/driver/repeats.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/repeats.rs):
  each condition of `merge_repeats`.
- [`tests/driver/flush.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/flush.rs):
  grouping, a merged block's shape, elision across blocks, and a note's place before the `help`s.
- [`tests/driver/postprocess.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/postprocess.rs):
  a rewritten span label keeping its spans.
- [`tests/error_processing/dedup.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/dedup.rs)
  and
  [`internal_error.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/internal_error.rs):
  the ledger's keys, and the note after a contained panic.
- [`tests/ui/pass-through/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/pass-through):
  diagnostics the tool leaves alone matching plain `cargo check`, and the `--verbose` limitation,
  marked `//@rewrites-falsely:`.
- [`tests/ui/robustness/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/robustness):
  a fatal error and a compiler crash after a buffered diagnostic. The crash fixture sets
  `RUSTFLAGS=-Ztreat-err-as-bug=2`, `RUST_BACKTRACE=0`, and `RUSTC_ICE=0`. Its snapshot holds
  rustc's own version, so a toolchain bump re-blesses it, while the host triple and the driver
  version are normalized to `$HOST` and `$VERSION`, so another machine or a release's version
  change does not.

## Source

- [`src/run.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/run.rs):
  the entrypoint, in the order this document gives.
- [`src/args.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/args.rs):
  `expand_arg_files`, `rustc_args`, and `is_wrapper_mode`.
- [`src/config/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/config):
  the injected flags, whose reasons [the argument levers](#the-drivers-diagnostic-transformations)
  give, and the names the recognition anchors to.
- [`src/callbacks.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/callbacks.rs):
  the three hooks.
- [`src/lib.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/lib.rs):
  the feature gate and the `extern crate` lines.
- [`src/emitter/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/emitter):
  `install.rs` and `cgp_emitter.rs` for the wrapper and its orchestration, `deferred.rs` for the
  queue of the analysis's diagnostics, `order.rs` for the canonical order, `stage/` and `pipeline/`
  for the stages, `flush/` for the rendering, `containment.rs`, `fallback.rs`, `output.rs`, and
  `registry.rs` for panics, `repeats.rs` for repeated errors, `buffer.rs` for the diagnostics held
  until the flush, and `edit/` for the `DiagInner` edits, with the rustc phrasings they key on in
  the rustc-free [`signals`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/signals.rs)
  module.
