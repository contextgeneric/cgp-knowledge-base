# Post-processing

Post-processing is the text pass over each message, which shows CGP's encodings in the form a
programmer writes. It runs after the [typed resolver](typed-resolution/overview.md) and the
[text rewrite](reshapes/text-rewrite.md). Its transforms are pure functions in
[the text crates](architecture.md#the-text-crates), and the driver runs them over each diagnostic as
a list of CGP providers.

## Where post-processing sits in the pipeline

How much of the pass applies depends on who built the diagnostic, which the emitter states as an
`Origin`.

**A rewritten diagnostic gets the whole pass.** The tool built its sentences, so the path strip
gives every name the bare form that the tool's wording uses, except where a qualifier
[tells two types apart](path-strips.md#ambiguous-names). The resugaring then folds the CGP types
that the rewrite took from the compiler's text.

**An untransformed diagnostic changes only where the pass recovers a CGP encoding.** The tool leaves
such a diagnostic as plain `cargo check` prints it, except for a raw `Symbol`, `PathCons`, or
`Cons`/`Either` list, or an unmet `HasField` bound, which a reader cannot use. These rules follow:

- **The strips alone never count as a change.** A path that rustc printed in full on purpose
  survives, such as one of two types that share a name, or a glob-imported CGP trait.
- **Once a later step recovers something, the strips apply to the rest of that message too.**
- **A resugared path keeps its `Path!(@…)` form,** since the reader meets it as a type.

**In a crate that does not use CGP, an untransformed diagnostic is never post-processed,** so the
crate's own `Symbol` or `HasField` is never taken for CGP's. A crate that declares `cgp` but never
names it does not use it. The driver can ask only once the crate store is frozen, so it also skips
an untransformed diagnostic that arrives earlier, during name resolution
([the hazard](panic-hazards.md#freezing-the-crate-store-during-name-resolution-data-should-not-be-frozen)).

Text that the [flush](emitter/merging.md#the-flush) builds is post-processed there: each
`root cause:` note on its own, and each merged block as a whole.

## How the driver applies the transforms

**The post-processing of a diagnostic runs on a context of its own, `MessageCx`.** It holds the
`Origin`, the [ambiguous names](path-strips.md#ambiguous-names), and the fact that the missing-field
reword needs, and each step reads the values that it uses. The emitter's context builds it through
the component `HasMessageCx`, for a diagnostic as it is transformed and for the text that the flush
builds.

**The driver edits the structured `DiagInner`, and never rendered text.** It takes every
plain-string message and span label of the diagnostic and its children. A transform therefore cannot
change a line of the user's own code, which the renderer reads from the `SourceMap`.

**A message can be several styled fragments, and the pass must read them together.** rustc splits a
message at each difference between two types that it highlights. Its "similar impl" hint splits
`Symbol<3, Chars<'B', …>>` into a fragment for each character, and no fragment holds a whole
construct. The driver works in two steps:

1. It post-processes each fragment, which keeps the highlighting.
2. It reads the fragments as the one line they render as (`postprocess_fragments`). The message
   becomes one unstyled string only when that recovers something the first step could not.

**The missing-field reword needs a fact about the whole diagnostic.** The text that shows it can sit
in another child than the clause, so the driver computes `context_has_hasfield_impls` once, before
it builds the `MessageCx`. It reads each message's fragments joined, since rustc styles the `is` of
`is implemented for it` as a fragment of its own. It also strips module paths first, since rustc's
note can name the trait qualified. Without either step, a struct that derives `HasField` would read
as one that does not.

## The transforms

These steps run in a fixed order, because each one matches what the one before left:

1. **`strip_unambiguous_paths`** shortens each path ([Path strips](path-strips.md)), so later steps
   match bare names.
2. **`resugar_symbol`** writes `Symbol!("…")`, which the next two read.
3. **`resugar_path`** writes a bare `@…`, or the `Path!(@…)` form in an untransformed message. It
   runs before the lists, since it declines a segment that is a folded list of qualified names.
4. **`resugar_lists`** writes `Product![…]` and `Sum![…]`, or a `Struct!` or `Enum!` shape when
   every element is a `Field` with an exact spelling.
5. **`rewrite_missing_fields`** matches the resugared `HasField<Symbol!("…")>`.

`postprocess_text` runs the strip itself, since the strip alone never counts as a change of an
untransformed message. Each later step has a provider of the component `CanRecoverText`, such as
`ResugarSymbol`, and `EachPass` runs them in the order that the wiring of `MessageCx` lists.

The three resugarings reverse a CGP expansion, and each declines rather than guess. Read
[Resugaring](resugaring.md) before changing one: a change to what a construct resugars to belongs in
all three implementations.

### The missing-field reword

**The reword fires only where the text proves that the field is missing.**
`` the trait `HasField<Symbol!("name")>` is not implemented for `Context` `` becomes
`` missing field `name` on `Context` `` when the diagnostic also shows the context implementing
`HasField` for another field. rustc's "similar impl" hint shows that, inline for one other field and
as a separate note for several. A struct with impls for its other fields derives the trait, so only
the field can be missing. The new text replaces the inline hint too, and the separate note stays.

The reworded text carries no code, since codes classify only a main message. It appears rarely,
because the resolver recovers most of these failures first.

**Every other clause keeps rustc's wording, because the text cannot tell what the fix is:**

- **No hint:** a struct that lacks the derive, one that lacks the field, and a fieldless struct
  whose derive generates nothing all look alike.
- **A digit tag:** `Symbol!("0")` names no field, since a tuple struct keys its fields by `Index<0>`
  (`tests/ui/checks/check-trait-failure/fields/symbol_tag_on_tuple_struct.rs`).
- **A generated parameter:** `__Context__` is no struct, so its fix is a bound
  ([`[CGP-E036]`](reshapes/undeclared-requirements.md)).

## Adding a transform

A new type-level encoding gets a new function that matches exactly or declines, as `resugar_symbol`
does, with a provider that the wiring of `MessageCx` lists in its place. Collapsing repeated
diagnostics does not belong here, because it needs the whole set of them. The
[flush](emitter/merging.md) does that.

## Comparison with Clippy

Clippy has no counterpart to this pass. It defines no diagnostic type of its own and never rewrites
a diagnostic: it builds its lints with rustc's `Diag` and emits them through the compiler's own
emitters, so its output is rustc's
([`clippy_utils/src/diagnostics.rs`](../../../external/rust/src/tools/clippy/clippy_utils/src/diagnostics.rs)).
`cargo-cgp` rewrites the diagnostics that rustc already built, which is why it needs text
transforms. Keeping them in rustc-free crates makes them testable without the compiler.

## Further reading

- [Architecture](architecture.md#the-flow-of-a-diagnostic): the steps around this pass.
- [CGP error catalog](../../cgp/errors/README.md): the error classes that the transforms recognize.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). Their `.cgp.stderr`
snapshots hold what the pass leaves of each message. These tests cover this document:

- [`cargo-cgp-text-pass/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-text-pass/tests):
  what a list of passes returns.
- [`cargo-cgp-postprocess/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-postprocess/tests):
  the whole pass, its order, and the `Origin` rule.
- [`cargo-cgp-strip-paths/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-strip-paths/tests),
  [`cargo-cgp-resugar-text/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-resugar-text/tests), and
  [`cargo-cgp-missing-field/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-missing-field/tests):
  each transform with what it must leave alone.
- [`cargo-cgp-emitter-context/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter/cargo-cgp-emitter-context/tests):
  the emitter's own list of passes, and the names that each origin reads.
- [`cargo-cgp-rustc-diag/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-diag/tests):
  the fact that the missing-field reword needs, and the pass over span labels.
- [`cargo-cgp-emitter/tests/emitter/crate_facts.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/tests/emitter/crate_facts.rs):
  a crate without CGP keeping its untransformed diagnostics, and a fact that is asked until the
  compiler answers.

## Source

- [`cargo-cgp-postprocess`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-postprocess):
  the strip, the passes after it, and the `Origin` rule.
- [`cargo-cgp-text-pass`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-text-pass):
  the component of one pass, and `EachPass`.
- [`cargo-cgp-emitter-context/src/message_cx.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter-context/src/message_cx.rs):
  `MessageCx`, with the order of the passes, and the provider that builds it.
- [`cargo-cgp-strip-paths`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-strip-paths),
  [`cargo-cgp-resugar-text`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-resugar-text), and
  [`cargo-cgp-missing-field`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-missing-field):
  the transforms. The second also holds the split of a type-level cell that the path and list
  resugarings read (`spine.rs`).
- [`cargo-cgp-rustc-diag/src/text.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-diag/src/text.rs):
  the caller, which applies the transforms to a `DiagInner`.
- [`cargo-cgp-emitter/src/crate_facts.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/src/crate_facts.rs):
  whether the crate uses CGP, and its ambiguous names, each asked of the compiler until it answers.
