# `check_components!` and `delegate_and_check_components!`: implementation

Both macros build a `CheckComponentsTable`, which becomes a trait and one empty impl for each
check. `check_components!` parses the table, and `delegate_and_check_components!` derives it from
a wiring table. The references of
[`check_components!`](../../reference/macros/check_components.md) and
[`delegate_and_check_components!`](../../reference/macros/delegate_and_check_components.md) have
the syntax, the rules of use, and the expansion. The types are in `check_components/` and
`delegate_and_check_components/`, under `cgp-macro-core/src/types/`.

## From entries to impls

`CheckComponentsTable::eval` writes the trait once. It then writes an impl for each
`EvaluatedCheckEntry`, which has one component, its parameters, and the place for an error:

| Type | Written as | Gives |
| --- | --- | --- |
| `CheckKey` | a type or a list | one component for each element |
| `CheckValue` | a type or a list, behind the colon | one list of parameters for each element |
| `TypeWithGenerics` | an element of a `CheckValue` | the parameters, with the generic parameters that the element declares |
| `CheckEntry` | a key with an optional value | each pair of a component and parameters |
| `KeyWithCheckParams` | a key of a wiring table, with its attribute | the `CheckEntry` values of that key |

**A missing value stays `None` until the impl is written,** and becomes `()` there. An empty list
of values takes the same way, which is
[an issue in the reference](../../reference/macros/check_components.md#known-issues). An empty
list of keys gives no pair, and so no impl.

**The generic parameters of an entry and of the table are joined without a comparison,** as in
[a wiring table](delegate_components.md#the-parameters-of-an-impl). A name that both declare fails
with `E0403`.

**Under `#[check_providers]`, the context is an argument of the trait.** The impls are then for
the providers, so the context needs another place. The supertrait could name it, as in
`trait CheckGen<..>: IsProviderFor<__Component__, Gen<T>, ..>`. The generic parameters of the
table stand on the impls alone, though, so `T` would be unknown in the trait. As an argument, the
context stands in the impl, which declares `T`:

```rust
trait CheckGen<__Component__, __Context__, __Params__: ?Sized>:
    IsProviderFor<__Component__, __Context__, __Params__>
{}

impl<T> CheckGen<AreaCalculatorComponent, Gen<T>, ()> for RectangleArea {}
```

**An empty table is accepted, and checks nothing.** The macro cannot tell a table that its author
has emptied while editing from one that is meant to be empty, and the empty one does no harm. A
table whose entries all have `#[skip_check]` is accepted as well. An empty `#[check_providers()]`
is refused, since it would turn off the check of each component that the table lists. The tests
have the refusal, and no empty table.

## Entries from a wiring table

`delegate_and_check_components!` parses the [`DelegateTable`](delegate_components.md) of
`delegate_components!`, and emits its impls unchanged. `to_check_components` reads the check table
from the keys:

- **A key brings its generic parameters along.** `<I> FooComponent<I>: AnyFoo` needs a check
  `impl<I> .. <FooComponent<I>, ()>`, or `I` would be unknown there. A check entry can declare
  parameters only with its value. So a key that has some gets the value `()` with them, and each
  type of `#[check_params]` gets them too.
- **A parameter that the key does not name is reported once more** than under
  `delegate_components!`, since the check's impl declares it as well (`E0207`).
  [`entry_generic_checked`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unconstrained-generic/entry_generic_checked.rs)
  in `cargo-cgp` shows it.
- **The attributes of a list and of a key inside it are joined** by `CheckParamsAttribute::merge`.
  It keeps a type that stands at both places twice, and the two impls conflict.

**A `type` statement gives the checks of its key,** before those of the entries, with the
attributes in front of `type`.

**A path, a redirect, and every other statement give no check.** A check names a component and its
parameters. The macro does not know which segments of a path are parameters, or which components a
namespace or a loop brings. The key of a redirect does name its component, as in
`FooComponent => @app.FooComponent`, but the macro has no support for it yet.
`ToKeysWithCheckParams` returns no key for these forms. It refuses an attribute on them, which
would otherwise be lost without a word.

**A nested table is not visited.** The outer key is the one that is checked, so an attribute on an
inner key has no meaning here. `delegate_components!` refuses such an attribute, by
`validate_attributes`, and this macro does not call that function. The
[limitation in the reference](../../reference/macros/delegate_and_check_components.md#known-limitations)
has the reason.

## Error spans

**An unmet check stands on the component.** rustc reports an unmet supertrait at the type that the
impl is for, which is the context. All checks of a table share the context, so each error would
stand at the same place. `override_span` therefore moves the context's tokens onto the component.
`CheckEntry::eval` takes the parameter in place of the component when the entry has more
parameters than components.

The fixture
[`missing_dependency`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/missing_dependency.rs)
of `cargo-cgp` guards this place. The snapshots of `cgp` have no spans, so they cannot show a
change.

**Under `#[check_providers]`, nothing is moved.** The impls are for the providers, so an unmet
check stands on the provider. The message names the component.

**The move misleads whatever else reads the place of the context.** An error on the context's name
stands on each component, and an editor does not find the context's struct from its name. The
[reference](../../reference/macros/check_components.md#known-issues) has this issue. A fix moves a
token that the macro writes, such as one of a helper item, and leaves the context where it is.

**A conflict is marked from the name of the macro to the later entry.** An impl's place runs from
its first token to the type that it is for. The mark therefore ends where an unmet check would
stand, which can also be a parameter or a provider. The macro writes the first token, whose place
is the whole call. The wiring macros use
[`override_item_span`](delegate_components.md#error-spans) against this, and the checks do not,
which is [an issue in the reference](../../reference/macros/check_components.md#known-issues) too.
In the combined macro, the conflicts of the wiring stand on the entries, and the conflict of the
checks beside them does not.
