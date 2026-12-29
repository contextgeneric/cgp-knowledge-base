# The driver

This directory documents `cargo-cgp-driver`, the `rustc` replacement cargo runs for each workspace
crate. [Diagnostic reshapes](../reshapes/README.md) covers what the emitter says about each class of
mistake, and [The emitter](../emitter/README.md) how it queues, orders, merges, and drops
diagnostics.

- [The driver as a program](program.md): how cargo invokes it, argument preparation, compiler-API
  access, and the comparison with Clippy.
- [The injected flags](flags.md): `--verbose`, and why the trait solver and the thread count have no
  flag.

The [typed resolver](../typed-resolution/README.md), which takes the diagnostics that no stage of
the emitter claims, has its own directory.
