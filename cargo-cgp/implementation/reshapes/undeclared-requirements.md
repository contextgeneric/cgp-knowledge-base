# Undeclared requirements

The error of a definition that lacks an abstract type's import, or of a provider that lacks a
requirement of its component, is reworded over the `#[use_type]` or `#[uses]` that it needs. The
decisions and the stages are in `cargo-cgp-undeclared-requirements`, and the readers in
`cargo-cgp-rustc-undeclared-requirements`. The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui).

The code and the message of rustc's error say which stage looks at it, before any question to the
compiler:

| rustc's error | What the tool does with it |
| --- | --- |
| `E0220` on `Self` or `__Context__` | rewords it as `[CGP-E035]`, and drops the `E0425` of each bare use that the import fixes |
| `E0277` whose main message quotes a bound on `__Context__` | rewords it as `[CGP-E036]`, or turns the `E0425` of a bare use into the `[CGP-E035]` |
| `E0276`, or an error without a code, on a type that is not well-formed | drops it, once another error stands for the cause |
| `E0576`, after name resolution | keeps the message, and names the import in the `help` |

[Undeclared dependency](../../../cgp/errors/lowering/undeclared-dependency.md) has the user's side
of the first three. The forms that keep rustc's error are under
[Left to rustc](../../issues/usability.md#left-to-rustc), and the advice that fails is under
[Faults on local mistakes](../../issues/usability.md#faults-on-local-mistakes).

## Unimported abstract types

An `E0220` arrives while the compiler lowers the types of the definition. So the readers use only
HIR and trait definitions, never the item being lowered, and the stage takes the type from the
diagnostic's arguments. The trait to import is the one abstract-type component without parameters
that declares the name. A second such trait leaves open which one is meant, so rustc's error
stays. The help writes the trait by
[the module's own name for it](undeclared-traits.md#names-and-arguments), or else by that of its
declaration.

**The definition around a use is found by the place of the name.** An impl holds it in each of its
items, in the trait that its header names, and in its bounds, which an attribute such as `#[uses]`
can write. The name's own place counts, since a macro that rewrites `Self` gives the word before
it another one. A trait holds the name in its items alone. The compiler can report a bound of the
trait itself while it still works that bound out, and the reader that tells a component's trait
reads bounds too. The macros copy each such bound into an impl of the component, where the name is
found without asking the trait
(`tests/ui/lowering/undeclared-dependency/self_error_in_other_places.rs`). An item in the body of
another one hides the outer one, so a provider inside a method of another provider gets a report
of its own.

**The import fixes the bare uses in the definition too.** Beside `Self::Error`, a definition can
write the type as `Error`, which nothing declares. Name resolution has then already reported an
`E0425` there, with a suggestion to import `std::error::Error`. The `[CGP-E035]` drops each such
error of the definition, whether or not the component requires the type. The bare uses are read
from the HIR of the item and of each impl that the same macro call wrote, so one in a struct of a
`#[cgp_module]` is not found. `#[use_type]` rewrites a bare name alone, so a name with arguments,
one behind a path, and one in a nested item keep their errors
(`tests/ui/lowering/undeclared-dependency/error_names_that_the_import_leaves.rs`).

## Undeclared requirements

A component's `#[extend]`, `#[use_type]`, supertrait, or `where` clause each puts a bound on the
provider trait. A provider that does not declare it fails with an `E0277` on `__Context__`. The
decision finds the provider impl that holds the caret, and evaluates each clause of its trait in
the impl's own `param_env`. An error in the body of a method counts for the innermost definition,
since a body can hold another provider, whose generated context has the same name.

**One report stands for all errors of a provider.** The first is reworded, with the caret at the
macro's call site, and the later ones are dropped. The report lists every unmet trait clause on
the context, which the tool works out itself, so the message is the same whichever error arrives
first. A clause on another type, such as `Scalar: Copy`, and a lifetime such as `'static` are not
listed, and neither is what the trait of an inner provider requires. The order is that of the
provider trait: the component's `where` clause, its supertraits, `#[extend]`, and `#[use_type]`.

**Only an error that the declaration satisfies counts.** The decision writes each unmet clause,
and each supertrait of it, as the compiler's errors do, with the same paths and the same
shortening. A bound over an associated type is written with the type behind it too, since the
compiler resolves a provider's header before it reports on it. The error counts when its message
names one of them, or when a note says that one of them needs the bound that fails, as for a
getter, which fails at its field. Any other error of the provider stays beside the report. It can
be on the same trait with another argument, on another trait of the same name, or on a trait
behind the required one, which `#[uses]` does not bring along
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_near_bounds.rs`).

**A trait with a message of its own is not recognized.** For `Send`, `Iterator`, or `Display`,
rustc does not write the bound in its message, so the error stays. Beside another requirement, the
report lists the trait as well, and the error on it still stays.

**A requirement over every lifetime stands for each of them.** The compiler writes such a bound
with its binder first, as `for<'b> __Context__: CanBorrow<'b>`, which the stage passes over to
find the type. One declaration of it satisfies `CanBorrow<'static>` and `for<'c> CanBorrow<'c>`
too. The two texts are therefore compared with each lifetime of the binder standing for one
lifetime
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_over_other_lifetimes.rs`). A
reference without a lifetime counts as one for an anonymous lifetime. These errors stay:

- **One that needs more,** as `CanPair<'c, 'd>` beside `for<'b> CanPair<'b, 'b>`.
- **One over a lifetime that a function type binds itself,** which no declaration outside of it
  can give
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_inner_lifetimes.rs`).
- **One whose binder has the name of a lifetime of the provider.** `CanBorrow<'c>` for the
  provider's `'c` does not explain an error on `for<'c> CanBorrow<'c>`
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_own_binder.rs`).

**Each requirement is written as its declaration has to be.** The compiler's trimmed printing
leaves out the lifetime of a reference and of a trait object, and it writes a bound without its
`for<'b>`. `#[uses(TagFor<&K>)]` and `#[uses(CanBorrow<'b>)]` do not compile, so the reader adds
each lifetime that has a name. A trait that the module does not import is written as the compiler
prints it, so one of another crate has its public name, which the program can import.

**A requirement that no attribute can hold takes the help away,** also for the requirements beside
it:

- **An anonymous lifetime** of the provider, as in `Keeper<'_, K>`, has no name to write.
- **A `for<'b>`** cannot repeat a lifetime name of the provider.
- **A callable context** has the compiler's form, `Fn<(&u8,)>`, which `#[uses]` does not take.
- **One name that stands for two items** among the requirements. The reader answers the other
  three for each requirement, and the names are compared over all that the report lists
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_of_two_same_names.rs`).

## Types that are not well-formed

A provider can write the type of a requirement by its whole path, as
`<Self as HasErrorType>::Error`. Without the import, rustc reports each such type as not
well-formed, and its method as stricter than the trait. A stage of its own drops these errors,
since the declaration mends them
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_ill_formed_types.rs`):

- **What counts:** the reader writes the associated types of each required trait, and of its
  supertraits, as the compiler does. The type in the error has to hold one of them. What is left
  of it must not name the context, so a type with a second fault keeps its error, as
  `(Named<Self>, <Self as HasPart>::Part)` does.
- **When:** another error has to stand for the cause. It is one on the provider's requirements, or
  on the use of the type itself, reported already or collected from the analysis's queue. So a
  requirement for `Iterator`, whose error the tool does not take, keeps these errors too.
- **What stays:** a type over a requirement for every lifetime, as
  `<Self as HasView<'static>>::View`, since the reader writes no type for a bound with a binder.
  So does the `E0271` on the future of an `async` method, or on an associated type, which does not
  say which type is not well-formed.

## The order of the errors

**The reports do not depend on rustc's order, since the stages read the queue twice.** The collect
pass goes over the analysis's queue before any of it is transformed. `UnimportedMemory` has two
lists of what that pass found and two of what was reported:

- **An abstract type that an `E0220` reports** makes the requirement that its import satisfies
  needless. The `[CGP-E036]` leaves it out, also when the requirement's `E0277` comes first. The
  type counts for its own provider alone, so another provider that lacks the same requirement
  still gets its report.
- **A provider with an error on its requirements** explains a type that is not well-formed, also
  when the error on that type comes first.

**A bare `Error` waits in the buffer for its cause.** Its `E0425` comes from name resolution,
before anything can say which trait declares the type, so the emitter buffers it untouched. When a
`[CGP-E036]` names an abstract-type component, the emitter turns the first buffered `E0425` at a
bare use of that type into the `[CGP-E035]`. It leaves the requirement out, since the import
satisfies it too. Another undeclared type in the provider keeps its error. So does a bare use that
no requirement and no `Self::Error` explains.

**A place is its bytes in the source.** Two calls of one macro therefore share each place that the
macro writes, and the errors on two providers written that way count as one mistake. The first
call's is reported, by [the canonical order](../emitter/order.md), for the first provider.

## Misspelled imports

`#[use_type(HasScalarType.Scalr)]` rewrites each bare `Scalr` to `<Self as HasScalarType>::Scalr`,
keeping the alias's span, so name resolution reports an `E0576` there. The header and note are
right, but the help respells the alias, which leaves the import wrong (the
[unresolved imported abstract type](../../../cgp/errors/lowering/unresolved-imported-type.md)
class).

The fix runs from the `after_expansion` hook, with the same collect, plan, and rewrite steps as
[the wiring-name pass](wiring-names.md#when-each-error-arrives). It takes the `E0576` only when
these hold:

- **The caret is in an item that a CGP macro generated,** and the source writes the name bare. A
  path that the program qualified itself is respelled where it stands, so rustc's help is right
  for it.
- **A `#[use_type]` before the caret names the type,** since a macro of the program can write a
  qualified path around a name from its call
  (`tests/ui/lowering/unresolved-imported-type/qualified_path_unknown_assoc_by_macro.rs`). The
  search goes over the whole file before the caret, so the import of
  [another definition](../../issues/usability.md#faults-on-local-mistakes) counts too.

The type meant is the trait's only associated type, or one that the name misspells. The trait is
the one that the generated path goes through. Name resolution records what each name of a path
stands for, also when it does not find the last one. So the name by which the program knows the
trait does not matter, nor does another trait of the same name. The header stays the compiler's,
without a code.

**Only the types that a trait names count.** The compiler gives a trait
[a type without a name](../panic-hazards.md#asking-an-item-without-a-name) for each method that
returns an `impl Trait`, which the reader of a trait's types leaves out.
