# An impl beside a dispatch macro

A program implements a trait by hand for a type that a dispatch macro's own impl can cover, so the
two overlap (`E0119`). `#[cgp_auto_dispatch]` writes a blanket impl of its trait, and
`#[derive_dispatch]` writes one of the provider trait for `UseDispatch`. Each covers every
extensible type, which includes types that another crate may make extensible.

## Beside `#[cgp_auto_dispatch]`

An impl of [a `#[cgp_auto_dispatch]` trait](../../reference/macros/cgp_auto_dispatch.md) belongs
to a payload that is a type of your own. For these types it overlaps:

```rust
#[cgp_auto_dispatch]
pub trait HasArea {
    fn area(&self) -> f64;
}

#[derive(CgpData)]
pub enum Shape {
    Circle(Circle),
    Empty,
}

impl HasArea for cgp::core::field::types::Nil { // the payload of `Empty`
    fn area(&self) -> f64 {
        0.0
    }
}
```

- **`Nil`,** the payload of a variant without fields.
- **A foreign or built-in payload,** as `String` or `f64`.
- **The enum itself,** when each of its payloads implements the trait. While one lacks it, an impl
  for the enum by hand compiles.

The raw error is one `E0119`, `` conflicting implementations of trait `HasArea` for type `Nil` ``,
with a caret on the trait's name and one on the impl. For `Nil`, a foreign type, and a built-in
one, the notes say that "upstream crates may add a new impl of trait `HasFields`", and of
`HasExtractorRef`, "in future versions". The enum has no note. Nothing names the macro, which
stands above the first caret.

`cargo-cgp` names it,
``[CGP-E023] `#[cgp_auto_dispatch]` implements `HasArea` for every extensible type, so the impl for `Nil` overlaps it``,
with a note on why the type is covered. Two impls that the program wrote keep rustc's error, and
so does an impl for a type parameter.

The fix follows the type:

- **`Nil`:** give the variant a struct of your own as its payload, as `Empty(Empty)`, and
  implement the trait for it.
- **A foreign or built-in payload:** hold it in a struct of your own, and implement the trait for
  that.
- **The enum:** remove the impl, since the macro has written it.

Where a payload or an enum needs a behavior of its own, make the trait a component with
[`#[derive_dispatch]`](../../reference/attributes/derive_dispatch.md). A context can then wire a
provider for any type.

## Beside `#[derive_dispatch]`

A provider impl for `UseDispatch` by hand, as `#[cgp_impl(UseDispatch)] impl Encoder<FooBar>`,
overlaps the one that
[`#[derive_dispatch]`](../../reference/attributes/derive_dispatch.md#expansion) writes. It does so
for an extensible type, and for a foreign one such as `String`.

Stable prints a pair of `E0119`, on the provider trait, as `Encoder<_, FooBar>`, and on
`IsProviderFor`. `cargo-cgp` drops the second and keeps rustc's text for the first.

**Give the type a provider of its own,** and wire it to the type, as
`@EncoderComponent.String: EncodeText`.
