# De-duplicating and coalescing

One mistake surfaces at many sites because CGP wiring is lazy, so the emitter removes repeats in two
steps: de-duplication as each diagnostic is transformed, and coalescing at the flush. **No trait's failure is ever
hidden:** the first step removes only re-reports of one failure, and the second states a shared
cause once while naming every site.

**The
[`DedupLedger`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/dedup.rs)
suppresses a transformed diagnostic whose span-independent signature it has seen,** and it has three
keys:

- **Recovered cause:** the context, the consumer traits, and each leaf. Two distinct consumers that
  share a cause keep separate signatures, so both survive to be coalesced.
- **Rendered text:** for a diagnostic the resolver declined and the text rewrite changed.
- **Coded class headline, in one direction only:** a resolved report records it but never consults
  it, and a declined report is suppressed when a resolved one recorded its headline. So a declined
  fallback that arrived first never hides the resolved tree, and two resolved reports with different
  causes both reach the flush. A resolved report records its class headline rather than the cause it
  displays, since the text rewrite words only the class. A declined report that arrived first is held,
  and the flush drops it once a resolved report recorded its headline, so the two show one block in
  either order.

A headline counts as a key only with a `[CGP-E0` prefix, a main-message code, so a header rustc kept
is never a key. The rendered-text key is computed only for a report with no recovered cause.

**The emitter holds every diagnostic and flushes from `Drop`,** because stating a shared cause needs
all its sites and the `Emitter` trait has no end-of-compilation hook. `Drop` runs in the
`DiagCtxt`'s teardown, while the inner emitter is still alive. The diagnostics were counted as they
arrived, so cargo's summary and the visible blocks agree. An untouched `rustc` error stays a plain
entry, emitted at its place in the [canonical order](order.md) beside the
CGP blocks.

**Failures group by sharing any root cause, transitively, not by an equal cause set.** The depths
one mistake surfaces at see different subsets: a check entry stops at the first unmet leaf on its
branch, while a use-site call walks every wired component. Those subsets overlap without being
equal, so an exact key would group none, and the block holding their union would have every root
already drawn. Transitivity makes this a partition, with the invariant that **no two coalesced
blocks share a root cause**. Each cause is keyed on its `Leaf` structurally, so rewording a lead
shifts nothing. A leaf names its owner, so failures on different contexts can group, while an
ordinary bound names none and is keyed with its context. Only a failure whose rewritten headline
gives way to its cause coalesces, so a type mismatch does not. Grouping keeps the order the flush's
sort gave the failures, ordering the groups by their first members, and a failure with no causes
forms a group alone.

**A group of several becomes one block.** Its members are in source order, the first entry takes the
one caret, and the others are labelled "also required here". Its headline states the shared cause
under the first member's class code, or every member's class sentence with a count when the causes
are mixed. Its causes pass through `Causes::union`
first, because members grouped for sharing a cause hold one copy each, and would otherwise state the
mistake once per member. The [dependency graph](../dependency-graph-rendering.md) then does the
merging, so the chain that subsumes another leads
([`density_3`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/verbose-cascade/density_3.rs),
[`dependency_cascade`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/verbose-cascade/dependency_cascade.rs)),
and independent chains render side by side
([`parallel_consumers`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/verbose-cascade/parallel_consumers.rs)).
Every resolution's note is rendered at the flush, even one that does not coalesce, because only then
is the emission order known for
[eliding against earlier blocks](../dependency-graph-rendering.md#eliding-across-blocks).

**An untouched error is merged only when rustc reports it twice.** In a crate that uses CGP,
`merge_repeats` merges two diagnostics with the same level, code, and message, and a primary caret
on the same line, into one block at the earlier one's position, written as the block with more
notes, the earlier on a tie, so the fuller notes survive whichever arrived first. rustc repeats an
error that way when it checks one requirement per generated item, or a call's bound for the call and
an argument
([`implicit_conflicting_types`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/implicit-arguments/implicit_conflicting_types.rs),
[`transform_map_fields_missing_marker`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/transform_map_fields_missing_marker.rs)).
A caret the earlier block does not cover is kept, labelled, so no location is lost. A crate without
CGP keeps both
([`repeated_bound_without_cgp`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/repeated_bound_without_cgp.rs)).

## Tests

- [`tests/driver/pending.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/pending.rs):
  the flush's drop of a `?` cascade and of a declined report, in either arrival order.
- [`tests/driver/repeats.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/repeats.rs):
  each condition of `merge_repeats`.
- [`tests/driver/flush.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/flush.rs):
  grouping, a merged block's shape, elision across blocks, and a note's place before the `help`s.
- [`tests/error_processing/dedup.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/dedup.rs)
  and
  [`internal_error.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/internal_error.rs):
  the ledger's keys, and the note after a contained panic.
- [`tests/ui/checks/verbose-cascade/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/checks/verbose-cascade):
  one cause at several sites.

## Source

- [`dedup.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/dedup.rs):
  the ledger.
- [`emitter/flush/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/emitter/flush) and
  [`emitter/buffer.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/buffer.rs):
  the grouping, the rendering, and the diagnostics held until then.
- [`emitter/repeats.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/repeats.rs):
  the merge of rustc's own repeats.
