# cgp-log-tracing reference

The crate's provider `LogToTracing` serves the log filter and both loggers through `tracing`'s runtime
interface, without its macros. The provider's work is split into public functions that take their
state as parameters, so tests reach each part without `tracing`'s global registry: the filter's
decision in `enabled_metadata`, the recording in `record`, the callsites in `callsite_in` and its
global form `callsite_for`, and the interest decision in `wants_call`.

## `LogToTracing`

`LogToTracing` filters a log call by `tracing`'s level filters and the site's cached interest, and
records it as a `tracing` event through the site's callsite.

### Definition

```rust
pub struct LogToTracing<const RECHECK: bool = false>;

#[cgp_impl(LogToTracing<RECHECK>)]
#[uses(HasCommonLogFields)]
impl<L, const RECHECK: bool> LogFilter<L>
where
    L: AsTracingLevel,
{ ... }

#[cgp_impl(LogToTracing<RECHECK>)]
#[uses(HasCommonLogFields)]
impl<'a, L, const RECHECK: bool> Logger<L, LogEvent<'a>>
where
    L: AsTracingLevel,
{ ... }

#[cgp_impl(LogToTracing<RECHECK>)]
#[uses(HasCommonLogFields)]
impl<'a, L, const RECHECK: bool> LoggerWithContext<L, LogEvent<'a>>
where
    L: AsTracingLevel,
{ ... }
```

### Behavior

The filter computes the context's [`CommonKeys`](#commonkeys) in an inline `const` block and answers
whether [`enabled_metadata`](#enabled_metadata-and-record) gives metadata. Both loggers call
[`record`](#enabled_metadata-and-record): `log_with_context` records inside `self`'s
`with_common_log_values`, so the common values come first, and `log` passes an empty slice of
values, so the event names the common fields and leaves them empty.

An event's level, target, file, line, and module path are the site's, its message is the call's
`format_args!`, and its fields follow the [value table](../architecture.md#recording-each-value-kind).
`fmt` prints a call as it prints the same `tracing::info!`.

### Context dependencies

`HasCommonLogFields`, for every impl, since every callsite names the context's common keys.

## `LogToTracingComponents`

`LogToTracingComponents` serves all of `@cgp.core.log` through `LogToTracing` and a provider of the
common fields, for a context that joins `DefaultNamespace`.

### Definition

```rust
pub struct LogToTracingComponents<Fields = NoCommonLogFields>(PhantomData<Fields>);

delegate_components! {
    <Fields> LogToTracingComponents<Fields> {
        namespace DefaultNamespace;

        @cgp.core.log.[logger, filter]: LogToTracing,
        @cgp.core.log.fields: Fields,
    }
}
```

### Behavior

The aggregate provider joins `DefaultNamespace` itself and routes the filter and both loggers to
`LogToTracing` with its default `RECHECK`, and the common fields to `Fields`, `NoCommonLogFields`
unless the context names its own. The [architecture](../architecture.md#the-aggregate-providers)
gives the reasons. An entry under `@cgp.core.log` beside it fails with `E0119`, so a context that
needs `LogToTracing<true>` or wires a level's filter separately wires `LogToTracing` by its paths.

### Context dependencies

Those of `LogToTracing`, and those of `Fields`.

## `AsTracingLevel`

`AsTracingLevel` gives the `tracing::Level` of a level type.

### Definition

```rust
pub trait AsTracingLevel {
    fn tracing_level(&self) -> Level;
}
```

It is implemented for `LevelTrace` to `LevelError`, mapped to `Level::TRACE` to `Level::ERROR`, and
for `AnyLogLevel`, by its variant.

### Behavior

The trait states the [level law](../architecture.md#levels): a level type and its `AnyLogLevel` map
to the same `tracing` level. A user implements it for a level type of their own.

### Context dependencies

None.

## `enabled_metadata` and `record`

`enabled_metadata` is the filter's decision, and `record` records an event; both are public, with
their contracts in their doc comments.

### Definition

```rust
pub fn enabled_metadata(
    level: Level,
    site: &'static LogSite,
    common: CommonKeys,
    keys: &[&'static str],
) -> Option<&'static Metadata<'static>>;

pub fn record<const RECHECK: bool>(
    level: Level,
    common_keys: CommonKeys,
    common: &[&dyn LogValue],
    event: LogEvent<'_>,
);
```

### Behavior

`enabled_metadata` returns `None` when `level` exceeds `tracing`'s `STATIC_MAX_LEVEL` or the current
`LevelFilter`. Otherwise it takes the site's callsite from [`callsite_for`](#callsite_for-and-callsite_in),
which builds and registers it on the first call, and returns its metadata when
[`wants_call`](#cachedinterest-and-wants_call) admits the call; `wants_call` asks the current
subscriber's `enabled` only when the cached interest cannot decide.

`record` looks the site's callsite up, through `enabled_metadata` as `RECHECK`, and dispatches the
event. Its precondition, without `RECHECK`, is that the caller got `Some` from `enabled_metadata` for
the same level and site; `common` is empty or holds one value per common key, which a debug build
checks. The values sit in a stack buffer of 4, 8, or 16 slots after the message, picked by the field
count, and in two `Vec`s beyond 16 fields. A `Fields` value, public with public fields, holds the
common and own values the buffers are filled from.

### Context dependencies

None; the providers call them.

## `callsite_for` and `callsite_in`

`callsite_for` gives the callsite of one site, set of common keys, and level, building and
registering it on its first call. `callsite_in` does the same over a map and a registration function
that the caller passes.

### Definition

```rust
pub fn callsite_for(
    site: &'static LogSite,
    level: Level,
    common: CommonKeys,
    keys: &[&'static str],
) -> &'static SiteCallsite;

pub fn callsite_in(
    map: &AddressMap<SiteKey, &'static SiteCallsites>,
    site: &'static LogSite,
    level: Level,
    common: CommonKeys,
    keys: &[&'static str],
    register: impl FnOnce(&'static SiteCallsite),
) -> &'static SiteCallsite;

pub fn entry_in<K: Copy + Eq + Hash, V: Copy>(
    map: &AddressMap<K, V>,
    address: K,
    make: impl FnOnce() -> V,
) -> V;

pub fn new_callsites(
    file: &str,
    line: u32,
    common: &[&'static str],
    keys: &[&'static str],
) -> SiteCallsites;
```

### Behavior

The map is keyed by a `SiteKey`, the site's address and the common keys' identity. `entry_in`
returns the map's value for a key, running `make` at most once, under the write lock, and a thread
that loses the race to insert uses the winner's value. `new_callsites` builds a site's five
callsites, whose field names are `"message"`, then the common keys, then the call's keys, and leaks
the names and the callsite's name, `event <file>:<line>`.

`callsite_in` leaks a site's entry once, fills a level's metadata on that level's first call, and
calls `register` only from the call whose metadata was stored, so each callsite registers once even
when threads race on it. Calls with the same site, common keys, and level return the same callsite,
and different sites or common keys return different ones. Its precondition is that every call at a
site with the same common keys passes the same keys, as the magic macros do; a debug build panics on
a second key set. `callsite_for` passes the crate's global map and `tracing_core::callsite::register`.

The map's hasher, `AddressHasher`, multiplies once per word, and a poisoned lock is used as it is,
since an insert is the map's only write. The entries live for the rest of the program.

### Context dependencies

None.

## The callsite types

`SiteCallsite` is the `tracing` callsite of one level of one site, and `SiteCallsites` holds a site's
five callsites with their field names.

### Definition

```rust
pub struct SiteCallsite { /* private: the metadata in a OnceLock, the interest in an AtomicU8 */ }

impl SiteCallsite {
    pub fn interest(&self) -> CachedInterest;
    pub fn meta(&'static self) -> Option<&'static Metadata<'static>>;
}

impl Callsite for SiteCallsite { ... }

pub struct SiteCallsites { /* private: the field names, the name, and a callsite per level */ }
```

### Behavior

`DefaultCallsite::new` needs its metadata first, while the metadata's `FieldSet` names the callsite,
so `SiteCallsite` holds its metadata in a `OnceLock` filled after the callsite has an address, and
caches its interest in an `AtomicU8` as `DefaultCallsite` does; `set_interest` stores the code of the
interest `tracing` gives. The types state their invariants: a callsite's `FieldSet` names that
callsite, the first field name is `"message"`, and the metadata of each level's callsite has that
level. Their fields are private, so only the crate's functions set them.

### Context dependencies

None.

## `CommonKeys`

`CommonKeys` pairs a context's common keys with an identity computed from their content.

### Definition

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct CommonKeys {
    pub keys: &'static [&'static str],
    pub id: u64,
}

impl CommonKeys {
    pub const fn new(keys: &'static [&'static str]) -> Self;
}

pub const NO_COMMON_KEYS: CommonKeys;
```

### Behavior

`new` hashes the keys with FNV-1a, ending each key with the byte `0xFF`, which UTF-8 text never
contains, so equal lists get equal identities and lists that join to the same text, such as
`["a", "b"]` and `["ab"]`, do not. The identity comes from the content because a constant's address
is not unique: a release build gave one context's keys two addresses, and so two callsites at one
site. Two different lists whose identities collide would share a callsite, which `callsite_in`'s
debug assertion reports. `NO_COMMON_KEYS` is the identity of an empty list.

### Context dependencies

None.

## `CachedInterest` and `wants_call`

`CachedInterest` is a callsite's cached interest as an enum, and `wants_call` decides a call from it.

### Definition

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum CachedInterest { Unset, Never, Sometimes, Always }

impl CachedInterest {
    pub const ALL: [Self; 4];
    pub fn from_interest(interest: &Interest) -> Self;
    pub fn code(self) -> u8;
    pub fn from_code(code: u8) -> Self;
}

pub fn wants_call(interest: CachedInterest, enabled: impl FnOnce() -> bool) -> bool;
```

### Behavior

`wants_call` returns `false` for `Never` and `true` for `Always` without calling `enabled`, and
`enabled()` for `Sometimes` and `Unset`, the state of a callsite not yet registered. `from_code`
inverts `code`, and reads as `Unset` a code that does not belong to an interest.

### Context dependencies

None.

## Source

- [`src/provider.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-tracing/src/provider.rs):
  `LogToTracing`
- [`src/components.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-tracing/src/components.rs):
  `LogToTracingComponents`
- [`src/levels.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-tracing/src/levels.rs):
  `AsTracingLevel`
- [`src/record.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-tracing/src/record.rs):
  `enabled_metadata`, `record`, `Fields`, and the dispatch
- [`src/callsites.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-tracing/src/callsites.rs):
  the callsite map, the callsite types, and `CommonKeys`
- [`src/interest.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-tracing/src/interest.rs):
  `CachedInterest` and `wants_call`

**Public material derived from this:** the crate's README, and the item docs in its source.
