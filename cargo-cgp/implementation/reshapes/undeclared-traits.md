# Undeclared traits

The error of a body that calls an undeclared trait, on the context or on an inner provider, is
reworded over the missing declaration. The decisions and the stages are in
`cargo-cgp-undeclared-traits`, and the readers in `cargo-cgp-rustc-undeclared-traits`. The
fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui).

A CGP macro lowers a body into an impl over a generated context, and only declared dependencies
become bounds on it. Both reports start from the `E0599` that rustc gives for the call, keep its
caret, and find the call in two ways:

| | A trait on the context, `[CGP-E030]` | An inner provider, `[CGP-E031]` |
| --- | --- | --- |
| The call | `self.method(…)`, `Self::method(…)` | `InnerCalculator::area(self)` |
| Shape of the `E0599` | the method-bounds message, or the `help` on a type parameter without a bound | that `help` alone |
| Which call at the caret | one on the type that rustc's message names | the last whose qualifier names a definition |
| Which trait | a consumer trait, then a blanket trait, among those in scope | the impl's own provider trait, or the only other one |
| No `help` | a lifetime or const parameter, no name in scope, or the provider's own component | a lifetime or const parameter, or any parameter of the component in a `#[cgp_fn]` or a `#[cgp_module]` |

[Undeclared dependency](../../../cgp/errors/lowering/undeclared-dependency.md) has the user's
side. The calls that keep rustc's error are under
[Left to rustc](../../issues/usability.md#left-to-rustc), and the wrong reports are under
[Faults on local mistakes](../../issues/usability.md#faults-on-local-mistakes).
[Undeclared requirements](undeclared-requirements.md) covers an abstract type and a component's
requirement, and [Builder mistakes](builder-mistakes.md) a composite's steps.

## Which definitions count

**The call has to be in the impl of a `#[cgp_fn]`, `#[cgp_impl]`, or `#[cgp_module]`,** since
these alone take the attributes that the reports name. A hand-written impl, with or without
`#[cgp_provider]`, keeps rustc's error. The macro is read from the impl's spans, since the
explicit-context form of `#[cgp_impl]` declares no reserved `__Context__`. It is known by its
definition, so an import under another name changes nothing.

**The function that holds the call has to be the impl's own.** The decision walks up from the
call's body owner, since an impl's item span does not reliably cover the call, and goes through
closures and `async` blocks. A function declared inside that one cannot use the impl's parameters,
also where one of its own has the name of the context
(`tests/ui/lowering/undeclared-dependency/undeclared_calls_in_nested_fn_with_context_name.rs`).

**A trait counts as declared by a bound on the context alone.** A bound on another type, as
`where Friend: CanGreet`, declares nothing for the context. When the search reaches a trait that
`#[uses]` names by its provider trait, the error is dropped, since
[the `[CGP-E037]`](trait-misuse.md#a-provider-trait-as-a-dependency) states that mistake.

## A call on the context

**rustc's own type of the receiver says whether the call is on the context,** so it is recognized
however the body reaches the context: through a clone, a reborrow, or a closure's parameter
(`tests/ui/lowering/undeclared-dependency/undeclared_uses_trait_receivers_in_impl.rs`). The type
stands in the text of the method-bounds message, and in the argument `ty` of the Fluent one. The
compiler looks for a method through references and pointers, so the stage reads the type behind
each `&`, `Box`, `Rc`, `Arc`, and `Pin`, and not behind the guard of a `RefCell` or a `Mutex`.
That type has to be the context's parameter by name. A call on any other type is left alone, since
`#[uses]` cannot bound it, but loses
[the suggestion of a call that lacks the context](../emitter/dropped-suggestions.md#calls-without-the-context).

**When several calls share the caret,** as a macro can write them, rustc reports each, and the
type in its message says whether that one is on the context. The help takes its arguments from the
call whose receiver an annotation or a signature declares as the context. Next comes one without a
declaration, and of two that are alike the last
(`tests/ui/lowering/undeclared-dependency/undeclared_calls_by_one_macro.rs`).

**When several traits share the method,** those in scope at the call count, or all of them when
none is. The compiler records them for a method call and for a path. An import under another name,
one without a name (`as _`), and one inside the function count too. Of these, the one whose
definition the diagnostic's notes touch is taken, and without such a note, a consumer trait comes
first. The first that the impl does not declare is reported.

**A function that is passed on as a value** counts as a call without arguments, as
`Self::raise_error` in `.map_err(Self::raise_error)`, so the trait's parameters stay named. The
same holds for an inner provider's.

**These shapes are not taken:** a call by the trait's own path, as `CanGreet::greet(self)`, is an
`E0277` and no `E0599`. The search for the trait looks for functions alone, so a constant keeps
its error. A trailing `[T]: Sized` cascade is left, for the reason given at
[the `?` cascade](../emitter/dropped-suggestions.md#question-mark-cascades).

## Names and arguments

**The help writes the trait with the arguments that the call fixes,** by unifying
[what can be read without typeck](../typed-resolution/expression-typer.md). A parameter left
unknown, or holding a lifetime or a generic parameter, stays named for the reader to replace. The
compiler prints the bound, so a last argument that equals its parameter's default is left out. A
call by a path, as `Self::format(self, 1)`, writes the receiver among its arguments, and a method
call does not.

**The header names the bound that the help writes,** when the call fixes every argument. Two calls
that need one trait with other arguments then have other headers
(`tests/ui/lowering/undeclared-dependency/undeclared_calls_with_other_arguments_on_one_line.rs`).
Where a parameter stays for the reader to replace, or the bound cannot be written, the header
names the trait alone. Two calls on one line can then read alike, and one `[CGP-E030]` marks both
places.

**The message writes the trait by the module's own name for it,** which a `use … as` or a glob can
give. The tool reads that name from the declarations and the `use` items of the module around the
impl. It goes through each module once, so it can miss a name behind two globs. In a module
without a name for the trait, the bound has the name on the shortest public path, which a
re-export can change
(`tests/ui/lowering/undeclared-dependency/undeclared_trait_reexported_name.rs`). A header that
names the trait alone then has the name of the declaration.

**The help needs the name in scope.** Without a name of the module's, the help stays only where a
block around the definition brings the bound's name into scope, as a function does that holds a
`#[cgp_fn]`. An import under another name does not.

**The help leaves out what the impl itself provides.** In a provider of `Runner`, `self.start()`
asks the context for the component that the provider serves. With `#[uses(CanRun)]`, a context
that wires the provider would lead back to it, as a `[CGP-E020]` at its check. The decision
compares the trait and the arguments of the impl's header with those that the call fixes, and
gives no help when all agree. A call for another type keeps it, since another provider can serve
that. So does one that leaves an argument open, though its type can be the header's own
(`tests/ui/lowering/undeclared-dependency/undeclared_calls_of_own_trait.rs`). For a context that
implements the trait by hand and calls the provider, the help would have been right, and the
header still names the trait.

## An inner provider

rustc's `E0599` leaks `__Context__` and offers the consumer trait, the wrong fix for a
higher-order provider. The stage takes only the unbounded-type-parameter shape. That shape is
reported during typeck, where the queries are cached, unlike the resolution-class `E0599`. Its
main message is a Fluent one, so it is recognized by its plain-string help.

**An inner provider is a parameter of the provider's own type,** as `Inner` is in `Scaled<Inner>`.
One that the component alone takes is the type of a value, and needs an ordinary bound, which
rustc suggests. The impl of a `#[cgp_fn]` or a `#[cgp_module]` has no such type, so
[a value's parameter](../../issues/usability.md#faults-on-local-mistakes) reads as an inner
provider there. A parameter of a function inside the impl, or of a module's function, is none of
the impl's, so no attribute can bound it.

**The provider trait to import** is the enclosing impl's own when it declares the called function,
and otherwise the only provider trait that does, or the only one of several that is in scope at
the call. The help writes it by the name that the module has for it, or else by that of its
declaration, also where that name is not in scope. Only the help names the trait, so it is not
left out there.

Both decisions [ask the compiler through facts](../architecture.md#the-compilers-context). A fact
that needs the call's expressions takes the call's identity, an abstract type, so the arguments
and the receiver are read only once a decision asks for them.
