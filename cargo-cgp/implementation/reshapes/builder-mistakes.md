# Builder mistakes

A `#[cgp_builder]` body that calls its steps in an order the chain does not allow is reworded over
the steps.

**A composite step called out of order (`[CGP-E072]`)** is an `E0599` in an impl that
`#[cgp_builder]` lowered. The `#[use_builder]` chain becomes the impl's `where` clauses, such as
`Self: BuildConfig<Output = WithConfig>` and `WithConfig: BuildDatabase<Output = Built>`. So a call
of `build_database` on `self` fails. The decision looks for a clause that bounds some type by the
called method's trait. It pairs that clause with one that makes the type a builder step's `Output`.
That step is the one to call first
(`tests/ui/lowering/undeclared-dependency/cgp_builder_body_out_of_order.rs`,
`tests/ui/lowering/undeclared-dependency/cgp_builder_body_skips_a_step.rs`). A step that the chains
lack leaves the decision without a pair. Its `E0599` keeps rustc's wording
(`tests/ui/lowering/undeclared-dependency/cgp_builder_body_undeclared_step.rs`). The called method's
trait must carry a builder-step marker. A composite's own `where` clause can bound an output by
another trait, whose method is not a step
(`tests/ui/lowering/undeclared-dependency/cgp_builder_where_bound_called_on_self.rs`). The macro is
read from the impl's span, so an impl of the same shape written by hand keeps rustc's error
(`tests/ui/lowering/undeclared-dependency/hand_written_composite_out_of_order.rs`). The macro is
known by its definition, so a body under a renamed import of `#[cgp_builder]` gets the report too
(`tests/ui/lowering/undeclared-dependency/cgp_builder_under_renamed_macro.rs`). A step counts as
called where the body passes it on, as in `map(Self::build_database)`
(`tests/ui/lowering/undeclared-dependency/cgp_builder_steps_called_in_other_forms.rs`).

**The first pair decides,** over every step of the called name and in the order of the impl's
clauses. A composite's own `where` clause comes before its chain there. So a bound on an output by
the called step gives a report that names the step as its own producer
(`tests/ui/lowering/undeclared-dependency/cgp_builder_where_bounds_name_outputs.rs`). No step
of a chain has `Self` as its output, so a repeated first step keeps rustc's error
(`tests/ui/lowering/undeclared-dependency/cgp_builder_body_repeats_a_step.rs`). The composite's own
`where` clause can name such an output, though. The repeated step then gets a report on
`__Context__` (`tests/ui/lowering/undeclared-dependency/cgp_builder_where_bound_gives_self.rs`).
With two chains, the pair can belong to the chain of another branch
(`tests/ui/lowering/undeclared-dependency/cgp_builder_body_with_two_chains.rs`). Of several calls at
one place, the last one counts
(`tests/ui/lowering/undeclared-dependency/cgp_builder_steps_by_one_macro.rs`).

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-builder-mistakes/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-builder-mistakes/tests):
  the wording. The decision runs over a program given as lists, and the stage over a diagnostic of
  the test's own.
- [`cargo-cgp-rustc-builder-mistakes/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-builder-mistakes/tests):
  which impls `#[cgp_builder]` wrote, which traits give a type in an impl's bounds, and the order of
  a composite's bounds.
- [`cargo-cgp-rustc-bodies/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-bodies/tests):
  the calls at a place and their order.
- `tests/ui/lowering/undeclared-dependency/`: the `cgp_builder` fixtures.

## Source

- [`cargo-cgp-rustc-builder-mistakes`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-builder-mistakes):
  the readers that answer the facts of this decision alone. Those that it shares with the undeclared
  traits are in other [reader crates](../architecture.md#the-reader-crates).
- [`cargo-cgp-builder-mistakes`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-builder-mistakes):
  the class, its wording, its code, the decision, and the stage.
