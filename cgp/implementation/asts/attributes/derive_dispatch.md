# `#[derive_dispatch]`: the AST stack

`#[derive_dispatch]` on a `#[cgp_component]` trait adds one hidden walk trait per method and a
`UseDispatch` provider impl, so a context can dispatch the value each method marks with
`#[dispatch]` on its enum variant. It is a modifier attribute collected by the component host. This
page covers its AST type, the preprocessing step that strips and records the markers, and the
generator that builds the walk and wraps it in the `UseDispatch` impl. The walk itself, which
[`#[cgp_auto_dispatch]`](../cgp_auto_dispatch.md) shares, is in [the dispatch walk](../dispatch.md). The shared collection mechanism lives in the
[attribute-modifier overview](README.md). For the user-facing syntax and expansion, read the
reference document
[reference/attributes/derive_dispatch.md](../../../reference/attributes/derive_dispatch.md).

## `DeriveDispatchAttribute`

The attribute parses into a `DeriveDispatchAttribute`, which has no content, since the markers hold
it. `DeriveDispatchAttribute::parse_attribute` accepts only a bare `Meta::Path` and rejects any
argument list with the message that tells the user to mark each method with `#[dispatch]`.
`CgpComponentAttributes::parse` collects it into the
`derive_dispatch: Option<DeriveDispatchAttribute>` field, and rejects a second attribute on the same
trait, spanned on it, with `` `#[derive_dispatch]` may appear once on a component ``.

## The preprocessing step

`CgpComponentAttributes::preprocess` runs the step right after `parse`, before `#[extend]` adds its
supertraits and before `#[use_type]` rewrites the trait, so every error points at the source the
user wrote. With the attribute, it calls `extract_dispatch` and keeps the stripped trait. Without
it, it calls `reject_stray_dispatch_markers`, which fails on the first `#[dispatch]` it finds. The
stripped trait then goes through the usual pipeline, so the consumer trait, the provider trait, and
`#[derive_dyn]`'s copy carry no marker.

`extract_dispatch(item_trait, imported_types)` is the marker pass, `extract_dispatch_markers`,
followed by the shared [`validate_dispatch`](../dispatch.md#validation) in `#[derive_dispatch]`'s
wording. The marker pass walks the trait's items once:

- **Each method** goes through `extract_method_marker`, which removes every `#[dispatch]` from the
  receiver and the arguments, rejects a typed receiver, a marker with arguments, and a second
  marker, and records the marker's position, its form, and the target it implies. A marked argument
  is classified by `classify_argument`, which accepts `P`, `&P`, or `&mut P` for a type parameter of
  the trait that the method's own generics do not shadow. It reads through parentheses and through
  the invisible group that a `macro_rules!` `$t:ty` fragment puts around a type.
- **Each associated const** is rejected, through the shared `associated_const_error`.
- **The target** of the first method must match every later one's, or the trait mixes receiver and
  argument dispatch or two parameters, which is rejected on the later marker.
- **A trait without methods** is rejected after the items.

`validate_dispatch` then rejects the dispatched type outside each marked value, in a method's
signature, its bounds, or an associated type's bounds, and, under receiver dispatch, a supertrait
type projected on `Self` by hand, whose message tells the user to import it with `#[use_type]`.

The step's result is the stripped trait and a [`DispatchRecords`](../dispatch.md#the-records), which
`PreprocessedCgpComponent` holds beside the attributes. Its `imported_types` hold, under receiver
dispatch, the own name of each type the trait imports with `#[use_type]`, which `preprocess` reads
from the `UseTypeAttributes` whatever alias the trait writes it as.

## The generator

`PreprocessedCgpComponent::eval` calls the [dispatch walk](../dispatch.md)'s
`to_component_dispatch_items` with the records and the provider trait, once `#[use_type]` has
rewritten the signatures. The result, a `DispatchItems` with the helpers, the walks, and the walk's
entry, goes into `EvaluatedCgpComponent`, and `to_dispatch_items.rs` emits it.
`EvaluatedCgpComponent::to_dispatch_items` returns the items, and `to_use_dispatch_provider_impl`
the `UseDispatch` impl, and each returns nothing for a component without the attribute.

`use_dispatch_impl` wraps the entry in the impl of the provider trait for `UseDispatch<__Inner__>`,
with the provider trait's attributes and safety, the entry's generics and predicates, its associated
types, and its methods in the provider form. The callee is `DispatchCallee::Provider`, so each walk
takes `__Inner__` and its `Either` impl calls
`<__Inner__ as Provider<…, __Value__>>::method(…)`.

`to_use_dispatch_provider_impl` wraps the impl in an `ItemProviderImpl`, which pairs it with an
`IsProviderFor` impl under the same generics and predicates. `EvaluatedCgpComponent::to_items` emits
the walks after the `#[derive_dyn]` items that follow the marker struct, and `to_provider_impls`
adds the `UseDispatch` impl after the `UseDyn` impl.

## Behavior and corner cases

The walk's own behavior, its lifetime cases, `async` methods, and `#[track_caller]`, is in the
[dispatch walk's Behavior and corner cases](../dispatch.md#behavior-and-corner-cases). These cases
belong to the component form:

**Imported projections follow the import's own name.** `imported_projections` finds each projection
`<__Context__ as Tr>::X` in the provider trait whose `X` is in `imported_types`, and `WalkNames`
names its walk parameter after `X`, so `HasErrorType.{Error as Failure}` binds `__Error__`, and two
traits' `Error` imports bind two parameters. A projection that no method names gets no parameter.

**`async` is read from the provider trait.** The specification copies the provider trait's
signatures, and a method that returns `impl Future` gets an asynchronous walk too.

**`#[track_caller]` reaches `UseDispatch`'s method through the provider trait.** The walk's
`dispatch` declaration takes the provider method's `#[track_caller]`, and `UseDispatch`'s method
inherits the attribute from the provider trait.

**`#[cgp_getter]` rejects the attribute, and `#[cgp_type]` fails its preprocessing.**
`ItemCgpGetter::to_items` checks `derive_dispatch` and returns a spanned error on the trait. A
`#[cgp_type]` trait goes through the same preprocessing, which fails on a trait without methods.

## Known issues

**A borrowing enum dispatches by reference only as `'static`.** Under `&self`, `&mut self`, or a
marked `&P` with an elided or method lifetime, `UseDispatch`'s
`for<'__a__> P::Fields: Walk<'__a__, …, P::ExtractorRef<'__a__>>` bound holds only for an enum that
outlives every lifetime, since `ExtractorRef<'__a__>` requires `Self: '__a__`. An outlives marker in
the walk's parameters does not remove the limit. A `Borrowed<'a>` therefore dispatches only as
`Borrowed<'static>`, and an `Event<&'a str>` only as `Event<&'static str>`, where a borrow for the
enum's own lifetime would be correct:

```rust
#[cgp_component(LengthGetter)]
#[derive_dispatch]
pub trait HasLength {
    fn length(#[dispatch] &self) -> usize;
}
// With `local: String`, `Borrowed::Word(Word(local.as_str())).length()` fails to prove the walk's
// bound, while a `Borrowed<'static>` dispatches.
```

**An async method that returns a borrow of its dispatched value gives a future that is not provably
`Send`.** `names_lifetime_outside` finds `'__a__` in the return, so the walk keeps its lifetime
parameter. Requiring `Send` then fails with rustc's "not general enough" error on the walk's impl,
under rust-lang issue 100013. By the design report's reading, a walk without the parameter cannot
serve such a method, since the payload's borrow would live only as long as the walk's local
binding. No probe has tested that reading.

**A self-containing enum overflows with a provider generic over the context.** Under argument
dispatch, a `Box<Expr>` payload whose provider is generic over the context and names
`CanEvaluate<Expr>` in `#[uses]` makes `UseDispatch`'s bound for `Expr` depend on itself, and rustc
reports `E0275`. A provider written for the concrete context dispatches.
