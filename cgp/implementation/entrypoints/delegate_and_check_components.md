# `delegate_and_check_components!`: implementation

`delegate_and_check_components!` wires a context and asserts the wiring in one step, by parsing the
shared `DelegateTable`, evaluating its delegation half, and deriving a `CheckComponentsTable` from
the delegation keys. This document covers how that fusion works internally; for the accepted syntax
and the complete expansion a user sees, read the reference document
[reference/macros/delegate_and_check_components.md](../../reference/macros/delegate_and_check_components.md).

## Entry point

The macro is driven by the thin `delegate_and_check_components` function in
[cgp-macro-lib/src/delegate_and_check_components.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/delegate_and_check_components.rs).
It parses the body into an [`ItemDelegateAndCheckComponents`](../asts/check_components.md) (a
wrapper around a `DelegateTable`), derives the check table from it, evaluates the delegation half
through the shared `DelegateTable`, and emits both halves:

```rust
let item: ItemDelegateAndCheckComponents = parse2(body)?;
let check_table = item.to_check_components()?;
let evaluated_table = item.table.eval()?;
let check_items = check_table.to_items()?;
Ok(quote! { #evaluated_table  #( #check_items )* })
```

All real logic lives in `cgp-macro-core`. The macro shares both stacks it fuses: the
[`delegate_component` stack](../asts/delegate_component.md) for the wiring half and the
[`check_components` stack](../asts/check_components.md) for the checking half.

## Pipeline

The macro reuses two existing pipelines rather than defining its own. The delegation half is exactly
`DelegateTable::eval`, unchanged from [`delegate_components!`](delegate_components.md), so the
wiring impls are identical to what that macro emits. The checking half is derived:
`to_check_components` reads the delegation keys, converts each into a check entry, and packages them
into a `CheckComponentsTable` whose `to_items` is exactly the
[`check_components!`](check_components.md) pipeline. The only new work is the key-to-check-entry
conversion and the per-entry `#[check_params]`/`#[skip_check]` handling.

## Generated items

The macro emits the delegation impls first (a `DelegateComponent` impl and an `IsProviderFor`
forwarding impl per entry, exactly as `delegate_components!` produces), then the check trait and one
impl per non-skipped entry, exactly as `check_components!` produces. The derived check trait
defaults to `__CanUse{Context}` (not `__Check{Context}`), so a `delegate_and_check_components!` and
a `check_components!` block can coexist once each in the same module:

```rust
// delegate_and_check_components! { MyContext { NameGetterComponent: UseField<Symbol!("name")> } }
impl DelegateComponent<NameGetterComponent> for MyContext {
    type Delegate = UseField<Symbol!("name")>;
}
impl<__Context__, __Params__: ?Sized>
    IsProviderFor<NameGetterComponent, __Context__, __Params__> for MyContext
where
    UseField<Symbol!("name")>: IsProviderFor<NameGetterComponent, __Context__, __Params__>,
{}
// … then the checking half:
trait __CanUseMyContext<__Component__, __Params__: ?Sized>:
    CanUseComponent<__Component__, __Params__>
{}
impl __CanUseMyContext<NameGetterComponent, ()> for MyContext {}
```

A table-level `#[check_trait(Name)]` overrides the derived name. A generic table threads its
generics through both halves, since both reuse the same `impl_generics` from the parsed
`DelegateTable`.

## Behavior and corner cases

**Every delegated key is checked by default.** The conversion walks the delegation entries and
produces one bare check entry per key, so wiring an entry with no attribute both delegates and
checks it.

**`#[check_params(...)]` supplies the parameters the check needs.** A component with generic
parameters has a parameter-generic `DelegateComponent` impl but a check that needs concrete
parameters, so `#[check_params(...)]` provides them: each listed parameter becomes its own check
impl, while the single delegation impl stays generic. `#[skip_check]` contributes the delegation
impls but no check impl.

**The two attributes are mutually exclusive and merge across bracket levels.** `#[check_params]` and
`#[skip_check]` cannot both apply to one key, and at most one of each may appear. For an array key,
a block-level attribute on the bracket merges with each inner key's own attribute: two
`#[check_params]` lists concatenate, without deduplicating, so a parameter named at both levels
yields two identical check impls and an `E0119`, while combining `#[skip_check]` with
`#[check_params]` is an error.

**A per-key generic list is threaded onto the derived check impl.** A delegation key that introduces
its own generic parameters (`<I> FooKey<I>: …`) carries them into the check half, so the generated
check impl binds them (`impl<I> __CanUse…<FooKey<I>, …> for Context {}`) rather than referencing
them unbound. `KeyWithCheckParams` attaches the key's generics to every check value it produces: a
bare `#[check_params(…)]`-less key gets a unit-params value carrying the generics, and each
`#[check_params(…)]` parameter carries them too, so the merge in `CheckComponentsTable::eval` binds
them alongside the table-level generics.

**Statement forms and non-plain keys are not checked.** The `open`/`namespace`/`for` statements and
redirect (`=>`) and `@`-path keys still produce delegation impls through `eval`, but the conversion
generates no check entries for them; it validates that they carry no attributes rather than silently
ignoring one. Path keys on the delegation side are likewise dropped from the check half. This means
a per-value `open` dispatch is wired but not checked.

## Failure modes

Because the macro reuses the `delegate_components!` and `check_components!` pipelines, its
accepted-but-uncompilable inputs are the same ones those macros defer to the compiler. A **duplicate
key** produces `E0119` on the wiring side (and, if checked, the check side too), the
[conflicting wiring](../../errors/wiring/conflicting-wiring.md) error class. A **missing impl-side
dependency** is what the check half exists to surface: the
[check-trait failure](../../errors/checks/check-trait-failure.md) error class, reported at the
wiring site rather than lazily at the call site. A **per-entry generic that never reaches the key**
is the [unconstrained generic](../../errors/wiring/unconstrained-generic.md) error class, which
the compiler reports once more than under `delegate_components!`, since the check impl copies the
entry's generic list too
([`entry_generic_checked`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unconstrained-generic/entry_generic_checked.rs)).

A table whose every entry is `#[skip_check]` (or an empty table, or one whose only key is an empty
array) still emits the check trait but no check impls, so it verifies nothing; this parallels the
empty `#[check_providers()]` that `check_components!` rejects, but here it is accepted because
skipping every entry is a legitimate, if degenerate, request.

## Known limitations

The attribute check does not reach nested tables. `delegate_components!` runs `validate_attributes`,
which recurses through mapping values, but this macro validates only the keys its conversion walks,
and the conversion never descends into a `UseDelegate<new Inner { … }>` value. An attribute on an
inner key is therefore dropped without an error. A check attribute could not take effect there
anyway, since only the outer key becomes a check entry, but the entry under a false `#[cfg]` stays
in the table. The form is legacy and CGP's macros do not support `#[cfg]`, so the macro does not run
the recursive validator, which would reject the attribute. The
[reference](../../reference/macros/delegate_and_check_components.md#known-limitations) describes the
user-visible side.

## Snapshots

Every `snapshot_delegate_and_check_components!` invocation across the suite is indexed here, since
these snapshots belong to this entrypoint:

- [checking/delegate_and_check_basic.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/checking/delegate_and_check_basic.rs):
  the basic form: two entries wired and checked, with the check trait renamed via
  `#[check_trait(...)]`.
- [checking/delegate_and_check_generic.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/checking/delegate_and_check_generic.rs):
  a generic context (`<T> MyContext<T>`) threaded through both halves, with the check trait
  defaulting to `__CanUse{Context}`.
- [checking/delegate_and_check_params.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/checking/delegate_and_check_params.rs):
  `#[check_params(...)]` supplying parameter tuples, an array key wiring several components to one
  provider, and a block-level `#[check_params(...)]` on the bracket merged with each entry's own.
- [checking/delegate_and_check_generic_key.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/checking/delegate_and_check_generic_key.rs):
  a delegation key carrying its own generic parameters (`<I> BarGetterAtComponent<I>`) whose
  generics are threaded onto the derived check impl, with a `#[check_params((I, Index<0>))]` value
  that mentions the key generic.
- [dispatching/use_delegate_getter.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/dispatching/use_delegate_getter.rs):
  a `UseDelegate`-table value wired and checked in one step, exercising the legacy nested-table form
  through this macro.
- [checking/delegate_and_check_skip.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/checking/delegate_and_check_skip.rs):
  a `#[skip_check]` entry beside two checked ones: the skipped key keeps its delegation impls and
  gets no check impl, and since the context lacks the skipped getter's field, the file compiling
  shows the skip took effect.

## Tests

- The snapshot files above are compile-only tests, so a successful build is the passing assertion
  for both the wiring and the derived check.
- [parser_rejections/delegate_and_check_components.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/delegate_and_check_components.rs)
  covers the check attributes the macro refuses: a `#[skip_check]` merged with a `#[check_params]`
  across a list key and its element (the case that only exists once the two are merged, so neither
  attribute is wrong on its own), two check attributes on one key, `#[skip_check]` given arguments,
  an unrecognized per-entry attribute, and `#[check_providers]` on the table, which belongs to the
  standalone `check_components!`.

## Source

- Entry point: `delegate_and_check_components` in
  [cgp-macro-lib/src/delegate_and_check_components.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/delegate_and_check_components.rs).
- Wrapper item, key-to-check conversion, and attribute types:
  [cgp-macro-core/src/types/delegate_and_check_components/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/delegate_and_check_components/),
  documented with the `check_components!` stack in
  [asts/check_components.md](../asts/check_components.md).
- The `__CanUse{Context}` default name and `#[check_trait]` handling are in `item.rs`, the
  `#[check_params]`/`#[skip_check]` parsing and mutual exclusion in `check_params.rs`, the per-key
  conversion in `key_with_check_params.rs`, and the walk over delegation entries in
  `to_keys_with_check_params.rs`.
- Reuses the [`DelegateTable`](../asts/delegate_component.md) for the wiring half and the
  [`CheckComponentsTable`](../asts/check_components.md) for the checking half.
