# The compile-errors page

The compile-errors page consolidates the internal error catalog into one public page, organized by
whether the compiler hides or surfaces a mistake's cause.

- **URL:** <https://contextgeneric.dev/docs/reference/errors>
- **Source:** [docs/reference/errors.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/docs/reference/errors.md)
- **Status:** Current
- **How it was made:** as for the [Reference](reference.md)

## The page's job

The page turns the class documents under [cgp/errors/](../../cgp/errors/README.md) into one page,
because one public page per class would be a category no reader scans. It has these parts:

- **A lookup table** keyed on what a reader has in front of them: a `rustc` code and a message
  shape.
- **The catalog's hidden-versus-surfaced axis,** stated once near the top, under "Checked and hidden
  errors". It organizes the page.
- **One section per class:** the program, what the compiler reports, and what `cargo cgp check`
  makes of it.
- ***The `[CGP-Exxx]` codes*,** near the end: what a code in a headline and one in the root-cause
  tree mark. The per-code entries are on [`cargo-cgp`'s error-codes page](tooling.md), because the
  internal catalog that defines them cannot be linked.

## What to keep

- **The checked route and the method-call route to one mistake appear together.** They give the same
  headline, chain, and `help` under different compiler codes, which is the page's main
  demonstration.
- ***Using something you did not declare*** collects the mistakes of a first week: the [undeclared
  dependency](../../cgp/errors/lowering/undeclared-dependency.md) and [wrong component
  half](../../cgp/errors/lowering/wrong-component-half.md) classes.
- **The page's wiring block compiles without a check,** as the page says in bold, because leaving
  the check out moves the error.

## Checks

- **Rerun the program to change a quote,** and never edit quoted output.
- **Compile the page's program.** It is in
  [`tests/reference/errors.rs`](https://github.com/contextgeneric/contextgeneric.dev/blob/main/example-code/tests/reference/errors.rs),
  whose live module omits the `check_components!` that the crate adds elsewhere. Two fixtures under
  `tests/compile_fail/reference/`, `errors_the_fix_1.rs` and `errors_the_fix_2.rs`, pin the checked
  failure and the hidden one. The merged failure is the [capture-only
  program](../site.md#the-example-code-crate) `shared_missing_name.rs`.
- **Change the page and [`cargo-cgp`'s pages](tooling.md) with the catalog,** when a class or a code
  is added.

## What is owed

- Three classes are missing: a module type's [parameter
  mismatch](../../cgp/errors/lowering/module-type-parameters.md) and its
  [use](../../cgp/errors/lowering/module-type-uses.md), and a [dyn-incompatible generated
  trait](../../cgp/errors/lowering/dyn-incompatible-trait.md).
