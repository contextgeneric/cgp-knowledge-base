# The driver

This directory documents `cargo-cgp-driver`, the `rustc` replacement cargo runs for each workspace
crate. [Diagnostic reshapes](../reshapes/README.md) covers what the emitter says about each class of
mistake, and [The emitter](../emitter/README.md) what it drops.

- [The driver as a program](program.md): how cargo invokes it, argument preparation, compiler-API access,
  the transforms at the end of the analysis, de-duplication and coalescing, and panic containment.
- [The injected flags](flags.md): the trait solver, `--verbose`, and the thread count.

The [typed resolver](../typed-resolution/README.md), the emitter's last stage, has its own directory.
