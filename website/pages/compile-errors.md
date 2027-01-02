# The compile-errors page

The compile-errors page explains each kind of error that the compiler reports after the macros have
run. It is the public form of the internal error catalog, for a reader with an error in front of
them.

- **URL:** <https://contextgeneric.dev/docs/reference/errors>
- **Source:** [docs/reference/errors.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/docs/reference/errors.md)
- **Status:** Current
- **How it was made:** as for the [Reference](reference.md)

## The page's job

The page turns the class documents under [cgp/errors/](../../cgp/errors/README.md) into one page,
because one public page per class would be a category no reader scans. It owns the question of how
to trace an error. It has these parts:

- **A lookup table** keyed on what a reader has in front of them: a `rustc` code and a message
  shape, as stable Rust prints it. It stands before the first code, which therefore starts after
  about 1,100 words, because a reader comes with an error and looks for its row. It is the short
  form of [the classes by code](../../cgp/errors/README.md#the-classes-by-code).
- **The difference between a checked and a hidden error,** stated once near the top.
- **One section per class,** or one part of a section for a class whose mistakes other classes
  share. It has the mistake in code or in words, the message of `cargo cgp check`, the sign in the
  output of plain `cargo check`, and the fix.
- ***The `[CGP-Exxx]` codes*,** at the end: what a code in a headline and one in the tree mark. The
  entry for each code is on [`cargo-cgp`'s error-codes page](tooling.md), because the internal
  catalog that defines them cannot be linked.

A detail that concerns one construct is on that construct's page, under *Errors*. The construct
pages link the sections here that concern several constructs.

## What to keep

- **The checked route and the method-call route to one mistake appear together.** They give the same
  headline, chain, and `help` under different compiler codes, which is the page's main
  demonstration.
- ***Using something you did not declare*** collects the mistakes of a first week: the [undeclared
  dependency](../../cgp/errors/lowering/undeclared-dependency.md) and [wrong component
  half](../../cgp/errors/lowering/wrong-component-half.md) classes.
- **The page's wiring block compiles without a check,** as the page says in bold, because leaving
  the check out moves the error.
- **The headings keep their anchors.** The pages of `cargo-cgp` and several reference and concept
  pages link them.

## Checks

- **Rerun the program to change a quote,** and never edit quoted output. A shortened quote leaves
  out whole lines, and the page says so near its top.
- **Compile the page's programs.** Each quoted message has a complete program among the fixtures
  `errors_*.rs` under `tests/compile_fail/reference/` of the [`example-code`
  crate](../site.md#the-example-code-crate). To take its message again, run `cargo cgp check` on the
  fixture as the `src/main.rs` of a package. The quoted line numbers are those of the fixture.
  [`tests/reference/errors.rs`](https://github.com/contextgeneric/contextgeneric.dev/blob/main/example-code/tests/reference/errors.rs)
  lists the fixtures by section, and holds the program that compiles. The merged failure is the
  [capture-only program](../site.md#the-example-code-crate) `shared_missing_name.rs`.
- **Change the page and [`cargo-cgp`'s pages](tooling.md) with the catalog,** when a class or a code
  is added.
