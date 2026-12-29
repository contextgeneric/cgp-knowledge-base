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
| [Extensible data](data.md) | `CGP-E118` to `CGP-E126`, `CGP-E133` | a builder's or an extractor's state, and a missing data derive |
| [Dispatched payloads](dispatch.md) | `CGP-E130` | a variant's payload that lacks the dispatched trait |
| [Source errors](errors.md) | `CGP-E132` | a source error without an error kind |

## The leaf shapes

The leaf classifier turns a terminal obligation into the rustc-free `Leaf` the emitter words, or
drops it. Most shapes are the plain cause they look like: an unmet `HasField` is the field leaf, and
an ordinary bound on a foreign type is itself the cause. [The order of the
cases](#the-order-of-the-cases) says how it chooses among them.

Each variant of `Leaf` holds one struct of the same name, with the facts of its cause, and each
domain in the table above has a [crate](../architecture.md#the-domain-crates) of such structs. The
crate also has an enum of its own causes, such as `WiringLeaf`, whose variants have the same names,
so it widens into `Leaf`. No domain's crate names `Leaf`. A decision that ends in the causes of two
domains, as [the one on an unmet lookup](providers.md#leaves) does, gives the abstract leaf of its
context.

**Each question about a cause is a component, with a provider for the cause's struct.** Each
component carries [`#[derive_dispatch]`](../../../cgp/reference/attributes/derive_dispatch.md), so a
`Leaf` is answered for by the provider of the struct it holds. The exceptions are the three
questions that concern one kind of cause alone. These are the questions:

| Component | What it asks |
| --- | --- |
| `CanDescribeCause` | the cause's sentence and its code |
| `CanHelpCause` | its `help`s |
| `CanGroupCause` | how a headline states it together with others |
| `CanClearFix` | clearing the facts that only a `help` reads |
| `CanReconcileCause` | folding those facts from two routes to the cause |
| `CanOmitStep` | leaving a builder step out of an unset field's `help` |
| `CanNameFieldlessVariant` | naming the fieldless variant whose `Nil` entry is missing |
| `CanRecognizeUnimplementedProvider` | whether the cause is that a given type is no provider |
| `CanRecognizeDataState` | whether the cause is a state of extensible data |

`SharedWordings` wires the providers. The resolver's context reaches it by [the
path](../architecture.md#the-compilers-context) `@cargo_cgp.wording`, and the emitter's contexts,
which join a namespace of their own, delegate to it the components they ask. Where a question does
not concern a cause, the table names a shared provider, such as `LeaveUnchanged`, `AnswerNo`,
`NoHelp`, or `NeverGrouped`. Beside its struct and its variants, a new cause therefore needs a line
in that table for each component but the three that the next paragraph names. Without one, the
`check_components!` of a context that asks the question fails with an error that names the struct.

**Three questions concern one kind of cause alone:** `CanOmitStep`, `CanNameFieldlessVariant`, and
`CanRecognizeUnimplementedProvider`. A provider for the whole `Leaf`, in `one_cause.rs` of
`cargo-cgp-leaf`, asks the context about that kind and answers for every other one itself. A new
cause therefore takes the answer "no", or stays unchanged, without a line in the table. Its author
has to extend that provider when the question concerns the new cause too.

**A new `help` changes the `help`s alone.** A headline and a note ask `CanDescribeCause` and
`CanGroupCause`, and never `CanHelpCause`. A test plans each kind of cause without any `help` and
expects the headline and the note unchanged.

**The facts that only a `help` reads are not part of what identifies a cause.** `cause_identity`
gives a leaf without them, and two leaves are the same cause when their identities are equal.
Elsewhere the facts compare like any other field, so a test of a leaf checks them too. Each kind of
cause keeps its facts in one field. The table names that field for `ResetField`, which clears it.
The compiler accepts `LeaveUnchanged` for a kind that has such a field. The author of a new kind has
to say whether it has one: the tests over every kind fail until it joins the leaves with facts, in
`clear_fix.rs`, or those without, in `leaf_operations.rs`.

## The order of the cases

**Each kind of cause that the classifier can name is a case, and the first case that claims an
obligation decides it.** A case is a provider of the component `CanClassifyLeafCase`, in the crate
of its domain. `None` leaves the obligation to the next case, `Claim::Take` holds the cause, and
`Claim::Drop` says that the obligation is no cause, which ends the search as well. The wiring of
`RustcCx` lists the cases for `FirstTake`, so the list is the order. An obligation can fail for its
trait, or for an associated type alone, which the cases call a mismatch:

| Case | Takes |
| --- | --- |
| `ClassifyUnknownField` | an update of a field that the struct lacks |
| `ClassifyDataBound` | the state of a builder or an extractor, a variant, or a missing derive |
| `ClassifyCopiedField` | a mismatch on the getter that reads a field by value |
| `ClassifyAssocType` | any other mismatch, except on `HasField` |
| `ClassifyUnmetLookup` | a lookup in a wiring table |
| `ClassifyNamespaceLookup` | a lookup in a namespace that the lookup of a table led to |
| `ClassifyUnsetField` | a read of a field that a builder does not hold |
| `ClassifyField` | a requirement on a field that its tag names, with a mismatch too |
| `ClassifyRemainingMismatch` | a mismatch on `HasField` whose tag names no field |
| `ClassifyPayload` | a dispatched payload without the trait |
| `ClassifySource` | a source error without an error kind |
| `ClassifyOrdinaryBound` | anything else |

Some obligations fit two cases, so these places in the order are fixed:

- **A mismatch that a domain words comes before `ClassifyAssocType`:** the state of a field that is
  updated, the payload of a variant, and the type of a field that is read by value.
- **A mismatch comes before the reasons why a trait is not met.** The trait is met there. The cases
  of a lookup, a payload, and a source error rely on this place, and do not look at the mismatch.
  They would say that an entry is missing, that a payload lacks the trait, or that a source has no
  kind (`tests/ui/checks/check-trait-failure/types/namespace_delegate_type_mismatch.rs`,
  `tests/ui/hidden/unsatisfied-dependency/auto_dispatch_nested_enum_associated_type_mismatch.rs`,
  `tests/ui/checks/check-trait-failure/errors/error_kind_mismatch_in_raiser.rs`).
- **A lookup in a table comes before one in a namespace.** CGP's `DelegateComponent` has the form of
  a namespace. A [dead-end](providers.md#leaves) is therefore dropped, and not passed on.
- **A field that is not set comes before one that is missing.** The struct declares it.
- **A mismatch on a field comes to `ClassifyField` before `ClassifyRemainingMismatch`,** which words
  what the first declines. Its cause has the trait with its arguments, since the tag alone tells two
  such fields apart.

`ClassifyUnmetLookup` is the only case that drops an obligation.

A new kind of cause needs a case, or a place in the decision of one. For each obligation that
another case takes too, it also needs a test in `leaf_order.rs`.

**Two causes have no case, since they show in what an impl lacks, and not in what the obligation
asks for.** The walk asks for each at its own point, through a component beside the one of a case:
`CanFindOwnCause` for [a copied field that is not `Copy`](fields.md#leaves), once it knows which
clauses of an impl fail and which impl asks for it, and `CanExplainFailedCheck` for
[an entry without `IsProviderFor`](providers.md#wiring-without-isproviderfor), where only
scaffolding fails.

## Labels

**Labels are read off the obligation,** with no marker or name map. These points need care:

- **Plumbing is dropped:** routing for the context itself, table and namespace lookups, a data
  trait's list recursion, and residual scaffolding. A provider hop with a placeholder for its
  provider is dropped too, since that provider would print as `_`. The hop's children stay
  (`tests/ui/hidden/unsatisfied-dependency/error_backend_path_without_namespace.rs`).
- **The context is found by type position,** here and in every reader of a provider trait's
  arguments, the fix finders and the readers of the classes of mistakes included. A component's
  lifetime parameters sort ahead of it, so indexing by raw position lands on a region. That raises a
  compiler bug inside the emitter. The panic is contained, so rustc's error stays, but the reshaping
  is lost ([the lock
  hazards](../panic-hazards.md#re-entering-the-diagnostic-context-lock-was-already-held)).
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
`merge_helps` merges them in the order the causes are listed, for the per-block plan and for the
emitter's coalesced block alike, so a merged block carries the same fixes.

These premises hold in every domain:

- **A method for a builder or extractor in the wrong place, and an adapter or another component for
  a non-provider,** are each confirmed by the solver against the same value and context. A `help`
  that needs an import names the `use`, because the data traits are outside the prelude and the
  compiler's own suggestion names a crate path that does not compile.
- **A near miss** comes before its cause's fix, also when that fix merges into a `help` an earlier
  cause opened (`tests/ui/checks/unregistered-namespace-path/near_miss_after_merged_wiring.rs`). Its
  candidates are only the struct's own fields, the enum's own variants, or the context's own wiring,
  so a slip that a context of another type wires is never named
  (`tests/ui/checks/unregistered-namespace-path/near_miss_in_another_context.rs`). A name is similar
  when it matches ignoring case, or when its edit distance is at most `(len / 3).clamp(1, 2)` for a
  target of length `len`. A key is similar when one of its segments differs in its case alone
  (`tests/ui/checks/check-trait-failure/missing-wiring/near_miss_component_key.rs`), when one symbol
  segment is similar as a name is, or when it has one prefix segment more or fewer. Two type
  segments that differ otherwise name two types, so they never count.
- **The wiring of a context is that of its own instance.** A fix for `Store<u8>` reads the entries
  of `<T> Store<T>`, and none of `Store<u16>`, as
  [the reader of the entries](../typed-resolution/recognizers.md#the-entries-of-a-table) lists them.
  This holds for a near miss, a missing `open` or namespace join, the segment that a key lacks, the
  route of an error raiser, and the delegate of a hand-written impl
  (`tests/ui/checks/unregistered-namespace-path/near_miss_in_another_instance.rs`,
  `tests/ui/checks/check-trait-failure/dispatch/entries_without_open_in_another_context.rs`,
  `tests/ui/checks/check-trait-failure/dispatch/short_key_beside_concrete_key_elsewhere.rs`,
  `tests/ui/checks/check-trait-failure/errors/raise_provider_in_several_contexts.rs`,
  `tests/ui/hidden/unsatisfied-dependency/hand_delegates_in_several_contexts.rs`).

Some causes carry no `help`. The headline of a mismatched field or variant already states both
types, that of an entry which a provider's table lacks names the key and the table, and an
extractor's state names the variants to handle. An ordinary bound, apart from a `UseDyn` field's,
and a provider for other arguments have no single entry to name.

**A cause that shares a `help` names the group itself.** It gives the group's kind and owner, the
item it adds, and the function that words the whole group. `merge_helps` then joins equal groups and
lists no kinds of its own. A cause can also say that its part of a group cannot be written, and the
group then has no `help`, since one with the other parts alone would pass for the whole fix. A
headline that states several causes together works the same way, over the groups that
`CanGroupCause` gives. A cause's `help` and its headline can therefore group differently: a missing
field always shares its headline, but shares a `help` only when adding the field is confirmed to fix
the cause.

Several `help`s read a fact from the hop above the leaf, such as those of
[a type that is not a provider](providers.md#helps), [a `UseDyn` field's value](bounds.md#helps),
[a dispatched variant's associated type](dispatch.md#helps), and
[a fieldless variant's missing `Nil` entry](wiring.md#helps). Several routes can reach one cause.
`CanReconcileCause` then keeps a fact that a `help` rests on, a near miss or a builder's steps
included, only when every route gives the same one. `KeepAgreedField` does so for a cause whose one
fact names a fix. A cause with several facts, or with one that only confirms a fix, has a provider
of its own.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- [The resolver's fixture directories](../typed-resolution/overview.md#tests), which pin the leaves.
- [`clear_fix.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/model/cargo-cgp-wording-wiring/tests/wording_wiring/clear_fix.rs):
  what a leaf's identity drops and keeps, for each kind that carries facts for a `help`.
- [`leaf_operations.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/model/cargo-cgp-wording-wiring/tests/wording_wiring/leaf_operations.rs):
  each question over every kind of cause: the kinds that an operation leaves alone, the kinds that
  answer yes, and the facts that a merge of two routes keeps.
- [`cargo-cgp-rustc-context/tests/rustc_context/leaf_order.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-context/tests/rustc_context/leaf_order.rs):
  the obligations that two cases would each take. The tests of each domain's causes beside it hold
  the other neighbours.
- [`cargo-cgp-leaf-case/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-leaf-case/tests):
  the first claim of a list decides, over cases of the test's own.
- [`domain_leaves.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/model/cargo-cgp-leaf/tests/leaf/domain_leaves.rs):
  the domains' enums, which together hold every variant of `Leaf`.
- [`crates/domain/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain):
  sentences and `help`s of causes in each domain, in the `tests/` directory of its crate, over a
  context that wires that domain alone.
- [`cargo-cgp-wording-wiring/tests/wording_wiring/diagnosis/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-wording-wiring/tests/wording_wiring/diagnosis):
  the `help`s of causes of several domains together, the names and wordings of the groups that
  causes share, the plan of each kind of cause without any `help`, and the facts that two routes to
  one cause must agree on.
- [`cargo-cgp-cause/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-cause/tests):
  the merging of `help`s by their group, and the list that a merged headline cuts off.

## Source

- [`crates/domain/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain): the crate
  of each domain: the struct of each cause, its wording, its `help`s, the headline that it shares,
  the merge of two routes to it, its answers to the narrower questions, and the decisions over
  facts.
- [`cargo-cgp-leaf`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-leaf):
  `Leaf`, the one enum over the causes of every domain, and the model of a whole failure.
- [`cargo-cgp-cause`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-cause):
  the components over a cause, the providers that several kinds share, and the merging of `help`s.
- [`cargo-cgp-leaf-case`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-leaf-case):
  the component of a case, the impls that let `FirstTake` ask a list of cases, and the components of
  the two causes without one. The providers are in `leaf_cases.rs` of each domain's crate.
- [`cargo-cgp-wording-wiring`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-wording-wiring):
  the table that wires the domains' providers.
- [`cargo-cgp-rustc-context`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-context):
  `leaf.rs` lists the cases in their order, and `fact_wiring.rs` wires what they ask.
- [`crates/rustc/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc):
  what the compiler answers to the decisions of each domain, in a crate that is named after it, such
  as `cargo-cgp-rustc-wiring`.
- [`cargo-cgp-rustc-labels`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-labels):
  each hop.
- [`cargo-cgp-rustc-render`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-render):
  the list resugaring.
