# The expression typer

The expression typer gives the type of an expression without type checking, and a call's arguments
fix its callee's parameters through it. The [anchors at a call](call-site.md) read a failing call
this way, and so do the detectors of
[undeclared traits](../reshapes/undeclared-traits.md) and
[body mistakes](../reshapes/body-mistakes.md).

## What a call still knows

The anchor reads only HIR and the queries the failing code already cached (`type_of`, `fn_sig`,
`generics_of`). `tcx.typeck` would answer every question, but it could check a body not yet
checked and emit. On the streaming path that emission
[re-enters rustc's diagnostic lock](../rustc-diagnostic-internals.md#re-entering-the-diagnostic-context-lock-was-already-held),
which panics on one thread and hangs under the parallel front end, so the anchor never forces it,
for any diagnostic.

Every anchor that reads an expression's type reads it through one expression typer, `ExprTyper`.
The typer gives the type that typeck would give the expression, before any coercion. A part it
cannot type becomes a fresh inference variable of its caller's context, which the caller folds into
a placeholder or declines on. The typer reads these shapes:

- **A binding:** its `let`'s annotation or initializer, its parameter's written type, or the
  tuple-struct or tuple-variant pattern that binds it (`Err(remainder)`). A `ref` binding takes a
  reference to that type.
- **A path or a struct literal:** its ADT, with the arguments the path writes. An argument the path
  leaves out comes from the literal's field values, or stays a variable, never the parameter's
  default, since typeck infers it.
- **A call by path:** its callee's declared output, normalized, with the turbofish and the arguments
  unified into the callee's parameters. So `Err::<u32, _>(ConfigError { line: 3 })` reads as
  `Result<u32, ConfigError>`.
- **Other shapes:** a reference, the dereference of a reference or a `Box`, a tuple, an array, a
  repeat expression, a block, and the `T` of a `Result<T, E>` or `Option<T>` that a `?` unwraps.

**A method call or a type-relative call is read through its candidates,** as the compiler's own
lookup reads it. The candidates are the inherent impls' functions of the name, a primitive's such as
`str`'s included, then the functions of the traits in scope at the call. A method call's turbofish
fixes the candidate's own type parameters, so `raw.parse::<u16>()` reads as
`Result<u16, ParseIntError>`, and a candidate with another number of them does not apply. A method
call's receiver is tried by value, then behind `&` and `&mut`, at each step of dereferencing it
through references. A trait's function applies when its `self` input takes the receiver and the
trait holds for its `Self`. Each applicable candidate's output is normalized in a fresh inference
context. The first applicable candidates decide, and they must agree: candidates whose outputs
differ give no type. Of two traits in scope that declare `make`, only `MakeApp` holds for
`AppFactory`, so `AppFactory.make()` reads as `App`
([`shared_method_name_feeds_call`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/shared_method_name_feeds_call.rs)).
The same lookup types a builder chain (`App::builder().build_config()`) and a chain of data
operations.

## Parameters by signature unification

The anchor assumes **no calling convention**, and a change must not add one. Reading "the first
argument's `PhantomData` tag" would work for handlers, but CGP does not prescribe how a method
relates its arguments to its trait's parameters, and such a rule would fail every other consumer.
The method's declared signature always records where each parameter appears, so the anchor runs a
small copy of inference: fresh variables for the method's item, `Self` pinned to the context, and
each argument the call writes unified with its declared input. The same mechanism serves both
idioms:

- **A tag:** `PhantomData::<Prog<…>>` against `_tag: PhantomData<Code>` binds `Code`.
- **A value:** `app.format_pair((1_u32, 2_u64))` against `value: T` binds `T = (u32, u64)`
  ([`generic_consumer_use_site`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_consumer_use_site.rs)).

Each argument takes the type the typer reads, and an argument that the typer does not read leaves
the parameters it would fix unknown. The typer's hand lowering declines a written type beyond its
small set rather than guess
([`call_site_written_shapes`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/call_site_written_shapes.rs)).
A reference to an array fills a slice-reference input as a slice, as the call's coercion makes it.
So `total(&[Shape::Circle(Circle)])` fills `items: &[T]` with `T = Shape`
([`auto_dispatch_missing_derive_generic_bound`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_missing_derive_generic_bound.rs)).

A **tuple literal** is the one shape read partially: its arity is kept and each unwritten element
becomes an unknown. A provider often destructures its input on a tuple, and its impl matches only a
tuple, so collapsing `(Vec::new(), Vec::new())` to one unknown would leave the impl unmatched and
hide a field its branch reads
([`call_site_tuple_input`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/call_site_tuple_input.rs)).

## Unknown parameters

What the call does not write, the anchor does not invent. Each unconstrained parameter becomes a
rigid placeholder, because it unifies with nothing concrete and can cross between the walk's fresh
inference contexts, which an inference variable cannot. The walk treats it as unknown in both
directions:

- **It descends through a bound that mentions one,** since a parameter-dependent bound can lead to
  parameter-independent needs. `HandleName`'s `Self: HasName` does not mention the input at all.
- **It never reports a leaf that carries one.** `_: Send` would be a requirement nobody can act on. A
  failure whose every leaf depends on the unknown declines
  ([`generic_consumer_unwritten_arg`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/use-site/generic_consumer_unwritten_arg.rs)).

A placeholder prints as `_`, including one nested in a recovered tuple (`((_, _), _)`).

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- `tests/ui/hidden/unsatisfied-dependency/`: the shapes a call writes, and the unknown ones.
- `tests/ui/uncataloged/handle-error-bodies/` and `tests/ui/uncataloged/log-fields/`: the types that
  the body detectors read.

## Source

- [`resolve/query/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/resolve/query):
  the readers these anchors share with the class detectors: `expr_ty/`, the expression typer, whose
  files `typer.rs`, `binding.rs`, `call.rs`, and `method.rs` split it by shape; and the modules
  `lower.rs`, `unify_call_inputs.rs`, `binding.rs`, `local_body_exprs.rs`, and
  `traits_with_method.rs`.
