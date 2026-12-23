# The driver

This directory documents `cargo-cgp-driver`, the `rustc` replacement cargo runs for each workspace crate.
The two documents answer different questions: read the first when debugging a launch or changing how the
driver runs the compiler, and the second when changing what the tool says about one class of mistake.

- [The driver as a program](program.md): how cargo invokes it, argument preparation, compiler-API access,
  the two argument levers, the front end on threads, the transforms at the end of the analysis,
  de-duplication and coalescing, and panic containment.
- [Reshapes by class](diagnostic-reshapes.md): what the emitter does to each class of CGP mistake, in the
  order that [the reshapes' overview](../reshapes/README.md) gives.

The [typed resolver](../typed-resolution/README.md), the emitter's last stage, has its own directory.
