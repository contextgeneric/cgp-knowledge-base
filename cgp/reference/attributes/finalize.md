# `#[finalize]`

`#[finalize]` on a [`#[cgp_builder]`](../macros/cgp_builder.md) function finishes the build. The
body returns the last step's output, and the macro turns it into the finished record, so the
function returns the context itself.

## Purpose

A composite without `#[finalize]` returns a partial record, which its caller finishes with
`finalize_build()`. `#[finalize]` moves that call into the composite. A composite without a
receiver then builds a context in one call, as `App::load_app(text)?`.

## Syntax

The attribute takes no arguments. The success type of the function says what it finishes:

```rust
#[cgp_builder]
#[finalize]
#[use_type(HasErrorType.Error)]
#[use_builder(InitConfig, BuildCache)]
pub fn load_app(text: &str) -> Result<Self, Error> {
    Ok(Self::init_config(text)?.build_cache())
}
```

| The composite | Its success type | What it finishes |
| --- | --- | --- |
| takes no receiver | `Self` | the context that it is called on |
| takes `self` | `Self::Target` | the record that the partial record belongs to |
| either | a type such as `App` | that context alone |

- **`Self` in a composite that takes `self`** is the partial record, and not the finished one. The
  composite compiles, and every call fails, with a bare `E0599` as a method and an `E0271` through
  its trait. Write `Self::Target`.
- **The body returns the last step's output,** also when it leaves early with `return`. A call of
  `finalize_build()` in it fails with an `E0308`.
- **The last [`#[use_builder]`](use_builder.md) step** needs no `=> Name`.
- **Other hosts,** as `#[cgp_fn]`, `#[cgp_module]`, and `#[cgp_impl]`, refuse the attribute.

## Expansion

The impl of `load_app` shows the three parts that change:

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
                Ok(Self::init_config(text)?.build_cache())
            })();
        __built__.map(<__Last__ as FinalizeBuild>::finalize_build)
    }
}
```

- **The bound:** the last output needs `FinalizeBuild<Target = Self>`. For `Self::Target`, the
  target is `<Self as PartialData>::Target`, and the impl requires `Self: PartialData`.
- **The output:** `type Output` is the finished type.
- **The body:** it runs in a `move` closure, or in an `async move` block in an async composite, so
  that `?` and `return` leave with the last output. It takes ownership of the arguments that it
  reads, as every such closure does.

The call names `FinalizeBuild` by its path, so the module does not import it.

## Examples

A composite that takes `self` finishes every context whose steps it chains:

```rust
#[cgp_builder]
#[finalize]
#[use_type(HasErrorType.Error)]
#[use_builder(BuildCache)]
pub fn finish_with_cache(self) -> Result<Self::Target, Error> {
    Ok(self.build_cache())
}

let app = App::init_config("2")?.finish_with_cache()?;
let other = OtherApp::init_config("2")?
    .build_field(PhantomData::<Symbol!("label")>, "other".to_owned())
    .finish_with_cache()?;
```

## Known issues

- **`Self::Target` is read only as the whole success type.** Severity: low. Confidence: confirmed.
  In parentheses, inside another type, as `Option<Self::Target>`, or from a `$t:ty` fragment of
  `macro_rules!`, it fails with an `E0220`, "associated type `Target` not found for `Self`". Write
  `Self::Target` or `Result<Self::Target, E>`. A fix looks through the group in `finalize_target`,
  in `cgp_builder/item.rs`.

## Known limitations

- **A finalizing composite ends a chain.** Its output is the finished context, which has no
  builder methods, so it cannot be a step of another composite. Put the shared steps into a
  composite without `#[finalize]`, and call that one from both.
