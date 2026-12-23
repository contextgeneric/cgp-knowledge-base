# The emitter

This directory documents how the driver's emitter handles a diagnostic apart from recognizing its
class, which [Diagnostic reshapes](../reshapes/README.md) covers.
[The driver as a program](../driver/program.md) covers when a diagnostic is transformed, ordered, and
merged.

- [The end of the analysis](deferral.md): when the queue of the analysis's diagnostics is transformed.
- [Dropped suggestions](dropped-suggestions.md): the `?` cascade, the suggestions that name a generated
  identifier or splice after an attribute, and the `--explain` footer.
