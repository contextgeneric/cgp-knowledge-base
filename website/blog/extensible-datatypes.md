# The extensible data types series

The four posts that announced CGP v0.4.2's extensible records and variants: builders, interpreters,
and the internals of each half.

- **Release:** [v0.4.2](../../releases/v0-4-2.md)
- **Status:** Historical, all four
- **Notices:** each post opens with a link to the current material, the sanctioned edit, as
  [projects/cgp-examples.md](../projects/cgp-examples.md#the-source-posts) lists

| Part | URL | Published | Tags |
| --- | --- | --- | --- |
| 1, builders | <https://contextgeneric.dev/blog/extensible-datatypes-part-1> | 2025-07-07 | `release`, `deepdive` |
| 2, interpreters | <https://contextgeneric.dev/blog/extensible-datatypes-part-2> | 2025-07-09 | `deepdive` |
| 3, implementing records | <https://contextgeneric.dev/blog/extensible-datatypes-part-3> | 2025-07-12 | `deepdive` |
| 4, implementing variants | <https://contextgeneric.dev/blog/extensible-datatypes-part-4> | 2025-07-30 | `deepdive` |

## Shared drift

All four parts use the inside-out provider form, `#[cgp_context]`, and `UseDelegate` tables, among
[the breaking changes](README.md#reading-the-drift-at-a-glance) that the catalog explains. These
changes affect the series as a whole:

- **The separate derives are now
  [`#[derive(CgpData)]`](../../cgp/reference/derives/derive_cgp_data.md),** added in v0.5.0.
  `HasFields`, `BuildField`, `FromVariant`, and `ExtractField` still work alone.
- **The generated partial types took a prefix** in v0.5.0, so `PartialPerson`, `PartialShape`, and
  `PartialRefShape` are `__PartialPerson`, `__PartialShape`, and `__PartialRefShape`.
- **The "future extensions" have shipped.** Defaults, overriding, the optional builder, and the
  `IsOptional` marker arrived in v0.5.0, in [optional
  fields](../../cgp/reference/traits/optional_fields.md).

## Part 1, builders

The post opens on upcasting, downcasting, and merging structs. It then grows an ordinary `App::new`
until the conventional builder fails, because a builder is tied to one target struct, and replaces
it with one `Handler` provider per subsystem, merged by `BuildAndMergeOutputs`.

- **Current source:** the [application builder example](../../examples/application-builder.md) and
  [extensible records](../../cgp/concepts/extensible-records.md). The code lives on in cgp-examples'
  [`builder` crate](../../projects/cgp-examples/builder/README.md#where-the-blog-posts-code-lives).
- **Its own drift:** configuration is read through `#[cgp_auto_getter]` traits, where
  [`#[implicit]`](../../cgp/reference/attributes/implicit.md) arguments are now used, and
  `CanRaiseAsyncError` was removed in v0.5.0.
- **Worth reusing:** the motivation, that a builder cannot be extended without editing it.

## Part 2, interpreters

The post argues that the visitor pattern is closed for extension, with `serde`'s `Visitor` as the
case. It then solves the expression problem with one struct per operator and one `Computer` provider
per evaluation step, adds a conversion to Lisp as a second operation, and extends the language
without changing the evaluators.

- **Current source:** the [expression interpreter example](../../examples/expression-interpreter.md)
  and [extensible variants](../../cgp/concepts/extensible-variants.md). The code lives on in
  cgp-examples' [`expression`
  crate](../../projects/cgp-examples/expression/README.md#where-the-blog-posts-code-lives).
- **Do not copy its wiring blocks.** Several mix an earlier `Expr` name with `MathExpr`.
- **Still right:** `BinarySubExpression` reads fields of the *input*, so a getter trait is the
  correct tool there.
- **Worth reusing:** the `serde::Visitor` argument, which needs no CGP syntax, and the point that
  lazy wiring lets an extended language skip an operation without `unimplemented!()`.

## Part 3, implementing records

The post builds the record machinery up from `HasField`: partial records with `MapType` markers,
`BuildField` and `FinalizeBuild`, merging with `CanBuildFrom`, and the builder dispatchers.

- **Current source:** [extensible records](../../cgp/concepts/extensible-records.md) and the trait
  references. The post's signatures are close enough to current ones to pass for reference
  documentation, so take none from it.
- **Its own drift:** `BuildField` is a blanket impl over `UpdateField` since v0.5.0.
- **Its typo:** a `build_from` walkthrough labels an `Employee` as `// Person`.
- **Worth reusing:** the constraint-propagation argument. Rust has no constraint kinds, so two
  generic functions with row constraints cannot compose into a third that inherits both. CGP
  represents functions as types, whose constraints are inferred at use. It is the sharpest statement
  of why CGP represents computations as types, and explains [higher-order
  providers](../../cgp/concepts/higher-order-providers.md). The trick of hiding a constraint behind
  a `DelegateComponent` impl explains [aggregate
  providers](../../cgp/concepts/aggregate-providers.md).

## Part 4, implementing variants

The post carries part 3 over to enums: `Void` for an extracted variant, `ExtractField` returning a
remainder, and a remainder whose type becomes uninhabited, so a match is exhaustive without
`unreachable!()`. It then builds the casts and the monadic visitor dispatchers.

- **Current source:** [extensible variants](../../cgp/concepts/extensible-variants.md),
  [dispatching](../../cgp/concepts/dispatching.md), and [monadic
  handlers](../../cgp/concepts/monadic-handlers.md).
- **Its own drift:** the mutable and tuple-input matchers and `AsyncComputer` arrived in v0.5.0. The
  proposed `#[cgp_dispatch]` shipped as
  [`#[cgp_auto_dispatch]`](../../cgp/reference/macros/cgp_auto_dispatch.md). v0.9.0 renamed the
  monad that it calls `OkMonadic`, as [monad
  providers](../../cgp/reference/providers/monad_providers.md) gives.
- **Its typo:** an impl for `PartialRefShape` names its `Remainder` as `PartialShape`.
- **The promised fifth part,** on the computation hierarchy, was never written.
  [Handlers](../../cgp/concepts/handlers.md) is the material it would come from.
- **Worth reusing:** the fictional `⸮` operator, the mirror of `?`, and the account of monads
  through `?` and `.await`.

## Maintaining it

Leave the posts alone, since they cross-reference one another and cannot be partly updated. When the
`builder` pages are written, part 1's notice gains a link to their index.
