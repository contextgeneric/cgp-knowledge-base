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
call's body owner, since an impl's item span does not reliably cover the call. The macro is read
from the impl's spans, since the explicit-context form of `#[cgp_impl]` declares no reserved
`__Context__`. The macro is known by its definition, so an import under another name changes nothing
(`tests/ui/lowering/undeclared-dependency/undeclared_items_under_renamed_macros.rs`). The decision
also confirms that the call is on that context, names a function of a CGP consumer or blanket trait,
and that no bound of the impl on the context names the trait yet. A bound on another type, as
`where Friend: CanGreet`, declares nothing for the context
(`tests/ui/lowering/undeclared-dependency/undeclared_trait_bounded_on_another_type.rs`). A
hand-written impl, with or without `#[cgp_provider]`, takes neither `#[uses]` nor `#[use_provider]`,
so it keeps rustc's error
(`tests/ui/lowering/undeclared-dependency/undeclared_calls_in_plain_impls.rs`).

- **A call on any other parameter is left alone** where a signature or a `let`'s annotation gives
  the receiver's type, since `#[uses]` cannot bound it. A receiver without such a type is left in a
  `#[cgp_impl]` and taken for the context in a `#[cgp_fn]`
  (`tests/ui/lowering/undeclared-dependency/undeclared_uses_trait_receivers_in_fn.rs`).
- **A function that is passed on as a value** counts as a call without arguments, as
  `Self::raise_error` in `.map_err(Self::raise_error)`. The trait's parameters then stay named
  (`tests/ui/lowering/undeclared-dependency/undeclared_trait_passed_as_function.rs`). The same holds
  for an inner provider's. A constant, as `Self::LIMIT`, keeps rustc's error, since the search for
  the trait looks for functions alone
  (`tests/ui/lowering/undeclared-dependency/undeclared_trait_constant.rs`).
- **When several traits share the method,** the one whose definition the diagnostic's notes touch is
  taken. Without such a note, a consumer trait comes first.
- **When several calls share the caret,** as a macro can write them, the last one decides
  (`tests/ui/lowering/undeclared-dependency/undeclared_calls_by_one_macro.rs`).
- **The help writes the trait with the arguments the call fixes,** by unifying
  [what can be read without typeck](../typed-resolution/expression-typer.md). A parameter left
  unknown, or holding a lifetime or a generic parameter, stays named for the reader to replace, and
  a trait with a lifetime or const parameter gets no help. The compiler prints the bound, so a last
  argument that equals its parameter's default is left out
  (`tests/ui/lowering/undeclared-dependency/undeclared_trait_default_parameter.rs`). A trait of
  another crate has the name on the shortest public path to it, which a re-export can change
  (`tests/ui/lowering/undeclared-dependency/undeclared_trait_reexported_name.rs`). The help then
  names a trait that is not in scope when the program imports it by another name
  (`tests/ui/lowering/undeclared-dependency/undeclared_trait_two_public_names.rs`).
- **A trailing `[T]: Sized` cascade is left,** for the reason
  [the `?` stage](../emitter/dropped-suggestions.md#question-mark-cascades) gives.

**An unimported inner provider (`[CGP-E031]`)** is `InnerCalculator::area(self)` on a parameter with
no bound, in an impl a CGP macro lowered. rustc's `E0599` leaks `__Context__` and offers the
consumer trait, the wrong fix for a higher-order provider. The stage takes only the
unbounded-type-parameter shape, a component's own parameter included
(`tests/ui/lowering/undeclared-dependency/missing_use_provider_component_parameter.rs`). That shape
is reported during typeck, where the queries are cached, unlike the resolution-class `E0599`. Its
main message is a Fluent one, so it is recognized by its plain-string help. When several calls share
the caret, the last one whose qualifier names a definition decides. The provider trait to import is
the enclosing impl's own when it declares the called function, and otherwise the only provider trait
that does. The help writes it by the name of its declaration. A provider trait that its crate makes
public under a new name alone therefore gets a name that the program cannot import, although the
arguments have their public names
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
