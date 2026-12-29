# Undeclared traits

The error of a body that calls an undeclared trait, on the context or on an inner provider, is
reworded over the missing declaration.

A CGP macro lowers a body into an impl over a generated context, and only declared dependencies
become bounds on it. So each kind of declaration has its own code (the
[undeclared dependency](../../../cgp/errors/lowering/undeclared-dependency.md) class). The two
reshapes here keep the caret rustc chose. [Undeclared requirements](undeclared-requirements.md)
covers an abstract type and a component's requirement, and [Builder mistakes](builder-mistakes.md) a
composite's steps.

**An undeclared trait (`[CGP-E030]`)** fails with an `E0599`, as `self.method(…)` or
`Self::method(…)`. The decision confirms that the call sits in an impl that a `#[cgp_fn]`,
`#[cgp_impl]`, or `#[cgp_module]` lowered, over a bare type-parameter context. It walks up from the
call's body owner, since an impl's item span does not reliably cover the call. The walk goes through
closures and `async` blocks to the function that holds the call, which has to be the impl's own. A
function declared inside it cannot use the impl's parameters, also where one of its own has the name
of the context
(`tests/ui/lowering/undeclared-dependency/undeclared_calls_in_nested_fn_with_context_name.rs`). The
macro is read from the impl's spans, since the explicit-context form of `#[cgp_impl]` declares no
reserved `__Context__`. The macro is known by its definition, so an import under another name
changes nothing
(`tests/ui/lowering/undeclared-dependency/undeclared_items_under_renamed_macros.rs`). The decision
also confirms that the call is on that context, names a function of a CGP consumer or blanket trait,
and that no bound of the impl on the context names the trait yet. A bound on another type, as
`where Friend: CanGreet`, declares nothing for the context
(`tests/ui/lowering/undeclared-dependency/undeclared_trait_bounded_on_another_type.rs`). A
hand-written impl, with or without `#[cgp_provider]`, takes neither `#[uses]` nor `#[use_provider]`,
so it keeps rustc's error
(`tests/ui/lowering/undeclared-dependency/undeclared_calls_in_plain_impls.rs`).

- **A call on any other type is left alone,** since `#[uses]` cannot bound it. rustc's own error
  names the type of the receiver, which its type check found, so the stage passes that type to the
  decision. It stands in the text of the method-bounds message, and in the argument `ty` of the
  Fluent one. The compiler looks for a method through references and pointers, so the stage reads
  the type behind each `&`, `Box`, `Rc`, `Arc`, and `Pin`
  (`tests/ui/lowering/undeclared-dependency/undeclared_calls_behind_pointers.rs`). That type has to
  be the context's parameter by name. The guard of a `RefCell` or a `Mutex` is not looked through
  (`tests/ui/lowering/undeclared-dependency/undeclared_call_through_guard.rs`). However the body
  reaches the context, the call is recognized: through a clone, a reborrow, or a closure's parameter
  (`tests/ui/lowering/undeclared-dependency/undeclared_uses_trait_receivers_in_impl.rs`). A
  `String`, a clone of another parameter, and an `Option` of the context keep rustc's error, without
  [its suggestion of a call that lacks the context](../emitter/dropped-suggestions.md#calls-without-the-context)
  (`tests/ui/lowering/undeclared-dependency/undeclared_calls_on_unread_receivers.rs`).
- **A function that is passed on as a value** counts as a call without arguments, as
  `Self::raise_error` in `.map_err(Self::raise_error)`. The trait's parameters then stay named
  (`tests/ui/lowering/undeclared-dependency/undeclared_trait_passed_as_function.rs`). The same holds
  for an inner provider's. A constant, as `Self::LIMIT`, keeps rustc's error, since the search for
  the trait looks for functions alone
  (`tests/ui/lowering/undeclared-dependency/undeclared_trait_constant.rs`).
- **A call by the trait's own path,** as `CanGreet::greet(self)`, is no `E0599`. rustc reports the
  bound `__Context__: CanGreet` as an `E0277`, which the stage does not take
  (`tests/ui/lowering/undeclared-dependency/undeclared_trait_called_by_its_own_path.rs`).
- **When several traits share the method,** those in scope at the call count, or all of them when
  none is. The compiler records them for a method call and for a path. An import under another name,
  one without a name (`as _`), and one inside the function count too
  (`tests/ui/lowering/undeclared-dependency/undeclared_items_chosen_by_scope.rs`). Of these, the one
  whose definition the diagnostic's notes touch is taken. Without such a note, a consumer trait
  comes first.
- **When several calls share the caret,** as a macro can write them, rustc reports each, and the
  type in its message says whether that one is on the context
  (`tests/ui/lowering/undeclared-dependency/undeclared_calls_by_one_macro.rs`). The help takes its
  arguments from the call whose receiver an annotation or a signature declares as the context. Next
  comes one without a declaration, and of two that are alike the last.
- **The help writes the trait with the arguments the call fixes,** by unifying
  [what can be read without typeck](../typed-resolution/expression-typer.md). A parameter left
  unknown, or holding a lifetime or a generic parameter, stays named for the reader to replace, and
  a trait with a lifetime or const parameter gets no help. The compiler prints the bound, so a last
  argument that equals its parameter's default is left out
  (`tests/ui/lowering/undeclared-dependency/undeclared_trait_default_parameter.rs`). A call by a
  path, as `Self::format(self, 1)`, writes the receiver among its arguments, and a method call does
  not (`tests/ui/lowering/undeclared-dependency/undeclared_trait_called_by_path.rs`).
- **The header names the bound that the help writes,** when the call fixes every argument. Two calls
  that need one trait with other arguments then have other headers
  (`tests/ui/lowering/undeclared-dependency/undeclared_calls_with_other_arguments_on_one_line.rs`).
  Where a parameter stays for the reader to replace, or no help is written, the header names the
  trait alone. Two calls on one line can then read alike, and one `[CGP-E030]` marks both places.
- **The message writes the trait by the module's own name for it,** which a `use … as` or a glob can
  give (`tests/ui/lowering/undeclared-dependency/undeclared_items_under_imported_names.rs`). The
  tool reads that name from the declarations and the `use` items of the module around the impl. It
  goes through each module once, so it can miss a name behind two globs. In a module without a name
  for the trait, the bound has the name on the shortest public path, which a re-export can change
  (`tests/ui/lowering/undeclared-dependency/undeclared_trait_reexported_name.rs`). A header that
  names the trait alone then has the name of the declaration.
- **The help needs the name in scope.** Without a name of the module's, the help stays only where a
  block around the definition brings the bound's name into scope, as a function does that holds a
  `#[cgp_fn]`. An import under another name does not
  (`tests/ui/lowering/undeclared-dependency/undeclared_trait_imported_inside_function.rs`).
- **The help leaves out what the impl itself provides.** In a provider of `Runner`, `self.start()`
  asks the context for the component that the provider serves. With `#[uses(CanRun)]`, a context
  that wires the provider would lead back to it, as a `[CGP-E020]` at its check. The decision
  compares the trait and the arguments of the impl's header with those that the call fixes, and
  gives no help when all agree. A call for another type keeps it, since another provider can serve
  that. So does one that leaves an argument open, though its type can be the header's own
  (`tests/ui/lowering/undeclared-dependency/undeclared_calls_of_own_trait.rs`). For a context that
  implements the trait by hand and calls the provider, the help would have been right, and the
  header still names the trait.
- **A trailing `[T]: Sized` cascade is left,** for the reason given at [the `?`
  cascade](../emitter/dropped-suggestions.md#question-mark-cascades).

**An unimported inner provider (`[CGP-E031]`)** is `InnerCalculator::area(self)` on a parameter with
no bound, in an impl a CGP macro lowered. rustc's `E0599` leaks `__Context__` and offers the
consumer trait, the wrong fix for a higher-order provider. The stage takes only the
unbounded-type-parameter shape. That shape is reported during typeck, where the queries are cached,
unlike the resolution-class `E0599`. Its main message is a Fluent one, so it is recognized by its
plain-string help.

**An inner provider is a parameter of the provider's own type,** as `Inner` is in `Scaled<Inner>`.
One that the component alone takes is the type of a value, and needs an ordinary bound, which rustc
suggests (`tests/ui/lowering/undeclared-dependency/missing_use_provider_component_parameter.rs`). A
parameter of a function inside the impl, or of a module's function, is none of the impl's, so no
attribute can bound it (`tests/ui/lowering/undeclared-dependency/undeclared_calls_in_nested_fn.rs`).
Nothing tells the two kinds apart in two places, so a value's parameter gets a wrong `[CGP-E031]`
there: in the impl of a `#[cgp_fn]`
(`tests/ui/lowering/undeclared-dependency/missing_use_provider_value_parameter_in_fn.rs`), and where
the provider's own type names the component's parameter
(`tests/ui/lowering/undeclared-dependency/missing_use_provider_value_parameter_of_provider.rs`).

When several calls share the caret, the last one whose qualifier names a definition decides. The
provider trait to import is the enclosing impl's own when it declares the called function, and
otherwise the only provider trait that does, or the only one of several that is in scope at the
call. The help writes it by the name
that the module has for it, or else by that of its declaration
(`tests/ui/lowering/undeclared-dependency/missing_use_provider_reexported_names.rs`).

Both decisions [ask the compiler through facts](../architecture.md#the-compilers-context). A fact
that needs the call's expressions takes the call's identity, an abstract type, so the arguments and
the receiver are read only once a decision asks for them.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-undeclared-traits/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-undeclared-traits/tests):
  each mistake's wording, and when its report has a `help`. The decisions run over a program given
  as lists, and the stages over a diagnostic of the test's own.
- [`cargo-cgp-rustc-undeclared-traits/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-undeclared-traits/tests):
  what the compiler answers about the receiver and the arguments of a call and about a trait.
- [`cargo-cgp-rustc-bodies/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-bodies/tests)
  and [`cargo-cgp-rustc-method-traits/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-method-traits/tests):
  the calls at a place, and the traits that a method's name can mean.
- [`cargo-cgp-rustc-macro-impls/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-macro-impls/tests):
  which impls come from a definition that takes `#[uses]`, over the impls of each macro and by hand.
- `tests/ui/lowering/undeclared-dependency/`: the class, end to end.

## Source

- [`cargo-cgp-undeclared-traits`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-undeclared-traits):
  the classes, their wording, their codes, the decisions, and the stages.
- [`cargo-cgp-rustc-undeclared-traits`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-undeclared-traits):
  the readers that answer the facts of these decisions alone. Those that other decisions ask too are
  in other [reader crates](../architecture.md#the-reader-crates), such as `cargo-cgp-rustc-bodies`.
