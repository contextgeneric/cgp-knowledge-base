# The library crates

This list says what each library crate of `cargo-cgp` holds, and which document explains it. Search
it for a crate or a subject. [Architecture](architecture.md#the-crates) has the crates of the two
programs, and the order in which the groups below may use each other.

Each crate has one subject and sits in the directory of its group. It keeps its modules private, and
its `lib.rs` lists the names it publishes.

## The text crates

The crates under [`crates/text/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text) each work on text, and need nothing of the compiler. A
change of one rebuilds only the crates that use it:

| Crate | Holds | Documented in |
| --- | --- | --- |
| `cargo-cgp-syntax` | Telling a string literal from code, the spelling of a name, where a generic type opens, and where its arguments divide | [Resugaring](resugaring.md) |
| `cargo-cgp-shape` | `Struct!` and `Enum!` spellings, shared by the text, typed, and syntax-tree resugaring so they cannot disagree | [Resugaring](resugaring.md#struct-and-enum) |
| `cargo-cgp-macro-names` | The reserved names CGP macros invent, a generated lifetime written as `'_`, a dispatch walk's name, and the macro of an invocation | [Dropped suggestions](emitter/dropped-suggestions.md#generated-identifiers) |
| `cargo-cgp-byte-range` | A range of source bytes, compared as rustc compares spans | [The anchors](typed-resolution/anchors.md) |
| `cargo-cgp-caret` | Whether a caret is about a call, and its place in an impl | [The anchors](typed-resolution/anchors.md) |
| `cargo-cgp-phrase` | The phrases several messages share: a quoted list, a required type, and a name with its arguments | [The transformed diagnostic](typed-resolution/output.md) |
| `cargo-cgp-similar` | The near miss of a misspelled name or wiring key | [Root causes](causes/README.md) |
| `cargo-cgp-coded-header` | A coded headline taken apart into its code and its sentence, and the test of a class's code | [The transformed diagnostic](typed-resolution/output.md) |
| `cargo-cgp-signals` | The rustc phrasings that the edits of a diagnostic or more than one stage read, and the component, the trait, or the unmet bound that a message names | [The rustc-free crates](architecture.md#the-rustc-free-crates) |
| `cargo-cgp-explain-footer` | The `rustc --explain` footer lines, read, written, and rebuilt for the errors still shown | [Dropped suggestions](emitter/dropped-suggestions.md#the-explain-footer) |
| `cargo-cgp-candidate-list` | The implementor list cut back to rustc's length | [The injected flags](driver/flags.md#un-eliding-the-diagnostic) |
| `cargo-cgp-tree` | The `cargo tree`-style renderer the graph expands into | [Dependency-graph rendering](dependency-graph-rendering.md) |
| `cargo-cgp-dedup` | The `DedupLedger` | [De-duplicating and coalescing](emitter/merging.md) |
| `cargo-cgp-order` | The canonical order the emitter decides and prints diagnostics in | [The canonical order](emitter/order.md) |
| `cargo-cgp-item-names` | The names of CGP's crates, items, and macros | [Recognizers](typed-resolution/recognizers.md) |
| `cargo-cgp-text-pass` | The component of one pass over a message, the list that runs several, and `Origin` | [Post-processing](post-processing.md#the-transforms) |
| `cargo-cgp-strip-paths` | The strip of a path's modules, and `AmbiguousNames` | [Path strips](path-strips.md) |
| `cargo-cgp-resugar-text` | The text resugaring of `Symbol!`, `Path!`, and the lists | [Resugaring](resugaring.md#the-text-approach) |
| `cargo-cgp-missing-field` | The missing-field reword | [Post-processing](post-processing.md#the-missing-field-reword) |
| `cargo-cgp-postprocess` | The post-processing of a message over its context, and `HasMessageCx`, which builds that context | [Post-processing](post-processing.md) |
| `cargo-cgp-rewrite` | The wiring-message rename and `ComponentNameMap` | [The text rewrite](reshapes/text-rewrite.md#component-markers) |
| `cargo-cgp-bound-text` | Whether a bound or a type in the compiler's text is an instance of another one, by its parameters or by its lifetimes, and whether two texts are one bound apart from lifetimes | [Trait misuse](reshapes/trait-misuse.md#provider-impls-without-the-macro) |

## The model crates

The crates under [`crates/model/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model) are of two kinds: those that several domains share, and
those that join the domains. None links the compiler.

**The shared crates** hold what several causes or classes of mistake have in common, so a cause or a
class can be read and tested without the others. None names a concrete cause or class, except for
the endless lookup, which is one subject of its own:

| Crate | Holds | Documented in |
| --- | --- | --- |
| `cargo-cgp-claim` | `Claim`, what a stage or a decision makes of an input that is its own, and `FirstTake`, which names a list of providers to try in order | [Diagnostic reshapes](reshapes/README.md#the-stages) |
| `cargo-cgp-plan` | `ClassPlan` and the component that asks for it, the component that asks for a class's `help`s, which of rustc's spans stay, the kind of a diagnostic, the label of a coalesced site, and the note on an internal error | [Diagnostic reshapes](reshapes/README.md) |
| `cargo-cgp-wiring-key` | `WiringKey`, and whether a key can be pasted as an entry | [Wiring conflicts](reshapes/wiring-conflicts.md), [Wiring](causes/wiring.md) |
| `cargo-cgp-borrow-shape` | The borrowed form of a type | [Fields](causes/fields.md#helps), [Getters](reshapes/getters.md) |
| `cargo-cgp-facts` | What a decision can ask of the compiler: the abstract types of the compiler's values, and a component for each question | [The compiler's context](architecture.md#the-compilers-context) |
| `cargo-cgp-walk` | The walk to a failure's causes with the cache of its results, and a component for each question that it alone asks of the compiler | [The walk](typed-resolution/walk.md), [Cached dependency resolution](cached-dependency-resolution.md) |
| `cargo-cgp-stage` | The component of a stage, the traits by which one reads a diagnostic, edits the buffer, and asks for its facts, the `Reshape` that it returns, and the impls that let `FirstTake` run a list of stages | [Diagnostic reshapes](reshapes/README.md#the-stages) |
| `cargo-cgp-partial` | A builder or an extractor: the state of each field or variant, the component that reads them from its type, and its name in words | [Extensible data](causes/data.md) |
| `cargo-cgp-cause` | `Causes` with the nodes of their chains, the components that a context answers about a cause, and what the `help`s and the headlines of several causes share | [Root causes](causes/README.md), [Dependency-graph rendering](dependency-graph-rendering.md) |
| `cargo-cgp-leaf-case` | The component of one case of the leaf classifier, the impls that let `FirstTake` ask a list of cases, and the components of the causes that a requirement states by what its impl lacks | [Root causes](causes/README.md#the-order-of-the-cases) |
| `cargo-cgp-graph` | `DependencyGraph` and its rendering | [Dependency-graph rendering](dependency-graph-rendering.md) |
| `cargo-cgp-wiring-overflow` | The reasons of an overflow, and what explains one, with the header and the `help` of a lookup that never resolves | [Lookups that never end](typed-resolution/endless-lookups.md) |

**The crates that join the domains** hold a whole failure. Each one uses those before it in this
table, and only the last names the providers that word a cause:

| Crate | Holds | Documented in |
| --- | --- | --- |
| `cargo-cgp-leaf` | The enum `Leaf` of every root cause, the answers for the whole enum to the questions that concern one kind of cause, the `Resolved` model of a failure with its class, the coalescing of underived fields, and the reads that another cause explains | [Root causes](causes/README.md#the-leaf-shapes), [Dependency-graph rendering](dependency-graph-rendering.md#one-cause-per-distinct-leaf) |
| `cargo-cgp-diagnosis-plan` | The message of a failure: its class sentence and code, its headline, its `help`s, its note, and the groups of failures that share a cause | [The transformed diagnostic](typed-resolution/output.md), [De-duplicating and coalescing](emitter/merging.md#groups-by-shared-cause) |
| `cargo-cgp-wording-wiring` | `SharedWordings`, the table that gives each cause, each class of mistake, and each class of failure its provider | [Root causes](causes/README.md#the-leaf-shapes), [Diagnostic reshapes](reshapes/README.md) |

A test of the other two that reads the wording of a real cause is in `cargo-cgp-wording-wiring` as
well, since no crate below the table can wire every domain.

`cargo-cgp-stage-testing` is in this directory too. It holds the diagnostic over which [the tests of
the stages](testing/README.md#tests-of-the-stages) run, and is not published.

## The domain crates

The crates under [`crates/domain/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain) hold the root causes and the classes of mistake, one
crate for each domain, so the wording of one domain can change and be tested without the others.
None links the compiler.

**A [domain of causes](causes/README.md#the-domains)** holds its causes as plain structs with an
enum over them, the providers that word and help with them, and their codes. It also has the
domain's decisions over facts, and its [cases](causes/README.md#the-order-of-the-cases) of the leaf
classifier. None names the enum `Leaf`, which holds the causes of every domain:

| Crate | Holds | Documented in |
| --- | --- | --- |
| `cargo-cgp-wiring` | An entry that a context or a table lacks, and what its fix names | [Missing wiring](causes/wiring.md) |
| `cargo-cgp-providers` | A wired type that does not provide its component, what its fix names, and the cause of an unmet `DelegateComponent` | [Provider problems](causes/providers.md) |
| `cargo-cgp-bounds` | An unmet bound, one that an abstract type asks for, what the field of a `UseDyn` component must hold, and an associated type of the wrong type | [Unmet bounds](causes/bounds.md) |
| `cargo-cgp-fields` | A field that is absent, underived, of another type, or not `Copy` | [Fields](causes/fields.md) |
| `cargo-cgp-data` | The state of a builder or an extractor, an enum's variants, and a missing data derive | [Extensible data](causes/data.md) |
| `cargo-cgp-dispatch` | A dispatched variant's payload without the trait, and what gives a variant's associated type | [Dispatched payloads](causes/dispatch.md) |
| `cargo-cgp-errors` | A source error without an error kind | [Source errors](causes/errors.md) |

**A domain of classes** holds the mistakes that [a stage](reshapes/README.md#the-stages) or a pass
after name resolution recognizes before the resolver runs. Each class is a plain struct with a code,
a planner for its header and notes, and a provider of its `help`s. The crate also has the rustc
phrasings that only its stages or passes read, and the stages of its classes with their decisions,
which [ask the compiler through facts](architecture.md#the-compilers-context).
`cargo-cgp-rejected-derives` has no class, since its stage only records what it finds:

| Crate | Holds | Documented in |
| --- | --- | --- |
| `cargo-cgp-wiring-conflicts` | Wiring entries that collide, and a registration that the orphan rule rejects | [Wiring conflicts](reshapes/wiring-conflicts.md) |
| `cargo-cgp-check-tables` | The mistakes in a check table | [Check tables](reshapes/check-tables.md) |
| `cargo-cgp-entry-generics` | The generic parameters that an entry's key does not use | [Entry generics](reshapes/entry-generics.md) |
| `cargo-cgp-wiring-names` | The wiring names that do not resolve, with the texts of their fixes, and a `type` statement on a wrong key | [Wiring names](reshapes/wiring-names.md) |
| `cargo-cgp-trait-misuse` | A consumer or a provider trait in the other's place, and a provider without its macro | [Trait misuse](reshapes/trait-misuse.md) |
| `cargo-cgp-undeclared-traits` | A trait or an inner provider that a body uses without declaring it | [Undeclared traits](reshapes/undeclared-traits.md) |
| `cargo-cgp-undeclared-requirements` | A requirement or an abstract type that a definition does not declare, and the help on a misspelled import | [Undeclared requirements](reshapes/undeclared-requirements.md) |
| `cargo-cgp-getters` | A getter that returns a field by value whose type is not `Copy` | [Getters](reshapes/getters.md) |
| `cargo-cgp-builder-mistakes` | A composite builder's step called out of order | [Builder mistakes](reshapes/builder-mistakes.md) |
| `cargo-cgp-rejected-derives` | The message by which a rejected data derive is recognized, the stage that records its place, and the decision on which enums it rejected | [Rejected derives](reshapes/rejected-derives.md) |
| `cargo-cgp-module-types` | A type of a `#[cgp_module]` that a definition does not open, or that a body names without its context | [Module types](reshapes/module-types.md) |
| `cargo-cgp-dispatch-overlaps` | An impl that overlaps a dispatched trait's blanket impl | [Dispatch overlaps](reshapes/dispatch-overlaps.md) |
| `cargo-cgp-body-mistakes` | The mistakes in a body that `#[handle_error]` or `#[handle_log]` rewrites | [Body mistakes](reshapes/body-mistakes.md) |

`SharedWordings` in `cargo-cgp-wording-wiring` wires each provider to its cause or its class. The
providers of a class register themselves for it in the domain's crate, and a context may still
choose others.

## The reader crates

The crates under [`crates/rustc/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc) link the compiler and read it. Each imports nothing of
the driver, so a reader can be read and tested without the rest of the tool. A test of a reader
compiles a small program, and asks a provider through a context of its own, which holds the handle
and little else. What these tests share is in `cargo-cgp-rustc-testing`, in the same directory,
which is not published ([Tests on the compiler](testing/README.md#tests-on-the-compiler)).

**A reader is a function over the compiler's types, with a provider beside it** when
[a decision asks for it as a fact](architecture.md#the-compilers-context). The crates from
`cargo-cgp-rustc-wiring` to `cargo-cgp-rustc-errors` each read for the decisions of one domain of
causes, and those from `cargo-cgp-rustc-wiring-conflicts` to `cargo-cgp-rustc-body-mistakes` for one
domain of classes. Each takes its name from the domain.

From `cargo-cgp-rustc-labels` to `cargo-cgp-rustc-overflow`, the table lists the resolver's own
parts: the start of the walk, the anchors, and the walk behind an overflow. None of them, nor a
crate that they use, reaches the emitter, a stage, or the edits of a diagnostic:

| Crate | Holds | Documented in |
| --- | --- | --- |
| `cargo-cgp-rustc-handle` | The compiler handle that a provider takes from its context, the test of whether an item is CGP's, the facts that the handle answers alone, and the trait of a bound without its `for<'a>` | [Recognizers](typed-resolution/recognizers.md) |
| `cargo-cgp-rustc-spine` | The names, paths, and positions that CGP writes as types, read back | [Resugaring](resugaring.md) |
| `cargo-cgp-rustc-components` | The two traits and the key of a component, each found from the others, and the short name of an abstract type's key | [Recognizers](typed-resolution/recognizers.md#a-components-traits) |
| `cargo-cgp-rustc-impls` | The impls of a program, and what one implements and bounds | [The walk](typed-resolution/walk.md) |
| `cargo-cgp-rustc-macro-impls` | Which macro of CGP wrote an impl | [Recognizing CGP's items](typed-resolution/recognizers.md#what-a-macro-wrote) |
| `cargo-cgp-rustc-builder-steps` | The steps that the builder macros write, and those that set a field | [Recognizers](typed-resolution/recognizers.md#builder-steps) |
| `cargo-cgp-rustc-dispatch-walks` | The hidden trait that goes through an enum's variants | [Recognizers](typed-resolution/recognizers.md#dispatch-walks) |
| `cargo-cgp-rustc-blanket-traits` | The trait of a `#[cgp_fn]` or `#[blanket_trait]` | [Recognizers](typed-resolution/recognizers.md#blanket-traits) |
| `cargo-cgp-rustc-namespaces` | The trait that `cgp_namespace!` writes | [Recognizers](typed-resolution/recognizers.md#namespaces) |
| `cargo-cgp-rustc-wired-types` | Which type is a context, and which a provider, and the types that have a table of their own | [Recognizers](typed-resolution/recognizers.md#contexts) |
| `cargo-cgp-rustc-solver` | Whether a requirement holds, what its impl requires, what an associated type is, which provider and which abstract type a look-up gives beside an unresolved entry, and whether a type with parameters can be another one | [The walk](typed-resolution/walk.md) |
| `cargo-cgp-rustc-misdirected-impls` | What a provider needs whose impl names the consumer trait | [The walk](typed-resolution/walk.md#a-provider-whose-header-names-the-consumer-trait) |
| `cargo-cgp-rustc-render` | A type with CGP's lists as the macros that make them | [Resugaring](resugaring.md#the-typed-approach) |
| `cargo-cgp-rustc-keys` | A wiring key, a path, a redirect, and a type, written as the program or the compiler writes them | [Wiring conflicts](reshapes/wiring-conflicts.md) |
| `cargo-cgp-rustc-data-traits` | Which traits belong to extensible data, and which derive implements one | [Extensible data](causes/data.md) |
| `cargo-cgp-rustc-bodies` | The expressions in the bodies of a program, and the calls at a place | [Undeclared traits](reshapes/undeclared-traits.md) |
| `cargo-cgp-rustc-exprs` | The type of an expression without type checking, and what a call's arguments fix | [The expression typer](typed-resolution/expression-typer.md) |
| `cargo-cgp-rustc-method-traits` | The traits of CGP that a method call can mean | [The call-site anchor](typed-resolution/call-site.md#the-receiver-and-the-candidate-traits) |
| `cargo-cgp-rustc-import-paths` | The path by which a program can import an item, the name that a module has for one, and the short names called by one name | [Wiring names](reshapes/wiring-names.md) |
| `cargo-cgp-rustc-ambiguous-names` | The names that a program imports with a `*`, and the items behind them | [Path strips](path-strips.md#what-the-driver-reads-for-a-strip) |
| `cargo-cgp-rustc-partial` | The state of a builder or an extractor, read from its type | [Extensible data](causes/data.md) |
| `cargo-cgp-rustc-wiring-entries` | The entries of a wiring table, what each maps its key to, and which one a `type` statement wrote | [Recognizers](typed-resolution/recognizers.md#the-entries-of-a-table) |
| `cargo-cgp-rustc-check-impls` | The impl that a check macro writes for an entry, found by the entry's place | [Check tables](reshapes/check-tables.md) |
| `cargo-cgp-rustc-borrow-shape` | How a type is borrowed in place of a copy | [Fields](causes/fields.md#helps), [Getters](reshapes/getters.md) |
| `cargo-cgp-rustc-wiring` | What the decisions on a missing entry ask of the compiler | [Missing wiring](causes/wiring.md) |
| `cargo-cgp-rustc-providers` | What the decisions on a provider that does not serve its component ask of the compiler | [Provider problems](causes/providers.md) |
| `cargo-cgp-rustc-bounds` | What the decisions on an ordinary bound ask of the compiler | [Unmet bounds](causes/bounds.md) |
| `cargo-cgp-rustc-fields` | What the decisions on a field ask of the compiler | [Fields](causes/fields.md) |
| `cargo-cgp-rustc-data` | What the decisions on an operation of extensible data ask of the compiler | [Extensible data](causes/data.md) |
| `cargo-cgp-rustc-dispatch` | What the decisions on a dispatched variant ask of the compiler | [Dispatched payloads](causes/dispatch.md) |
| `cargo-cgp-rustc-errors` | What the decisions on a source error ask of the compiler | [Source errors](causes/errors.md) |
| `cargo-cgp-rustc-wiring-conflicts` | What the decisions on colliding entries and on orphan registrations ask of the compiler | [Wiring conflicts](reshapes/wiring-conflicts.md) |
| `cargo-cgp-rustc-check-tables` | What the decisions on a check table ask of the compiler | [Check tables](reshapes/check-tables.md) |
| `cargo-cgp-rustc-entry-generics` | What the decisions on an entry's generic parameters ask of the compiler | [Entry generics](reshapes/entry-generics.md) |
| `cargo-cgp-rustc-wiring-names` | What the decisions on a wiring name that does not resolve ask of the compiler, and the pass that rewords such names | [Wiring names](reshapes/wiring-names.md) |
| `cargo-cgp-rustc-trait-misuse` | What the decisions on a misused trait ask of the compiler | [Trait misuse](reshapes/trait-misuse.md) |
| `cargo-cgp-rustc-undeclared-traits` | What the decisions on an undeclared trait and an inner provider ask of the compiler | [Undeclared traits](reshapes/undeclared-traits.md) |
| `cargo-cgp-rustc-undeclared-requirements` | What the decisions on an undeclared requirement and an unimported type ask of the compiler, and the pass over misspelled imports | [Undeclared requirements](reshapes/undeclared-requirements.md) |
| `cargo-cgp-rustc-getters` | What the decision on a getter's owned return asks of the compiler | [Getters](reshapes/getters.md) |
| `cargo-cgp-rustc-builder-mistakes` | What the decision on a composite's steps asks of the compiler | [Builder mistakes](reshapes/builder-mistakes.md) |
| `cargo-cgp-rustc-rejected-derives` | The enums that a program declares, with the places of their variants | [Rejected derives](reshapes/rejected-derives.md) |
| `cargo-cgp-rustc-module-types` | What the decisions on a module's type ask of the compiler: the types that modules declare, and the alias that a place names | [Module types](reshapes/module-types.md) |
| `cargo-cgp-rustc-dispatch-overlaps` | Whether `#[cgp_auto_dispatch]` wrote an impl, and which types are built in | [Dispatch overlaps](reshapes/dispatch-overlaps.md) |
| `cargo-cgp-rustc-body-mistakes` | What the decisions on a body that handles errors or logs ask of the compiler | [Body mistakes](reshapes/body-mistakes.md) |
| `cargo-cgp-rustc-labels` | A requirement as a step of the chain to a cause | [Labels](dependency-graph-rendering.md#labels) |
| `cargo-cgp-rustc-walk` | The start of the walk at a requirement, the class of what it finds, and what the walk alone asks of the compiler | [The walk](typed-resolution/walk.md) |
| `cargo-cgp-rustc-anchors` | What an anchor reads and states, and how a list of anchors is tried | [The anchors](typed-resolution/anchors.md) |
| `cargo-cgp-rustc-seeds` | The requirement of a component's trait, built from the parameters that a check groups | [The anchors](typed-resolution/anchors.md#the-check-anchors) |
| `cargo-cgp-rustc-method-calls` | The method calls that a caret is about, and whether one leaves out the context that a provider's function takes | [The call-site anchor](typed-resolution/call-site.md#checks-on-a-wrong-guess), [Dropped suggestions](emitter/dropped-suggestions.md#calls-without-the-context) |
| `cargo-cgp-rustc-call-seeds` | The context that a call is made on, the contexts of a value that fails a bound, and the requirement that a call makes | [The call-site anchor](typed-resolution/call-site.md), [The failing value](typed-resolution/anchors.md#the-failing-value) |
| `cargo-cgp-rustc-check-anchors` | The anchors that read an entry of a check or of a wiring table | [The anchors](typed-resolution/anchors.md#the-check-anchors) |
| `cargo-cgp-rustc-impl-anchors` | The anchors that read a hand-written impl | [The anchors](typed-resolution/anchors.md#the-impl-anchors) |
| `cargo-cgp-rustc-use-site-anchors` | The anchors that read the items at a diagnostic's places | [The anchors](typed-resolution/anchors.md#the-use-site-anchors) |
| `cargo-cgp-rustc-call-anchors` | The anchors that read a failing call | [The call-site anchor](typed-resolution/call-site.md) |
| `cargo-cgp-rustc-overflow` | Why the compiler reports an overflow, and the requirement that its message names | [Lookups that never end](typed-resolution/endless-lookups.md) |
| `cargo-cgp-rustc-context` | `RustcCx`, with the provider of each fact, the cache, and the lists of the anchors and of the leaf cases | [The compiler's context](architecture.md#the-compilers-context) |
| `cargo-cgp-rustc-diag` | Reading and editing rustc's own diagnostic, such as writing a stage's reshape into it | [Diagnostic reshapes](reshapes/README.md) |

## The emitter crates

The crates under [`crates/emitter/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter) take each diagnostic from the compiler, transform
it, and write the result. Each links the compiler. A part that needs a context is written over any,
and only the last crate of the table names one:

| Crate | Holds | Documented in |
| --- | --- | --- |
| `cargo-cgp-buffer` | The diagnostics held until the flush, and which of them restate another | [De-duplicating and coalescing](emitter/merging.md) |
| `cargo-cgp-flush` | The rendering of the buffer: merged blocks, notes, rustc's repeated errors, and the closing lines | [De-duplicating and coalescing](emitter/merging.md#the-flush) |
| `cargo-cgp-emitter` | The queue of the analysis, the transform, the core's state, the containment of a panic, and the output | [The emitter](emitter/README.md) |
| `cargo-cgp-rustc-name-map` | The traits behind each component's key, listed for the text rewrite | [The text rewrite](reshapes/text-rewrite.md#component-markers) |
| `cargo-cgp-rustc-resolver` | The step after the stages: which diagnostics are traced, how a traced failure is written, which overflows are dropped, and the text rewrite of any other | [Typed resolution](typed-resolution/overview.md) |
| `cargo-cgp-emitter-context` | `JsonCgpEmitter` and `HumanCgpEmitter`, with the memory and the wiring that they share, their installation on a session, and `run_after_expansion` | [The emitter](emitter/README.md) |
