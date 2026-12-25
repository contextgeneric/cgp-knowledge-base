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
- **Then the code, then the message,** for reports at one span, and then every other part the
  diagnostic prints: its labels, notes, suggestions, arguments, level, and message styles, each span
  read within its file ([`cargo-cgp-emitter/src/order.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/src/order.rs)
  lists them). Two reports at one span with one code and message, such as two `E0207`s of which only
  one carries the macro's span label, then still have one order.
- **No span last:** a diagnostic without a span comes after those with one. Within a batch of the
  queue, rustc's threads produce such diagnostics in any order, so they are ordered by their code,
  message, and the rest of their content. The flush keeps the order they reached its buffer in, so
  rustc's closing lines, such as the "For more information" footer, stay last in theirs.

**Two errors from two calls of one macro can tie,** a known defect. The key reads each span as its
bytes in the file, and leaves out the call that the span's expansion comes from. Two calls of a
`macro_rules!` macro give errors at the same bytes, which print differently only by the call that
rustc shows below them. Such errors keep the order in which they arrive, and under threads that
order differs between runs. When the tool reports one of them and drops the other as a repeat, the
call that it shows differs too
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_by_two_macro_calls.rs`).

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
  the canonical order's key, read within a span's file, the detail that breaks a tie, in either
  arrival order, the comparison, exhaustively over small spans, the diagnostics without a span
  ordered by content in a batch and kept in their order at the flush, and the check entries moved
  ahead of the rest.

## Source

- [`cargo-cgp-order`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-order):
  the key, and the check entries moved ahead.
- [`cargo-cgp-emitter/src/order.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/src/order.rs):
  the key read off a diagnostic.
- [`cargo-cgp-emitter-context/src/check_entry.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter-context/src/check_entry.rs):
  which diagnostics sit at a check entry.
