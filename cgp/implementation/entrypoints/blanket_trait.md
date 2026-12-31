# `#[blanket_trait]`: implementation

`#[blanket_trait]` emits the trait as it is written, and an impl for every type with its
supertraits, which takes the default of each method and constant.
[The reference](../../reference/macros/blanket_trait.md) has the syntax, the refused items, and
the expansion.

The macro has one stage, `ItemBlanketTrait::to_items` in `types/blanket_trait.rs`. It copies the
items of a trait, while the other macros with a blanket impl fill
[the shared builder](cgp_fn.md#the-shared-builder), whose file is beside it. A change to that
builder does not reach this macro. The two also differ in the order of the parameters: here, the
context stands after those of the trait.

**An associated type becomes a parameter of the impl,** because the macro cannot tell which
supertrait fixes the type. The impl has the parameter `__FooBarType__` with
`type FooBar = __FooBarType__;`, and the bound of the supertrait, such as
`HasFooTypeAt<Bar, Foo = __FooBarType__>`, fixes it. When no supertrait does, rustc reports the
parameter (`E0207`).

**`assoc_type_param_ident` gives each parameter a reserved name that holds the type's own,** since
a trait may declare several types. A reserved name hides no trait or type that a bound uses. The
ending `Type__` keeps the parameter of a type called `Context` apart from `__Context__`.

`AssocTypeParamsVisitor` first replaces each `Self::FooBar` in the whole trait, so that the
supertraits, the bounds, the signatures, and the default bodies agree. It knows only this
spelling, which is
[an issue in the reference](../../reference/macros/blanket_trait.md#known-issues).

**The predicate on the context is always written.** A trait without supertraits gives
`__Context__:`, an empty bound that Rust accepts.

**The impl repeats the attributes of the trait and of each item, and the `unsafe` of the trait.**
An `unsafe trait` needs an `unsafe impl`. For some attributes the copy is wrong, as the same issue
list says.

## What no test covers

- **A trait with parameters of its own, an `unsafe trait`, and a trait with an attribute,** such
  as `#[async_trait]`. Each works, as tried by hand.
- **An associated type that no supertrait fixes.**
