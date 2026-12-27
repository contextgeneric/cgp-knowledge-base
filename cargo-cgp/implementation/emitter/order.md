# The canonical order

**The emitter decides and prints in one canonical order, whatever order rustc produced the
diagnostics in.** Under threads, errors from different items arrive in a different order on each
run. Several choices keep the first of several reports: which copy of a re-reported failure the
ledger keeps, which block a repeat merges into, and which subtrees a note elides against the blocks
before it. The order is
[`OrderKey`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-order),
read off each diagnostic's primary span:

- **An inner span first:** of two overlapping spans, the one inside the other leads, because it is
  the more specific report, such as the failing call inside the expression that uses it.
- **Otherwise the source:** the file's name, then the offset within that file. The offsets are the
  file's own, never the source map's global positions, because a dependency's file enters the source
  map whenever a span from it is first decoded, which under threads happens in any order.
- **Then the code, the message, and the macro calls,** for reports at one span, and then every other
  part the diagnostic prints: its labels, notes, suggestions, arguments, level, and message styles,
  each span read within its file
  ([`cargo-cgp-emitter/src/order_detail.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/src/order_detail.rs)
  has a function for each). Two reports at one span with one code and message, such as two `E0207`s
  of which only one carries the macro's span label, then still have one order.
- **No span last:** a diagnostic without a span comes after those with one. Within a batch of the
  queue, rustc's threads produce such diagnostics in any order, so they are ordered by their code,
  message, and the rest of their content. The flush keeps the order they reached its buffer in, so
  rustc's closing lines, such as the "For more information" footer, stay last in theirs.

**The calls of one macro order the errors that it writes at one place.** Two calls of a
`macro_rules!` macro give errors at the same bytes, which print differently by the call that rustc
shows below them. The key holds the places of the macro calls behind the primary span, the
outermost first, and compares them after the message, by the file and then the offsets. The first
call in the source therefore leads. When the tool reports one of two such errors and drops the
other as a repeat, it shows the first call
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_by_two_macro_calls.rs`). The
calls behind the other spans, those of labels, notes, and edits, break the last tie, as the end of
the rest.

## Where the order applies

**The order applies twice.** Each batch of the queue is sorted before it is transformed, and the
diagnostics at a `check_components!` entry are then moved ahead of the rest, each part keeping its
order
([`preferred_first`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-order)).
Of the copies of one mistake, the ledger therefore keeps the check entry's when there is one, since
the check is where the user declared what the context must support. Otherwise it keeps the one the
order puts first. Being a check entry is a fact about the diagnostic, so the choice is the same in
every run. The flush then sorts its whole buffer, the diagnostics transformed as they arrived
included, so the blocks, the elision across them, and the merged repeats follow it too. The cost is
that the tool's output can list the same untouched errors in another order than plain `cargo check`
does.

## Tests

- [`cargo-cgp-emitter/tests/emitter/canonical_order.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/tests/emitter/canonical_order.rs)
  and
  [`cargo-cgp-order/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-order/tests):
  the canonical order's key, read within a span's file, the macro calls and the detail that break a
  tie, in every arrival order, the comparison, exhaustively over small spans, the diagnostics
  without a span ordered by content in a batch and kept in their order at the flush, and the check
  entries moved ahead of the rest. One test compares the fields of rustc's `DiagInner` with a list,
  so a field that a new nightly adds fails it until the key reads the field or the list names it.

## Source

- [`cargo-cgp-order`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-order):
  the key, and the check entries moved ahead.
- [`cargo-cgp-emitter/src/order.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/src/order.rs)
  and `order_detail.rs` beside it: the key read off a diagnostic, and what breaks its last tie.
- [`cargo-cgp-emitter-context/src/check_entry.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter-context/src/check_entry.rs):
  which diagnostics sit at a check entry.
