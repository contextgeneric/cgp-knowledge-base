# Typed resolution: the transformed diagnostic

A resolved failure's diagnostic is rebuilt from three parts: a coded headline, one `root cause:`
note, and the fix `help`s. The wording is decided in the rustc-free crates from the `Resolved` model
and only applied by the emitter. The functions that state a cause or a class run on the emitter's
context, which [gives each cause its sentence](../causes/README.md#the-leaf-shapes). [The
anchors](anchors.md) and [the walk](walk.md) find the causes, and
[the root causes](../causes/README.md) give each one's lead and `help`.
[error-code.md](../../error-code.md) catalogs every code with its example.

## The coded headline

**The class comes from the anchor, never from the bound rustc's headline stopped on,** because that
bound may be dispatch plumbing or a provider deep in the chain, which the programmer never asserted
on. The Rust error code (`E0277`, `E0599`, `E0271`) is always kept. Each class has a class sentence,
naming the trait off its `DefId`, so it stays exact when two components share a name, and
[as a step names it](#the-names-in-a-message):

| Code | Class | Class sentence |
| --- | --- | --- |
| `[CGP-E001]` | A context that cannot implement a consumer trait | `` the consumer trait `C` is not implemented for context `X` `` |
| `[CGP-E002]` | A `#[check_providers]` entry, or a provider's method called directly | `` the provider trait `P` with context `X` is not implemented for provider `Q` `` |
| `[CGP-E003]` | A trait that is no consumer: a hand-written wrapper or a blanket trait | `` the trait `W` is not implemented for … `` |
| `[CGP-E004]` | An `E0271` traced to a `HasField` projection, or to an owned read's `ValueGetter` projection | none: the cause is the headline |
| `[CGP-E005]` | An `E0271` traced to any other associated type | none: the cause is the headline |
| `[CGP-E050]` | A call to an extensible-data operation | as `[CGP-E003]` |
| `[CGP-E051]` | A call to a builder step | `` the builder step `S` cannot run on the builder of `X` with no field set `` |

**Each class in this table that has a sentence is worded by a provider of its own.** Its struct is
the payload of a variant of `ResolvedClass`, and the struct's provider of the `CanWordFailureClass`
component gives the sentence and the code. `SharedWordings` names the provider of each struct, so a
new class needs a line there. Without one, the `check_components!` of the emitter's contexts fails.

`[CGP-E003]` and `[CGP-E050]` name a foreign subject, or one that carries no wiring, plainly rather
than calling it a context. `[CGP-E051]` names a builder in words, and the context type an
initializer runs on plainly. A data cause reached through a check or a consumer keeps that anchor's
class.

**The displayed headline states the causes the note lists, by three rules:**

- **One cause** reads as itself, in the same sentence the `root cause:` line and the tree's last
  entry use.
- **Several causes of one kind on one owner** are stated together: fields missing from a struct
  (`` missing fields `first_name` and `last_name` on `Person` ``), wiring missing from a context,
  entries missing from a table, data traits a type lacks, dispatched payloads that lack one trait,
  or fieldless variants that lack one. A list longer than four names its first three and counts the
  rest, while the note lists every cause
  (`tests/ui/checks/check-trait-failure/fields/many_missing_fields.rs`). Causes that would name one
  item twice, such as two variants that hold one payload type, are not stated together
  (`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_shared_payload_missing_impl.rs`).
- **Mixed causes** keep the class sentence with their count:
  `` [CGP-E001] the consumer trait `CanCalculateVolume` is not implemented for context `Shape`: 2 root causes ``.

`[CGP-E004]` and `[CGP-E005]` have no class sentence, so they state the first mismatch among the
causes. Where the provider lacks something else too, the note lists every cause
(`tests/ui/checks/check-trait-failure/field-types/mistyped_field_beside_missing_field.rs`).

Causes are listed in the order the walk reached them, which is
[the order the program wrote them](walk.md#walking-the-dependency-graph-downward).
The class sentence also stays as the block's internal headline for the de-duplication ledger, since
a re-report the resolver declined carries that wording from the text rewrite.

**A mismatch's headline is unusually specific.** Here `HasField<Symbol!("height")>` holds, since
`Rectangle` derives it, but with `Value = i32`, so only the projection fails. The resolver reads the
expected type from the projection and the actual type off the struct:

```rust
#[cgp_impl(new RectangleArea)]
impl AreaCalculator {
    fn area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
        width * height
    }
}

#[derive(HasField)]
pub struct Rectangle {
    pub width: f64,
    pub height: i32, // `RectangleArea` needs `f64`
}
```

```text
error[E0271]: [CGP-E004] field `height` on `Rectangle` has type `i32`, but `f64` is required
  --> src/main.rs:47:9
   |
47 |         AreaCalculatorComponent,
   |         ^^^^^^^^^^^^^^^^^^^^^^^
   |
   = note: this is required through the dependency chain:
             [CGP-E101] consumer trait impl `CanCalculateArea` for context `Rectangle`
             └─ [CGP-E102] provider trait impl `AreaCalculator` with context `Rectangle` for provider `RectangleArea`
               └─ [CGP-E112] field `height` on `Rectangle` has type `i32`, but `f64` is required
```

An `E0271` traced to anything else is a consequence rather than a mismatch: a `Send`-recovery
wrapper's opaque future, say, whose `type mismatch resolving …` is unreadable. It takes the anchor's
class (`tests/ui/checks/check-trait-failure/duplication/foreign_wrapper_chain.rs`).

**rustc's headline survives in three cases:**

- **It states a recovered leaf,** such as an ordinary bound like `f64: Eq` the solver descended
  to, so it already names the cause. [The two printings](#comparing-a-headline-with-a-cause) can
  still differ.
- **It lies below the only cause,** which is an ordinary bound. The walk ends at a bound behind
  [a blanket impl](walk.md#which-obligations-the-walk-follows), such as `Dollars: Into<Cents>`,
  while rustc goes on to `Cents: From<Dollars>`. A note of rustc's,
  ``required for `Dollars` to implement `Into<Cents>` ``, shows that the headline is what the cause
  itself needs. The chain still ends at the cause
  (`tests/ui/checks/ordinary-trait-bound/bound_below_blanket_impl.rs`).
- **It is no trait bound and names no class,** such as an unrelated `E0308`.

Any other ordinary bound in a headline is a mid-chain symptom, above the cause, and is replaced:
naming the trait the context fails to implement is truer than leaking the symptom. Beside several
causes, a headline below one of them is replaced as well, by the count of the causes. The
method-bounds `E0599` at a call also names a bound, but not its place in the chain, so the message
there keeps the bound of the provider.

### Comparing a headline with a cause

`bound_leaf` finds the cause that a headline states, and leaves out what differs between the
compiler's printing and the leaf's:

- **An empty list:** rustc prints `Nil` or `Void`, and the leaf writes `Product![]` or `Sum![]`. The
  headline takes the leaf's wording, uncoded
  (`tests/ui/checks/check-trait-failure/constrained-key/constrained_delegate_key.rs`,
  `tests/ui/checks/check-trait-failure/constrained-key/constrained_delegate_key_empty_sum.rs`).
- **A lifetime:** the walk erases it from the leaf, so `&'static u8: Shown` and
  `for<'x> &'x u8: Shown` both read `&u8: Shown` there. The headline keeps rustc's text, which alone
  tells the two apart. Only the `+ 'static` of a trait object, which the program does not write,
  gives way to the leaf's wording.
- **The path of a trait:** a trait with a message of its own can name itself there by a path, as
  `serde::Serialize` does. The leaf has a bare name only where one trait has it, so the last
  segments decide then. A leaf with a path has to match the whole path.

One fixture has each form of the last two
(`tests/ui/checks/ordinary-trait-bound/bounds_with_lifetimes.rs`).

## The root-cause notes

**rustc's sub-messages are always replaced, and a failure gets one note however many causes it
has.** Every cause's paths fold into one [dependency graph](../dependency-graph-rendering.md), which
merges the nodes they share and branches where they diverge. This collapses the long prefix a
program-sized context type would otherwise repeat. The heading is a singular `root cause:` when all
paths end on one leaf, or a `root causes:` list when they differ.

The chain repeats the root cause as its own last entry, so it always ends at the cause. A branch
[elided against an earlier block](../dependency-graph-rendering.md#eliding-across-blocks) keeps that
end too, and a note with no chain names the cause in its lead. Paths render as a bare
`@app.GreeterComponent`, and module qualifiers are stripped except where they tell two types apart,
as [Path strips](../path-strips.md) describes.

A lead is worded by why its leaf is unmet, and [the document of each domain of
causes](../causes/README.md#the-domains) gives the readings of its leaves.

**A lead is dropped only where the headline was worded from that very leaf:** a mismatch class, a
variant payload of the wrong type, or a kept rustc headline that restates the ordinary bound or lies
below it. Every other block keeps its `root cause:` line, even though its headline states the same
cause, so the tree sits under a line naming where it ends. The header's wording comes from the test
rather than from the kind of leaf.

## The names in a message

**A trait, a component's key, and a type are all written as the compiler prints a type:** with the
module where two items share the name, and bare otherwise. The class sentence, the steps, the
causes, and the `help`s follow this rule, so one message names one item in one way. A provider of
`imperial::Measurer` that is wired for `metric::Measurer` is then said to provide the first and not
the second (`tests/ui/checks/check-trait-failure/providers/provider_of_same_named_component.rs`).
Two missing components of one name are two causes
(`tests/ui/checks/check-trait-failure/missing-wiring/same_named_components_unwired.rs`). A key that
takes a parameter keeps its argument, which its entry needs too
(`tests/ui/checks/check-trait-failure/missing-wiring/component_key_with_parameter.rs`).

`trait_name` of `cargo-cgp-rustc-handle` prints a trait, and `CanNameTrait` asks for it where a
cause is named without the compiler. These names keep the form of the declaration:

- the near miss of a component's key,
- a data trait of CGP's own that a type or a builder lacks, as in `[CGP-E123]` and `[CGP-E126]`,
- a name in a message on what a macro lowered, such as `[CGP-E030]` to `[CGP-E037]`.

## Emitting the transformed diagnostic

The emitter maps the rustc code to a rustc-free `DiagKind` (`E0271` a projection mismatch, `E0599` a
use-site method, anything else a plain check) and calls `plan_resolved`, which returns the displayed
header (or `None` to keep rustc's), the class header, the `help`s, and an unrendered note. A
resolution anchored at the call, or at a forwarding entry, plans as a use-site failure whatever its
code, except an `E0271`, so its class is the trait that the call or the entry needs.

`transform_resolved` then edits rustc's `DiagInner`. With a header it replaces the main message and
collapses the span to the primary caret, since the original labels restate the replaced message. In
every case it replaces the children with the `help`s and discards rustc's structured suggestions,
and it never touches the Rust code. The note waits for the flush, because its graph depends on what
earlier notes drew. The plan therefore carries it unrendered, as a `PendingNote`. This one
representation also keeps a test from pinning another note than the emitter shows. The rendered note
goes ahead of the `help`s, so each fix follows the cause it repairs. The JSON emitter regenerates
every field from the `DiagInner`.

Where a lookup below the failing trait grows, the note on the causes is followed by one more, which
names the first larger requirement (`Resolved.growing`). An anchor that starts several walks, and a
merged block, keep that of the first one. Nothing else in the block depends on it
(`tests/ui/wiring/wiring-cycle/growing_lookup_beside_missing_field.rs`).

When rustc's headline is an `IsProviderFor` bound, the plan also keeps the provider form the text
rewrite gives it, because a declined re-report of the same failure carries that wording and the
de-duplication ledger records both. This is the one place the text rewrite's name map serves a
resolved diagnostic. A final de-duplication suppresses a block that re-reports a failure already
shown, and the flush coalesces the blocks that share a root cause, as
[De-duplicating and coalescing](../emitter/merging.md) describes.

## Further reading

- [Typed root-cause resolution](overview.md): the pipeline overview and the tests and source
  catalogs.
- [The model crates](../architecture.md#the-model-crates), which hold the message of a failure, and
  [the domain crates](../architecture.md#the-domain-crates), which word each cause.
- [The emitter](../emitter/README.md): its de-duplication ledger, and when it prints.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-wording-wiring/tests/wording_wiring/diagnosis/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-wording-wiring/tests/wording_wiring/diagnosis):
  the headers that a plan chooses, the displayed headlines (`headline.rs`), the notes, and the
  `help`s of causes together (`helps.rs`), over hand-built inputs with no compiler. The sentences
  and `help`s of each domain alone are tested in [its crate](../causes/README.md#tests).
- [`failure_class.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/model/cargo-cgp-diagnosis-plan/tests/diagnosis_plan/failure_class.rs):
  the class sentences of consumer traits, of other traits, and of builder steps, over a context that
  words no cause.
- [`coalesce.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/model/cargo-cgp-leaf/tests/leaf/coalesce.rs):
  the underived-field coalescing and its boundaries.
- [`cargo-cgp-graph/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-graph/tests)
  and
  [`cargo-cgp-tree/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-tree/tests):
  the graph and the renderer.
- [The resolver's fixture directories](overview.md#tests), end to end.

## Source

- [`cargo-cgp-leaf`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-leaf):
  the model (`leaf.rs`, `resolved.rs`), and the coalescing (`coalesce.rs`).
- [`cargo-cgp-diagnosis-plan`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-diagnosis-plan):
  the class sentences (`failure_class.rs`), the displayed headline (`headline.rs`), the note
  (`note.rs`), and the plan (`diagnosis_plan.rs`), with the choice of its header
  (`categorized_header.rs`).
- [`cargo-cgp-wording-wiring`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-wording-wiring):
  the provider of each class sentence, and of each cause.
- [`crates/domain/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain):
  the sentence of each cause, its `help`s, and the headline it shares, in the crate of its domain.
- [`cargo-cgp-cause`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-cause) and
  [`cargo-cgp-graph`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-graph):
  the nodes of a chain, the causes, and the graph.
- [`cargo-cgp-tree`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-tree):
  the renderer the graph expands into.
- [`cargo-cgp-plan`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-plan):
  `DiagKind`.
- [`cargo-cgp-rustc-resolver/src/resolve.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-rustc-resolver/src/resolve.rs):
  `transform_resolved`, which applies the plan.
