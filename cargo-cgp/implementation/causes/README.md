# Root causes

A root cause is a terminal unmet bound, which ends a branch of the
[walk](../typed-resolution/walk.md). The documents here say which bound counts as which cause, when
a bound is dropped, and how a cause reads in the tree
[the emitter emits](../typed-resolution/output.md). Two rules hold for every cause:

- **A program's names are never trusted.**
  [CGP's traits are recognized](../typed-resolution/recognizers.md) by their shape, or by `DefId`
  when anchored to the crate that defines them. A lookalike is therefore never misread.
- **A `help` that names a specific adapter or component is confirmed against the program,** never
  guessed. An obligation that holds an unknown gets none.

## The domains

Each domain of causes has a document with its leaves, the `root cause:` leads that word them, and
their `help`s:

| Domain | Codes | Causes |
| --- | --- | --- |
| [Provider problems](providers.md) | `CGP-E115`, `CGP-E127`, `CGP-E128` | a wired type that does not provide the component, or a hand-written entry without `IsProviderFor` |
| [Missing wiring](wiring.md) | `CGP-E113`, `CGP-E114` | an entry that a context or a table lacks |
| [Unmet bounds](bounds.md) | `CGP-E116`, `CGP-E117`, `CGP-E129` | an ordinary bound, a bound that a type parameter lacks, or an associated type of another type |
| [Fields](fields.md) | `CGP-E110` to `CGP-E112`, `CGP-E131` | a field that is absent, underived, of another type, or not `Copy` |
| [Extensible data](data.md) | `CGP-E118` to `CGP-E126` | a builder's or an extractor's state, and a missing data derive |
| [Dispatched payloads](dispatch.md) | `CGP-E130` | a variant's payload that lacks the dispatched trait |
| [Source errors](errors.md) | `CGP-E132` | a source error without an error kind |

## The leaf shapes

`classify_leaf` turns a terminal obligation into the rustc-free `Leaf` the emitter words, or drops
it. Most shapes are the plain cause they look like: an unmet `HasField` is the field leaf, and an
ordinary bound on a foreign type is itself the cause.

Each variant of `Leaf` holds one struct of the same name, with the facts of its cause, and each
domain in the table above has a module of such structs. The domain also has an enum of its own
causes, such as `WiringLeaf`, whose variants have the same names, so it widens into `Leaf`. The
classifiers return a `Leaf` directly.

**Each struct is worded by a provider of its own.** `CanDescribeCause` gives a cause its sentence
and its code, and `DescribeMissingWiring` provides both for `MissingWiring`. The component carries
[`#[derive_dispatch]`](../../../cgp/reference/attributes/derive_dispatch.md), so a `Leaf` is worded
through the provider of the struct it holds. `SharedWordings` wires every provider, and both emitter
contexts delegate to it. Beside its struct and its variants, a new cause therefore needs a provider
and a line in that table. Without the line, the contexts' `check_components!` fails with an error
that names the struct.

**The facts that only a `help` reads are not part of what identifies a cause.** `Leaf::identity`
gives a leaf without them, and two leaves are the same cause when their identities are equal.
Elsewhere the facts compare like any other field, so a test of a leaf checks them too. `clear_fix`
names every kind of leaf, so a new one has to say which of its fields are such facts.

## Labels

**Labels are read off the obligation,** with no marker or name map. These points need care:

- **Plumbing is dropped:** routing for the context itself, table and namespace lookups, a data
  trait's list recursion, and residual scaffolding. A provider hop with a placeholder for its
  provider is dropped too, since that provider would print as `_`. The hop's children stay
  (`tests/ui/hidden/unsatisfied-dependency/error_backend_path_without_namespace.rs`).
- **The context is found by type position,** here and in every reader of a provider trait's
  arguments, the fix finders and the detectors included. A component's lifetime parameters sort
  ahead of it, so indexing by raw position lands on a region. That raises a compiler bug inside the
  emitter. The panic is contained, so rustc's error stays, but the reshaping is lost
  ([the lock hazards](../panic-hazards.md#re-entering-the-diagnostic-context-lock-was-already-held)).
- **A redirect hop names its own table,** not the walk's context, so a hop inside an aggregate
  provider names the aggregate.
- **"Context" is used only for a type with wiring of its own.** A builder or an extractor in a
  consumer or provider hop is named in words, as in any other hop
  (`tests/ui/data/extensible-data/builder_step_provider_reads_unbuilt_field.rs`).
- **Every hop spells its types in full,** deliberately, since a pipeline's program-sized `Code` is
  the type a reader is tracing
  (`tests/ui/checks/check-trait-failure/verbosity/deep_dispatch_chain.rs`).
- **A seed that is itself the cause heads its chain with its own step,** so the chain names the
  operation (`tests/ui/data/extensible-data/finalize_build_premature.rs`).
- **An intermediate consumer reads `consumer trait impl`** (`CGP-E101`), since the walk descends the
  real trait a provider `#[uses]`. A getter reads `trait impl` (`CGP-E104`).

Each hop is a [`DepNode`](../dependency-graph-rendering.md) with a code from `CGP-E101` to `CGP-E105`, and a
leaf takes one from `CGP-E110` onward. The walk emits one flat path per way a cause is reached, and
the [dependency graph](../dependency-graph-rendering.md) merges them. List types are resugared as
[Resugaring](../resugaring.md) describes.

## The fix `help`s

**A `help` appears only when its premise holds, because a fix that does not compile is worse than
none.** A resolved block ends with a `help` for each fix, after the note. The fixes of one kind on
one owner merge into one `help` with no cap: the fields one struct lacks, the derive it needs, the
components one context does not wire, the entries one table lacks, the data derives one type needs,
and the payloads of one enum that lack a dispatched trait. Every other fix is worded whole.
`fix_help_messages` builds them in the order the causes are listed, for the per-block plan and for
the emitter's coalesced block alike, so a merged block carries the same fixes.

These premises hold in every domain:

- **A method for a builder or extractor in the wrong place, and an adapter or another component for
  a non-provider,** are each confirmed by the solver against the same value and context. A `help`
  that needs an import names the `use`, because the data traits are outside the prelude and the
  compiler's own suggestion names a crate path that does not compile.
- **A near miss** comes before its cause's fix, also when that fix merges into a `help` an earlier
  cause opened (`tests/ui/checks/unregistered-namespace-path/near_miss_after_merged_wiring.rs`). Its
  candidates are only the struct's own fields, the enum's own variants, or the context's own wiring,
  so a slip another context wires is never named
  (`tests/ui/checks/unregistered-namespace-path/near_miss_in_another_context.rs`). A name is similar
  when it matches ignoring case, or when its edit distance is at most `(len / 3).clamp(1, 2)` for a
  target of length `len`. A key is similar when one symbol segment is, or when it has one prefix
  segment more or fewer. Two type segments that differ name two types, so they never count.

Some causes carry no `help`. The headline of a mismatched field or variant already states both
types, and an extractor's state names the variants to handle. An ordinary bound, apart from a
`UseDyn` field's, and a provider for other arguments have no single entry to name.

**A cause that shares a `help` names the group itself.** It gives the group's kind and owner, the
item it adds, and the function that words the whole group. `merge_helps` then joins equal groups and
lists no kinds of its own. A headline that states several causes together works the same way. A
cause's `help` and its headline can still group differently: a missing field always shares its
headline, but shares a `help` only when adding the field is confirmed to fix the cause.

Several `help`s read a fact from the hop above the leaf, such as those of
[a type that is not a provider](providers.md#helps), [a `UseDyn` field's value](bounds.md#helps),
[a dispatched variant's associated type](dispatch.md#helps), and
[a fieldless variant's missing `Nil` entry](wiring.md#helps). Several routes can reach one cause.
`reconcile_fix` then keeps a fact that a `help` rests on, a near miss or a builder's steps included,
only when every route gives the same one.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- [The resolver's fixture directories](../typed-resolution/overview.md#tests), which pin the leaves.
- [`tests/error_processing/clear_fix.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/clear_fix.rs):
  what a leaf's identity drops and keeps, for each kind that carries facts for a `help`.
- [`tests/error_processing/domain_leaves.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/domain_leaves.rs):
  the domains' enums, which together hold every variant of `Leaf`.
- [`tests/error_processing/diagnosis/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/tests/error_processing/diagnosis):
  the `help`s of each cause, the groups that causes share, and the facts that two routes to one
  cause must agree on.

## Source

- [`diagnosis/leaf/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/src/diagnosis/leaf):
  `Leaf`, the struct of each cause in a module for its domain, and the decisions over facts.
- [`diagnosis/describe/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/src/diagnosis/describe):
  the provider that words each cause, in a module for its domain.
- [`diagnosis/shared_wordings.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/diagnosis/shared_wordings.rs):
  the table that wires them.
- [`diagnosis/wording/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/src/diagnosis/wording):
  the `help`s of each cause, and the groups of helps and headlines with their wordings.
- [`resolve/classify/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/resolve/classify):
  the leaf classifiers, and in `fix/` the finders of what a `help` names; `leaf.rs` holds the
  compiler reads behind the `DelegateComponent` facts.
- [`resolve/label/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/resolve/label):
  each hop, and the list resugaring.
