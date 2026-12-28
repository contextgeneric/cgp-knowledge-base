# Builder mistakes

A `#[cgp_builder]` body that calls its steps in an order the chain does not allow is reworded over
the steps.

**A composite step called out of order (`[CGP-E072]`)** is an `E0599` in an impl that
`#[cgp_builder]` lowered. The `#[use_builder]` chain becomes the impl's `where` clauses, such as
`Self: BuildConfig<Output = WithConfig>` and `WithConfig: BuildDatabase<Output = Built>`. So a call
of `build_database` on `self` fails. Each clause that sets the `Output` of a builder step leads from
one type to the next, and the decision follows these clauses from the type that the call is on. The
last step on the way to the called one is the step to call first
(`tests/ui/lowering/undeclared-dependency/cgp_builder_body_out_of_order.rs`,
`tests/ui/lowering/undeclared-dependency/cgp_builder_body_skips_a_step.rs`).

**The start is the receiver that rustc's message names.** The compiler still checks the body when
the error arrives, so its types cannot be asked for. The parameter in the message says how far the
body has come, and so which chain it is in when the composite declares several
(`tests/ui/lowering/undeclared-dependency/cgp_builder_body_in_second_chain.rs`). Two rules choose
among the ways that lead on:

- **The shortest way wins,** and of those as short, the one whose clause stands first. A body that
  calls a step on `self` may mean any chain that has it
  (`tests/ui/lowering/undeclared-dependency/cgp_builder_body_with_two_chains.rs`).
- **A way never runs the called step itself.** A `where` clause of the composite's own can run the
  step on its own output, which would name the step as its own predecessor.

**A step that has run is reported as repeated.** Nothing in the chain leads to such a step again, so
the report says that the chain has run it, and the help removes the call
(`tests/ui/lowering/undeclared-dependency/cgp_builder_body_repeats_a_step.rs`,
`tests/ui/lowering/undeclared-dependency/cgp_builder_body_repeats_later_steps.rs`). The decision
asks whether every way from the context to the receiver runs the step. Two chains end in one output,
so a body that has reached it may have come by the chain without the step. A call through a type, as
`WithConfig::build_config(self)`, is never read as repeated, since a body can write the type without
a value of it.

**A call that no chain explains keeps rustc's error,** such as a step that the chains lack, a step
of another chain, or a call on a parameter that is in no chain
([left to rustc](../../issues/usability.md#left-to-rustc)).

**What counts as a step and as a composite** decides which errors the report takes:

- **A step's trait carries a builder-step marker.** A composite's own `where` clause can bound an
  output by another trait, whose method is not a step
  (`tests/ui/lowering/undeclared-dependency/cgp_builder_where_bound_called_on_self.rs`), or set
  the output of such a trait
  (`tests/ui/lowering/undeclared-dependency/cgp_builder_where_bounds_name_outputs.rs`).
- **A clause on a type that no chain reaches is passed.** The composite's own `where` clause can
  bound another parameter by a step, even one whose output is `Self`
  (`tests/ui/lowering/undeclared-dependency/cgp_builder_where_bound_gives_self.rs`).
- **The impl comes from `#[cgp_builder]`.** An impl of the same shape written by hand keeps rustc's
  error (`tests/ui/lowering/undeclared-dependency/hand_written_composite_out_of_order.rs`). The
  macro is known by its definition, so a body under a renamed import of it gets the report too
  (`tests/ui/lowering/undeclared-dependency/cgp_builder_under_renamed_macro.rs`).
- **A step counts as called where the body passes it on,** as in `map(Self::build_database)`
  (`tests/ui/lowering/undeclared-dependency/cgp_builder_steps_called_in_other_forms.rs`).
- **Of several calls at one place, the last one counts**
  (`tests/ui/lowering/undeclared-dependency/cgp_builder_steps_by_one_macro.rs`).

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-builder-mistakes/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-builder-mistakes/tests):
  the wording, and the ways through the chains, over types that are letters. The decision runs over
  a program given as lists, and the stage over a diagnostic of the test's own.
- [`cargo-cgp-rustc-builder-mistakes/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-builder-mistakes/tests):
  which impls `#[cgp_builder]` wrote, and which bounds of an impl set a type, also for a composite
  with two chains.
- [`cargo-cgp-rustc-bodies/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-bodies/tests):
  the calls at a place and their order.
- `tests/ui/lowering/undeclared-dependency/`: the `cgp_builder` fixtures.

## Source

- [`cargo-cgp-rustc-builder-mistakes`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-builder-mistakes):
  the readers that answer the facts of this decision alone. Those that it shares with the undeclared
  traits are in other [reader crates](../architecture.md#the-reader-crates).
- [`cargo-cgp-builder-mistakes`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-builder-mistakes):
  the class, its wording, its code, the decision, and the stage.
