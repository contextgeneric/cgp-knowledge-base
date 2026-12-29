# De-duplicating and coalescing

One mistake surfaces at many sites because CGP wiring is lazy, so the emitter removes repeats in
two steps: de-duplication as each diagnostic is transformed, and coalescing at the flush. The first
step removes re-reports of one failure, and the second states a cause once for the different
failures that share it, and names the place of each.

Four rules of the emitter can remove an error, so look here first when one is lost. A
[stage](../reshapes/README.md#the-stages) can drop one too, when it restates a mistake that has a
report:

| Rule | Where | It removes an error when |
| --- | --- | --- |
| a repeat of a CGP failure | [the ledger](#the-ledger) | its context, consumers, and causes were reported, or its text |
| a declined report | the ledger, and the flush | a resolved report has its coded headline |
| a `?` error | [the cascade](dropped-suggestions.md#question-mark-cascades) | its caret contains that of a CGP failure |
| a repeat of rustc's | [the merge](#errors-that-rustc-repeats) | the message, the line, and the label agree, and one adds no note or help |

## The ledger

**The
[`DedupLedger`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-dedup)
suppresses a transformed diagnostic whose span-independent signature it has seen,** and it has three
keys:

- **Recovered cause:** the context, the consumer traits, and each leaf's lead, as text
  (`cause_signature`), since the ledger keeps all its keys in one set of strings. Two distinct
  consumers that share a cause keep separate signatures, so both survive to be coalesced.
- **Rendered text:** for a diagnostic the resolver declined and the text rewrite changed.
- **Coded class headline, in one direction only:** a resolved report records it but never consults
  it, and a declined report is suppressed when a resolved one recorded its headline. A declined
  fallback that arrived first therefore never hides the resolved tree, and two resolved reports with
  different causes both reach the flush. A resolved report records its class headline rather than
  the cause it displays, since the text rewrite words only the class. A declined report that arrived
  first is held, and the flush drops it once a resolved report recorded its headline, so the two
  show one block in either order.

A headline counts as a key only when it carries a class's code, `[CGP-E0xx]`. A header that rustc
kept is therefore never a key, nor is one with the code of a chain's step or root cause.
`carries_class_code`, in `cargo-cgp-coded-header`, is the one test of it. The rendered-text key is
computed only for a report with no recovered cause.

## The flush

**The emitter holds every diagnostic and flushes from `Drop`,** because stating a shared cause needs
all its sites and the `Emitter` trait has no end-of-compilation hook. `Drop` runs in the
`DiagCtxt`'s teardown, while the inner emitter is still alive. The diagnostics were counted as they
arrived, so cargo's summary and the visible blocks agree. An untouched `rustc` error stays a plain
entry, emitted at its place in the [canonical order](order.md) beside the CGP blocks.

## Groups by shared cause

**Failures group by sharing any root cause, transitively, not by an equal cause set.** The depths
one mistake surfaces at see different subsets of its causes: a check entry stops at the first unmet
leaf on its branch, while a use-site call walks every wired component. Those subsets overlap without
being equal. An exact key would therefore group none, and the block holding their union would have
every root already drawn. Transitivity makes this a partition, with the invariant that **no two
coalesced blocks share a root cause**.

`group_by_shared_cause` keys each cause on its [identity](../causes/README.md#the-leaf-shapes) and
not on its text. Rewording a lead therefore shifts nothing, and two reports whose `help`s would name
different facts still group. A leaf names its owner, so failures on different contexts can group,
while an ordinary bound names none and is keyed with its context. Only a failure whose rewritten
headline gives way to its cause coalesces, so a type mismatch does not
(`tests/ui/checks/check-trait-failure/field-types/field_type_mismatch_two_consumers.rs`). Neither
does one that [keeps rustc's headline](../typed-resolution/output.md#the-coded-headline), so two
components that lack the same bound have a block each
(`tests/ui/checks/ordinary-trait-bound/bounds_with_lifetimes.rs`). Grouping keeps the order the
flush's sort gave the failures, ordering the groups by their first members, and a failure with no
causes forms a group alone.

## A merged block

**A group of several becomes one block.** Its members are in source order, the first entry takes the
one caret, and the others are labelled "also required here". Its headline states the shared cause
under the first member's class code, or every member's class sentence with a count when the causes
are mixed. Its causes pass through `union_causes` first. Members grouped for sharing a cause hold
one copy each, and would otherwise state the mistake once per member. The
[dependency graph](../dependency-graph-rendering.md) then does the merging, so the chain that
subsumes another leads (`tests/ui/checks/verbose-cascade/density_3.rs`,
`tests/ui/checks/verbose-cascade/dependency_cascade.rs`), and independent chains render side by side
(`tests/ui/checks/verbose-cascade/parallel_consumers.rs`). Every resolution's note is rendered at
the flush, even one that does not coalesce, because only then is the emission order known for
[eliding against earlier blocks](../dependency-graph-rendering.md#eliding-across-blocks).

## Errors that rustc repeats

**Two errors on one line are merged only when they say the same.** rustc repeats an error when it
checks one requirement per generated item, or a call's bound for the call and an argument
(`tests/ui/uncataloged/implicit-arguments/implicit_conflicting_types.rs`,
`tests/ui/data/extensible-data/transform_map_fields_missing_marker.rs`). In a crate that uses CGP,
`merge_repeats` takes two diagnostics with the same level, code, and message, and a primary caret on
the same line, for such a repeat when both of these hold:

- **The label:** the labels at their primary carets agree.
- **The notes and helps:** one error has none that the other lacks. Where both carets are at the
  same place, only the helps count. rustc names a generated item in a note, which differs in each
  repeat, and the type that lacks a trait in a help.

The message alone does not decide, because it can leave the type out. Two `?` on one line, on errors
that do not convert, share rustc's headline and differ in the label
(`tests/ui/pass-through/two_question_marks_on_one_line.rs`). A trait of the program can give itself a
message and a label that name no type, and then only a help tells two errors apart, also where one
caret lies inside the other, or where both are the same argument
(`tests/ui/pass-through/one_message_for_two_types_on_one_line.rs`). Two consumer traits that fail on
one bound differ in their chains
(`tests/ui/checks/check-trait-failure/duplication/two_consumers_on_one_line.rs`).

A place is the bytes of a caret with the macro call behind it, so two calls of one macro are two
places. It leaves out the item that an incremental compilation marks each span with, since one
repeat can come from two items. That is why CI also runs `implicit_conflicting_types` with
`CARGO_INCREMENTAL=1`.

The merged block stands at the earlier one's position. It is written as the block that says more, or
the earlier on a tie, so the fuller notes survive whichever arrived first. A caret the earlier block
does not cover is kept, labelled, so no location is lost. A crate without CGP keeps both
(`tests/ui/pass-through/repeated_bound_without_cgp.rs`).

**An error with the headline of a class is a repeat only with the same notes and helps.** The
headline can leave out what differs. Two calls of an inner provider on one line that need
`Pairer<u8>` and `Pairer<bool>` share the headline of `[CGP-E031]`, and only their helps name the
arguments, so both are kept
(`tests/ui/lowering/undeclared-dependency/missing_use_provider_with_other_arguments_on_one_line.rs`).
A mistake that stands in two check tables on one line gives one block, which marks the place in the
second table
(`tests/ui/checks/check-trait-failure/checks/same_mistake_in_two_tables_on_one_line.rs`). Where a
macro of the program writes both tables, and the wrong name with them, the two places are the same,
so the block shows the first call of the macro alone.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- [`cargo-cgp-buffer/tests/buffer/pending.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-buffer/tests/buffer/pending.rs):
  the flush's drop of a `?` cascade and of a declined report, in either arrival order.
- [`cargo-cgp-emitter/tests/emitter/emitter_core.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/tests/emitter/emitter_core.rs):
  the class headline that a resolved report records, the drop of a repeated one, and which declined
  reports are held.
- [`cargo-cgp-flush/tests/flush/repeats.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-flush/tests/flush/repeats.rs):
  each condition of `merge_repeats`.
- [`cargo-cgp-flush/tests/flush/flush_blocks.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-flush/tests/flush/flush_blocks.rs):
  grouping, a merged block's shape, elision across blocks, and a note's place before the `help`s.
- [`cargo-cgp-dedup/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-dedup/tests):
  the ledger's keys.
- [`cargo-cgp-coded-header/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-coded-header/tests):
  which headlines carry a class's code.
- [`group.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/model/cargo-cgp-diagnosis-plan/tests/diagnosis_plan/group.rs):
  the groups of failures that share a cause, also with different facts for a `help`, and the context
  that keys an ordinary bound.
- `tests/ui/checks/verbose-cascade/`: one cause at several sites.

## Source

- [`cargo-cgp-dedup`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-dedup):
  the ledger.
- [`cargo-cgp-flush`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter/cargo-cgp-flush)
  and
  [`cargo-cgp-buffer/src/buffer.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-buffer/src/buffer.rs):
  the grouping, the rendering, and the diagnostics held until then.
- [`cargo-cgp-diagnosis-plan`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-diagnosis-plan):
  the groups of failures that share a cause (`group.rs`), the signature of a failure
  (`signature.rs`), and the headline of a merged block (`headline.rs`).
- [`cargo-cgp-flush/src/repeats.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-flush/src/repeats.rs):
  the merge of rustc's own repeats.
