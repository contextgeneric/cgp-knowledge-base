# Architecture

`cargo-cgp` is two executables, the library crates behind them, and a test harness, split so that
the logic that needs no compiler sits in crates that can be tested on any toolchain. This document
is the map: the groups of crates and their order, the flow of a diagnostic through the driver, and
the context that answers questions about the program. [The library crates](crates.md) lists every
crate, and each subsystem's own document has the detail.

## The crates

Of the crates that ship, the driver, the reader crates, and the emitter crates link the compiler's
internal libraries. These are the crates and what each one holds:

- **`cargo-cgp`:** the front-end's binary, the cargo subcommand a user runs, with the CGP context
  that chooses the front-end's error type and the provider of each of [its
  effects](executable-structure.md#the-front-ends-effects).
- **`cargo-cgp-front-end`:** the subcommands that the binary runs. It provisions the driver,
  launches cargo with the driver wired in, and forwards cargo's output. Of the crates here, it
  depends only on `cargo-cgp-handshake`, so `cargo install` builds both on stable Rust
  ([Executable structure](executable-structure.md), [Distribution](distribution/README.md)).
- **`cargo-cgp-driver`:** the `rustc` replacement cargo calls for each workspace crate. It runs the
  real compiler in-process through `rustc_driver`, so it needs the pinned nightly
  ([The driver](driver/program.md)).
- **`cargo-cgp-handshake`:** what the front-end and the driver agree on: the names that the tool
  made up for what one tells the other, and the record that the driver prints for `--version`. It
  also names the variable that the front-end shares with the UI harness, and it has no dependencies
  ([The environment contract](executable-structure.md#the-environment-contract)).
- **The reader crates, under `crates/rustc/`:** small crates of one subject each that link the
  compiler and answer what the tool asks it, such as which traits belong to a component
  ([The reader crates](crates.md#the-reader-crates)).
- **The emitter crates, under `crates/emitter/`:** the parts of the emitter that transforms each
  diagnostic, such as the buffer, the flush, and the contexts for the two output formats. They link
  the compiler as well ([The emitter crates](#the-emitter-crates)).
- **The domain crates, under `crates/domain/`:** one rustc-free crate for each domain of root
  causes, such as the causes in a field, or of classes of mistake, such as the wiring conflicts,
  with their wording ([The domain crates](crates.md#the-domain-crates)).
- **The model crates, under `crates/model/`:** small rustc-free crates that several causes or
  classes share, such as the chain of a cause, the dependency graph, and the plan of a class. Three
  of them join the domains into the message of a failure
  ([The model crates](crates.md#the-model-crates)).
- **The text crates, under `crates/text/`:** small rustc-free crates of one subject each, such as
  the text transforms, the tree's renderer, and the names of CGP's items
  ([The text crates](crates.md#the-text-crates)).
- **`cargo-cgp-expand`:** the rustc-free half of `cargo cgp expand`, which resugars the source the
  compiler printed ([The expand command](expand-command.md)). It follows the spelling rules of two
  text crates, so a name is spelled the same in an expansion and in a diagnostic. It reads the names
  of CGP's types from a third.
- **`cargo-cgp-ui-tests`:** the snapshot harness, which is not shipped
  ([The UI harness](testing/harness.md)).
- **`cargo-cgp-rustc-testing`, also under `crates/rustc/`:** what the tests of the code that links
  the compiler share, which is not shipped either. It links the compiler too
  ([Tests on the compiler](testing/README.md#tests-on-the-compiler)).
- **`cargo-cgp-stage-testing`, under `crates/model/`:** the diagnostic over which the tests of the
  stages run, which is not shipped and needs no compiler
  ([Tests of the stages](testing/README.md#tests-of-the-stages)).

The line between the crates that link the compiler and the rustc-free ones follows one rule:
compiler state is read into an owned, `String`-only model at the edge, and the wording, the plan,
and the tree built from that model live outside the compiler's linkage. The wording of an error
therefore gets unit tests that need no compiler, while the code that reads the compiler is tested on
[small programs that a test compiles](testing/README.md#tests-on-the-compiler) and by the
whole-program fixtures. A decision can cross the line the same way when its inputs reduce to plain
answers. It then lives in a rustc-free crate and asks for each answer as
[a fact](#the-compilers-context), as the shape of a `DelegateComponent` leaf does
([Provider problems](causes/providers.md#leaves)).

**The groups use each other in one order:** text, model, domain, reader, emitter, and then the
driver. A crate depends on its own group and on those before it, and these are the exceptions:

| Exception | Reason |
| --- | --- |
| `cargo-cgp-leaf`, `cargo-cgp-diagnosis-plan`, and `cargo-cgp-wording-wiring` are model crates, and use domains | they join the domains into the message of a failure |
| The readers `cargo-cgp-rustc-wiring-names` and `cargo-cgp-rustc-undeclared-requirements` use the emitter | each has a pass over the buffer after name resolution |

A domain crate stays apart from the other domains, with these exceptions:

| Domain crate | Uses | For |
| --- | --- | --- |
| `cargo-cgp-providers` | `cargo-cgp-wiring` | an unmet lookup, which can be a cause of either |
| `cargo-cgp-data` | `cargo-cgp-fields` | the update of a field that the struct lacks, which is a missing field |
| `cargo-cgp-dispatch` | `cargo-cgp-bounds` | the variant behind an associated type of the wrong type |
| `cargo-cgp-dispatch-overlaps` | `cargo-cgp-dispatch` | the question whether `#[cgp_auto_dispatch]` dispatches a trait |
| `cargo-cgp-wiring-names` | `cargo-cgp-trait-misuse` | the memory of the provider impls that lack their macro |

Both lists are about `[dependencies]`. A test may use more.

## The flow of a diagnostic

Every transformation runs inside the driver, in three steps, because only the driver can reach the
live `TyCtxt`. A front-end that saw only cargo's serialized output could not name the traits behind
a component marker or re-run a check obligation, so the front-end plays no part beyond launching
cargo and letting its output stream through. [The path of an
error](https://github.com/contextgeneric/cargo-cgp/blob/main/docs/error-path.md) follows one error
through the files that take these steps.

**Configure** adds `--verbose` to each workspace crate's check, which changes how the compiler
produces diagnostics rather than rewriting what it built. It stops rustc compressing the deep
`Symbol` and `Cons` types a CGP error carries ([un-eliding the
diagnostic](driver/flags.md#un-eliding-the-diagnostic), [rustc diagnostic
internals](rustc-diagnostic-internals.md)). The [trait
solver](driver/flags.md#choosing-the-trait-solver) is the pinned nightly's own. The driver sets no
thread count, so rustc runs its front end on its default threads, or on the count the invocation
sets ([running the front end on threads](driver/flags.md#running-the-front-end-on-threads)). Expand
mode leaves `--verbose` off, because it stops before analysis.

**Transform** runs in
[`cargo-cgp-emitter/src/transform.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/src/transform.rs),
over the emitter's context for the active output format, which receives each diagnostic before any
inner emitter sees it. A diagnostic that arrives during rustc's analysis, where the crate is
type-checked, is queued and transformed once the analysis ends, with no compiler lock held. One that
arrives before or after the analysis, such as name resolution's, is transformed as it arrives
([transforming at the end of the analysis](emitter/deferral.md)). It tries a type-level list of
stages, each a CGP provider that recognizes one class of mistake or its consequence. A stage claims
the diagnostic, to drop it or to reshape it, or leaves it to the next one ([Diagnostic
reshapes](reshapes/README.md)). A diagnostic no stage claims goes to the [typed
resolver](typed-resolution/README.md), which replaces a wiring failure with its root-cause tree.
When the resolver declines, a text rewrite names the traits behind any wiring notes it recognizes.
Either way the [post-processing chain](post-processing.md) then runs, so in a crate that loads CGP a
diagnostic the tool did not rewrite still shows the constructs the chain recognizes in [their
surface spelling](resugaring.md). A rewritten diagnostic that repeats one already reported is
dropped here, which is why one wiring mistake surfacing at many sites shows once, at its
`check_components!` entry when it has one ([one order](emitter/order.md)).

The name-resolution errors of a wiring entry are the exception to reshaping them as they arrive.
They arrive before the compiler can read the entries they sit in, so the emitter buffers them as
rustc wrote them, and the driver's `after_expansion` callback rewrites them in the buffer once
resolution is over.

**Render** happens at the end of the compilation, because deciding a block's final form needs every
diagnostic. The emitter buffers each result, and its `Drop` flushes the buffer: it puts the buffer
in one canonical order, by each diagnostic's primary span, so the output does not depend on the
order rustc produced it in ([one order](emitter/order.md)),
coalesces failures that share a root cause, renders each `root cause:` note against what earlier
blocks drew, and rebuilds the "detailed explanations" footer. The result goes to the inner emitter,
the one the compiler's `default_emitter` would build for the active error format, so JSON and human
output both come from the compiler's own renderers. A fixture's `.cgp.stderr` and its plain
`.rust.stderr` share a renderer for that reason, and their difference is purely the tool's work.

A panic in the transform or the flush falls back to the diagnostics rustc built, so a panic in the
tool does not lose an error
([containing the driver's own panics](emitter/containment.md)).

## The driver's modules

The driver's own crate holds the program alone. `run`, `args`, `callbacks`, `help`, `version`, and
`config` are its arguments, the compiler callbacks, and the strings that it shares with the
front-end or passes to the compiler. `expand` is expand mode. The callbacks call the emitter at each
point that [the driver's program](driver/program.md) describes: they install a context on the
compiler's session, wrap the query that type-checks the crate, run the passes after expansion, and
transform what the analysis queued.

## The emitter crates

The crates under
[`crates/emitter/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter) take each
diagnostic from the compiler, transform it, and write the result. A part that needs a context is
written over any, and only `cargo-cgp-emitter-context` names one
([the crates](crates.md#the-emitter-crates)).

**The emitter asks what it needs to know through CGP components of its own:** `CanReadCrateFacts`
about the crate, `CanPreferCheckEntry` about a check entry, and `CanResolveDiagnostic` about a
diagnostic's root causes. A test can therefore answer them without a compiler. The wiring in
`cargo-cgp-emitter-context` lists the stages in order and names the provider of each answer. The
crate also has the provider that builds [the context of a stage's facts](#the-compilers-context),
and `MessageCx`, the context for the [post-processing](post-processing.md) of one diagnostic.

**A crate's manifest holds its place in the order.** Cargo allows no cycle between crates, so the
resolver cannot come to depend on the contexts that wire it. The walk could depend on a stage only
through a new line in a manifest, which a reviewer sees.

## The rustc-free crates

The text, the model, and the domain crates hold the tool's logic apart from the compiler, so that it
can be tested without one. They link no compiler internals, so they build and their tests run on any
toolchain. A unit test words a hand-built failure, without cargo or a `cargo-cgp` process. The
crates that link the compiler call them, and they depend on none of those. Move logic out of a crate
that links the compiler when a plain-data boundary allows it:

- **A [text crate](crates.md#the-text-crates)** takes a subject of its own over text.
- **A [model crate](crates.md#the-model-crates)** takes what several causes or classes share, or
  what a failure's whole message needs.
- **A [domain crate](crates.md#the-domain-crates)** takes what concerns the causes or the classes of
  one domain.

**Each dependence on rustc's phrasing is one pure function.** The phrasings that the emitter
matches or reads a name out of are in the crate of a class's domain when only that domain's stages
or passes need them, apart from rustc's advice on the recursion limit, which is in
`cargo-cgp-wiring-overflow`. Those that the edits of a diagnostic or more than one stage read are
in the text crate `cargo-cgp-signals`, beside the readers of the component, the trait, or the unmet
bound that a message names. The footer lines that the emitter writes back are in
`cargo-cgp-explain-footer`, and the heading of the implementor list is in
`cargo-cgp-candidate-list`. The two text transforms that reword a sentence of rustc's,
`cargo-cgp-missing-field` and `cargo-cgp-rewrite`, each match it themselves, apart from the header
of an unmet bound, which the second takes from `cargo-cgp-signals`. When a nightly rewords a
message, the fix and its test are in that one place, and [the guide to a
bump](distribution/pinned-nightly-bump.md#finding-the-matches-of-rustcs-phrasings) says how to find
it.

## The compiler's context

`RustcCx`, in
[`cargo-cgp-rustc-context`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-context),
carries the compiler handle and a borrow of the [dependency cache](cached-dependency-resolution.md)
through the anchors and the walk as one value, and its lifetimes explain its shape. The emitter's
context is built at session setup, before any `TyCtxt` exists, so it cannot name `'tcx`. During
emission the compiler handle is reachable only through `rustc_middle::ty::tls::with_opt`, for a
lifetime bounded by that closure, so the borrow checker forbids storing it. The state therefore
splits in two:

- **`RustcCache`:** owned, free of compiler lifetimes, and kept on the emitter for the whole
  compilation. It is the `ResolveCache` of `cargo-cgp-walk` over the types that `RustcWalkTypes`
  names, a marker that stands for the context where no lifetime may.
- **`RustcCx`:** a `Copy` value holding the `TyCtxt` and a borrow of the cache, built per diagnostic
  inside the closure. The passes after expansion get the `TyCtxt` from the callback, and build one
  over a cache of their own.

Reusing the cache across closures is sound because one crate's compilation has one `GlobalCtxt`, so
every entry yields a handle to the same compiler state, and the cache's keys are compiler-free and
its values owned.

`RustcCx` is also the context on which the resolver
[merges causes](dependency-graph-rendering.md#one-cause-per-distinct-leaf). It wires the leaf type
and what the resolver asks about a cause: the reconciling of two routes, whether the cause is a type
without the required impl, and the omission of a builder step from its `help`.

**`RustcCx` answers the facts that a decision asks for.** A fact is one question about the program,
such as which name a type-level string spells. A decision asks for it through a component of
`cargo-cgp-facts`, and names an abstract type for each compiler value that it only passes on, so it
links no compiler and a test can answer it from plain values. `RustcCx` wires the abstract types to
the compiler's own, and each component to a provider that reads the compiler. Such a provider takes
the handle through the `HasTcx` of `cargo-cgp-rustc-handle`, which any context with a `tcx` field
has, so it does not name `RustcCx`. The anchors, the functions that start the walk, and the walk of
an overflow are written over their context in the same way.

A question that only one domain asks has its component in that domain's crate, and one that [the
walk](typed-resolution/walk.md#what-the-walk-asks-the-compiler) alone asks is in `cargo-cgp-walk`.
`cargo-cgp-facts` also has components that no decision asks, for readers that the code of several
domains calls. A reader that other code calls as well is a function over the compiler's types, which
its provider calls.

**One path wires a whole domain.** Where one crate of readers answers every question that a domain's
crate defines, these questions share a prefix in `DefaultNamespace`, which `RustcCx` joins. The
prefix has the domain's name, such as `@cargo_cgp.getters` for `cargo-cgp-getters`. The crate of the
readers exports them as one provider, such as `GetterReaders`, and the context has one entry for the
path. The abstract types of the compiler's values have the path `@cargo_cgp.facts.types`:

```rust
delegate_components! {
    <'a, 'tcx> RustcCx<'a, 'tcx> {
        namespace DefaultNamespace;

        @cargo_cgp.facts.types: RustcFactTypes<'tcx>,
        @cargo_cgp.getters: GetterReaders,
        // ... a path for each other domain, and the entries of the other questions
    }
}
```

A new question about getters needs its prefix, an entry in `GetterReaders`, and a line in the
`check_components!` of `RustcCx`. Without the entry, that check fails with an error that names the
component and `GetterReaders`. A context that joins the namespace cannot wire a component with a
prefix by its bare name, since the two entries conflict (`E0119`).

The other questions have an entry each. Among them are those of `cargo-cgp-facts`, apart from the
types, those of the walk, and those of the domains whose answers come from several crates, such as
`cargo-cgp-providers`. The domains with a single question, such as `cargo-cgp-partial`, have no path
either. `CanReadCheckMacro` of `cargo-cgp-check-tables` has none because a stage asks it of its own
context.

**The questions about causes and classes have the path `@cargo_cgp.wording`,** which `RustcCx` wires
to `SharedWordings`. That table names the provider for each cause, and takes in the providers that
[each class](reshapes/README.md) registers for itself. A missing entry for a cause gives an error
that names the question with the struct, such as `@CauseReconcilerComponent.Bound`, and the table.
The emitter's contexts join the namespace `CgpEmitterWiring` alone, which binds the questions that
they ask to `SharedWordings` instead.

**The contract of a fact says how it prints.** Two components describe a wiring key, since a type
prints by its shortest path in one and by its own name in the other. The own name leaves the path
out, and for a type of another crate it is the public name that a re-export can give. Two more print
a type alone, and two describe a namespace, in the same two ways. `CanPrintTy`, the one by the
shortest path, erases the lifetimes, so [a repeated check entry](reshapes/check-tables.md) and [a
composite's step](reshapes/builder-mistakes.md) ask a third, which keeps them. Only the printing by
its own name is safe on an error whose message names no type, because [the first print of a shortest
path](panic-hazards.md#other-ways-to-take-the-lock) takes the diagnostic context's lock.

**A stage gets this context from its own.** It asks for one through `HasFactCx`, over an abstract
handle, and the emitter's contexts answer with a `RustcCx` over the handle and the resolver's cache.
The stage and its decision therefore name neither the `TyCtxt` nor `RustcCx`. A test gives them a
diagnostic and a list of facts of its own. The stage of [two check tables that share a
name](reshapes/check-tables.md) builds none, since its error comes from name resolution. It asks the
emitter's context which macro wrote a definition, which the span alone answers.

A step that never reads the cache, such as the search for names that two types share, takes the
`TyCtxt` alone.

