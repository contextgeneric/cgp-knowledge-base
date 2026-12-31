# Issues

This document records what is wrong with or missing from `expression` on `main`, grouped as defects,
missing features, and housekeeping. Every entry was confirmed against the source, by a probe crate
where it says so. Remove an entry in the same change that fixes it in the crate, per
[../../writing-guide.md](../../writing-guide.md#the-shape-of-a-project-section).

## Defects

No defect has been confirmed. Every context that has a test passes it, and a probe ran the two that
do not and got the expected results.

## Missing features

- **Two contexts have no test**: `add_mult_binary_op` and `add_mult_code` are exercised only by
  their checks. See [testing.md](testing.md#what-is-untested).
- **`BinaryOpToLisp` cannot convert the new operators**: `Minus` does not derive `HasField`, so it
  does not implement `BinarySubExpression`, and a context that converts the extended language could
  not use `BinaryOpToLisp` for it without that derive. See
  [types](reference/types.md#minus-and-negate).

## Housekeeping

- **`EvalSubtractWithNegate` is unwired**: it is defined in `providers/eval/subtract.rs` and no
  context uses it. As a `Computer` provider for `Minus`, it could serve a context that evaluates the
  extended language by value; otherwise it is worth removing. See
  [evaluation providers](reference/eval-providers.md#evalsubtractwithnegate).
- **`BinarySubExpression` could be two implicit arguments**: only `BinaryOpToLisp` uses the getter
  trait, to read `left` and `right` from its `expr` argument, the case the [reading-context-fields
  guide](../../../cgp/guides/reading-context-fields.md#read-an-arguments-fields-with-a-source) gives
  to `#[implicit(in expr)]`. The form needs `cgp` 0.9.0, which the
  repository's `v0.9.0` branch takes by Git.
- **The wrappers could use `UseDispatch`**: `DispatchEval` and `DispatchToLisp` call a matcher,
  and `UseDispatch` of `cgp` 0.9.0 would serve them in its place, with one name for owned and
  borrowed input. The wrapper itself has to stay, since the cycle remains.
- **An unread type binding**: `add_mult` wires `MathExprTypeProviderComponent`, which none of its
  providers reads.

## Public material derived from this

None yet.
