# Trait misuse

A definition that names the wrong trait of a component, or implements a provider trait without its
macro, is reworded over the traits the program wrote.

## Reshaping a wrong component half

A definition can name the wrong half of a component (the
[wrong component half](../../../cgp/errors/lowering/wrong-component-half.md) class), most often in a
`#[cgp_impl]` header. The macro turns `impl AreaCalculator` inside out, inserting the context as the
leading generic. Naming the consumer trait `CanCalculateArea` there, or a non-CGP trait, gives one
mistake a burst of cryptic errors: `E0425`, `E0107`, `E0186`, `E0207`, and a downstream check
failure. The reshape rewrites the `E0107`, whose caret sits on the misused name, into `[CGP-E032]`
or `[CGP-E033]`, and suppresses the rest. An inner-provider bound naming the consumer trait, usually
through `#[use_provider]`, is the sibling `[CGP-E034]`
([`lowering/wrong-component-half/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/lowering/wrong-component-half)).
An inner-provider bound is one on a type parameter other than `__Context__` whose trait takes
`__Context__` first after any lifetimes, the shape `#[use_provider]` writes. A `#[uses]` bound sits on the context, so
a wrong argument count there keeps rustc's error, and an impl without a `#[cgp_impl]` mistake keeps
its own errors
([`uses_wrong_arity`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/uses_wrong_arity.rs),
[`provider_body_error_beside_unrelated_e0107`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/provider_body_error_beside_unrelated_e0107.rs)).

**Three structural conditions select the user's impl and exclude every generated one,** which also
carries `__Context__`: it has the inserted `__Context__`, its `Self` is a concrete local struct or
enum, and its header trait reference is a token the user wrote.

**A help names each trait with the arguments the program wrote,** so the reader can type it as it
stands. The detector reads each argument and constraint of the trait reference from its source and
leaves out the inserted `__Context__`, which follows any lifetimes
(`CanRead<'a, __Context__, Text>`). An argument whose source cannot be read leaves the help naming
the bare trait.

**Only the `E0107` triggers detection,** because the detector's queries would re-enter the
diagnostic lock during the earlier `E0425`. The siblings are suppressed by their spans against the
impl body and the macro's call site, and one that arrived first is purged from the buffer. A span is
all that ties one to the mistake, so a typo of the program's own in that body is dropped too, and
appears once the header is fixed. A
downstream check re-report is dropped when its leaf is the offending provider, but a requirement of
that impl that fails on its own resolves to its own cause and stays
([the walk](../typed-resolution/walk.md#a-provider-whose-header-names-the-consumer-trait)).

**The reshape is deliberately specific to `#[cgp_impl]`.** Without the reserved `__Context__`,
`impl<Ctx> SomeConsumer<Ctx> for ConcreteType` from `#[cgp_provider]` cannot be told from a
legitimate impl of a generic consumer on a context, so recognizing it would risk a false positive on
valid code.

**The mirror mistake names a provider trait in `#[uses(…)]` (`[CGP-E037]`).** `Self: AreaCalculator`
lacks the context argument, so rustc reports an `E0107` and suggests `<__Context__>`. A generic
component's provider trait written with its own arguments is one type argument short too, and is
taken only with exactly that count, lifetimes aside, so an arity mistake of the program's own keeps
rustc's error. That form also fails the body's call of the consumer trait, an `E0599` the
undeclared-trait stage drops when the impl bounds the context by the provider trait in this shape.
It arrives
while the compiler lowers the impl's `where` clause, so the bound is read from HIR, and the search
for the consumer trait skips the impl's own trait, whose blanket may be the impl being lowered,
which would cycle into the query in flight.

## Reshaping a provider impl written without its macro

A provider trait has `IsProviderFor` as a supertrait, and `#[cgp_provider]` writes that impl. A
hand-written provider-trait impl has none, so the compiler rejects it with an `E0277` at the impl's
`Self` and lists every unrelated implementor. The detector confirms the caret is the `Self` of a
local impl of a CGP provider trait the user named, on a struct, enum, or union with no
`IsProviderFor` impl for that marker. It words `[CGP-E039]`, and a failing check of a context wiring
the provider is dropped as the same mistake. Before the analysis's queue is transformed, a collect
pass records every such provider, so the check is dropped whether it arrives before or after the
impl's error
([`provider_impl_without_macro`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro.rs),
[`provider_impl_without_macro_wired`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_wired.rs)).

## Tests

- [`tests/ui/lowering/wrong-component-half/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/lowering/wrong-component-half) and
  [`tests/ui/lowering/provider-impl-without-macro/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/lowering/provider-impl-without-macro):
  the classes, end to end.

## Source

- [`detect/cgp_impl_misuse.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/detect/cgp_impl_misuse.rs),
  [`detect/uses_misuse.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/detect/uses_misuse.rs),
  and [`detect/macro_less_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/detect/macro_less_provider.rs):
  the detectors.
