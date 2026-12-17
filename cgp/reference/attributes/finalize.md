# `#[finalize]`

`#[finalize]` on a [`#[cgp_builder]`](../macros/cgp_builder.md) function finishes the build: the
body returns the last step's output, and the macro turns it into the finished record with
[`FinalizeBuild`](../traits/has_builder.md), so the function returns the context itself.

## Purpose

A composite without `#[finalize]` returns a partial record, which its caller finishes with
`finalize_build()`. `#[finalize]` moves that call into the composite. With an initializer composite,
one that takes no receiver, a program then builds a context in one call, such as
`App::load_app(text)?`, and writes neither `App::builder()` nor `.finalize_build()`.

## Syntax

The attribute is written without arguments. The function's success type names what it finishes:

```rust
#[cgp_builder]
#[finalize]
#[use_type(HasErrorType.Error)]
#[use_builder(InitConfig, BuildCache)]
pub fn load_app(text: &str) -> Result<Self, Error> {
    Self::init_config(text)?.build_cache()
}
```

The success type takes one of these forms:

- **`Self` in an initializer composite:** the context the composite runs on.
- **`Self::Target` in a composite that takes `self`:** the target of the partial record that `self`
  holds. One such composite finishes every context whose steps it chains.
- **A concrete type,** as `App`: that context alone.

Under `#[finalize]`, the last `#[use_builder]` step needs no `=> Name`, and the last output takes
the hidden name `__Last__`.

## Expansion

The attribute changes three parts of the composite, as the `builder_functions` target's snapshot of
`load_app` pins them:

```rust
impl<__Context__, __Chain0Step0__, __Last__> LoadApp for __Context__
where
    Self: HasErrorType,
    Self: InitConfig<Output = __Chain0Step0__>,
    __Chain0Step0__: BuildCache<Output = __Last__>,
    __Chain0Step0__: HasErrorType<Error = <Self as HasErrorType>::Error>,
    __Last__: HasErrorType<Error = <Self as HasErrorType>::Error>,
    __Last__: FinalizeBuild<Target = Self>,
{
    type Output = Self;
    fn load_app(text: &str) -> Result<Self::Output, <Self as HasErrorType>::Error> {
        let __built__: Result<__Last__, <Self as HasErrorType>::Error> =
            (move || -> Result<__Last__, <Self as HasErrorType>::Error> {
                Self::init_config(text)?.build_cache()
            })();
        __built__.map(<__Last__ as FinalizeBuild>::finalize_build)
    }
}
```

- **The bound:** the last output gets `FinalizeBuild<Target = R>`, where `R` is the success type.
  For `Self::Target`, `R` is `<Self as PartialData>::Target`, and the impl adds `Self: PartialData`.
- **The output:** `type Output` is the success type rather than the last output.
- **The body:** the body runs in a `move` closure that returns the last output, or in an
  `async move` block that the function awaits in an async composite. Its result passes through
  `finalize_build`, mapped over the `Result` or applied to a plain value. A `return` or `?` in the
  body therefore leaves the closure or block with the last output, as the body's code expects.

The call names `FinalizeBuild` by its trait path, so the user's module does not import it.

## Examples

A composite that takes `self` and returns `Self::Target` finishes two different contexts:

```rust
#[cgp_builder]
#[finalize]
#[use_type(HasErrorType.Error)]
#[use_builder(BuildCache)]
pub fn finish_with_cache(self) -> Result<Self::Target, Error> {
    self.build_cache()
}

let app = App::init_config("2")?.finish_with_cache()?;
let other = OtherApp::init_config("2")?
    .build_field(PhantomData::<Symbol!("label")>, "other".to_owned())
    .finish_with_cache()?;
```

## Related constructs

`#[finalize]` is a companion attribute of [`#[cgp_builder]`](../macros/cgp_builder.md), whose
chains [`#[use_builder]`](use_builder.md) declares. It calls `FinalizeBuild` from the
[`HasBuilder` family](../traits/has_builder.md), and pairs with the initializer steps that
[`#[builder]`](builder.md) generates on a source without a receiver.

## Known issues

These cases are rejected or worth recognizing:

- **Rejections:** `#[finalize]` with arguments, a second `#[finalize]`, and `#[finalize]` on
  `#[cgp_fn]`, `#[cgp_module]` and its functions, and `#[cgp_impl]`, each with its own message.
- **The success type differs from what the body returns,** since the body returns the last step's
  output and the macro finishes it.
- **A finalizing composite ends a chain.** Its `Output` is the finished context, which lacks builder
  methods, so it cannot serve as a step of another composite.
- **The closure moves its captures.** The body runs in a `move` closure or block, so it takes
  ownership of the arguments it reads, as any `move` closure does.

## Source

- Parsing: `#[finalize]` in `FunctionAttributes::parse` in
  [crates/macros/cgp-macro-core/src/types/attributes/function.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/function.rs).
- The bound and the body: `finalize_target` and `finalize_block` in
  [crates/macros/cgp-macro-core/src/types/cgp_builder/item.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_builder/item.rs).
- Implementation document:
  [implementation/entrypoints/cgp_builder.md](../../implementation/entrypoints/cgp_builder.md).
