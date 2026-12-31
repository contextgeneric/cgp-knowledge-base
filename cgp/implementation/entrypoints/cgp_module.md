# `#[cgp_module]`: implementation

`#[cgp_module]` turns an inline module into a trait with a blanket impl, and adds a private trait
when the module has private functions. It lowers each function as [`#[cgp_fn]`](cgp_fn.md) lowers
its one function. Its own work is on the types of the module: which parameters each one takes, and
which name it has at each place. The references of
[`#[cgp_module]`](../../reference/macros/cgp_module.md),
[`#[bounds]`](../../reference/attributes/bounds.md), and
[`#[generics]`](../../reference/attributes/generics.md) have the syntax, the refused forms, and
the expansion.

The code is in `cgp-macro-core/src/types/cgp_module/`. `ItemCgpModule::preprocess` checks the
module, writes its types, and lowers its functions. `PreprocessedItemCgpModule::to_items` then
writes the traits, the impls, and the re-export.
[Builder functions](builder_functions.md#a-step-in-a-module) has the steps that `#[builder]` adds.

**A trait and its impl come from two values of `BlanketTraitBuilder`,** where `#[cgp_fn]` needs
one. The two take a type of the module under different names, and an impl takes `#[generics]`
without its defaults, which Rust refuses there.

**The implicit arguments are read twice.** The checks read them before the types are rewritten, so
that a message prints the type as the author wrote it. The lowering reads them again after the
rewrite.

## The names of a type

A type with parameters can be named in three ways. For the `Amount` of a module `transfers`, they
are:

- **the inner item,** `transfers_types::Amount<Currency, Quantity>`
- **the alias over the context,** `Amount<Self>`
- **the projection,** `Self::Amount`, which only a `pub` type has

The place decides between them, because the other names fail there:

| Place | Name | Why no other name |
| --- | --- | --- |
| the body of another type | the inner item | the alias needs the context as a parameter of that type, and a derive would then ask the context for its trait |
| an expression or a pattern | the inner item | the alias alone leaves its context open (`E0284`). A tuple struct has a constructor only under this name (`E0423` for the alias, `E0599` for the projection), and a private type has no projection |
| a signature | the projection | a consumer that imports the type plainly holds the projection, and an alias in the signature does not match it (`E0308`) |
| a private type in a signature | the alias | the trait has no such associated type (`E0220`) |
| a bound or an import on the traits | the projection | as for a signature. A consumer with a plain import cannot prove a bound over the alias (`E0277`) |
| a predicate of an impl | the alias | the projection makes the impl depend on itself (`E0275`) |
| the signature, imports, parameters, and predicates of a builder step | `<Self as Transfers>::Amount` | the step's trait lacks the associated type (`E0220`) |

`RewriteModuleTypes` is one visitor for all of them, with a constructor for each place:

| Constructor | Used on | Reads | Writes |
| --- | --- | --- | --- |
| `in_type_body` | the inner items, the types without parameters, and the aliases | `Amount` | the inner item |
| `in_functions` | the functions, and the attributes on the traits | `Amount` | the projection, or the alias for a private type; the inner item in an expression or a pattern |
| `in_impl_bounds` | the attributes on the impls | `Amount` | the alias |
| `in_lowered_impl_bounds` | the `where` clause of each finished impl, and the parameters of its associated types | `Self::Amount` | the alias |
| `in_step_signatures` | the signature, imports, parameters, and predicates of a builder step | `Self::Amount` | the qualified projection |

A type in a function's body is written as in a signature. There, the compiler knows that the
projection and the alias are one type.

The last two constructors run after `in_functions`. The bound of an implicit argument comes from
the argument's rewritten type, so it has the projection and has to be turned back.

- **A type without parameters** keeps its name everywhere, apart from the projection of a `pub`
  one.
- **An alias of the module has no inner item.** In the body of another type, its own body takes
  its place, with the reference's arguments in place of its parameters. An alias that names itself
  is written out once and then left as it is, so that the macro ends and rustc reports the cycle
  (`E0391`).
- **An item inside a function is not visited,** since it cannot name the `Self` of that function.

### The attributes

`complete_attributes` in `item.rs` rewrites the types in all attributes of the module. It runs
twice, once with the projection for the traits and once with the alias for the impls:

- **It runs before the types and the functions are lowered.** Only the checks and the search for
  the imported names read the attributes earlier. The bounds of `#[handle_error]` and the imports
  in the aliases of the module types come from the form for the impls.
- **A bound on the traits has to hold for a consumer that sees only `Self::Amount`.** This decides
  the form of `#[extend]`, `#[extend_where]`, `#[generics]`, and `#[use_type]`, whose import adds a
  bound to the traits.

Other code rewrites the types that stand outside the module's own attributes:

- **`#[bounds]`, and the parameters of a type.** `assoc_type` writes the projection into the
  associated type. The predicate that `#[bounds]` adds to the impls has the alias, and `to_impl`
  turns the parameters back. A bound over the alias, as `type Tagged<V: Into<Amount<Self>>>`,
  would fail on the signature of a function with `V: Into<Amount>` (`E0277`).
- **The getter of `#[implicit]`,** which stands in the tokens of an attribute until the arguments
  are parsed. `LoweredFunctions::lower` then writes the alias.
- **A builder step,** which repeats the imports, the parameters, and the predicates of the traits.
  `to_builder_step_items` qualifies the projections in them.

## The parameters of a type

**A type takes what it can reach.** `collect_type_mentions` reads the names in each type: the
abstract types, `Self`, the parameters of `#[generics]`, and the other types of the module.
`infer_module_type_params` then adds to each type the parameters of the types that it names, until
nothing changes. A recursive type therefore ends with a finite list. The unit test
[`inference_matches_reachability.rs`](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/inference_matches_reachability.rs)
compares the result with a model on every graph of three module types and two abstract types.

**The reading and the rewrite have to see the same names,** which are paths of one segment without
a macro around them. A name that only the rewrite saw would write a parameter that the type does
not declare.

**In a module with `#[generics]`, every type takes all of its parameters,** also those that it
does not mention. `capture_module_generics` adds the types and consts, and `ModuleTypeNames::new`
the lifetimes. An
[open import](../../reference/attributes/use_type_open.md#the-arguments-of-the-alias) gives the
alias the arguments of the trait's path, and cannot see which of them a type uses. The rule also
covers a const in an expression, as the `N` of `[u8; N]`, which the reading passes over.

**The macro leaves an unused parameter to rustc.** The error of an unused context (`E0091`) stands
on the author's type, because the generated parameter takes the span of the type's name. That of
an unused parameter of `#[generics]` (`E0392`) stands on its declaration in the attribute. The
class [module type parameter mismatch](../../errors/lowering/module-type-parameters.md) has both.

The reference has
[the order of the parameters](../../reference/macros/cgp_module.md#the-order-of-the-parameters).

## The shared `where` clause

**The functions share one `where` clause, so that they can call each other in any direction.**
With a trait for each function, each impl would require the traits of the functions that it calls.
Two functions that call each other would then wait for one another, as two `#[cgp_fn]`s do. Those
compile, and fail at the call, with an `E0275` when it goes through the trait's path.

These parts of the macro follow from the shared clause:

- **`reject_conflicting_implicit_fields`** refuses one field that two functions read as two types.
  The clause would have two equality bounds on it (`E0284`). The key of the check has the type
  that has the field, the field's name, and a named getter. An argument of type `&str` or `&[T]`
  pins no type, since its bound asks only for a conversion.
- **`reject_implicit_method_generics`** refuses an implicit argument whose type names a type or
  const parameter of its function, which the clause does not see. It does not look into
  expressions, so the `N` of `[u8; N]` is left to the compiler (`E0425`).
- **A bound of `#[handle_error]` or `#[handle_log]`** is kept once, compared by its tokens.
- **The impl of the private trait does not require the public trait,** although its functions may
  call the public ones. With the bound `Self: Transfers`, the compiler takes `Self::Amount` from
  the bound, which does not say what the type is, and reading a field fails with an `E0609`.
  Without it, the compiler finds the blanket impl and sees the type.
- **`#[bounds]` on a type with parameters of its own adds no predicate,** since the clause would
  name a parameter that only the type declares (`E0425`). The bound then stands on the associated
  type alone.

## The inner module

The inner module holds each struct and enum with parameters, so that the item and its alias can
have one name. These reasons decide its form:

- **Its name begins with the module's own,** because the re-export carries it into the parent.
  With one fixed name, two public modules of a parent would export it twice. rustc warns of that
  (`ambiguous_glob_reexports`), and an impl by hand in the parent could not name either by it
  (`E0659`).
- **It is `pub` and `#[doc(hidden)]`.** An impl by hand and a value built outside name the item in
  it, while rustdoc shows the alias alone.
- **`use super::*` gives it the author's names,** private imports included. It also makes the path
  `transfers_types::Amount` resolve inside the inner module, so the rewrite does not have to know
  in which of the two modules it writes.
  [Limits in the reference](../../reference/macros/cgp_module.md#known-limitations) follow from
  it.
- **The re-export names the module without `self::`.** That prefix would settle the clash with a
  CGP module called like the inner one. It would also break every CGP module inside a function
  (`E0432`), since `self::` starts at the module around the function.

In a path to an inner item, the added module name and its `::` take the span of the name that the
author wrote. The nightly that `cargo-cgp` pins joins the spans of all these tokens, so an error
on the path, such as a missing field, would otherwise stand on the macro.

## What no test covers

- **A module inside a function.** It works, and the form of the re-export depends on it.
