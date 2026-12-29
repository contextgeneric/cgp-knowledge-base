# Trait misuse

A definition that names the wrong trait of a component, or implements a provider trait without its
macro, is reworded over the traits the program wrote. The decisions and the stages are in
`cargo-cgp-trait-misuse`, and the readers in `cargo-cgp-rustc-trait-misuse`. The fixtures cited
here are under [`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui).

Four of the reports are on a trait at a wrong place, and one is on an impl. They know the impl in
different ways:

| rustc's error | The impl and the trait | Report |
| --- | --- | --- |
| `E0107` on the trait of a header | an impl over the inserted `__Context__`, for a struct, an enum, or a union of any crate, whose header the program wrote; a consumer trait | `[CGP-E032]` |
| the same | the same impl; a trait of no component | `[CGP-E033]` |
| `E0107` on a bound on another parameter than the context | the same impl; a consumer trait that takes `__Context__` first after any lifetimes | `[CGP-E034]` |
| `E0107` on a bound on `Self` or `__Context__` | an impl over the inserted `__Context__`, of any CGP macro; a provider trait that lacks only the context | `[CGP-E037]` |
| `E0277` on `IsProviderFor`, at the type of an impl | an impl of a provider trait whose header the program wrote, for a struct, an enum, or a union without the marker impl | `[CGP-E039]` |

[Wrong component half](../../../cgp/errors/lowering/wrong-component-half.md) and
[provider impl without the macro](../../../cgp/errors/lowering/provider-impl-without-macro.md)
have the user's side. The forms that keep rustc's errors are under
[Left to rustc](../../issues/usability.md#left-to-rustc), and the advice that fails is under
[Faults on local mistakes](../../issues/usability.md#faults-on-local-mistakes).

## A wrong component half

The macro moves the context of `impl AreaCalculator` into the trait, as its leading generic.
Naming the consumer trait `CanCalculateArea` there, or a non-CGP trait, gives one mistake several
cryptic errors: `E0425`, `E0107`, `E0186`, `E0207`, and a downstream check failure. The reshape
rewrites the `E0107`, whose caret sits on the misused name, and suppresses the rest.

**The conditions on the impl exclude every generated one,** which also carries `__Context__`. A
blanket impl is for a type parameter, and a macro writes the trait of an `IsProviderFor` impl. An
impl without a mistake keeps its own errors, also beside an unrelated `E0107`
(`tests/ui/pass-through/provider_body_error_beside_unrelated_e0107.rs`).

**The reshape is deliberately specific to `#[cgp_impl]`.** Without the reserved `__Context__`,
`impl<Ctx> SomeConsumer<Ctx> for ConcreteType` from `#[cgp_provider]` cannot be told from a
legitimate impl of a generic consumer on a context, so recognizing it would risk a false positive
on valid code.

**An inner-provider bound has the shape that `#[use_provider]` writes,** as the table gives it. A
`#[uses]` bound sits on the context, so a consumer trait with a wrong count of arguments there
keeps rustc's error.

**A help names each trait with the arguments the program wrote,** so the reader can type it as it
stands. The tool reads each argument and constraint of the trait reference from its source and
leaves out the inserted `__Context__`, which follows any lifetimes
(`CanRead<'a, __Context__, Text>`). An argument whose source cannot be read leaves the help naming
the bare trait.

**The message has the module's own names for both traits,** since the caret is on one of them.
They are [read as for an undeclared trait](undeclared-traits.md#names-and-arguments). A trait that
the module does not have keeps the name of its declaration. So does a trait of no component, whose
declaration is the place to fix.

### The errors that follow

**Only the `E0107` starts the search,** because its queries would re-enter the diagnostic lock
during the earlier `E0425`. An error that follows from the mistake and arrived first is purged
from the buffer.

**An error follows from a wrong header only at its own place.** rustc puts the `E0425` on the
missing `…Component` on the trait's name, the `E0207` on `__Context__` at the attribute, and an
`E0186` on each method. The name of the trait can stand outside the impl, where a macro of the
program passes it. Any other `E0425` or `E0207` in the impl is the program's own and stays, such
as one on a misspelled name, a bare `Error`, or an unused type parameter. A wrong trait in a bound
gives none of the three, since the header beside it is right
(`tests/ui/lowering/wrong-component-half/own_errors_beside_misused_traits.rs`).

**An `E0308` follows from either mistake when it names the generated `__Context__`,** so a plain
type error in the body stays. [One of the program's
own](../../issues/usability.md#errors-that-are-lost-or-repeated) that names it is lost. The stage
comes before [those that would reword an error in that impl](README.md#the-stages), so it drops
such an error too, as the `E0308` of a wrong `.wrap_error()`
(`tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_wrap_error.rs`).

**A failure is dropped when the impl with the report is why the type is no provider.** The leaf of
such a type holds the place of its impl whose header names the consumer trait. The compiler finds
that impl for the failing type itself. An impl for `GreetWith<T>` therefore explains a failure of
`GreetWith<u8>`, and one for `GreetWith<u16>` does not. A failure can go through several impls of
one provider, one for each argument, and is dropped when each of them has a report. The stage
looks for the mistakes in the collect pass, since a check can stand before the `E0107` in the
analysis's queue. The drop itself is in the resolver, as `restates_cgp_impl_misuse`, since it
reads the resolved causes. A requirement of that impl that fails on its own resolves to its own
cause and stays
([the walk](../typed-resolution/walk.md#a-provider-whose-header-names-the-consumer-trait)).

**The header has to take the arguments of the failure too.** An impl of `CanShow<u8>` does not
serve a check for `u16` once its header is right, so that check keeps its report. The compiler
drops the arguments that the consumer trait does not take, so the reader compares what the source
writes. It reads a written type as [the expression typer](../typed-resolution/expression-typer.md)
does, so `Symbol!("name")` differs from `Symbol!("nama")`, and an alias is the type that it stands
for (`tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_for_other_names.rs`).
A type with a parameter of the impl is compared part by part, without its constants. What it
cannot compare counts as equal, so [a second
mistake](../../issues/usability.md#errors-that-are-lost-or-repeated) can wait behind the header.

### A provider trait as a dependency

`Self: AreaCalculator` lacks the context argument, so rustc reports an `E0107` and suggests
`<__Context__>`. A generic component's provider trait written with its own arguments is one type
argument short too. The bound is taken without any type argument, or with exactly that count,
lifetimes aside, so another arity mistake keeps rustc's error.

**The call of the consumer trait fails as well,** an `E0599` that
[the undeclared-trait stage](undeclared-traits.md#which-definitions-count) drops when the impl
bounds the context by the provider trait in this shape.

**The search for the consumer trait skips the impl's own trait.** The `E0107` arrives while the
compiler lowers the impl's `where` clause, so the bound is read from HIR. The blanket impl of the
impl's own trait may be the impl being lowered, and reading it would cycle into the running query.
So `#[uses(Greeter)]` in an impl whose header names `CanGreet` keeps rustc's error beside the
`[CGP-E032]`.

## Provider impls without the macro

A provider trait has `IsProviderFor` as a supertrait, and `#[cgp_provider]` writes that impl. A
hand-written provider-trait impl lacks it, so the compiler rejects the impl with an `E0277` at its
`Self` and lists every unrelated implementor. An error at that place on another bound, such as one
of the provider's argument, stays. The decision confirms that the type has no `IsProviderFor` impl
for the marker of that component.

**A failing check that the macro would make pass is dropped** as the same mistake. Before the
analysis's queue is transformed, a collect pass records every such impl, so the check is dropped
whether it arrives before or after the impl's error.

**The walk is asked before a check is dropped.** The provider can also need something that the
context lacks, such as a field, and the check's own error does not say so. The resolver therefore
drops a check only when [the walk](../typed-resolution/walk.md) has found no cause for it. A cause
gets its report beside the `[CGP-E039]`
(`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_with_other_mistakes.rs`).
The walk declines a check with a type parameter of its own, whose need
[stays hidden](../../issues/hidden-root-cause.md) until the impl is fixed.

**The compiler's error on the impl says which bound is missing.** For an impl with parameters it
is `ShowAs<T>: IsProviderFor<ShowerComponent, C, T>`. A check is a consequence when its own bound
is an instance of that text, with one text for each parameter of the impl. A check of the same
provider for another component, another context, or other arguments than the impl has fails with
the macro too, so it stays
(`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_beside_near_failures.rs`).
So does a check whose entry has [a mistake of its own](check-tables.md). The comparison goes into
the arguments of a type, a tuple, and a reference. For a parameter in another place, such as an
array, the check stays beside the report. So does one for [a provider that leaves a default
argument out](../../issues/usability.md#component-halves-and-provider-impls), when the impl uses
that parameter elsewhere too. The compiler's text does not say what the default is, so a right
argument cannot be told from a wrong one.

**A header that derives another struct leaves the same bound unmet.** The macro then wrote the
marker impl for that struct, so the provider lacks the one for the real key. The stage of
[`CGP-E070`](wiring-names.md#a-derived-name-that-is-another-structs) records that bound in the
same memory, and its checks are dropped by the same rules.
