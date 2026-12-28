# `#[async_trait]`: implementation

`#[async_trait]` adds `#[allow(async_fn_in_trait)]` to a trait and returns every other item
unchanged. The reference document
[reference/macros/async_trait.md](../../reference/macros/async_trait.md) covers its use and its
limitations; this document covers what a change of the macro has to keep.

The macro is one function, `allow_async_fn` in
[cgp-async-macro/src/allow_async_fn.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-async-macro/src/allow_async_fn.rs).
The crate does not use `cgp-macro-core`.

## Behavior and corner cases

**The passthrough on other items is deliberate.** A host macro such as [`#[cgp_fn]`](cgp_fn.md)
copies the attribute onto the impls that it generates beside a trait, so an item that does not parse
as an `ItemTrait` is returned as it came.

**The `#[allow]` goes after the trait's own attributes.** The last level attribute on an item
decides, so in front it would lose to a `#[deny(async_fn_in_trait)]` or a `#[deny(warnings)]` of the
trait.

**The methods stay as they are.** A rewrite to `-> impl Future` would have to turn a default body
into an `async move` block, which is not the body of an `async fn`: an argument written as `_` or as
a pattern would be dropped before the body runs, and a boxed value would not be coerced to the
declared return type. `async_and_send/default_body.rs` has a case for each.

## Tests

No snapshot shows the macro's output, since a `snapshot_*!` macro records what its host macro gives
before `#[async_trait]` runs. The `async_and_send` target of `cgp-tests` pins the behavior instead.
