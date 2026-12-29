# Extensible shapes

The program runs operations over shapes that are the variants of an enum: area, scaling, and
perimeter. Each operation has one implementation for each shape, and none has a `match`. It fits any
operation over a set of cases that should stay open to new ones.

The first half works on the enum itself. In the second half, the area is **parameter-targeted**, and
`App` and `CuttingApp` are **environmental contexts** that only carry wiring. The perimeter is
**self-targeted**, with the shapes and the enum as **value contexts**. The
[modularity hierarchy](../cgp/concepts/modularity-hierarchy.md) says when each is right.

## The program

The crate [`shapes`](https://github.com/contextgeneric/cgp-examples/tree/main/shapes) holds the
program. `cargo test -p cgp-example-shapes` runs each operation on enums, and each conversion
between them.

## What it demonstrates

1. **A plain trait on an enum.**
   [`HasArea`](https://github.com/contextgeneric/cgp-examples/blob/main/shapes/src/traits/has_area.rs)
   is an ordinary trait with an impl for each shape.
   [`#[cgp_auto_dispatch]`](../cgp/reference/macros/cgp_auto_dispatch.md) gives it to every enum of
   these shapes that derives [`CgpData`](../cgp/reference/derives/derive_cgp_data.md). A shape
   without the impl is an error where the enum's method is used.
2. **Changes and arguments.**
   [`CanScale`](https://github.com/contextgeneric/cgp-examples/blob/main/shapes/src/traits/can_scale.rs)
   takes `&mut self` and a factor, and is dispatched in the same way.
3. **Enums that convert.** `Shape` [upcasts and downcasts](../cgp/reference/traits/cast.md) to
   [other enums](https://github.com/contextgeneric/cgp-examples/blob/main/shapes/src/types/enums.rs)
   with some of the same variants. A failed downcast returns a remainder without the variants that
   were tried. The
   [test](https://github.com/contextgeneric/cgp-examples/blob/main/shapes/tests/conversions.rs) goes
   on to another enum with it, and the last `Err` needs no arm, since it can hold no value.
4. **An application that chooses for each shape.** In
   [`App`](https://github.com/contextgeneric/cgp-examples/blob/main/shapes/src/contexts/app.rs),
   each shape has an entry of its own, and the enums have
   [`UseDispatch`](../cgp/reference/providers/use_dispatch.md), which
   [`#[derive_dispatch]`](../cgp/reference/attributes/derive_dispatch.md) on the component allows.
   The enum's entry sends a value back to the table, by the shape that it holds.
5. **One entry changes one shape.**
   [`CuttingApp`](https://github.com/contextgeneric/cgp-examples/blob/main/shapes/src/contexts/cutting_app.rs)
   counts the sheet that a circle is cut from. It differs from `App` in the entry of the circle, and
   the entry of the enum stays.
6. **Dispatch on the receiver.**
   [`CanCalculatePerimeter`](https://github.com/contextgeneric/cgp-examples/blob/main/shapes/src/components/perimeter_calculator.rs)
   marks `&self` instead of an argument, so each shape and the enum have
   [tables of their own](https://github.com/contextgeneric/cgp-examples/blob/main/shapes/src/contexts/shapes.rs).

A check of the enum's entry covers every variant: when the entry of the triangle is missing, the
check of `ShapePlus` fails, and `cargo cgp check` names the triangle.

An enum that contains itself needs a wrapper for its entry, as the
[expression interpreter](expression-interpreter.md) shows.
[Choosing how to dispatch](../cgp/concepts/dispatching.md#choosing-how-to-dispatch) says when a
matcher serves better than `UseDispatch`.
