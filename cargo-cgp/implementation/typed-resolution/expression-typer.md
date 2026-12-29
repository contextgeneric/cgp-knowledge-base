# The expression typer

The expression typer, `ExprTyper`, gives the type of an expression without type checking. A call's
arguments then fix its callee's parameters, and a parameter that the call does not fix becomes a
placeholder. The [anchors at a call](call-site.md) read a failing call this way. The readers behind
the decisions on [undeclared traits](../reshapes/undeclared-traits.md) and [body
mistakes](../reshapes/body-mistakes.md) read their expressions through it too. The fixtures cited
here are under [`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui).

## Reading without type checking

The typer reads only HIR and the queries the failing code already cached (`type_of`, `fn_sig`,
`generics_of`). `tcx.typeck` would answer every question, but it could check a body not yet checked
and emit. On the streaming path that emission
[re-enters rustc's diagnostic lock](../panic-hazards.md#re-entering-the-diagnostic-context-lock-was-already-held),
which panics on one thread and hangs under the parallel front end. So no reader forces it, for any
diagnostic.

## The shapes it reads

The typer gives the type that typeck would give the expression, before any coercion. A part it
cannot type becomes a fresh inference variable of its caller's context. The caller folds the
variable into a placeholder, or declines. The tests of `cargo-cgp-rustc-exprs` compare each type
that the typer reads whole with typeck's, in `check_type`, so a new shape gets a case there. The
typer reads these shapes:

- **A binding:** its `let`'s annotation or initializer, its parameter's written type, or the
  tuple-struct or tuple-variant pattern that binds it (`Err(remainder)`). A `ref` binding takes a
  reference to that type.
- **A path or a struct literal:** its ADT, with the arguments the path writes. An argument the path
  leaves out comes from the literal's field values, or stays a variable. It never takes the
  parameter's default, since typeck infers it. A path to a const or a static without generics gives
  the item's type.
- **A literal:** its type when the literal alone fixes it, as for `"a"`, `true`, or `1_u32`. An
  unsuffixed number is not read.
- **A call by path:** its callee's declared output, normalized, with the turbofish and the arguments
  unified into the callee's parameters. So `Err::<u32, _>(ConfigError { line: 3 })` reads as
  `Result<u32, ConfigError>`.
- **Other shapes:** a reference, the dereference of a reference or a `Box`, a tuple, an array, a
  repeat expression, a block, and the `T` of a `Result<T, E>` or `Option<T>` that a `?` unwraps.

**These common expressions give no type:**

- a field access, as `config.amount`, and an index, as `list[0]`
- the variable of a `for` loop, and a binding of a `match` arm or a `let` whose pattern is no
  tuple struct or tuple variant, as in `let (x, y) = pair`
- the parameter of a closure that writes no type for it
- a method that the receiver reaches through `Deref`, as `list.first()` on a `Vec`
- an operator, a comparison, a cast, an `if`, and a `match`

As an argument, such an expression leaves the parameter that it would fix
[unknown](#unknown-parameters), so a chain shows `CanPay<_>`. As the receiver of the failing call,
it keeps the anchors at a call from reading the call. The code around a closure's parameter or an
unsuffixed number decides its type, which only the type checker can follow. The other forms are
gaps that the typer could fill.

## Calls through a name

**A method call or a type-relative call is read through its candidates,** in nearly the order of
[the compiler's own lookup](#known-issues). The candidates are the inherent impls' functions of
the name, a primitive's such as `str`'s included, then the functions of the traits in scope at the
call:

- **The receiver** of a method call must be read whole. It is tried by value, then behind `&` and
  `&mut`, at each step of dereferencing it through references.
- **A trait's function** applies when its `self` input takes the receiver and the trait holds for
  its `Self`.
- **The turbofish** of a method call fixes the candidate's own type parameters, so
  `raw.parse::<u16>()` reads as `Result<u16, ParseIntError>`. A candidate with another number of
  them does not apply.
- **The output** of a candidate is normalized in a fresh inference context. A candidate whose output
  keeps an unknown part, or does not reduce, does not apply.

A type-relative call is read only where its path writes the arguments of a generic type, so
`Vec::<u8>::new()` has a type and `Vec::new()` has none.

The first applicable candidates decide, and they must agree: candidates whose outputs differ give no
type. Of two traits in scope that declare `make`, only `MakeApp` holds for `AppFactory`, so
`AppFactory.make()` reads as `App`
(`tests/ui/hidden/unsatisfied-dependency/shared_method_name_feeds_call.rs`). The same lookup types a
builder chain (`App::builder().build_config()`) and a chain of data operations.

## Parameters by signature unification

The unification assumes **no calling convention**, and a change must not add one. Reading "the first
argument's `PhantomData` tag" would work for handlers and fail every other consumer. CGP does not
prescribe how a method relates its arguments to its trait's parameters. The method's declared
signature always records where each parameter appears. The reader therefore runs a small copy of
inference: fresh variables for the method's item, `Self` pinned to the context, and each argument
the call writes unified with its declared input. The same mechanism serves both idioms:

- **A tag:** `PhantomData::<Prog<…>>` against `_tag: PhantomData<Code>` binds `Code`.
- **A value:** `app.format_pair((1_u32, 2_u64))` against `value: T` binds `T = (u32, u64)`
  (`tests/ui/hidden/unsatisfied-dependency/generic_consumer_use_site.rs`).

Each argument takes the type the typer reads, and an argument that the typer does not read leaves
the parameters it would fix unknown. The typer's hand lowering declines a written type beyond its
small set rather than guess (`tests/ui/hidden/unsatisfied-dependency/call_site_written_shapes.rs`).
A reference to an array fills a slice-reference input as a slice, as the call's coercion makes it.
So `total(&[Shape::Circle(Circle)])` fills `items: &[T]` with `T = Shape`
(`tests/ui/data/extensible-data/auto_dispatch_missing_derive_generic_bound.rs`).

A **tuple literal** keeps its arity, and each element that the typer does not read becomes an
unknown. A provider often destructures its input on a tuple, and its impl then matches only a tuple.
Collapsing `(Vec::new(), Vec::new())` to one unknown would leave that impl unmatched and hide a
field its branch reads (`tests/ui/hidden/unsatisfied-dependency/call_site_tuple_input.rs`).

**The reader that names an undeclared trait's arguments reads one shape more** (`argument_ty`): a
function parameter whose written type the typer does not lower, such as a type parameter. It takes
the type from the enclosing function's signature.

## Unknown parameters

An anchor does not invent what the call does not write. Each unconstrained parameter of its seed
becomes a rigid placeholder, which unifies with nothing concrete. The placeholders come from
`unknowns.rs` in `cargo-cgp-rustc-solver`. One can also cross between the walk's fresh inference
contexts, which an inference variable cannot. [The walk](walk.md) treats it as unknown in both
directions:

- **It descends through a bound that mentions one,** since a parameter-dependent bound can lead to
  parameter-independent needs. `HandleName`'s `Self: HasName` does not mention the input at all.
- **It never reports a leaf that carries one.** `_: Send` would be a requirement nobody can act on.
  A failure whose every leaf depends on the unknown declines
  (`tests/ui/checks/check-trait-failure/use-site/generic_consumer_unwritten_arg.rs`).

A seed whose trait has a const parameter declines, because this recovery cannot supply one.

A placeholder prints as `_`, on its own and in a tuple (`((_, _), _)`) or a list of CGP. Inside
another type it [prints as the compiler writes it](#known-issues).

## Known issues

- **A trait's method is read in place of the type's own.** Severity: medium. Confidence:
  confirmed. For a receiver `&Config`, where `Config` has a method `port` and a trait in scope
  declares another one, the typer takes the trait's. The compiler takes the method of `Config`.
  The call then gets another type, and the message names a cause that the program does not have.
  The typer collects the inherent methods of one step of dereferencing at a time, and the compiler
  those of all steps before it tries the traits. It also counts a private inherent method. A fix
  starts in `method_ty`, in `cargo-cgp-rustc-exprs`.
- **An unknown part of a type prints as `!2`.** Severity: medium. Confidence: confirmed. The call
  `app.pay(&Wrap(5))` gives a chain with `CanPay<Wrap<!2>>`, where a reader expects
  `CanPay<Wrap<_>>`. `render_ty`, in `cargo-cgp-rustc-render`, replaces a placeholder on its own,
  in a tuple, and in a list of CGP, and leaves any other type to rustc's printer.
- **Two unknown types can become one placeholder.** Severity: low. Confidence: likely. A
  placeholder has the number of its inference variable. A `where` clause that holds one from the
  call can also hold a variable of the matched impl, which has a number of its own context. Where
  the two numbers agree, both read as one type, so a header such as `(T, T)` could match where it
  should not. No program is known that shows it. A fix would number from above the largest
  placeholder that the value holds, in `unknowns_to_placeholders` of `cargo-cgp-rustc-solver`.
