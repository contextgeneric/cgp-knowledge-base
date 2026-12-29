# Trait misuse

A definition that names the wrong trait of a component, or implements a provider trait without its
macro, is reworded over the traits the program wrote.

## A wrong component half

A definition can name the wrong half of a component (the
[wrong component half](../../../cgp/errors/lowering/wrong-component-half.md) class), most often in a
`#[cgp_impl]` header. The macro moves the context of `impl AreaCalculator` into the trait, as its
leading generic. Naming the consumer trait `CanCalculateArea` there, or a non-CGP trait, gives one
mistake several cryptic errors: `E0425`, `E0107`, `E0186`, `E0207`, and a downstream check failure.
The reshape rewrites the `E0107`, whose caret sits on the misused name, into `[CGP-E032]` or
`[CGP-E033]`, and suppresses the rest. An inner-provider bound naming the consumer trait, usually
through `#[use_provider]`, is the sibling `[CGP-E034]`. An inner-provider bound is one on a type
parameter other than `__Context__` whose trait takes `__Context__` first after any lifetimes, the
shape `#[use_provider]` writes. A `#[uses]` bound sits on the context, so a wrong argument count
there keeps rustc's error. An impl without a `#[cgp_impl]` mistake keeps its own errors
(`tests/ui/pass-through/uses_wrong_arity.rs`,
`tests/ui/pass-through/provider_body_error_beside_unrelated_e0107.rs`).

**Three structural conditions select the user's impl and exclude every generated one,** which also
carries `__Context__`: it has the inserted `__Context__`, its `Self` is a concrete local struct or
enum, and its header trait reference is a token the user wrote. A header that names its context, as
`impl<Context> CanGreet for Context` does, lacks the inserted parameter and keeps rustc's errors
(`tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_shapes.rs`).

**A help names each trait with the arguments the program wrote,** so the reader can type it as it
stands. The tool reads each argument and constraint of the trait reference from its source and
leaves out the inserted `__Context__`, which follows any lifetimes
(`CanRead<'a, __Context__, Text>`). An argument whose source cannot be read leaves the help naming
the bare trait.

**The message has the module's own names for both traits,** since the caret is on one of them. They
are [read as for an undeclared trait](undeclared-traits.md), from the declarations and the `use`
items of the module around the impl
(`tests/ui/lowering/wrong-component-half/misused_traits_under_imported_names.rs`). A trait that the
module does not have keeps the name of its declaration. So does a trait of no component, whose
declaration is the place to fix.

**Only the `E0107` starts the search,** because its queries would re-enter the diagnostic lock
during the earlier `E0425`. An error that follows from the mistake and arrived first is purged from
the buffer.

**An error follows from a wrong header only at its own place.** rustc puts the `E0425` on the
missing `…Component` on the trait's name, the `E0207` on `__Context__` at the attribute, and an
`E0186` on each method. The name of the trait can stand outside the impl, where a macro of the
program passes it
(`tests/ui/lowering/wrong-component-half/consumer_trait_in_headers_of_other_forms.rs`). Any other
`E0425` or `E0207` in the impl is the program's own and stays, such as one on a misspelled name, a
bare `Error`, or an unused type parameter. A wrong trait in a bound gives none of the three, since
the header beside it is right
(`tests/ui/lowering/wrong-component-half/own_errors_beside_misused_traits.rs`). An `E0308` follows
from either mistake when it names the generated `__Context__`, so a plain type error in the body
stays (`tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_body_mismatch.rs`).
Nothing tells an `E0308` of the program's own that names `__Context__` from one that follows, so it
is dropped too. The stage comes before [those that would reword an error in that
impl](README.md#the-stages), so it drops such an error too, as the `E0308` of a wrong
`.wrap_error()`
(`tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_wrap_error.rs`). A
requirement of that impl that fails on its own resolves to its own cause and stays ([the
walk](../typed-resolution/walk.md#a-provider-whose-header-names-the-consumer-trait)).

**A failure is dropped when the impl with the report is why the type is no provider.** The leaf of
such a type holds the place of its impl whose header names the consumer trait. The compiler finds
that impl for the failing type itself. An impl for `GreetWith<T>` therefore explains a failure of
`GreetWith<u8>`
(`tests/ui/lowering/wrong-component-half/consumer_trait_in_generic_provider_impl_instances.rs`), and
one for `GreetWith<u16>` does not
(`tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_beside_near_failures.rs`).
The stage looks for the mistakes in the collect pass, since a check can stand before the `E0107` in
the analysis's queue.

**The header has to take the arguments of the failure too.** An impl of `CanShow<u8>` does not serve
a check for `u16` once its header is right, so that check keeps its report
(`tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_for_other_arguments.rs`).
The compiler drops the arguments that the consumer trait does not take, so the reader compares what
the source writes. It reads a written type as
[the expression typer](../typed-resolution/expression-typer.md) does, so `Symbol!("name")` differs
from `Symbol!("nama")`, and an alias is the type that it stands for
(`tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_for_other_names.rs`). A
type with a parameter of the impl is compared part by part, without its constants. An associated
type or an array in the header counts for every type, so a second mistake behind one shows only once
the header is fixed. A failure can go through several impls of one provider, one for each argument.
It is dropped when each of them has a report.

**The reshape is deliberately specific to `#[cgp_impl]`.** Without the reserved `__Context__`,
`impl<Ctx> SomeConsumer<Ctx> for ConcreteType` from `#[cgp_provider]` cannot be told from a
legitimate impl of a generic consumer on a context, so recognizing it would risk a false positive on
valid code.

**The reverse mistake names a provider trait in `#[uses(…)]` (`[CGP-E037]`).**
`Self: AreaCalculator` lacks the context argument, so rustc reports an `E0107` and suggests
`<__Context__>`. A generic component's provider trait written with its own arguments is one type
argument short too. It is taken only with exactly that count, lifetimes aside, so an arity mistake
of the program's own keeps rustc's error. That form also fails the body's call of the consumer
trait, an `E0599` that [the undeclared-trait stage](undeclared-traits.md) drops when the impl bounds
the context by the provider trait in this shape. The `E0107` arrives while the compiler lowers the
impl's `where` clause, so the bound is read from HIR. The search for the consumer trait skips the
impl's own trait. That trait's blanket may be the impl being lowered, and reading it would cycle
into the running query.

## Provider impls without the macro

A provider trait has `IsProviderFor` as a supertrait, and `#[cgp_provider]` writes that impl. A
hand-written provider-trait impl lacks it, so the compiler rejects the impl with an `E0277` at its
`Self` and lists every unrelated implementor. An error at that place on another bound, such as one
of the provider's argument, stays
(`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_named_like_marker.rs`).
The decision confirms the caret is the `Self` of a local impl of a CGP provider trait the user
named, on a struct, enum, or union with no `IsProviderFor` impl for that marker. It words
`[CGP-E039]`, and a failing check that the macro would make pass is dropped as the same mistake.
Before the analysis's queue is transformed, a collect pass records every such impl, so the check is
dropped whether it arrives before or after the impl's error
(`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro.rs`,
`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_wired.rs`).

**The walk is asked before a check is dropped.** The provider can also need something that the
context lacks, such as a field, and the check's own error does not say so. The resolver therefore
drops a check only when [the walk](../typed-resolution/walk.md) has found no cause for it. A cause
gets its report beside the `[CGP-E039]`
(`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_with_other_mistakes.rs`).
The walk declines a check with a type parameter of its own, as `<T> App<T>`, so such a check is
dropped although the provider may need something else. That shows once the impl is fixed
(`tests/ui/wiring/unresolved-wiring-name/provider_header_names_another_struct_generic_check.rs`).

**The compiler's error on the impl says which bound is missing.** For an impl with parameters it is
`ShowAs<T>: IsProviderFor<ShowerComponent, C, T>`. A check is a consequence when its own bound is an
instance of that text, with one text for each parameter of the impl
(`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_instances.rs`). A check
of the same provider for another component, another context, or other arguments than the impl has
fails with the macro too, so it stays
(`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_beside_near_failures.rs`).
So does a check whose entry has [a mistake of its own](check-tables.md)
(`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_unit_check.rs`). The
comparison goes into the arguments of a type, a tuple, and a reference. For a parameter in another
place, such as an array, the check stays beside the report. So does one for a provider that leaves a
default argument out, when the impl uses that parameter elsewhere too. The compiler's text does not
say what the default is, so a right argument cannot be told from a wrong one
(`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_default_argument.rs`).

**A header that derives another struct leaves the same bound unmet.** The macro then wrote the
marker impl for that struct, so the provider lacks the one for the real key. The stage of
[`CGP-E070`](wiring-names.md) records that bound in the same memory, and its checks are dropped by
the same rules.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-trait-misuse/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-trait-misuse/tests):
  each mistake's wording. The decisions run over a program given as lists, and the stages over a
  buffer of the test's own, which shows the errors that each drops.
- [`cargo-cgp-bound-text/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-bound-text/tests):
  the comparison of a check's bound with the impl's, over text.
- `tests/ui/lowering/wrong-component-half/` and `tests/ui/lowering/provider-impl-without-macro/`:
  the classes, end to end.
- [`cargo-cgp-rustc-trait-misuse/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-trait-misuse/tests):
  what the compiler answers about the impls of a program that it rejects, and the comparison of the
  bounds over what the compiler itself writes.
- [`cargo-cgp-rustc-misdirected-impls/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-misdirected-impls/tests):
  the impl with a wrong header that a type has.
- [`cargo-cgp-rustc-resolver/tests/rustc_resolver/cgp_impl_misuse.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-rustc-resolver/tests/rustc_resolver/cgp_impl_misuse.rs):
  which resolved failures only restate a `#[cgp_impl]` mistake.

## Source

- [`cargo-cgp-trait-misuse`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-trait-misuse):
  the classes, their wording, their codes, the decisions, and the stages.
- [`cargo-cgp-bound-text`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-bound-text):
  the comparison of a bound or a type with one over parameters.
- [`cargo-cgp-rustc-trait-misuse`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-trait-misuse):
  the readers that answer the decisions' facts.
- [`cargo-cgp-rustc-misdirected-impls`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-misdirected-impls):
  the reader that finds the impl with a wrong header, and what it needs.
- [`cargo-cgp-rustc-resolver/src/resolve.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-rustc-resolver/src/resolve.rs):
  `restates_cgp_impl_misuse`, which drops a check re-report of a mistake.
