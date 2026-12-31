# Builder functions: implementation

`#[builder]` adds a step to a function of `#[cgp_fn]` or `#[cgp_module]`, and `#[cgp_builder]`
chains steps into a composite. Both write a trait with a blanket impl over the partial record. The
references of [`#[builder]`](../../reference/attributes/builder.md),
[`#[use_builder]`](../../reference/attributes/use_builder.md),
[`#[cgp_builder]`](../../reference/macros/cgp_builder.md), and
[`#[finalize]`](../../reference/attributes/finalize.md) have the syntax, the refused forms, and
the expansions.

The code is in several directories under `cgp-macro-core/src/types/`. `cgp_fn/builder_items.rs`
writes a step for both macros, `builder/return_shape.rs` reads the return type of a step and of a
composite, `cgp_builder/` has the composite, and `attributes/builder.rs` the three attributes. The
macros consume these attributes, and `cgp-macro` does not export them, so rustc knows them nowhere
else.

## A step over its source

**A step is a second trait, and leaves the function's own trait alone.** The function stays
callable on any context, and the step's impl requires the function's trait on the partial record.
This one bound carries everything that the function needs into the step: its implicit arguments,
its `#[uses]`, and the bounds of its magic calls. So the macro has no rule on the order of the
steps. A function that reads a field asks for `HasField`, which a partial record has only once the
field is set.

**The next partial record is the impl parameter `__Output__`.** The macro cannot name the type,
since it does not see the record. The insertion's bound has it as its `Output`, and so fixes it.

The receiver of the function decides how the step calls it and where the value goes:

| Function takes | The step calls it with | The value is inserted into |
| --- | --- | --- |
| `&self` | `&__context__` | the partial record |
| `&mut self` | `&mut __context__` | the partial record |
| no receiver | no context, on the finished type | `<__Context__ as HasBuilder>::builder()` |

- **The arguments get new names,** `__arg0__` and so on, since an argument may be any pattern and
  the step only passes it on. The pattern then binds in the function's own impl.
- **The value's type stands in a bound of the step's impl.** It can name only what the impl has in
  scope, which excludes an elided lifetime, and in a module also a parameter of the function
  itself.
- **The step repeats what the function's trait asks of its user.** The bound on the function's trait
  implies only what that trait asks of `Self`. The step's trait and impl therefore take the
  `#[use_type]` imports and the predicates of `#[extend_where]`. They leave out the bounds of
  `#[extend]`, so a step does not know
  [the types that a supertrait declares](../../reference/attributes/builder.md#known-issues).
- **A marker is a supertrait of each generated trait,** such as `IsFieldBuilderStep<Tag>`. It
  holds for every type and adds no requirement. `cargo-cgp` recognizes a step by it, and learns
  the field, without a convention for names.

### The return shape

A step has to know whether to insert the whole value or the value inside a `Result`.
`ReturnShape::parse` decides it by the tokens, since a macro cannot resolve a type:

- **A path that ends in `Result` with two type arguments** is fallible. The step keeps the path as
  written and replaces the first argument, so `core::result::Result<T, E>` still works beside a
  local alias `Result<T>`.
- **A `Result` with another number of arguments** is refused, as `anyhow::Result<T>`. The step has
  to write the error type, and the alias hides it.
- **Everything else is a plain value.** An alias of another name for a `Result` belongs here,
  which is also the way to build a field that holds one. A `Result` in parentheses, or from a
  `$t:ty` fragment, is read as a plain value too, although it is not meant so.

## A step in a module

`#[cgp_module]` takes `#[builder]` off the function before it writes the method, and passes the
signature to the same `to_builder_items`. The function's trait is then the trait of the module,
which brings two differences:

- **A type of the module needs another name.** The function's signature has `Self::Report` for it,
  and the step's trait lacks that associated type. `RewriteModuleTypes::in_step_signatures`
  therefore writes `<Self as Reports>::Report`, also in the imports, the `#[generics]` bounds, and
  the predicates that the step repeats.
- **The trait of the module is sometimes a supertrait of the step.** An argument, an import, a
  `#[generics]` bound, or a predicate with such a type needs `Self: Reports` in the step's trait
  (`E0277` without it). So does the marker of a record step, which names the record. A field
  step's return type does not need it, since the trait has `Self::Output` in that place.

The step takes the module's `#[generics]` without their defaults, and the `#[cfg]` of its
function. Why it needs the fields of every function is in
[the module's reference](../../reference/macros/cgp_module.md#builder-steps).

## The chains of a composite

**A composite is generic over every record between its steps.** Each step's output is an impl
parameter, and one predicate for each step ties it to the one before, as
`WithConfig: BuildDatabase<Output = Built>`. `BuilderChains` checks the attributes once, so the
later functions can rely on at least one chain and on one last output for all.

**Two chains that begin with the same step need one parameter for its output.** With two, the impl
has the bounds `Self: BuildConfig<Output = A>` and `Self: BuildConfig<Output = B>`. Rust does not
conclude that `A` and `B` are one type, and the definition fails with an `E0284`.
`chain_step_names` therefore merges such steps:

- **The key of a step** is its input and the tokens of its trait's path, with the arguments.
  `BuildConfig` and `self::BuildConfig` are two keys, since the macro cannot resolve a path.
- **A name wins over a hidden one.** An unnamed step has a hidden name such as `__Chain0Step1__`
  until a merge. The last output counts as named, also as `__Last__`.
- **Two different names stay apart,** since they state two types. This form never compiles. The
  macro leaves the `E0284` to the compiler, by the
  [limit on checks](https://github.com/contextgeneric/cgp/blob/main/crates/macros/README.md#keep-the-macros-simple).
- **The passes repeat until nothing changes,** because a merge gives the next steps one input, and
  they may then merge as well.

The unit test
[`chain_predicates.rs`](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/builder_parsing/chain_predicates.rs)
compares the result with a model of this rule, for every shape of one or two chains of up to three
steps.

**An import is bound on every output.** `#[use_type(HasErrorType.Error)]` gives each parameter
`HasErrorType<Error = <Self as HasErrorType>::Error>`. The composite cannot see that a partial
record has the error type of its context, and `?` needs the two to be equal.

## The wrapper of `#[finalize]`

**The author's body runs in a `move` closure, or in an `async move` block.** A `return` or a `?`
in the body gives the last partial record or an error. Without the closure, a `return` would leave
the function, which returns the finished context (`E0308`). The closure has the type of the last
output, and the function then calls `finalize_build` on the result. An `async` block takes no
return type, so the type stands on the binding `__built__` as well.

**`Self::Target` is replaced only when it is the whole success type.** `finalize_target` compares
the tokens with `Self::Target` and writes `<Self as PartialData>::Target`. The trait has no
associated type `Target` of its own, so the name fails with an `E0220` inside another type, in
parentheses, or from a `$t:ty` fragment.

## What the macro cannot decide

**A step may return its input.** A trait by hand can do so, and so does a record step over a
struct without fields. The macro sees only the name of a step's trait, and never what the step
builds. Each of these composites is valid with such a step, so none is refused:

- chains whose steps do not build the same fields
- one name for two steps of a chain
- a last step in one chain that is an intermediate step in another
- `-> Self` under `#[finalize]` with a `self`

With ordinary steps, all four compile and fail at each call with the same `E0599`. On stable Rust,
its notes list only `&__PartialApp<..>` and `&mut __PartialApp<..>`, the other receivers that
rustc tries. Under `cargo cgp check`, whose compiler is newer, the first note has the cause, as an
equality between two partial records. The tool leaves the text as it is.

**The success type is not compared with the last output.** It becomes `type Output` as written. A
tuple around the last output is useful there, and the output of an earlier step is a mistake that
compiles, as [the reference](../../reference/macros/cgp_builder.md#checks-at-the-definition)
shows.

The fixture
[`builder_chains_diverge`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_chains_diverge.rs)
of `cargo-cgp` has the first of the four. No fixture has the other three, or two names on a shared
step. The errors of a body that calls its steps in another order are in the class
[undeclared dependency](../../errors/lowering/undeclared-dependency.md).
