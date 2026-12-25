# Builder mistakes

A `#[cgp_builder]` body that calls its steps in an order the chain does not allow is reworded over
the steps.

**A composite step called out of order (`[CGP-E072]`)** is an `E0599` in an impl that
`#[cgp_builder]` lowered. The `#[use_builder]` chain becomes the impl's `where` clauses, such as
`Self: BuildConfig<Output = WithConfig>` and `WithConfig: BuildDatabase<Output = Built>`. So a call
of `build_database` on `self` fails. The detector looks for a clause that bounds some type by the
called method's trait. It pairs that clause with one that makes the type a builder step's `Output`.
That step is the one to call first
(`tests/ui/lowering/undeclared-dependency/cgp_builder_body_out_of_order.rs`,
`tests/ui/lowering/undeclared-dependency/cgp_builder_body_skips_a_step.rs`). A step that the chains
lack leaves the detector without a pair. Its `E0599` keeps rustc's wording
(`tests/ui/lowering/undeclared-dependency/cgp_builder_body_undeclared_step.rs`). The called method's
trait must carry a builder-step marker. A composite's own `where` clause can bound an output by
another trait, whose method is not a step
(`tests/ui/lowering/undeclared-dependency/cgp_builder_where_bound_called_on_self.rs`). The macro is
read from the impl's span, so an impl of the same shape written by hand keeps rustc's error
(`tests/ui/lowering/undeclared-dependency/hand_written_composite_out_of_order.rs`).

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-builder-mistakes/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-builder-mistakes/tests):
  the wording.
- `tests/ui/lowering/undeclared-dependency/`: the `cgp_builder` fixtures.

## Source

- [`detect/undeclared.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/detect/undeclared.rs):
  the detector, beside the readers for the undeclared traits.
- [`cargo-cgp-builder-mistakes`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-builder-mistakes):
  the class, its wording, and its code.
