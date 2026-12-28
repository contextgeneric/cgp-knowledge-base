# Module types

Two stages reword an error on a type of a `#[cgp_module]`: `[CGP-E073]` for a type that
`#[use_type]` does not open, and `[CGP-E074]` for one that a body names without its context. The
macro writes a struct `Label` as an inner item in [a module of its
own](../../../cgp/reference/macros/cgp_module.md#module-types), an alias over the context, and an
associated type of the module's trait. rustc's errors name these three, and never say that they are
one type.

**A module is known by its macro.** `module_types` lists the types from the traits whose span comes
from `#[cgp_module]`, by the definition of the macro. The alias is recognized in the same way, so
an alias that a program writes itself over an abstract type keeps rustc's error
(`tests/ui/pass-through/own_alias_over_abstract_type_without_context.rs`). The inner item has the
program's own tokens, so it is found by its name: `Label` in the module `shapes_types`, beside the
trait of the module `shapes`. The constant `INNER_MODULE_ENDING` has that ending, which has to
agree with the macro. The spans are kept in a crate's metadata, so both errors read the same for a
module of a dependency
(`tests/ui/lowering/module-type-parameters/cgp_module_types_of_dependency.rs`).

## A type that is not open

An `E0308` arrives while the body is still checked, so no query can give the type of an expression.
The stage reads the expected and the found type off the note, whole, and asks the decision only when
one of them has an associated type. Every other mismatch of two types is an `E0308` too, and is left
without a search of the traits.

The decision compares the two texts. It takes out each associated type of a module's trait and each
inner item, by the paths that rustc prints for them, and the rest has to be equal. So `Option<…>`
and `&…` around a type do not hide it, and a mismatch that has another part keeps rustc's error. A
type is reported when one text has its associated type where the other has its inner item
(`tests/ui/lowering/module-type-parameters/cgp_module_inner_type_not_open.rs`,
`tests/ui/lowering/module-type-parameters/cgp_module_plain_import_in_open_struct.rs`). These
conditions bound the class:

- **A context of the definition:** the associated type has to be on a type parameter of the
  definition around the caret. Its own context is `__Context__`, or the one that the header of a
  `#[cgp_impl]` names itself
  (`tests/ui/lowering/module-type-parameters/cgp_module_type_not_open_on_named_context.rs`). On any
  other parameter, as an argument of the component, the import needs an `in`, which the `help`
  writes
  (`tests/ui/lowering/module-type-parameters/cgp_module_type_not_open_on_component_parameter.rs`). A
  function that no macro of CGP wrote has no `#[use_type]` to change.
- **One context:** the inner item's arguments have to name the same one, and no associated type of
  another. A value of another context is a mismatch that opening does not end
  (`tests/ui/pass-through/cgp_module_type_of_another_context.rs`). An inner item over concrete
  types alone names none, so rustc's error stays
  (`tests/ui/lowering/module-type-parameters/cgp_module_type_not_open_beside_equality.rs`).
- **Two open types:** a `Shape` where a `Label` belongs has an inner item on both sides, so rustc's
  error stays (`tests/ui/pass-through/cgp_module_two_open_types_mismatch.rs`).

The `help` writes the import with the arguments of the trait and of the type, as
`Tags<u8>.{open Tagged<u32>}`. Arguments that the program could not write, such as an erased
lifetime, read `…`. A trait whose name another module's trait has is written by its path, so the
errors on the two modules read apart. `#[use_type]` takes each name once, so a second type of one
name is renamed, as `open Tagged<u32> as Tagged2`
(`tests/ui/lowering/module-type-parameters/cgp_module_types_of_one_name_not_open.rs`).

## A type without its context

The stage takes an `E0284` whose label names the parameter `Context` of a type alias, or no
parameter at all, as rustc words it for a name in a macro's text. The decision finds the path at the
caret in the HIR, and confirms that it names the alias of a module's type. The caret is on the name
alone or on a whole path, as `super::Slot`. When a macro of the program takes the name as an
argument, it is on the path in the macro's text. So the place of the path counts beside that of the
name.

The `help` writes the context after the path as the body has it, so that it is in scope there, while
the header names the type itself, and it writes a `_` for each other parameter of the type
(`tests/ui/lowering/module-type-parameters/cgp_module_type_under_written_paths_without_context.rs`).
The context comes from the source around the path. It is the argument that the signature of the
function, the type of a constant, or the header of the impl, its trait included, gives an alias of
the module (`tests/ui/lowering/module-type-parameters/cgp_module_type_without_context.rs`). The
header of a definition that opens the type has it, as `Self` or as the context that an `in` names. A
definition whose header has none is on `Self`. Where a plain function gives none, or more than one,
the `help` leaves a gap for the context.

A note names the macro in whose call the path stands, such as `matches!`, when the path is in a
definition of CGP's
(`tests/ui/lowering/module-type-parameters/cgp_module_open_type_in_macro_call.rs`,
`tests/ui/lowering/module-type-parameters/cgp_module_own_type_in_macro_call.rs`). There,
`#[use_type]` or `#[cgp_module]` would have written the context outside of the call. In plain code,
the call has no part in the mistake, so the note stays out
(`tests/ui/lowering/module-type-parameters/cgp_module_type_in_macro_call_in_plain_code.rs`). The
call of a macro that writes a whole definition has no part in it either, since CGP's macros run on
the definition after that macro. So only a call inside the body counts
(`tests/ui/lowering/module-type-parameters/cgp_module_type_in_macro_that_writes_definition.rs`).

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-module-types/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-module-types/tests):
  the reading of a printed type, the wording, and the rustc phrasings. The decisions run over a
  program given as lists, and the stages over a diagnostic of the test's own.
- [`cargo-cgp-rustc-module-types/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-module-types/tests):
  the types that modules declare, their aliases, and the alias that a place names, with the contexts
  and the macro call around it.
- `tests/ui/lowering/module-type-parameters/`: both mistakes, end to end.

## Source

- [`cargo-cgp-module-types`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-module-types):
  the two classes, their wording, their codes, the matches of rustc's messages, the decisions, and
  the stages.
- [`cargo-cgp-rustc-module-types`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-module-types):
  the readers that answer the decisions' facts.
- [`cargo-cgp-rustc-macro-impls`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-macro-impls):
  whether a macro of CGP wrote an item, by the macro's definition.
