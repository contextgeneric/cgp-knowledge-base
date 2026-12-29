# Modular serialization

The programs serialize and deserialize values with [cgp-serde](../projects/cgp-serde/README.md),
which has Serde's two traits as components. Each application chooses how each type is encoded. They
fit any trait that needs several implementations for one type, or implementations for types of other
crates.

The contexts are **environmental contexts** and the components are **parameter-targeted**: `AppA`
and `AppB` only carry wiring, and the value is a parameter. The encoded types are foreign, as
`Vec<u8>` is. A component about the value itself would give such a type one encoding for the whole
program. See the [modularity hierarchy](../cgp/concepts/modularity-hierarchy.md).

## The programs

The crate `cgp-serde-examples` of the library holds the programs, and
`cargo test -p cgp-serde-examples` checks what each prints. These two carry the example, and
[the project's catalog](../projects/cgp-serde/examples/README.md) has the others:

- [`messages`](https://github.com/contextgeneric/cgp-serde/blob/main/crates/cgp-serde-examples/examples/messages.rs):
  two applications encode the same nested data differently.
  [Its document](../projects/cgp-serde/examples/messages.md) shows both outputs.
- [`arena`](https://github.com/contextgeneric/cgp-serde/blob/main/crates/cgp-serde-examples/examples/arena.rs):
  a deserializer allocates its values in an arena of the context.
  [Its document](../projects/cgp-serde/examples/arena.md) has the wiring.

## What it demonstrates

1. **The value leaves `Self`.** `CanSerializeValue<Value>` has the value as a parameter, and the
   context as `Self`. Every implementation can then ask the context how to encode a nested value.
   [The component design](../projects/cgp-serde/architecture/component-design.md) has the reasons.
2. **Implementations that overlap.** `UseSerde`, `SerializeBytes`, and `SerializeWithDisplay` all
   serve a `String`. As blanket impls of `Serialize`, two of them would be rejected. As providers,
   each is an impl for a type of its own, which is how CGP
   [works around coherence](../cgp/concepts/coherence.md).
3. **Nested values go back to the context.** `SerializeHex` turns bytes into a string, and lets the
   context encode that string. The providers for lists and structs do the same with each item and
   field. [Re-entrant providers](../projects/cgp-serde/architecture/reentrant-providers.md) explains
   it.
4. **Data without a serialization derive.** The structs derive
   [`CgpData`](../cgp/reference/derives/derive_cgp_data.md) alone, so their crate depends on neither
   Serde nor cgp-serde. See
   [derive-free records](../projects/cgp-serde/architecture/derive-free-records.md).
5. **Two formats by a few entries.** `AppA` writes bytes as hex and dates in RFC 3339. `AppB` writes
   base64 and Unix timestamps. Their [`open`](../cgp/reference/macros/delegate_components.md) tables
   differ in those two entries, and in one for `i64`, which a timestamp becomes.
6. **State from the context.** In `arena`, the context holds the arena as a field, and the provider
   for a borrowed value allocates there. No function takes the arena as an argument. With Serde,
   each type between the root and that value needs a `DeserializeSeed` written by hand.
   [Context services](../projects/cgp-serde/architecture/context-services.md) describes the layers.
