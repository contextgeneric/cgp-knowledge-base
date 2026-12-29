# The driver

`cargo-cgp-driver` is the `rustc` replacement cargo runs for each workspace crate. It runs the real
compiler in-process through `rustc_driver`. Only in-process can it install the callbacks and the
emitter that read and rewrite diagnostics, which is why the driver exists. Aside from the injected
flags, that emitter, and expand mode, it compiles exactly as `rustc` would. The front-end that
invokes it and the environment contract between them are in
[Executable structure](../executable-structure.md), and the flow its transformations sit within is
in [Architecture](../architecture.md).

## How cargo invokes the driver

Cargo runs the driver as `RUSTC_WORKSPACE_WRAPPER` prescribes: the wrapper, the real compiler's
path, then the rustc arguments.

```text
cargo-cgp-driver  /path/to/rustc  --edition=2024  --crate-name foo  src/lib.rs  ...
```

**A direct invocation answers the tool's own queries first.** `--help`, `-h`, or no arguments prints
the help, and `--version` or `-V` prints the handshake the front-end's preflight reads. In wrapper
mode the driver passes these flags on, because there they belong to the compiler cargo is probing.

## Preparing the argument vector

The steps run in an order that matters:

1. **Read with rustc's `raw_args`,** which reports a non-Unicode argument as a fatal error where
   `env::args` would panic. This comes before the panic hooks are installed, because rustc's ICE
   hook reads `env::args` itself when `RUST_BACKTRACE` is unset. The direct-query checks use a lossy
   copy, in which such an argument matches no flag.
2. **Expand `@file` arguments before reading any flag.** Cargo moves a long command line into a
   file, so `--cgp-expand=` and a user's `--verbose` or `--sysroot` may sit inside it. An unreadable
   file ends the compilation with rustc's own fatal error.
3. **Take out the expand request,** since it is no rustc flag. Expand mode also leaves `--verbose`
   off, because it stops before analysis.
4. **Drop the compiler path in wrapper mode** (the second argument's file stem is `rustc`).
   `compiler_entrypoint` ignores the first element and reads the rest as flags, so the path would
   become an input file.
5. **Inject flags, each only when absent, so an explicit choice always wins:** `--sysroot` from
   [`CARGO_CGP_SYSROOT`](../executable-structure.md#the-environment-contract), since a driver
   outside a toolchain cannot find `std`, then [`--verbose`](flags.md#un-eliding-the-diagnostic).
   Absence is checked in every spelling rustc accepts: the flag alone, `flag=value`, and `-v` for
   `--verbose`.

**A thread count is left as the invocation set it**
([running the front end on threads](flags.md#running-the-front-end-on-threads)).

**The diagnostic flags are skipped for cargo's info queries,** `-vV` and `--print`. `-vV` already
implies `-v`, so a second one makes rustc reject the invocation. A query carrying unexpected flags
also poisons cargo's cache
([rust-lang/cargo#14385](https://github.com/rust-lang/cargo/issues/14385)).

## Running the compiler

`catch_with_exit_code` runs the compiler and returns what plain `rustc` would. `CgpCallbacks` adds
three hooks:

- **`config`** installs the emitter, wraps the `required_analysis` query in a check
  ([transforming at the end of the analysis](../emitter/deferral.md)), and turns on
  `trimmed_def_paths`, as rustc's own driver does. A compiler run through `rustc_driver` leaves it
  off. Every diagnostic the tool leaves alone would then print paths plain rustc shortens,
  suggestions included (`tests/ui/pass-through/suggestion_full_paths.rs`).
- **`after_expansion`,** called once name resolution is over, reshapes in a check
  [an unresolved wiring name and a derived key without its lifetimes](../reshapes/wiring-names.md)
  and
  [a misspelled `#[use_type]` import](../reshapes/undeclared-requirements.md#misspelled-imports),
  and
  [drops a suggestion that names a generated identifier](../emitter/dropped-suggestions.md#generated-identifiers).
  In [expand mode](../expand-command.md) it prints the crate and stops the compilation instead.
- **`after_analysis`,** called once the analysis of a crate that type-checks returns, transforms the
  diagnostics the analysis queued
  ([transforming at the end of the analysis](../emitter/deferral.md)).

## Accessing the Rust compiler API

The driver links the compiler's internal crates through `rustc_private`, and three facts shape the
crate:

- **The compiler crates come through `extern crate` in `lib.rs`,** never `[dependencies]`. The only
  Cargo dependencies are the tool's own library crates
  ([The crates](../architecture.md#the-crates)).
- **The feature gate sits on both the library and the binary,** because the binary links the
  compiler dylib, and that link needs the linking crate to opt in.
- **The API ships only with a nightly carrying `rustc-dev`,** so `rust-toolchain.toml` pins an exact
  nightly ([the bump](../distribution/pinned-nightly-bump.md)). That nightly is the compiler the
  driver embeds. The sysroot must belong to it, or the driver loads the wrong `librustc_driver`.
  Verify each use of the API against [`../external/rust`](../../../../external/rust), since it moves
  between nightlies.

## The driver's diagnostic transformations

The driver changes diagnostics in two ways. The [injected](flags.md) `--verbose` changes how the
compiler produces them and needs no parsing. Everything else runs in a [custom
emitter](../emitter/README.md), on diagnostics already built, using facts only the live compiler
holds. Its stages run in order, as [Architecture](../architecture.md#the-flow-of-a-diagnostic)
describes, and [Diagnostic reshapes](../reshapes/README.md) covers each. A diagnostic no stage
claims goes to the [typed resolver](../typed-resolution/overview.md), then to the [text
rewrite](../reshapes/text-rewrite.md#component-markers) if it declines.
[Post-processing](../post-processing.md) then cleans up every rewritten diagnostic, and changes an
untransformed one only where it recovers a CGP encoding.

## Comparison with Clippy

The driver follows `clippy-driver` in its skeleton: both detect wrapper mode the same way, inject
`--sysroot` only when absent, and run `compiler_entrypoint` inside `catch_with_exit_code`
([`external/rust/src/tools/clippy/src/driver.rs`](../../../../external/rust/src/tools/clippy/src/driver.rs)).

The transformations diverge where the purpose does. Clippy's `config` callback calls
`register_lints` to add lint passes that emit *new* diagnostics. `cargo-cgp`'s `config` callback
installs a diagnostic *emitter* that *rewrites* the compiler's existing notes. The driver therefore
reads the `TyCtxt` from a custom emitter, where Clippy reads it from a lint pass. The `--sysroot`
handling also diverges, because `cargo-cgp-driver` is out-of-tree while `clippy-driver` ships inside
the toolchain. [Executable structure](../executable-structure.md#comparison-with-clippy) covers that
difference.

The remaining differences are where the driver is simpler than Clippy, or does more:

- **Argument reading.** Both read `rustc_driver::args::raw_args`. The driver then expands `@file`
  arguments before reading its flags. Clippy reads them unexpanded, and looks inside an argument
  file only for `--sysroot`. The driver needs the full expansion because its own `--cgp-expand=`
  flag can sit in the file.
- **Driver front-matter.** Both drivers install rustc's logger (`init_rustc_env_logger`) and its ICE
  hook (`install_ice_hook`) with their own bug-report URL, and both answer `--version` and `--help`.
  `cargo-cgp` also wraps the ICE hook, so a panic its emitter contains is not reported and a real
  crash prints the buffered diagnostics first ([Contained panics](../emitter/containment.md)).
  Clippy emits as it goes and needs neither. Clippy also has a `--rustc` passthrough, which
  `cargo-cgp` lacks.
- **Info-query handling.** Clippy detects cargo's info queries (`-vV`, `--print`) and its
  `--cap-lints=allow` / `--no-deps` cases to *skip* running its lints for them. The driver already
  skips *flag injection* for `-vV` and `--print`. Its emitter's rewrite is a no-op on the
  diagnostic-free output of an info query, so it needs no further guard.
- **Callbacks.** Clippy carries three `Callbacks` implementations (default, rustc-only, and
  lint-registering) and selects among them per invocation. `cargo-cgp` has one `CgpCallbacks`, which
  varies by its fields rather than by type. Its `config` hook always installs the rewriting emitter,
  and its `after_expansion` hook prints the expansion when the invocation carried an expansion
  request. [Running the compiler](#running-the-compiler) gives what each hook does in a check.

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

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- [`tests/driver/args.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/args.rs):
  wrapper-mode stripping, flag injection in each spelling, the info-query skips, `@file` expansion,
  and a thread count kept in each spelling.
- [`tests/driver/run.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/run.rs):
  a non-Unicode argument exits with rustc's error rather than a panic, a closed stdout ends the
  driver without a panic or an ICE file, and an error is printed in each output format.
- [`tests/driver/help.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/help.rs):
  the help flags and text.
- [`tests/driver/solver.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/solver.rs):
  the pinned compiler's default trait solver.

## Source

- [`src/run.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/run.rs):
  the entrypoint, in the order this document gives.
- [`src/args.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/args.rs):
  `expand_arg_files`, `rustc_args`, and `is_wrapper_mode`.
- [`src/callbacks.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/callbacks.rs):
  the three hooks.
- [`src/lib.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/lib.rs):
  the feature gate and the `extern crate` lines.
