# Executable structure

`cargo-cgp` is two cooperating executables, a front-end that wraps `cargo` and a driver that wraps
`rustc`, so that it can work inside a real compilation through the compiler's `rustc_driver` API while
presenting an ordinary cargo subcommand to the user.

## Why two executables

The tool is split because only one binary may link the compiler internals, and isolating that linkage
keeps the other small and ordinary. The **front-end**
([`crates/cargo-cgp`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp) and
[`crates/cargo-cgp-front-end`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-front-end))
is the cargo subcommand a user invokes, and it has no compiler linkage. The **driver**
([`crates/cargo-cgp-driver`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver)) is a `rustc` replacement that links
the compiler's unstable libraries under the `rustc_private` feature. In one binary, the front-end would
carry the compiler dylib and LLVM behind every invocation, and `cargo install` could not build it on
stable Rust. The [architecture document](architecture.md#the-crates) places the rustc-free library
crates the driver uses.

## The front-end

The front-end's main job is to run cargo with the driver installed as the compiler for the user's own
crates: `cargo check` for a check, `cargo rustc` for an [expansion](expand-command.md). It sets
`RUSTC_WORKSPACE_WRAPPER`, which makes cargo call the driver in place of `rustc` for each *workspace*
crate and compile dependencies with the normal compiler. That scope is deliberate, because the point of
the tool is the user's code, not their dependency tree.

The tool is reachable two ways, which the front-end reduces to the same arguments before it routes on
the first remaining word:

```text
cargo cgp check --workspace   →  cargo-cgp  cgp  check --workspace   (cargo inserts "cgp")
cargo-cgp check --workspace   →  cargo-cgp       check --workspace   (invoked directly)
```

Only a *leading* `cgp` is dropped, so a later argument with that value survives. There are four
subcommands: `check`, `expand`, and the provisioning commands `setup` and `update`
([Distribution](distribution/provisioning.md)). Arguments after `check` go to `cargo check` as written.
No subcommand or a help flag prints the help and succeeds, so a bare `cargo cgp` is an overview rather
than an error. `setup` and `update` install things, so they refuse any argument other than `--help`
rather than ignore it.

The wrapped command differs from a plain cargo run in these ways:

- **The driver:** the path in the `CARGO_CGP_DRIVER` override unless it is empty, else beside the
  running front-end, since `cargo install` and `setup` put the two together, else on `PATH`.
  Messages say which it was, so a stale driver found on `PATH` is not mistaken for the installed
  one.
- **A replaced wrapper:** cargo runs one workspace wrapper, so the driver takes the place of a wrapper
  the user had set, as in `cargo clippy`, and the front-end warns that it did not run.
- **The target directory:** the `cgp` subdirectory of the directory cargo would use, unless the
  caller forwards `--target-dir`, so a check does not wait on the lock other cargo runs hold
  ([why](distribution/rust-analyzer-integration.md)). The front-end asks `cargo metadata --no-deps`,
  which reads manifests and configuration without resolving dependencies, so the directory follows
  `CARGO_TARGET_DIR` and `build.target-dir`. Cargo locks a configured `build.build-dir` too, so
  where the answer names one, the tool passes that directory's own `cgp` subdirectory as a
  `--config` after the user's, since the last value of a key wins. A path with a brace is left out,
  because cargo reads `{…}` in that key as a variable. The query runs under the wrapped command's
  `RUSTUP_TOOLCHAIN`, so rustup never resolves, or installs, the toolchain the project pins. When
  cargo cannot answer, as with no package or a broken manifest, the relative `target/cgp` is used,
  and the wrapped command reports the problem itself.
- **The toolchain and the environment:** the [contract below](#the-environment-contract).

The front-end never sees a diagnostic. It inherits cargo's stdio, so progress lines and the compiler's
diagnostics appear live, and every CGP transform happens inside the driver's emitter, which renders in
whatever format the invocation asks for ([the flow](architecture.md#the-flow-of-a-diagnostic)). It
propagates cargo's exit code, so a failed check fails the command. A signal leaves `cargo` without a
code, so on Unix the front-end exits with 128 plus the signal number, as a shell reports it; elsewhere,
and for a status that is neither, it exits with 1.

The front-end's own messages take cargo's forms on stderr, so they read as part of cargo's output:
`error:` with each cause under a `Caused by:`, `help:`, `warning:`, and right-aligned status lines.
Another program's output, such as rustup's reason a toolchain is missing, is quoted indented two
spaces, so its own `error:` lines read as part of the quote. The help and version texts go to
stdout, as cargo's do, and so does an expansion. A reader that closes stdout early, as `head` does,
got what it wanted, so the front-end then ends successfully rather than with a panic or an error. A
message that stderr does not take is dropped, and the exit code stays what it was.

### The front-end's crates

The front-end is two crates, so that the code of its subcommands does not depend on the context that
wires it. `cargo-cgp-front-end` holds the subcommands and everything they use. `cargo-cgp`, which a
user installs, holds the binary and `CargoCgp`, a CGP context. Its table wires CGP's error
components to `UseAnyhowError` of
[`cgp-error-anyhow`](../../projects/error/cgp-error-anyhow/README.md), which makes `anyhow::Error`
the context's error type.

Both crates take the workspace's version, so the version that the front-end compares with the
driver's is `cargo-cgp`'s too.

### The front-end's effects

Each function that asks something of the operating system, such as to start a program or to read a
variable, runs on a context, and the context chooses who answers. So a test can run a whole
subcommand on a context that answers from its own fields, without a toolchain or a network.
`cargo-cgp-front-end` holds a component for each kind of effect, beside the provider that `CargoCgp`
wires, which asks the operating system itself:

- **`CanRunProcess`** runs another program. The request and the answer are plain data, so a test
  can read which program would run, with its arguments and its variables.
- **`CanReadEnv`** reads a variable of the front-end's environment.
- **`CanLocateSelf`** finds the running executable.
- **`CanFindFile`** tells whether a file exists, for the driver lookup.
- **`CanStoreExpansion`** creates the private directory of an
  [expansion](expand-command.md) and reads the driver's file back.
- **`CanFetchIndex`** reads a crate's entry in the crates.io index.
- **`CanTellUser`** prints a message on stderr, or an answer on stdout.

An effect that can fail returns an `io::Error`, and the function that asked for it words the failure
or goes on without the answer. For a program that does not start, that is the operating system's own
error, whose kind tells `setup` and the toolchain query whether rustup is missing. The index is the
exception: its provider words the two ways that a request can fail.

### The front-end's errors

The context also chooses the type of the front-end's errors. A function whose failure can end the
run raises an error into that type, or wraps one with a message, through
[`#[handle_error]`](../../cgp/reference/attributes/handle_error.md), so none of them names the type.
One that fails without asking for an effect, such as the reading of `--item`, takes no receiver, and
a test calls it on a context's type alone. The toolchain query and the decisions of the preflight
return a failure of their own instead. The preflight words and raises it, unless it already holds
the context's error, which then keeps its own message.

The binary words an error with `CanReportError`. Its provider, `ReportAnyhowChain`, prints the
message and each cause of an `anyhow::Error`. It is the only part of `cargo-cgp-front-end` that
names `anyhow`.

## The driver

Cargo invokes the driver the way `RUSTC_WORKSPACE_WRAPPER` prescribes, with the real compiler's path
first:

```text
cargo-cgp-driver  /path/to/rustc  --edition=2024  --crate-name foo  src/lib.rs  ...
```

The driver runs the compiler in-process rather than shelling out to that path, because only in-process
can it read and rewrite the compilation's diagnostics. [The driver](driver/program.md) covers its
argument preparation, its compiler-API access, and the transformations.

## The environment contract

The two are separate processes, so what the driver needs travels through the environment, and all of it
exists because the driver lives *outside* any toolchain (in `target/debug` or `~/.cargo/bin`, not the
toolchain's `bin`). The compiler cannot infer from that location what it normally would. Three things
cross the boundary:

- **The toolchain:** the front-end forces `RUSTUP_TOOLCHAIN` to the pinned nightly, so the sysroot
  and the `librustc_driver` the driver loads both belong to the nightly it embeds, whatever the
  project pins. It also sets `RUSTC` to the compiler in that sysroot. A `RUSTC` of the user's own
  would build the dependencies with another compiler, whose output the driver cannot read. A
  preflight confirms a matching driver first. `CARGO_CGP_NO_MANAGE` turns all of this off and uses
  the ambient compiler ([why this is internal](distribution/provisioning.md#the-pinned-toolchain)).
- **The sysroot:** `CARGO_CGP_SYSROOT` holds what `rustc --print sysroot` reports. The driver injects it
  as `--sysroot` unless the invocation carries one, because a `rustc_driver` binary outside a toolchain
  has no other way to find `std`.
- **The library path:** the sysroot's `lib` directory goes first on the dynamic-library search path
  (`LD_LIBRARY_PATH` or its platform equivalent), so the loader finds `librustc_driver` when cargo spawns
  the driver. Nothing else would put it there.

`expand`'s requests are flags rather than environment variables, placed after cargo's `--`, so cargo
scopes them to the one target ([The expand command](expand-command.md)).

[`cargo-cgp-handshake`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-handshake)
holds the tool's variables and flags that more than one program uses, such as `SYSROOT_ENV` and
`EXPAND_FLAG`, and the record that the driver prints for `--version`, with its writer beside its
parser. Both programs and the UI harness take them from there, so a name cannot change on one side
alone. The Nix flake is not Rust, so it writes `CARGO_CGP_NO_MANAGE` itself.

## Comparison with Clippy

`cargo-cgp` is modeled closely on Clippy. Both are a front-end plus a driver; both set
`RUSTC_WORKSPACE_WRAPPER` to the driver and run a cargo subcommand; both locate the driver beside the
front-end through `current_exe`; both detect wrapper mode by testing whether the second argument's file
stem is `rustc` and drop it; both inject `--sysroot` only when one is absent; and both run the compiler
with `rustc_driver::compiler_entrypoint` inside `catch_with_exit_code`. Read
[`external/rust/src/tools/clippy/src/driver.rs`](../../../external/rust/src/tools/clippy/src/driver.rs) and
[`external/rust/src/tools/clippy/src/main.rs`](../../../external/rust/src/tools/clippy/src/main.rs) beside
the front-end and the driver.

The sysroot is the structural difference, and it follows from not being a rustup component.
`clippy-driver` ships inside the toolchain, next to `rustc`, so the compiler infers the sysroot from the
driver's location, and Clippy injects `--sysroot` only when its `SYSROOT` variable is set and never
touches the dynamic-library path. `cargo-cgp-driver` is out of tree, so the front-end computes the sysroot
and sets the loader path itself.

Argument forwarding is simpler here. `cargo-cgp` forwards extra arguments straight to cargo, while Clippy
packs its own into a `CLIPPY_ARGS` variable and chooses between the `check` and `fix` cargo subcommands.
`cargo-cgp`'s one tool-specific argument, `expand`'s `--item`, becomes a flag after cargo's `--`, so it
needs no environment packing. The driver-side gaps are catalogued in
[the driver's comparison](driver/program.md#comparison-with-clippy).

## Further reading

The Cargo Book states the protocol the front-end drives and the driver decodes in wrapper mode:

- [Environment Variables, in The Cargo Book](https://doc.rust-lang.org/cargo/reference/environment-variables.html)
  defines `RUSTC_WORKSPACE_WRAPPER` and `RUSTC_WRAPPER`: cargo runs the wrapper with the real `rustc`
  path as its first argument, the workspace variant applies only to workspace members, and it affects the
  artifact hash, so wrapped builds cache separately.

[The driver's reading list](driver/program.md#further-reading) collects the compiler-side references.

## Tests

The front-end's helpers are tested directly, and each subcommand is tested on a mock context, which
runs no program and needs no network. The UI snapshot suite exercises the end-to-end wrapping, since
it runs every fixture through the real front-end ([The UI harness](testing/harness.md)). The files
for the preflight, `setup`, and `update` belong to
[Distribution](distribution/provisioning.md#tests), and those for `expand` to
[The expand command](expand-command.md#tests). These are the files under
[`crates/cargo-cgp-front-end/tests/front_end/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-front-end/tests/front_end):

- [`args.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/args.rs): the invocation forms, and a
  non-Unicode argument reported by position.
- [`command.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/command.rs): the target directory, read
  from `cargo metadata` under the forwarded configuration.
- [`dispatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/dispatch.rs): the answers that the
  front-end gives itself, and the arguments that it refuses.
- [`driver_path.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/driver_path.rs): the order of the
  driver's locations.
- [`dylib.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/dylib.rs): the sysroot library first, and a
  directory holding the list separator reported instead of panicking.
- [`environment.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/environment.rs): a
  variable read as text, and the default for one that is unset or not valid Unicode.
- [`error_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/error_type.rs): the
  front-end run on a context whose errors are plain text.
- [`exit.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/exit.rs): an exit code passed through, and a
  signal turned into 128 plus its number.
- [`forwarded_flag.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/forwarded_flag.rs): reading a flag
  from the forwarded arguments, in either form and only before a separator.
- [`help.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/help.rs): what the help texts list.
- [`invocation.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/invocation.rs): the order of a wrapped
  command's arguments, with one separator.
- [`mock.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/mock.rs): the mock, which logs the programs
  that a subcommand runs and what it prints, in order.
- [`process.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/process.rs): the
  provider that starts a real program, with its output captured and passed through.
- [`report.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/report.rs): the message forms.
- [`stdout.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/stdout.rs): a closed
  pipe accepted as the end of the output.
- [`sysroot.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/sysroot.rs): a failed sysroot probe's
  stderr quoted in its error, and the query through `rustup run` under a forced toolchain.
- [`workspace_wrapper.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/workspace_wrapper.rs): the
  warning for a replaced wrapper, and silence when it is unset, empty, or already the driver.
- [`wrapped_launch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/wrapped_launch.rs): the cargo that
  `check` starts, managed and unmanaged, and what the front-end does when a question before it has
  no answer.

One test runs the binary itself, in the crate that holds it:

- [`crates/cargo-cgp/tests/binary/stdout.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp/tests/binary/stdout.rs):
  each of the front-end's answers ending successfully on a closed pipe.

## Source

These are the front-end's modules, which sit under
[`crates/cargo-cgp-front-end/src/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-front-end/src); the driver's are in
[its Source section](driver/program.md#source).

- [`crates/cargo-cgp/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp): the binary, and the context
  in `src/context.rs`.
- [`run.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/run.rs), [`args.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/args.rs),
  [`help.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/help.rs):
  the entry point, the normalization, the dispatch, and the help texts.
- [`launch/command.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/launch/command.rs): the request for
  the wrapped cargo command that both reading subcommands run.
- [`launch/invocation.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/launch/invocation.rs),
  [`launch/forwarded_flag.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/launch/forwarded_flag.rs): its arguments,
  and the one scan that reads a flag from the forwarded ones.
- [`launch/driver_path.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/launch/driver_path.rs),
  [`launch/workspace_wrapper.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/launch/workspace_wrapper.rs): locating
  the driver, and the warning for a replaced wrapper.
- [`launch/build_dirs.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/launch/build_dirs.rs):
  the isolated directories.
- [`launch/sysroot.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/launch/sysroot.rs),
  [`launch/dylib.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/launch/dylib.rs): the sysroot and the search path.
- [`launch/preflight/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-front-end/src/launch/preflight): the read-only pre-check
  ([Distribution](distribution/provisioning.md)).
- [`check.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/check.rs), [`expand/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-front-end/src/expand):
  the two reading subcommands.
- [`toolchain.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/toolchain.rs),
  [`setup.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/setup.rs),
  [`update/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-front-end/src/update): toolchain resolution and provisioning.
- [`effect/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-front-end/src/effect):
  the components for the effects, each with its provider.
- [`exit.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/exit.rs), [`report.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/report.rs),
  [`stdout.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/stdout.rs):
  the exit code, the message forms, and the writes to stdout.
- [`crates/cargo-cgp-handshake/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-handshake):
  the names and the version record that the front-end shares with the driver.
- [`config.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/config.rs),
  [`build.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/build.rs): the front-end's other names, and the baked-in
  `PINNED_TOOLCHAIN` read from `rust-toolchain.toml`.
