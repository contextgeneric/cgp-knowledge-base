# Area calculation

The program computes the areas of rectangles and circles, some of them scaled. It starts with one
function and ends with a component whose providers compose. It fits any operation that has several
interchangeable implementations, of which each context picks one.

The contexts are **value contexts** and the component is **self-targeted**: the wired types are the
shapes, and `CanCalculateArea` is about the shape that it is called on. That is the simplest shape
to follow, and the least common one in CGP code. Most other examples wire an application instead. No
signature shows the difference, so a document that uses both has to say where it changes over. The
[modularity hierarchy](../cgp/concepts/modularity-hierarchy.md) explains both.

## The program

The crate [`area`](https://github.com/contextgeneric/cgp-examples/tree/main/area) holds the program.
`cargo test -p cgp-example-area` checks the result of each step.

## What it demonstrates

1. **A function over fields.** `rectangle_area` in
   [`functions.rs`](https://github.com/contextgeneric/cgp-examples/blob/main/area/src/functions.rs)
   is a [`#[cgp_fn]`](../cgp/reference/macros/cgp_fn.md) with
   [`#[implicit]`](../cgp/reference/attributes/implicit.md) arguments. Every shape that derives
   [`HasField`](../cgp/reference/derives/derive_has_field.md) and has a `width` and a `height` gets
   it, without an impl for each shape.
2. **A function on top of another.** `scaled_rectangle_area` imports the first one with
   [`#[uses(RectangleArea)]`](../cgp/reference/attributes/uses.md), the trait that the macro names
   after it. It needs one field more, and shapes without that field keep the first function.
3. **One interface for every shape.** A function has a single implementation, so it cannot serve
   circles too.
   [`CanCalculateArea`](https://github.com/contextgeneric/cgp-examples/blob/main/area/src/components/area_calculator.rs)
   is a [component](../cgp/reference/macros/cgp_component.md) instead, and each shape's formula is a
   [provider](../cgp/reference/macros/cgp_impl.md) with a name. Providers may overlap where blanket
   impls may not.
4. **Wiring.** A provider belongs to no shape until a table names it. Each file under
   [`contexts/`](https://github.com/contextgeneric/cgp-examples/tree/main/area/src/contexts) has a
   shape with its one entry, which
   [`delegate_and_check_components!`](../cgp/reference/macros/delegate_and_check_components.md) also
   checks.
5. **A provider over a provider.** Scaling is the same for every shape. The
   [higher-order provider](../cgp/concepts/higher-order-providers.md)
   [`ScaledAreaCalculator`](https://github.com/contextgeneric/cgp-examples/blob/main/area/src/providers/scaled.rs)
   therefore takes the area from an inner provider, whose bound
   [`#[use_provider]`](../cgp/reference/attributes/use_provider.md) completes. A scaled circle is
   one entry, `ScaledAreaCalculator<CircleAreaCalculator>`.
