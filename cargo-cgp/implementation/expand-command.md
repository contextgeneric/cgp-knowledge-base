# The expand command

`cargo cgp expand` shows a CGP programmer the ordinary Rust their CGP macros generate: a full macro
expansion in the style of `cargo-expand`, with CGP's type-level sugar resugared by the driver, so a
field name reads as `Symbol!("height")` rather than as a six-deep `Chars` list. It reuses the split
in [Executable structure](executable-structure.md) and adds a second hook to the callbacks in [The
driver](driver/program.md). Its reference implementation is `cargo-expand`, checked out read-only at
[`../external/cargo-expand`](../../../external/cargo-expand), rather than Clippy. The fixtures cited
here are under [`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui).

## What the command shows

The command answers one question: what did that macro generate? CGP is macro-heavy, so most of what the
compiler type-checks is code nobody wrote, and reading it confirms a wiring table means what was intended
or shows why a provider needs a bound. Take a rectangle whose fields an auto-getter reads:

```rust
#[cgp_auto_getter]
pub trait HasRectangleFields {
    fn width(&self) -> f64;
    fn height(&self) -> f64;
}
```

Expanded and resugared, its blanket impl reads the way the programmer thinks about it:

```rust
impl<__Context__> HasRectangleFields for __Context__
where
    __Context__: HasField<Symbol!("width"), Value = f64>,
    __Context__: HasField<Symbol!("height"), Value = f64>,
{
    fn width(&self) -> f64 {
                copy_value(
            HasField::get_field(self, ::core::marker::PhantomData::<Symbol!("width")>),
        )

    }
    …
}
```

Without the resugaring, each bound is a list of characters that the compiler's printer line-breaks
mid-list. This is the same difference the [diagnostic resugaring](resugaring.md) makes to an error
message.

**Expanding is not checking.** The driver stops once expansion is done, so type analysis never runs:
a type error or a wiring mistake goes unreported, and the command exits 0. `cargo cgp check` remains
the diagnostic command. An error reported during expansion or name resolution behaves as
[the failure cases](#how-a-run-fails) describe.

## Why the whole crate is expanded

The command expands everything because `rustc` offers no way to expand selectively. Expansion is
[a fixed point over the whole crate](https://rustc-dev-guide.rust-lang.org/macro-expansion.html),
driven to completion before anything can look at the result, and `-Zunpretty=expanded` only prints
the finished AST: its `PpSourceMode`
([`rustc_session/src/config.rs`](../../../external/rust/compiler/rustc_session/src/config.rs)) has
no mode that filters by macro. No driver callback sits inside expansion, and
`after_crate_root_parsing` runs before submodules are parsed. The only route to selectivity is
*un*-expansion, which the tool does not do ([the limitation](#known-limitations)).

## The `expand` subcommand

**It runs `cargo rustc`, not `cargo check`,** because the driver must be told which crate to
expand, and [`cargo rustc`](https://doc.rust-lang.org/cargo/commands/cargo-rustc.html) is the one
subcommand that appends rustc arguments to a *single* target's invocation:

```text
cargo rustc <forwarded args> --profile check --target-dir <dir> -- --cgp-expand=<output path>
```

The marker flag after `--` reaches only the selected target, so its dependencies, including
workspace siblings that also go through the driver, compile normally and produce their metadata. An
environment variable would reach every workspace crate at once, and the driver would have to
reconstruct the user's choice from `--crate-name`. `--profile check` skips codegen, and is left out
when the caller chose a profile, by `--profile`, `--release`, or `-r`.

A `--` of the user's own stays the one separator: the flags the tool adds for cargo go in front of
it, and the marker flags follow the user's rustc flags after it. The arguments after it are rustc's,
so the front-end reads none of them. `--item` there is rustc's unknown option, and `--help` there
prints rustc's help. Everything else about the launch is the
[wrapped command](executable-structure.md) `check` runs, shared rather than copied.

**Target selection is cargo's.** `cargo rustc` requires exactly one target, so the front-end forwards
`--lib`, `--bin`, `-p`, `--features`, and the rest, and cargo's own error tells the user to disambiguate.

**`expand` answers `--help` itself,** unlike `check`, because `cargo rustc --help` never mentions
`--item`, and the run would then report a help request as a failed expansion.

**`--item <path>` is the one argument the front-end does not forward.** It travels to the driver
as a second marker flag, `--cgp-expand-item=<path>`. It is a flag rather than the bare positional
`cargo-expand` accepts, because a bare word cannot be told from the value of a cargo flag
(`--bin my_module`) without re-declaring cargo's whole grammar, which forwarding exists to avoid.
The front-end checks the path's shape before anything compiles, so a typo costs nothing, and the
driver parses it again for real; the driver's parser owns the matching, so the front-end's check
need only be no stricter. A path is plain identifiers joined by `::`, and anything else is
rejected as malformed rather than matched against nothing, so a typo such as `shapes:Rectangle`
reports itself instead of passing for an item that does not exist. [What a path
selects](#what-a-path-selects) is the matching.

**The driver writes the text to a file, and the front-end prints it.** The file sits in a directory
created exclusively for the one run under the system temp directory (mode 0700 on Unix) and removed
afterward. A fixed name in the shared temp directory would let another user place a symlink for the
driver's write to follow, and a fresh directory means no earlier run's output can be printed by
mistake. A run that a signal ends leaves its directory behind, for the system to clear. Using a file
rather than stdout keeps the content from interleaving with cargo's progress, and leaves the
front-end relaying output without parsing it.

## What a path selects

The selection in
[`select.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-expand/src/select.rs)
works on the names that the expansion writes, since nothing in the printed source is resolved.
Three kinds of item match, and the third is the CGP-shaped one:

- an item **declared** at the path, where a module selects its *contents*;
- an `impl` whose **self type** is the path, so `--item Rectangle` shows the struct with its
  `HasField` impls and its wiring;
- an `impl` whose **trait** is the path, so `--item AreaCalculator` shows a component's provider
  trait with the blanket impls and each provider's impl.

A CGP component's generated items are almost all impls, which have no names of their own, so a
filter on declarations alone would answer "what does this component generate?" with just the
trait. The impl rules also reach an impl inside an unnamed constant's block,
`const _: () = { … };`, the shape many third-party derives emit. Selecting one selects its whole
block, because the impl's paths resolve through the block's imports.

**How many segments the path has decides how far it reaches.** A leading `crate::`, `self::`, or
`::` is dropped first, since `crate::…` is how a reader spells a module:

- **One segment,** as `App`, matches in every module. It takes each item of that name, and each
  impl whose self type or trait ends in it, however the impl writes the path.
- **Several segments,** as `contexts::App`, take what is declared at that path from the crate
  root. Of the impls, they take those that stand in the module `contexts` itself and whose self
  type or trait ends in `App`, and those anywhere that write exactly `contexts::App`.

So a longer path [misses impls that the bare name finds](#known-issues), such as the wiring of a
context that another module writes for `crate::contexts::App`.

## How a run fails

Each layer reports what it knows, and the front-end only says that nothing came back, because it
sees only an absent expansion. Guessing at a cause would contradict cargo's correct explanation
when, say, a package with several targets needs `--lib`. The exit code keeps any failure in cargo's,
and a run with nothing to print is never 0. [`expansion_exit_code`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/expand/command.rs)
decides it, and running each case gave:

| Run | Expansion printed | Exit code |
| --- | --- | --- |
| A clean crate, or one with a type error or a wiring mistake | yes | 0 |
| A CGP macro rejecting its input, `compile_error!`, a wiring entry or import naming nothing, a missing module file, or a syntax error the parser recovers from | what expanded | cargo's 101 |
| A type defined twice, a `macro_rules!` call matching no rule, or an unclosed delimiter | no | cargo's 101 |
| Several targets and none selected | no | cargo's 101 |
| Syntax that the resugaring does not know, outside all braces | the whole crate, not resugared | 0 |
| An `--item` path that matches nothing | no | 1 |

The second row surprises readers: the compilation reaches `after_expansion` after those errors, and
the listing omits what the failed macro would have generated. The third row's `macro_rules!` case
differs because a call matching no rule counts in `nb_macro_errors`, on which rustc aborts after
expansion
([`rustc_interface/src/passes.rs`](../../../external/rust/compiler/rustc_interface/src/passes.rs)),
while the CGP macros' rejections, in the runs above, do not stop it. The driver's reshaping of
name-resolution errors runs only in a check, so those errors print as rustc wrote them.

The [UI suite](testing/harness.md#three-passes-per-fixture) expands every fixture, and requires the
command to fail exactly when it reported an error. For the second row,
`tests/ui/pass-through/compile_error_macro.rs` and `tests/ui/pass-through/recovered_syntax_error.rs`
pin what is still printed. For the third row,
`tests/ui/pass-through/macro_rules_no_matching_rule.rs` and
`tests/ui/pass-through/unclosed_delimiter.rs` pin that nothing is.

The driver prints the `--item` miss straight to stderr rather than as a diagnostic, for two reasons.
It is not about the code, so it should not fail the compilation in cargo's eyes. And the
[post-processing](post-processing.md) would rewrite it: the module-path strip would turn the quoted
`contexts::nope` into `nope`.

Syntax that the resugaring [does not know](#syntax-that-the-resugaring-does-not-know) fails
nothing. Where it stands outside all braces, `--item` has no effect either, because the filter
works on the parsed tree. Nothing reports that case, and no program is known that reaches it.

A reader that closes the pipe early, as `head` does, is not a failure, so the command then exits with
cargo's code; any other write error reports. A forwarded `--message-format=json` puts cargo's JSON on
stdout ahead of the expansion, since stdout is inherited.

Cargo re-runs the expanded unit on each invocation, and a `cargo cgp check` in the same target
directory afterward re-checks the crate normally.

## The driver's expand mode

The driver strips its two flags first, since neither is rustc's, and records them as its expand
request. The pair is the second half of [the contract between the
executables](executable-structure.md#the-environment-contract), alongside `CARGO_CGP_SYSROOT`, and
`cargo-cgp-handshake` holds the spelling of all three. The item flag is taken even without the mode
flag, so a stray one never reaches the compiler.

**The driver must not set `-Zunpretty=expanded`, and this is the most important fact in this
document.** When `sess.opts.pretty` is set, `compiler_entrypoint`
([`rustc_driver_impl/src/lib.rs`](../../../external/rust/compiler/rustc_driver_impl/src/lib.rs))
prints the crate and exits *before* any callback runs, so the driver would never get a turn to
resugar. Capturing the output through `Config.output_file` would also trip the `IgnoringOutDir`
warning alongside cargo's `--out-dir`.

So the driver hooks `after_expansion` and prints the crate itself. The compiler forces
`resolver_for_lowering` just before that callback, which drives expansion and name resolution, and
the expanded AST is reachable from that query, where rustc's own
[`pretty.rs`](../../../external/rust/compiler/rustc_driver_impl/src/pretty.rs) reads it. The driver
clones it and calls `pprust::print_crate` with `is_expanded` set, the call `-Zunpretty=expanded`
makes, so the text matches what `cargo-expand` consumes, including the `#![feature(prelude_import)]`
preamble. It then resugars, writes the file, and returns `Compilation::Stop`, because analyzing a
crate it is only reading would cost a full type-check for no output. A failed write is a compiler
warning, so a bad path does not look like a crate that would not expand.

The driver's `--verbose` is left off, since it shapes the diagnostics of the analysis, which never
runs. The CGP emitter stays installed, so an expansion-time error still passes through it.

## Printing the crate

The library crate `cargo-cgp-expand` turns the compiler's text into what the user reads. It links
no compiler internals, so it builds and its tests run on any toolchain. It parses the text with
`syn`, narrows it to the `--item`, folds CGP's types, prints the tree with
`prettyplease::unparse`, and tightens the printed spacing.
[Resugaring](resugaring.md#the-syntax-tree-approach) describes the folds, and why they work on the
tree. The rest of the work exists only because a whole crate is printed.

**The prelude strip runs first.** It drops `cgp::macro_prelude::`, the qualifier that CGP's macros
emit, so the folds match bare names. No option keeps it. Other module qualifiers stay, unlike in a
diagnostic, because in source they carry information a reader may want. A qualified path
(`<__Provider__ as DelegateComponent<C>>::Delegate`) records where its qualifier ends. Dropping
segments without moving that index makes the printer assert, which panics the driver, so the strip
corrects it for both node kinds that carry one.

**The spacing pass runs last.** The printer lays a macro body out token by token, so it prints
`Product![Multiply < Symbol!("foo") >]`, and breaks a brace-delimited body onto its own lines. The
pass edits the text inside the bodies of the macros that the crate emits, the ones `SUGAR_MACROS`
names. It removes the spaces around punctuation such as `<` and `::`, and joins a `Struct!` or
`Enum!` body onto the macro's line. It steps over literals and line comments, and does not know [a
block comment](#known-issues). A `Product![…]` the programmer wrote is tightened the same way. A
decoded path does not need the pass: its `@` and `.` are joined to their neighbors as tokens, so
the printer lays the path out as one word.

**Removing a space can change what the text says,** since spaces separate tokens: `a: ::core::X`
becomes `a:::core::X`, which rustc does not parse. A new rule in the pass has to ask whether the
two tokens stay two without the space.

Sugar the user wrote needs no attention, because the CGP macro that copied it never expanded it.

### Syntax that the resugaring does not know

**The innermost braces around unknown syntax keep the compiler's text, and everything else is
resugared.** The compiler can print syntax that has no stable form: `core::pin::pin!` expands to a
block with `super let`, and `offset_of!` to `const { k#offset_of(…) }`. `syn` parses neither. It
keeps a `safe fn` or a `safe static` of an `unsafe extern` block as bare tokens, on which
`prettyplease` panics. The standard macros and recent syntax that were tried beside these all parse.

`parse_known` in `cargo-cgp-expand` finds the place by the span of the error, or of the bare tokens,
and puts a macro call as a placeholder into the braces around it. Where no macro call can stand, as
in a `match`, the next error is at the placeholder, and the braces around those are taken instead.
The text goes back in after the printing, with the indentation that the compiler gave it. Nothing
reports such a block, so a raw `Chars` list beside `super let` or `k#offset_of` is as intended.

These properties of `syn` and its spans shape the code:

- **An error gives one place.** Each round therefore finds one block, and goes on from the item that
  failed. A parse of the whole crate in each round took minutes in a debug build for a hundred uses
  of `pin!`.
- **Tokens that an item leaves over in some delimiters are reported only at the end of the list,**
  after the item was returned without them. The round then starts again at those tokens.
- **A span has a place in the text only with `proc-macro2`'s feature `span-locations`,** which the
  workspace turns on.

## Comparison with cargo-expand

`cargo-expand` owns no expansion logic, and that explains most of its design
([`main.rs`](../../../external/cargo-expand/src/main.rs)). It runs `cargo rustc` with
`-o <tmpfile> -Zunpretty=expanded`, reads the file, discards the comments the compiler misplaced,
prints with `prettyplease` or `rustfmt`, and pipes the result through `bat`. `cargo cgp expand` has
one thing to add, the resugaring.

The two agree on the same `cargo rustc` for per-target rustc arguments, on a file rather than
stdout, on printing the expansion whenever one exists with cargo's code returned, and on `syn`
with `prettyplease` behind a fallback to the compiler's text. `cargo cgp expand` diverges
deliberately on these points:

- **The driver post-processes, without `-Zunpretty=expanded`.** `cargo-expand` has no driver, so
  it post-processes after cargo exits. `cargo-cgp`'s driver owns every transform while the
  front-end relays output, and the flag [exits before any callback](#the-drivers-expand-mode).
- **No `RUSTC_BOOTSTRAP` machinery.** `cargo-expand` needs `needs_rustc_bootstrap` and
  `do_rustc_wrapper` to enable a `-Z` flag on a stable toolchain. `cargo cgp expand` forces the
  pinned nightly.
- **No `rustfmt`.** `cargo-expand` rewrites `$crate` to `Ξcrate` so `rustfmt` can parse its input.
- **`--item` rather than a positional,** matched by the crate's own selection rather than
  `syn-select`, which adds the rule selecting the impls *of* a named trait.

## Known issues

- **`--item` with a module path leaves impls out.** Severity: medium. Confidence: confirmed.
  `--item contexts::App` prints `App` without its wiring when another module has
  `delegate_components! { crate::contexts::App { … } }`, and nothing says so. An impl through
  `super::`, and one in a submodule that imports the type, are missing too. `--item App` finds all
  of them. `matches_path` in `select.rs` would resolve `crate`, `self`, and `super` against the
  module. An imported name needs the `use` items as well.
- **`--item` with a module path takes a namesake.** Severity: low. Confidence: confirmed. Inside
  `mod contexts`, an `impl … for crate::elsewhere::App` is selected by `contexts::App`, since only
  the last segment that the impl writes is compared.
- **`--item` does not find some items.** Severity: low. Confidence: confirmed. `r#type` is refused
  as a path, and `type` does not match it. A function in an `extern` block is not found. An empty
  module reports that nothing matched, since the driver takes an empty result for a miss.
- **The spacing pass joins tokens.** Severity: low. Confidence: confirmed. A field of the type
  `::std::string::String` prints as `Struct! { name:::std::string::String }`, which rustc does not
  parse, and one of the type `<T as HasX>::X` as `Struct! { value:<T as HasX>::X }`. The rules are
  in `tighten`, in the crate's `layout.rs`.
- **A block of documentation disturbs the spacing.** Severity: low. Confidence: confirmed. The
  printer writes documentation that holds a line break as `/** … */`, which the scan reads as
  code. After an odd `"` in it, the macro bodies up to the next `"` keep the printer's spacing,
  and a `Product![…]` that the text mentions is edited.

## Known limitations

- **Every macro is expanded.** `println!` and `#[derive(Debug)]` appear expanded beside the CGP
  code. Printing only the CGP expansions would mean un-expanding the rest. Every `ExpnData`
  carries `macro_def_id`
  ([`rustc_span/src/hygiene.rs`](../../../external/rust/compiler/rustc_span/src/hygiene.rs)), so
  each node can be traced to its macro by defining crate. Three things make it hard: one
  invocation commonly expands to several sibling items, a derive strips its attribute and appends
  impls, and code a `cfg` eliminated cannot come back.
- **The printed expansion does not compile as it stands.** The `cgp::macro_prelude::` qualifier is
  always stripped, because the output is meant to be read. `cargo expand` prints the paths in
  full.
