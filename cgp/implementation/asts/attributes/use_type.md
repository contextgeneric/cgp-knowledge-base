# `#[use_type]`: the AST stack

`#[use_type]` imports an abstract type: the macro resolves the imports against one another, replaces
each bare name in the host by its qualified form, and adds the bounds. This document covers the
types and the reasons behind these steps. The [attribute-modifier overview](README.md) covers how a
host collects its attributes, and the references on
[imports](../../../reference/attributes/use_type.md) and
[open imports](../../../reference/attributes/use_type_open.md) the syntax and the expansion.

One import parses into a `UseTypeAttribute`, with the trait's path, the context, and a list of
`UseTypeIdent`, one for each name with its rename, its pin or `open`, and its own arguments. A host
keeps all its imports in one `UseTypeAttributes`, which owns the transform.

Three methods of `UseTypeAttribute` hold rules that several steps share:

- **`replace_ident`** gives a replacement the span of the name that the user wrote. The caret of a
  [misspelled type](../../../errors/lowering/unresolved-imported-type.md) stands on that name
  because of it, and not on the whole macro.
- **`groundable_types`** lists the positions of an import that may name another import: the context,
  the type arguments of the trait, and the type arguments of an open name. The step that resolves
  them, the bounds, and the check for a cycle all read this one list.
- **`open_alias_path`** gives the path of the module's alias, with its arguments in the order in
  which `#[cgp_module]` declares them.

## `UseTypeAttributes` and the three-step transform

`transform_item_trait` and `transform_item_impl` take the same steps for a generated trait and a
generated impl:

1. **Resolve.** `forbid_duplicate_aliases` rejects a name that two imports give, and
   [`ground_specs`](#ground_specs) then qualifies the groundable positions. The first check gives
   each name one owner, which the second relies on.
2. **Replace.** One pass of [`SubstituteAbstractTypes`](#substituteabstracttypes) handles all
   imports. On an impl with an open import, [`OpenModuleTypes`](#openmoduletypes) runs before it.
3. **Add the bounds.** On a trait, an import from `Self` becomes a supertrait, and one from another
   context a `where` predicate, without which the signatures would not be well formed. On an impl,
   `derive_use_type_predicates` gives one predicate for each import, with the pins as bindings. A
   pin never reaches a trait.

**The place of the transform in its host is what lets other attributes name an import.** Implicit
arguments, `#[uses]`, `#[handle_log]`, and `#[handle_error]` are lowered before it, so the pass
replaces the names in what they generate. The `#[use_provider]` bounds and the extra predicates of
`BlanketTraitBuilder` join the impl after it, through `add_late_predicates`, which replaces the
names in them first. A new attribute that adds a predicate belongs to one of these two groups.

`resolved_specs_for` gives the resolved imports with another type in place of `Self`, for the
aliases of `#[cgp_module]`, which are generic over their own `Context`.

## The pins

A pin becomes a binding on the trait, and `PathWithTypeArgs::to_bound_tokens` merges it into the
arguments that the trait's path has already: `HasFooType<u8, Foo = u32>`. A caller that appended the
bindings itself would write `HasFooType<u8><Foo = u32>`, which fails inside the macro without naming
a cause. The method puts the bindings after the path's own arguments, as Rust wants them.

The right side of a pin goes through the same replacement as the rest of the item, against the
resolved imports. So `{Transaction = Tx<Db>}` needs no rule beside `{HashedPassword = Password}`.
`specs_excluding_alias` leaves the pinned name out. Otherwise `{Foo = Foo}` would become a bound
that says nothing, `Foo = <Self as HasFooType>::Foo`, in place of a pin to the user's own `Foo`.

**Two pins that name each other are emitted, unlike two contexts that do.** Two contexts in a cycle
have no order in which to resolve them, so the macro has nothing to emit. Two pins have a meaning:
they say that two types are equal, which a context can satisfy. Only the solver knows that it cannot
use the two bounds together, so the macro leaves the `E0275` to it.

## `ground_specs`

`ground_specs` resolves each import after those that it depends on, and rejects a cycle. Both are
one walk over one graph, since a cycle is exactly the case without such an order. An edge stands for
each name in a groundable position that another import gives. `collect_bare_aliases` finds these
names with the same function that the replacement uses, `bare_alias_ident`, so the graph sees each
reference that the replacement would rewrite.

**Do not resolve by repeating the replacement until nothing changes.** On a list without a cycle,
that gives the right result. On a cycle, each round wraps the names in one more layer, so the check
"is a bare name left?" finds nothing, and the compiler reports an `E0425` four levels deep in a
projection. In the order of the dependencies, an import is only ever resolved against finished ones,
so no replacement can hold a bare name.

The name of the trait itself is not a groundable position. In `HasFooType.Foo, Foo.Bar`, the second
`Foo` must be a trait, and an import is a type. Left alone, it gives an `E0405` on the word that is
wrong.

## `SubstituteAbstractTypes`

The visitor holds all resolved imports, so one pass is enough, and the order of the imports does not
matter. It replaces a name in two kinds of position:

- **A type** that is the name alone: one segment, without arguments, a qualifier, or a leading `::`.
- **The first segment of an expression's path with two or more segments.**
  `Transaction::begin(pool)` becomes `<<Self as HasTransactionType>::Transaction>::begin(pool)`,
  since `<Self as Trait>::Assoc::method` is not valid syntax. The new path keeps the
  attributes of the old one. A name alone in an expression is a value, such as a unit struct, and
  stays.

These positions stay as they are written:

- **The qualifier of a type,** as `Pool::Conn`. The replacement would be
  `<<Self as HasPoolType>::Pool>::Conn`, which Rust rejects with an `E0223`, and the macro does not
  know the trait of `Conn`.
- **The body of a macro call.** `syn` keeps it as tokens. `#[cgp_impl]` does replace `Self` in
  tokens, but `Self` can only be the type, while an imported name can also be a variant, a field, or
  a value. A rewrite would need the grammar of each macro, which is past
  [the limit on checks](https://github.com/contextgeneric/cgp/blob/main/crates/macros/README.md#keep-the-macros-simple).
  The reference has both cases as limitations.

## `OpenModuleTypes`

The visitor gives the module's alias its arguments in the expressions and patterns of an impl:
`Amount { .. }` becomes `Amount::<Self> { .. }`. It runs before the replacement, which would turn
`Outcome::Held { .. }` into a qualified path, and such a path is unstable in a struct expression
(`E0658`).

The module is another item, so the visitor cannot look up what a name is. It takes a call or a tuple
pattern of one segment for a tuple struct, and a longer path for a variant. For the same reason, it
leaves a pattern with a `..` before another element, `Pair(.., b)`, as it is.

**The rewritten path has the place of the written name.** rustc reports a missing field on the
path. It joins the places of the path's names, of each `::`, and of the `<` and the `>`. One token
with the macro's place moves the error to the macro, and one from the attribute moves it to the
attribute. `place_at` therefore sets the place of all these tokens, and keeps the scope of each
name. The arguments keep their own places. A wrong import is reported at each literal and pattern
too, since the alias's name stands there.

The form that replaces a tuple struct takes further places from the author. Its braces get the
place of the parentheses, since an error on the whole expression needs it. The index of each
field, as the `0` of `{ 0: a }`, gets the place of its argument or pattern, so an error on a
surplus one (`E0560`, `E0026`) stands there.

No test checks the places, because `proc-macro2` cannot read them outside a macro.

The struct expression that replaces a call of a tuple struct keeps the attributes of the call. An
attribute on one argument ends up on the value of a field, where Rust refuses it with an `E0658`.

The visitor runs on impls alone. The trait hosts that can have a default body reject an open import.

## Gaps in the tests

No test has these forms, which all work: a trait's path with a leading `::`, an empty list
`HasFooType.{}`, and `in Self`. The names that stay as they are in a type's qualifier and in a call
such as `vec![…]` have no test either, apart from
[the fixtures on module types](../../../errors/lowering/module-type-uses.md).
