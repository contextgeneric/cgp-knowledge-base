# Root causes

This document covers what ends a branch of the [walk](../typed-resolution/walk.md): which terminal
bound counts as which cause, when it is dropped, and how a cause reads in the tree
[the emitter emits](../typed-resolution/output.md). Two rules run throughout. A program's names are
never trusted: CGP's traits are recognized by their shape, or by `DefId` when anchored to the crate
that defines them, so a lookalike is never misread. And a `help` naming a specific adapter or
component is confirmed against the program, never guessed, so an obligation holding an unknown gets
none.

## The domains

Each domain of causes has a document with its leaves, the `root cause:` leads that word them, and
their `help`s:

| Domain | Codes | Causes |
| --- | --- | --- |
| Provider problems, in [Leaves and labels](../typed-resolution/leaves.md) | `CGP-E115`, `CGP-E127`, `CGP-E128` | a wired type that does not provide the component |
| Missing wiring, in [Leaves and labels](../typed-resolution/leaves.md) | `CGP-E113`, `CGP-E114` | an entry that a context or a table lacks |
| Unmet bounds, in [Leaves and labels](../typed-resolution/leaves.md) | `CGP-E116`, `CGP-E117`, `CGP-E129` | an ordinary bound, or an associated type of another type |
| Fields, in [Leaves and labels](../typed-resolution/leaves.md) | `CGP-E110` to `CGP-E112`, `CGP-E131` | a field that is absent, underived, of another type, or not `Copy` |
| Extensible data, in [Leaves and labels](../typed-resolution/leaves.md) | `CGP-E118` to `CGP-E126` | a builder's or an extractor's state, and a missing data derive |
| Dispatched payloads, in [Leaves and labels](../typed-resolution/leaves.md) | `CGP-E130` | a variant's payload that lacks the dispatched trait |
| Source errors, in [Leaves and labels](../typed-resolution/leaves.md) | `CGP-E132` | a source error without an error kind |

## The leaf shapes

`classify_leaf` turns a terminal obligation into the rustc-free `Leaf` the emitter words, or drops
it. Most shapes are the plain cause they look like: an unmet `HasField` is the field leaf, and an
ordinary bound on a foreign type is itself the cause.

## Labels

**Labels are read off the obligation,** with no marker or name map. These points need care:

- **Plumbing is dropped:** routing for the context itself, table and namespace lookups, a data
  trait's list recursion, and residual scaffolding. A provider hop with a placeholder for its
  provider is dropped too, since that provider would print as `_`. The hop's children stay
  ([`error_backend_path_without_namespace`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/error_backend_path_without_namespace.rs)).
- **The context is found by type position,** here and in every reader of a provider trait's
  arguments, the fix finders and the detectors included. A component's lifetime parameters sort
  ahead of it, and indexing by raw position lands on a region, which raises a compiler bug inside
  the emitter: the panic is contained, so rustc's error stays, but the reshaping is lost
  ([the lock hazards](../rustc-diagnostic-internals.md#re-entering-the-diagnostic-context-lock-was-already-held)).
- **A redirect hop names its own table,** not the walk's context, so a hop inside an aggregate
  provider names the aggregate.
- **"Context" is used only for a type with wiring of its own.** A builder or an extractor in a
  consumer or provider hop is named in words, as in any other hop
  ([`builder_step_provider_reads_unbuilt_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_provider_reads_unbuilt_field.rs)).
- **Every hop spells its types in full,** deliberately, since a pipeline's program-sized `Code` is
  the type a reader is tracing
  ([`deep_dispatch_chain`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/verbosity/deep_dispatch_chain.rs)).
- **A seed that is itself the cause heads its chain with its own step,** so the chain names the
  operation
  ([`finalize_build_premature`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/finalize_build_premature.rs)).
- **An intermediate consumer reads `consumer trait impl`** (`CGP-E101`), since the walk descends the
  real trait a provider `#[uses]`, rather than the `trait impl` (`CGP-E104`) a getter gets.

Each hop is a [`DepNode`](../error-processing.md) with a code from `CGP-E101` to `CGP-E105`, and a
leaf takes one from `CGP-E110` onward. The walk emits one flat path per way a cause is reached, and
the [dependency graph](../dependency-graph-rendering.md) merges them. List types are resugared as
[Resugaring](../resugaring.md) describes.

## The fix `help`s

**A `help` appears only when its premise holds, because a fix that does not compile is worse than
none.** A resolved block ends with a `help` for each fix, after the note, and the fixes of one kind
on one owner merge into one `help` with no cap: the fields one struct lacks, the derive it needs,
the components one context does not wire, the entries one table lacks, and the data derives one type
needs. Every other fix is worded whole. `fix_help_messages` builds them in the order the causes are
listed, for the per-block plan and for the emitter's coalesced block alike, so a merged block
carries the same fixes.

These premises hold in every domain:

- **A method for a builder or extractor in the wrong place, and an adapter or another component for
  a non-provider,** are each confirmed by the solver against the same value and context. A `help`
  that needs an import names the `use`, because the data traits are outside the prelude and the
  compiler's own suggestion names a crate path that does not compile.
- **A near miss** comes before its cause's fix, also when that fix merges into a `help` an earlier
  cause opened
  ([`near_miss_after_merged_wiring`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/unregistered-namespace-path/near_miss_after_merged_wiring.rs)).
  Its candidates are only the struct's own fields, the enum's own variants, or the context's own
  wiring, so a slip another context wires is never named
  ([`near_miss_in_another_context`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/unregistered-namespace-path/near_miss_in_another_context.rs)).
  A name is similar when it matches ignoring case, or when its edit distance is at most
  `(len / 3).clamp(1, 2)` for a target of length `len`. A key is similar when
  one symbol segment is, or when it has one prefix segment more or fewer. Two type segments that
  differ name two types, so they never count.

A field-type mismatch, an ordinary bound, and most extensible-data state causes carry no `help`: the
headlines already state both types, a state cause names what to handle, and the others have no
single entry to name.

Four leaves, in [the domains'](#the-domains) documents, gain a `help` from the hop above them:

Each of these facts stays only when every route to the cause names the same one.

## Tests

- [The parent document's catalog](../typed-resolution/overview.md#tests): the fixture groups that pin
  the leaves.

## Source

- [`resolve/classify/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/resolve/classify):
  the leaf classifiers, and in `fix/` the finders of what a `help` names; `leaf.rs` holds the
  compiler reads behind the `DelegateComponent` facts.
- [`resolve/label/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/resolve/label):
  each hop, and the list resugaring.
