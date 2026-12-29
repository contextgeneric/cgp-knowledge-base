# Architecture

`cargo-cgp` is two executables, the library crates behind them, and a test harness, split so that
the logic that needs no compiler sits in crates that can be tested on any toolchain. This document
is the map: the crates, the flow of a diagnostic through the driver, and what each group of crates
holds. Each subsystem's own document has the detail.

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
  ([The reader crates](#the-reader-crates)).
- **The emitter crates, under `crates/emitter/`:** the parts of the emitter that transforms each
  diagnostic, such as the buffer, the flush, and the contexts for the two output formats. They link
  the compiler as well ([The emitter crates](#the-emitter-crates)).
- **The domain crates, under `crates/domain/`:** one rustc-free crate for each domain of root
  causes, such as the causes in a field, or of classes of mistake, such as the wiring conflicts,
  with their wording ([The domain crates](#the-domain-crates)).
- **The model crates, under `crates/model/`:** small rustc-free crates that several causes or
  classes share, such as the chain of a cause, the dependency graph, and the plan of a class. Three
  of them join the domains into the message of a failure
  ([The model crates](#the-model-crates)).
- **The text crates, under `crates/text/`:** small rustc-free crates of one subject each, such as
  the text transforms, the tree's renderer, and the names of CGP's items
  ([The text crates](#the-text-crates)).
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

## The flow of a diagnostic

Every transformation runs inside the driver, in three steps, because only the driver can reach the
live `TyCtxt`. A front-end that saw only cargo's serialized output could not name the traits behind
a component marker or re-run a check obligation, so the front-end plays no part beyond launching
cargo and letting its output stream through.

**Configure** adds two flags to each workspace crate's check, each changing how the compiler
produces diagnostics rather than rewriting what it built. `-Znext-solver=globally` reaches the
missing leaf bound the default solver may stop short of
([choosing the trait solver](driver/flags.md#choosing-the-trait-solver)), and `--verbose` stops rustc
compressing the deep `Symbol` and `Cons` types a CGP error carries
([un-eliding the diagnostic](driver/flags.md#un-eliding-the-diagnostic),
[rustc diagnostic internals](rustc-diagnostic-internals.md)). A flag the invocation already sets wins.
The driver sets no thread count, so rustc runs its front end on its default threads, or on the
count the invocation sets
([running the front end on threads](driver/flags.md#running-the-front-end-on-threads)). Expand
mode adds neither flag, because it stops before analysis.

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
diagnostic from the compiler, transform it, and write the result. Each links the compiler and holds
one subject, in the form of the text crates. A part that needs a context is written over any, and
only the last crate of the table names one:

| Crate | Holds | Documented in |
| --- | --- | --- |
| [`cargo-cgp-buffer`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter/cargo-cgp-buffer) | The diagnostics held until the flush, and which of them restate another | [De-duplicating and coalescing](emitter/merging.md) |
| [`cargo-cgp-flush`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter/cargo-cgp-flush) | The rendering of the buffer: merged blocks, notes, rustc's repeated errors, and the closing lines | [De-duplicating and coalescing](emitter/merging.md#the-flush) |
| [`cargo-cgp-emitter`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter/cargo-cgp-emitter) | The queue of the analysis, the transform, the core's state, the containment of a panic, and the output | [The emitter](emitter/README.md) |
| [`cargo-cgp-rustc-name-map`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter/cargo-cgp-rustc-name-map) | The traits behind each component's key, listed for the text rewrite | [The text rewrite](reshapes/text-rewrite.md#component-markers) |
| [`cargo-cgp-rustc-resolver`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter/cargo-cgp-rustc-resolver) | The step after the stages: which diagnostics are traced, how a traced failure is written, and the text rewrite of any other | [Typed resolution](typed-resolution/overview.md) |
| [`cargo-cgp-emitter-context`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter/cargo-cgp-emitter-context) | `JsonCgpEmitter` and `HumanCgpEmitter`, with the memory and the wiring that they share, their installation on a session, and `run_after_expansion` | [The emitter](emitter/README.md) |

**The emitter asks what it needs to know through CGP components of its own:** `CanReadCrateFacts`
about the crate, `CanPreferCheckEntry` about a check entry, and `CanResolveDiagnostic` about a
diagnostic's root causes. A test can therefore answer them without a compiler. The wiring in
`cargo-cgp-emitter-context` lists the stages in order and names the provider of each answer. The
crate also has the provider that builds [the context of a stage's facts](#the-compilers-context),
and `MessageCx`, the context for the [post-processing](post-processing.md) of one diagnostic.

**A crate's manifest holds its place in the order.** Cargo allows no cycle between crates, so the
resolver cannot come to depend on the contexts that wire it. The walk could depend on a stage only
through a new line in a manifest, which a reviewer sees. Two crates of readers use the emitter:
those for [a wiring name that does not resolve](reshapes/wiring-names.md) and for
[an undeclared requirement](reshapes/undeclared-requirements.md), since each has a pass over the
buffer after name resolution.

## The rustc-free crates

The text, the model, and the domain crates hold the tool's logic apart from the compiler, so that it
can be tested without one. They link no compiler internals, so they build and their tests run on any
toolchain. A unit test words a hand-built failure, without cargo or a `cargo-cgp` process. The
crates that link the compiler call them, and they depend on none of those. Move logic out of a crate
that links the compiler when a plain-data boundary allows it:

- **A [text crate](#the-text-crates)** takes a subject of its own over text.
- **A [model crate](#the-model-crates)** takes what several causes or classes share, or what a
  failure's whole message needs.
- **A [domain crate](#the-domain-crates)** takes what concerns the causes or the classes of one
  domain.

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

## The text crates

The crates under
[`crates/text/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text)
hold one subject each, so a change of one rebuilds only the crates that use it, and each can be read
and tested alone. None links the compiler. Each keeps its modules private, and its `lib.rs` lists
the names it publishes:

| Crate | Holds | Documented in |
| --- | --- | --- |
| [`cargo-cgp-syntax`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-syntax) | Telling a string literal from code, the spelling of a name, where a generic type opens, and where its arguments divide | [Resugaring](resugaring.md) |
| [`cargo-cgp-shape`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-shape) | `Struct!` and `Enum!` spellings, shared by the text, typed, and syntax-tree resugaring so they cannot disagree | [Resugaring](resugaring.md#struct-and-enum) |
| [`cargo-cgp-macro-names`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-macro-names) | The reserved names CGP macros invent, a generated lifetime written as `'_`, a dispatch walk's name, and the macro of an invocation | [Dropped suggestions](emitter/dropped-suggestions.md#generated-identifiers) |
| [`cargo-cgp-byte-range`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-byte-range) | A range of source bytes, compared as rustc compares spans | [The anchors](typed-resolution/anchors.md) |
| [`cargo-cgp-caret`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-caret) | Whether a caret is about a call, and its place in an impl | [The anchors](typed-resolution/anchors.md) |
| [`cargo-cgp-phrase`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-phrase) | The phrases several messages share: a quoted list, a required type, and a name with its arguments | [The transformed diagnostic](typed-resolution/output.md) |
| [`cargo-cgp-similar`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-similar) | The near miss of a misspelled name or wiring key | [Root causes](causes/README.md) |
| [`cargo-cgp-coded-header`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-coded-header) | A coded headline taken apart into its code and its sentence, and the test of a class's code | [The transformed diagnostic](typed-resolution/output.md) |
| [`cargo-cgp-signals`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-signals) | The rustc phrasings that the edits of a diagnostic or more than one stage read, and the component, the trait, or the unmet bound that a message names | [The rustc-free crates](#the-rustc-free-crates) |
| [`cargo-cgp-explain-footer`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-explain-footer) | The `rustc --explain` footer lines, read, written, and rebuilt for the errors still shown | [Dropped suggestions](emitter/dropped-suggestions.md#the-explain-footer) |
| [`cargo-cgp-candidate-list`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-candidate-list) | The implementor list cut back to rustc's length | [The injected flags](driver/flags.md#un-eliding-the-diagnostic) |
| [`cargo-cgp-tree`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-tree) | The `cargo tree`-style renderer the graph expands into | [Dependency-graph rendering](dependency-graph-rendering.md) |
| [`cargo-cgp-dedup`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-dedup) | The `DedupLedger` | [De-duplicating and coalescing](emitter/merging.md) |
| [`cargo-cgp-order`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-order) | The canonical order the emitter decides and prints diagnostics in | [The canonical order](emitter/order.md) |
| [`cargo-cgp-item-names`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-item-names) | The names of CGP's crates, items, and macros | [Recognizers](typed-resolution/recognizers.md) |
| [`cargo-cgp-text-pass`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-text-pass) | The component of one pass over a message, the list that runs several, and `Origin` | [Post-processing](post-processing.md#the-transforms) |
| [`cargo-cgp-strip-paths`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-strip-paths) | The strip of a path's modules, and `AmbiguousNames` | [Path strips](path-strips.md) |
| [`cargo-cgp-resugar-text`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-resugar-text) | The text resugaring of `Symbol!`, `Path!`, and the lists | [Resugaring](resugaring.md#the-text-approach) |
| [`cargo-cgp-missing-field`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-missing-field) | The missing-field reword | [Post-processing](post-processing.md#the-missing-field-reword) |
| [`cargo-cgp-postprocess`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-postprocess) | The post-processing of a message over its context, and `HasMessageCx`, which builds that context | [Post-processing](post-processing.md) |
| [`cargo-cgp-rewrite`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-rewrite) | The wiring-message rename and `ComponentNameMap` | [The text rewrite](reshapes/text-rewrite.md#component-markers) |
| [`cargo-cgp-bound-text`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-bound-text) | Whether a bound or a type in the compiler's text is an instance of another one, by its parameters or by its lifetimes, and whether two texts are one bound apart from lifetimes | [Trait misuse](reshapes/trait-misuse.md#provider-impls-without-the-macro) |

## The model crates

The crates under [`crates/model/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model) are
of two kinds: those that several domains share, and those that join the domains. They follow the
form of the text crates, and none links the compiler.

**The shared crates** hold what several causes or classes of mistake have in common, so a cause or a
class can be read and tested without the others. None names a concrete cause or class, except for
the endless lookup, which is one subject of its own:

| Crate | Holds | Documented in |
| --- | --- | --- |
| [`cargo-cgp-claim`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-claim) | `Claim`, what a stage or a decision makes of an input that is its own, and `FirstTake`, which names a list of providers to try in order | [Diagnostic reshapes](reshapes/README.md#the-stages) |
| [`cargo-cgp-plan`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-plan) | `ClassPlan` and the component that asks for it, the component that asks for a class's `help`s, which of rustc's spans stay, the kind of a diagnostic, the label of a coalesced site, and the note on an internal error | [Diagnostic reshapes](reshapes/README.md) |
| [`cargo-cgp-wiring-key`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-wiring-key) | `WiringKey`, and whether a key can be pasted as an entry | [Wiring conflicts](reshapes/wiring-conflicts.md), [Wiring](causes/wiring.md) |
| [`cargo-cgp-borrow-shape`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-borrow-shape) | The borrowed form of a type | [Fields](causes/fields.md#helps), [Getters](reshapes/getters.md) |
| [`cargo-cgp-facts`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-facts) | What a decision can ask of the compiler: the abstract types of the compiler's values, and a component for each question | [The compiler's context](#the-compilers-context) |
| [`cargo-cgp-walk`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-walk) | The walk to a failure's causes with the cache of its results, and a component for each question that it alone asks of the compiler | [The walk](typed-resolution/walk.md), [Cached dependency resolution](cached-dependency-resolution.md) |
| [`cargo-cgp-stage`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-stage) | The component of a stage, the traits by which one reads a diagnostic, edits the buffer, and asks for its facts, the `Reshape` that it returns, and the impls that let `FirstTake` run a list of stages | [Diagnostic reshapes](reshapes/README.md#the-stages) |
| [`cargo-cgp-partial`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-partial) | A builder or an extractor: the state of each field or variant, the component that reads them from its type, and its name in words | [Extensible data](causes/data.md) |
| [`cargo-cgp-cause`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-cause) | `Causes` with the nodes of their chains, the components that a context answers about a cause, and what the `help`s and the headlines of several causes share | [Root causes](causes/README.md), [Dependency-graph rendering](dependency-graph-rendering.md) |
| [`cargo-cgp-leaf-case`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-leaf-case) | The component of one case of the leaf classifier, the impls that let `FirstTake` ask a list of cases, and the components of the causes that a requirement states by what its impl lacks | [Root causes](causes/README.md#the-order-of-the-cases) |
| [`cargo-cgp-graph`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-graph) | `DependencyGraph` and its rendering | [Dependency-graph rendering](dependency-graph-rendering.md) |
| [`cargo-cgp-wiring-overflow`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-wiring-overflow) | Why a wiring lookup never resolves, with its header and its `help` | [The text rewrite](reshapes/text-rewrite.md#wiring-overflows) |

**The crates that join the domains** hold a whole failure. Each one uses those before it in this
table, and only the last names the providers that word a cause:

| Crate | Holds | Documented in |
| --- | --- | --- |
| [`cargo-cgp-leaf`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-leaf) | The enum `Leaf` of every root cause, the answers for the whole enum to the questions that concern one kind of cause, the `Resolved` model of a failure with its class, and the coalescing of underived fields | [Root causes](causes/README.md#the-leaf-shapes), [Dependency-graph rendering](dependency-graph-rendering.md#one-cause-per-distinct-leaf) |
| [`cargo-cgp-diagnosis-plan`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-diagnosis-plan) | The message of a failure: its class sentence and code, its headline, its `help`s, its note, and the groups of failures that share a cause | [The transformed diagnostic](typed-resolution/output.md), [De-duplicating and coalescing](emitter/merging.md#groups-by-shared-cause) |
| [`cargo-cgp-wording-wiring`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-wording-wiring) | `SharedWordings`, the table that gives each cause, each class of mistake, and each class of failure its provider | [Root causes](causes/README.md#the-leaf-shapes), [Diagnostic reshapes](reshapes/README.md) |

A test of the other two that reads the wording of a real cause is in `cargo-cgp-wording-wiring` as
well, since no crate below the table can wire every domain.

## The domain crates

The crates under [`crates/domain/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain) hold
the root causes and the classes of mistake, one crate for each domain, so the wording of one domain
can change and be tested without the others. None depends on another domain of classes, and none
links the compiler. Three domains of causes depend on another: `cargo-cgp-providers` on
`cargo-cgp-wiring`, since an unmet lookup can be a cause of either, `cargo-cgp-data` on
`cargo-cgp-fields`, since the update of a field that the struct lacks is a missing field, and
`cargo-cgp-dispatch` on `cargo-cgp-bounds`. They follow the form of the text crates.

**A [domain of causes](causes/README.md#the-domains)** holds its causes as plain structs with an
enum over them, the providers that word and help with them, and their codes. It also has the
domain's decisions over facts, and its [cases](causes/README.md#the-order-of-the-cases) of the leaf
classifier. None names the enum `Leaf`, which holds the causes of every domain:

| Crate | Holds | Documented in |
| --- | --- | --- |
| [`cargo-cgp-wiring`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-wiring) | An entry that a context or a table lacks, and what its fix names | [Missing wiring](causes/wiring.md) |
| [`cargo-cgp-providers`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-providers) | A wired type that does not provide its component, what its fix names, and the cause of an unmet `DelegateComponent` | [Provider problems](causes/providers.md) |
| [`cargo-cgp-bounds`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-bounds) | An unmet bound, what the field of a `UseDyn` component must hold, and an associated type of the wrong type | [Unmet bounds](causes/bounds.md) |
| [`cargo-cgp-fields`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-fields) | A field that is absent, underived, of another type, or not `Copy` | [Fields](causes/fields.md) |
| [`cargo-cgp-data`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-data) | The state of a builder or an extractor, an enum's variants, and a missing data derive | [Extensible data](causes/data.md) |
| [`cargo-cgp-dispatch`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-dispatch) | A dispatched variant's payload without the trait, and what gives a variant's associated type | [Dispatched payloads](causes/dispatch.md) |
| [`cargo-cgp-errors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-errors) | A source error without an error kind | [Source errors](causes/errors.md) |

**A domain of classes** holds the mistakes that [a stage](reshapes/README.md#the-stages) or a pass
after name resolution recognizes before the resolver runs. Each class is a plain struct with a code,
a planner for its header and notes, and a provider of its `help`s. The crate also has the rustc
phrasings that only its stages or passes read, and the stages of its classes with their decisions,
which [ask the compiler through facts](#the-compilers-context). `cargo-cgp-rejected-derives` has no
class, since its stage only records what it finds:

| Crate | Holds | Documented in |
| --- | --- | --- |
| [`cargo-cgp-wiring-conflicts`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-wiring-conflicts) | Wiring entries that collide, and a registration that the orphan rule rejects | [Wiring conflicts](reshapes/wiring-conflicts.md) |
| [`cargo-cgp-check-tables`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-check-tables) | The mistakes in a check table | [Check tables](reshapes/check-tables.md) |
| [`cargo-cgp-entry-generics`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-entry-generics) | The generic parameters that an entry's key does not use | [Entry generics](reshapes/entry-generics.md) |
| [`cargo-cgp-wiring-names`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-wiring-names) | The wiring names that do not resolve, with the texts of their fixes | [Wiring names](reshapes/wiring-names.md) |
| [`cargo-cgp-trait-misuse`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-trait-misuse) | A consumer or a provider trait in the other's place, and a provider without its macro | [Trait misuse](reshapes/trait-misuse.md) |
| [`cargo-cgp-undeclared-traits`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-undeclared-traits) | A trait or an inner provider that a body uses without declaring it | [Undeclared traits](reshapes/undeclared-traits.md) |
| [`cargo-cgp-undeclared-requirements`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-undeclared-requirements) | A requirement or an abstract type that a definition does not declare, and the help on a misspelled import | [Undeclared requirements](reshapes/undeclared-requirements.md) |
| [`cargo-cgp-getters`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-getters) | A getter that returns a field by value whose type is not `Copy` | [Getters](reshapes/getters.md) |
| [`cargo-cgp-builder-mistakes`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-builder-mistakes) | A composite builder's step called out of order | [Builder mistakes](reshapes/builder-mistakes.md) |
| [`cargo-cgp-rejected-derives`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-rejected-derives) | The message by which a rejected data derive is recognized, the stage that records its place, and the decision on which enums it rejected | [Rejected derives](reshapes/rejected-derives.md) |
| [`cargo-cgp-module-types`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-module-types) | A type of a `#[cgp_module]` that a definition does not open, or that a body names without its context | [Module types](reshapes/module-types.md) |
| [`cargo-cgp-dispatch-overlaps`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-dispatch-overlaps) | An impl that overlaps a dispatched trait's blanket impl | [Dispatch overlaps](reshapes/dispatch-overlaps.md) |
| [`cargo-cgp-body-mistakes`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-body-mistakes) | The mistakes in a body that `#[handle_error]` or `#[handle_log]` rewrites | [Body mistakes](reshapes/body-mistakes.md) |

`SharedWordings` in `cargo-cgp-wording-wiring` wires each provider to its cause or its class. The
providers of a class register themselves for it in the domain's crate, and a context may still
choose others.

## The reader crates

The crates under
[`crates/rustc/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc) read the
compiler. Each links it, holds one subject, and imports nothing of the driver, so a reader can be
read and tested without the rest of the tool. They follow the form of the text crates. From
`cargo-cgp-rustc-labels` to `cargo-cgp-rustc-overflow`, the table lists the resolver's own parts:
the start of the walk, the anchors, and the walk behind an overflow. None of them, nor a crate that
they use, reaches the emitter, a stage, or the edits of a diagnostic. A test of a reader compiles a
small program, and asks a provider through a context of its own, which holds the handle and little
else ([Tests on the compiler](testing/README.md#tests-on-the-compiler)).

**A reader is a function over the compiler's types, with a provider beside it** when
[a decision asks for it as a fact](#the-compilers-context). The crates from `cargo-cgp-rustc-wiring`
to `cargo-cgp-rustc-errors` each read for the decisions of one domain of causes, and those from
`cargo-cgp-rustc-wiring-conflicts` to `cargo-cgp-rustc-body-mistakes` for one domain of classes.
Each takes its name from the domain. These are the crates:

| Crate | Holds | Documented in |
| --- | --- | --- |
| [`cargo-cgp-rustc-handle`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-handle) | The compiler handle that a provider takes from its context, the test of whether an item is CGP's, the facts that the handle answers alone, and the trait of a bound without its `for<'a>` | [Recognizers](typed-resolution/recognizers.md) |
| [`cargo-cgp-rustc-spine`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-spine) | The names, paths, and positions that CGP writes as types, read back | [Resugaring](resugaring.md) |
| [`cargo-cgp-rustc-components`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-components) | The two traits and the key of a component, each found from the others | [Recognizers](typed-resolution/recognizers.md#a-components-traits) |
| [`cargo-cgp-rustc-impls`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-impls) | The impls of a program, and what one implements and bounds | [The walk](typed-resolution/walk.md) |
| [`cargo-cgp-rustc-macro-impls`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-macro-impls) | Which macro of CGP wrote an impl | [Undeclared traits](reshapes/undeclared-traits.md) |
| [`cargo-cgp-rustc-builder-steps`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-builder-steps) | The steps that the builder macros write, and those that set a field | [Recognizers](typed-resolution/recognizers.md#builder-steps) |
| [`cargo-cgp-rustc-dispatch-walks`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-dispatch-walks) | The hidden trait that goes through an enum's variants | [Recognizers](typed-resolution/recognizers.md#dispatch-walks) |
| [`cargo-cgp-rustc-blanket-traits`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-blanket-traits) | The trait of a `#[cgp_fn]` or `#[blanket_trait]` | [Recognizers](typed-resolution/recognizers.md#blanket-traits) |
| [`cargo-cgp-rustc-namespaces`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-namespaces) | The trait that `cgp_namespace!` writes | [Recognizers](typed-resolution/recognizers.md#namespaces) |
| [`cargo-cgp-rustc-wired-types`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-wired-types) | Which type is a context, and which a provider | [Recognizers](typed-resolution/recognizers.md#contexts) |
| [`cargo-cgp-rustc-solver`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-solver) | Whether a requirement holds, what its impl requires, what an associated type is, and whether a type with parameters can be another one | [The walk](typed-resolution/walk.md) |
| [`cargo-cgp-rustc-misdirected-impls`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-misdirected-impls) | What a provider needs whose impl names the consumer trait | [The walk](typed-resolution/walk.md#a-provider-whose-header-names-the-consumer-trait) |
| [`cargo-cgp-rustc-render`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-render) | A type with CGP's lists as the macros that make them | [Resugaring](resugaring.md#the-typed-approach) |
| [`cargo-cgp-rustc-keys`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-keys) | A wiring key, a path, a redirect, and a type, written as the program or the compiler writes them | [Wiring conflicts](reshapes/wiring-conflicts.md) |
| [`cargo-cgp-rustc-data-traits`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-data-traits) | Which traits belong to extensible data, and which derive implements one | [Extensible data](causes/data.md) |
| [`cargo-cgp-rustc-bodies`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-bodies) | The expressions in the bodies of a program, and the calls at a place | [Undeclared traits](reshapes/undeclared-traits.md) |
| [`cargo-cgp-rustc-exprs`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-exprs) | The type of an expression without type checking, and what a call's arguments fix | [The expression typer](typed-resolution/expression-typer.md) |
| [`cargo-cgp-rustc-method-traits`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-method-traits) | The traits of CGP that a method call can mean | [The call-site anchor](typed-resolution/call-site.md#the-receiver-and-the-candidate-traits) |
| [`cargo-cgp-rustc-import-paths`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-import-paths) | The path by which a program can import an item, and the name that a module has for one | [Wiring names](reshapes/wiring-names.md) |
| [`cargo-cgp-rustc-ambiguous-names`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-ambiguous-names) | The names that a program imports with a `*`, and the items behind them | [Path strips](path-strips.md#what-the-driver-reads-for-a-strip) |
| [`cargo-cgp-rustc-partial`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-partial) | The state of a builder or an extractor, read from its type | [Extensible data](causes/data.md) |
| [`cargo-cgp-rustc-wiring-entries`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-wiring-entries) | The entries of a wiring table, and what each maps its key to | [Recognizers](typed-resolution/recognizers.md#the-entries-of-a-table) |
| [`cargo-cgp-rustc-check-impls`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-check-impls) | The impl that a check macro writes for an entry, found by the entry's place | [Check tables](reshapes/check-tables.md) |
| [`cargo-cgp-rustc-borrow-shape`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-borrow-shape) | How a type is borrowed in place of a copy | [Fields](causes/fields.md#helps), [Getters](reshapes/getters.md) |
| [`cargo-cgp-rustc-wiring`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-wiring) | What the decisions on a missing entry ask of the compiler | [Missing wiring](causes/wiring.md) |
| [`cargo-cgp-rustc-providers`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-providers) | What the decisions on a provider that does not serve its component ask of the compiler | [Provider problems](causes/providers.md) |
| [`cargo-cgp-rustc-bounds`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-bounds) | What the decisions on an ordinary bound ask of the compiler | [Unmet bounds](causes/bounds.md) |
| [`cargo-cgp-rustc-fields`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-fields) | What the decisions on a field ask of the compiler | [Fields](causes/fields.md) |
| [`cargo-cgp-rustc-data`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-data) | What the decisions on an operation of extensible data ask of the compiler | [Extensible data](causes/data.md) |
| [`cargo-cgp-rustc-dispatch`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-dispatch) | What the decisions on a dispatched variant ask of the compiler | [Dispatched payloads](causes/dispatch.md) |
| [`cargo-cgp-rustc-errors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-errors) | What the decisions on a source error ask of the compiler | [Source errors](causes/errors.md) |
| [`cargo-cgp-rustc-wiring-conflicts`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-wiring-conflicts) | What the decisions on colliding entries and on orphan registrations ask of the compiler | [Wiring conflicts](reshapes/wiring-conflicts.md) |
| [`cargo-cgp-rustc-check-tables`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-check-tables) | What the decisions on a check table ask of the compiler | [Check tables](reshapes/check-tables.md) |
| [`cargo-cgp-rustc-entry-generics`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-entry-generics) | What the decisions on an entry's generic parameters ask of the compiler | [Entry generics](reshapes/entry-generics.md) |
| [`cargo-cgp-rustc-wiring-names`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-wiring-names) | What the decisions on a wiring name that does not resolve ask of the compiler, and the pass that rewords such names | [Wiring names](reshapes/wiring-names.md) |
| [`cargo-cgp-rustc-trait-misuse`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-trait-misuse) | What the decisions on a misused trait ask of the compiler | [Trait misuse](reshapes/trait-misuse.md) |
| [`cargo-cgp-rustc-undeclared-traits`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-undeclared-traits) | What the decisions on an undeclared trait and an inner provider ask of the compiler | [Undeclared traits](reshapes/undeclared-traits.md) |
| [`cargo-cgp-rustc-undeclared-requirements`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-undeclared-requirements) | What the decisions on an undeclared requirement and an unimported type ask of the compiler, and the pass over misspelled imports | [Undeclared requirements](reshapes/undeclared-requirements.md) |
| [`cargo-cgp-rustc-getters`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-getters) | What the decision on a getter's owned return asks of the compiler | [Getters](reshapes/getters.md) |
| [`cargo-cgp-rustc-builder-mistakes`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-builder-mistakes) | What the decision on a composite's steps asks of the compiler | [Builder mistakes](reshapes/builder-mistakes.md) |
| [`cargo-cgp-rustc-rejected-derives`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-rejected-derives) | The enums that a program declares, with the places of their variants | [Rejected derives](reshapes/rejected-derives.md) |
| [`cargo-cgp-rustc-module-types`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-module-types) | What the decisions on a module's type ask of the compiler: the types that modules declare, and the alias that a place names | [Module types](reshapes/module-types.md) |
| [`cargo-cgp-rustc-dispatch-overlaps`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-dispatch-overlaps) | Whether `#[cgp_auto_dispatch]` wrote an impl, and which types are built in | [Dispatch overlaps](reshapes/dispatch-overlaps.md) |
| [`cargo-cgp-rustc-body-mistakes`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-body-mistakes) | What the decisions on a body that handles errors or logs ask of the compiler | [Body mistakes](reshapes/body-mistakes.md) |
| [`cargo-cgp-rustc-labels`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-labels) | A requirement as a step of the chain to a cause | [Root causes](causes/README.md#labels) |
| [`cargo-cgp-rustc-walk`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-walk) | The start of the walk at a requirement, the class of what it finds, and what the walk alone asks of the compiler | [The walk](typed-resolution/walk.md) |
| [`cargo-cgp-rustc-anchors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-anchors) | What an anchor reads and states, and how a list of anchors is tried | [The anchors](typed-resolution/anchors.md) |
| [`cargo-cgp-rustc-seeds`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-seeds) | The requirement of a component's trait, built from the parameters that a check groups | [The anchors](typed-resolution/anchors.md#the-check-anchors) |
| [`cargo-cgp-rustc-method-calls`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-method-calls) | The method calls that a caret is about, and whether one leaves out the context that a provider's function takes | [The call-site anchor](typed-resolution/call-site.md#checks-on-a-wrong-guess), [Dropped suggestions](emitter/dropped-suggestions.md#calls-without-the-context) |
| [`cargo-cgp-rustc-call-seeds`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-call-seeds) | The context that a call is made on, and the requirement that the call makes | [The call-site anchor](typed-resolution/call-site.md) |
| [`cargo-cgp-rustc-check-anchors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-check-anchors) | The anchors that read an entry of a check or of a wiring table | [The anchors](typed-resolution/anchors.md#the-check-anchors) |
| [`cargo-cgp-rustc-impl-anchors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-impl-anchors) | The anchors that read a hand-written impl | [The anchors](typed-resolution/anchors.md#the-impl-anchors) |
| [`cargo-cgp-rustc-use-site-anchors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-use-site-anchors) | The anchors that read the items at a diagnostic's places | [The anchors](typed-resolution/anchors.md#the-use-site-anchors) |
| [`cargo-cgp-rustc-call-anchors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-call-anchors) | The anchors that read a failing call | [The call-site anchor](typed-resolution/call-site.md) |
| [`cargo-cgp-rustc-overflow`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-overflow) | Why the lookup behind an overflow never resolves | [The text rewrite](reshapes/text-rewrite.md#wiring-overflows) |
| [`cargo-cgp-rustc-context`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-context) | `RustcCx`, with the provider of each fact, the cache, and the lists of the anchors and of the leaf cases | [The compiler's context](#the-compilers-context) |
| [`cargo-cgp-rustc-diag`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-diag) | Reading and editing rustc's own diagnostic, such as writing a stage's reshape into it | [Diagnostic reshapes](reshapes/README.md) |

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

A question that only one domain asks has its component in that domain's crate, and one that
[the walk](typed-resolution/walk.md#what-the-walk-asks-the-compiler) alone asks is in
`cargo-cgp-walk`. Beside the walk, these decisions ask through components: those on
[two entries that conflict](reshapes/wiring-conflicts.md#duplicate-keys) and on
[an orphan registration](reshapes/wiring-conflicts.md#orphan-registrations), those on
[a mistake in a check table](reshapes/check-tables.md), those on
[an entry's generic parameters](reshapes/entry-generics.md), those on
[a wiring name that does not resolve](reshapes/wiring-names.md), those on
[a misused trait](reshapes/trait-misuse.md), those on
[an undeclared trait or inner provider](reshapes/undeclared-traits.md), those on
[an undeclared requirement or type](reshapes/undeclared-requirements.md), the one on
[a getter's owned return](reshapes/getters.md), the one on
[a composite's step](reshapes/builder-mistakes.md), the one on
[the enums of a rejected derive](reshapes/rejected-derives.md), those on
[an unmet `DelegateComponent` and the fixes for its provider](causes/providers.md#leaves), those on
[a missing entry](causes/wiring.md#helps), those on
[an ordinary bound and an associated type](causes/bounds.md#leaves), those on
[a field](causes/fields.md#leaves), those on [extensible data](causes/data.md#leaves), those on
[a dispatched variant](causes/dispatch.md#leaves), the one on
[a source error](causes/errors.md#leaves), and those on
[the mistakes in a rewritten body](reshapes/body-mistakes.md). The orphan decision asks for the name
of a definition, the bytes of a span, and the description of a key from `cargo-cgp-facts`, and for
the program's registrations from its own crate. A reader that other code calls as well is a function
over the compiler's types, which its provider calls. `cargo-cgp-facts` also has components that no
decision asks, for readers that the code of several domains calls.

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

## Comparison with Clippy

Clippy is also a diagnostic tool built on this integration, but it adds diagnostics where
`cargo-cgp` rewrites the ones rustc built. Both work inside the compilation and let cargo carry the
output out unchanged, so neither processes output in its front-end. Clippy registers lint passes and
keeps the compiler's default emitter, while `cargo-cgp` wraps that emitter in one that edits each
diagnostic first. The
[driver's comparison](driver/program.md#comparison-with-clippy) gives the detail.

## Tests

The UI snapshot suite covers this document's own concern: every fixture's `.cgp.stderr` holds the
output the whole tool, front-end and driver printed. Each subsystem's document lists its own tests.

- [`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui): the fixtures,
  compiled through the tool and compared with their snapshots
  ([The UI harness](testing/harness.md)).

## Source

The crates are listed above, and these are the entry points into the flow:

- [`crates/cargo-cgp-front-end/src/launch/command.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/src/launch/command.rs):
  the wrapped cargo command.
- [`crates/cargo-cgp-driver/src/run.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/run.rs):
  the driver's entry point, with its flags.
- [`cargo-cgp-emitter/src/transform.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/src/transform.rs):
  the transform of one diagnostic and the buffering.
- [`cargo-cgp-emitter-context/src/wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter-context/src/wiring.rs):
  the stage list.
- [`cargo-cgp-emitter/src/deferred.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/src/deferred.rs):
  the queue of the analysis's diagnostics and the code that transforms it.
- [`cargo-cgp-flush`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter/cargo-cgp-flush):
  the flush.
- [`cargo-cgp-rustc-context/src/anchor_list.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-context/src/anchor_list.rs):
  the anchor list.
- [`cargo-cgp-rustc-context/src/ctx.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-context/src/ctx.rs):
  `RustcCx`.
