# Dynamic dispatch, dynamic typing, and prototypal inheritance

Dynamic dispatch answers one question at runtime: which code does this call run? Languages answer it in several
ways: a tag matched against a closed set, a table of function pointers chosen by the receiver's type, a name looked
up along a chain of dictionaries, a dictionary passed as an argument, and a choice made on several arguments. CGP
answers the same question at compile time. A context's wiring is a table keyed by the component, which the compiler
reads for each context, and it chooses associated types as well as methods. It serves choices known
when the program is built, beside runtime dispatch rather than in place of it.

## Purpose

Dynamic dispatch decouples a call site from the implementation it invokes, so one piece of code works over many
implementations chosen later. Readers who know objects, vtables, prototypes, or dynamic languages already hold most
of CGP's structure under other names. This document explains each family of dispatch as its users know it, then
places CGP among them.

The framing: CGP is a static dispatch system that dispatches methods, and also types, at compile time, for
polymorphic behavior usually written with dynamic dispatch. The boundary comes with it: CGP does not choose at
runtime, so runtime choice stays with the mechanisms below, which a CGP context can hold. The type-system side of duck typing, structural against nominal typing, is in
[row polymorphism](row-polymorphism.md), and dictionary passing in depth is in [type classes](type-classes.md) and
[Rust's own proposals](rust-language-proposals.md).

## The concept in depth

**Dynamic dispatch chooses the code a call runs from a value known only at runtime, and dynamic typing is a separate
question.** Dynamic typing decides when a call's validity is checked: Rust's `dyn Trait` dispatches dynamically and
is checked statically, while Python checks and dispatches at runtime
([*Dynamic dispatch*, Wikipedia](https://en.wikipedia.org/wiki/Dynamic_dispatch);
[*Duck typing*, Python glossary](https://docs.python.org/3/glossary.html#term-duck-typing)).

**Ordinary Rust generics dispatch statically.** A call through `T: HasStaticStringFor<FooKey>` is compiled once per concrete type and
calls the implementation directly. CGP's contribution is therefore not static dispatch itself but a choice recorded
per context in a table.

The examples share one running case, the keyed lookup of [type-level tables](../cgp/concepts/type-level-tables.md):
`MyTable` answers `FooKey` with `"Bar"` and `BarKey` with `"Baz"`, and `OtherTable` answers `FooKey` with `"Qux"`. Each snippet
is a cut of a probe that ran against the toolchain named in [Sources](#sources).

### A tag matched against a closed set

**An enum and a `match`, or a C `switch` on a tag, choose code from a runtime value among cases fixed in one
place:**

```rust
pub enum Table {
    MyTable,
    OtherTable,
}

impl Table {
    pub fn foo_value(&self) -> &'static str {
        match self {
            Table::MyTable => "Bar",
            Table::OtherTable => "Qux",
        }
    }
}

fn main() {
    for table in [Table::MyTable, Table::OtherTable] {
        println!("{}", table.foo_value()); // Bar, then Qux
    }
}
```

This family is the simplest form of dynamic dispatch, and the one to prefer for a small closed set, as
[policy-based design](policy-based-design.md) discusses.

### Function pointers chosen by the type

**A slot table gives each method a fixed position, and each implementation supplies a table of function pointers.**
The call site knows the position at compile time and reads the pointer at runtime. A C struct of function pointers
is the same idea written by hand:

- **C++:** each object of a class with a virtual function holds a pointer to its class's vtable.
  - **Layout:** under the [Itanium C++ ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html), which GCC and Clang
    use on Linux, the vtable also stores offset-to-top and RTTI; the standard fixes neither.
  - **Size:** a class with a virtual method is one pointer larger than the same fields without one, on GCC 15.3.1.
- **Java:** an instance method that is neither private nor static dispatches on the receiver.
  - **Selection:** the receiver's class, then its superclasses, then a maximally specific default method of an
    interface ([JVM specification](https://docs.oracle.com/javase/specs/), §5.4.6 and `invokevirtual` in §6.5).
  - **Implementation:** HotSpot's vtables and itables are details the specification leaves open.
- **Rust `dyn Trait`:** a `&dyn Trait` is a pointer to the value and a pointer to a vtable for the concrete type.
  - **Vtable:** it holds "for each method of SomeTrait and its supertraits that T implements, a pointer to T's
    implementation" ([Reference, trait objects](https://doc.rust-lang.org/reference/types/trait-object.html)).
  - **Dyn compatibility:** a method without a receiver fails with `E0038`, and `dyn HasError` fails with `E0191`
    until it fixes `Error = String`; trait-object upcasting is stable since
    [Rust 1.86](https://blog.rust-lang.org/2025/04/03/Rust-1.86.0/).
- **Go:** an interface value pairs a pointer to the data with an itab of method pointers for that pair of interface
  and concrete type ([Russ Cox, *Go Data Structures: Interfaces*](https://research.swtch.com/interfaces)).

The running example in C++ gives each key its own interface, so `MyTable` implements one per key it answers:

```cpp
#include <cstdio>

struct FooKey {};
struct BarKey {};

template <class Key>
struct HasStaticStringFor {
    virtual ~HasStaticStringFor() = default;
    virtual const char* static_string(Key) const = 0;
};

struct MyTable : HasStaticStringFor<FooKey>, HasStaticStringFor<BarKey> {
    const char* static_string(FooKey) const override { return "Bar"; }
    const char* static_string(BarKey) const override { return "Baz"; }
};
struct OtherTable : HasStaticStringFor<FooKey> {
    const char* static_string(FooKey) const override { return "Qux"; }
};

int main() {
    MyTable my_table;
    OtherTable other_table;
    const HasStaticStringFor<FooKey>* tables[] = {&my_table, &other_table};
    for (auto table : tables) std::puts(table->static_string(FooKey{}));  // Bar, then Qux
}
```

In Rust, the keyed trait is a trait object once its method takes `&self`, and each table's implementation for the key
has its own vtable:

```rust
pub trait HasStaticStringFor<Key> {
    fn static_string(&self) -> &'static str;
}

pub struct FooKey;
pub struct MyTable;
pub struct OtherTable;

impl HasStaticStringFor<FooKey> for MyTable {
    fn static_string(&self) -> &'static str { "Bar" }
}

impl HasStaticStringFor<FooKey> for OtherTable {
    fn static_string(&self) -> &'static str { "Qux" }
}

fn main() {
    let tables: Vec<Box<dyn HasStaticStringFor<FooKey>>> = vec![Box::new(MyTable), Box::new(OtherTable)];
    for table in &tables {
        println!("{}", table.static_string()); // Bar, then Qux
    }
}
```

Go has one interface per question, and each interface value carries the itab for its concrete type:

```go
package main

import "fmt"

type HasFooValue interface{ FooValue() string } // one interface for the FooKey question

type MyTable struct{}
type OtherTable struct{}

func (MyTable) FooValue() string    { return "Bar" }
func (OtherTable) FooValue() string { return "Qux" }

func main() {
	tables := []HasFooValue{MyTable{}, OtherTable{}} // each value carries an itab
	for _, table := range tables {
		fmt.Println(table.FooValue()) // Bar, then Qux
	}
}
```

**A slot table fills its slots when the program is compiled.** In C++ and Java an inherited method's slot holds the
inherited function itself, and Go's promoted methods resolve the same way, so the call reads one slot. This filled
table is the nearest runtime picture of what CGP's compiled code does.

**A slot table chooses functions, not the types they mention.** A statically typed trait object fixes its associated
types in its own type, as `E0191` shows, so two implementations behind one `dyn HasError<Error = String>` share their
error type.

### Names looked up along a chain of dictionaries

**A dictionary-based language looks a method up by name, in the object and then along a chain, while the call
runs.** The chain is data, so the program can change it:

- **JavaScript:** `[[Get]]` checks the object's own properties, then asks its `[[Prototype]]`.
  - **Rule:** `[[Get]]` calls `OrdinaryGet`, which passes the original receiver down unchanged
    ([ECMAScript, ordinary objects](https://tc39.es/ecma262/multipage/ordinary-and-exotic-objects-behaviours.html);
    [V8, *Understanding the ECMAScript spec, part 2*](https://v8.dev/blog/understanding-ecmascript-part-2)).
  - **`this`:** "the value of `this` depends on how the function is called"
    ([MDN, `this`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)), so a
    detached method loses its receiver.
  - **Change at runtime:** `Object.setPrototypeOf` rewires a chain, and `class` syntax builds the same chain.
- **Python:** lookup searches data descriptors along the class's MRO, the instance's `__dict__`, other class
  attributes, then `__getattr__`.
  - **Sources:** the [descriptor guide](https://docs.python.org/3/howto/descriptor.html) and the
    [data model](https://docs.python.org/3/reference/datamodel.html#customizing-attribute-access); C3 linearization
    orders multiple inheritance ([*The Python 2.3 MRO*](https://docs.python.org/3/howto/mro.html)).
  - **Special methods:** an implicit call such as `len(s)` looks `__len__` up on the type, as
    [*Special method lookup*](https://docs.python.org/3/reference/datamodel.html#special-method-lookup) states.
- **Smalltalk and Self:** a Smalltalk message send consults the receiver's class method dictionary at call time, and
  Self shares behavior by delegation to prototype objects, the model
  [Lieberman (1986)](https://web.media.mit.edu/~lieber/Lieberary/OOP/Delegation/Delegation.html) described, which
  JavaScript's lookup rule also follows. Neither source traces JavaScript's design to Self, so state the resemblance,
  not a lineage.

The running example in JavaScript, the one prototype chain on this page: `otherTable`'s prototype is `myTable`, whose
prototype holds the shared method:

```js
const tables = { staticString(key) { return this[key]; } };                  // shared behavior
const myTable = Object.assign(Object.create(tables), { FooKey: "Bar", BarKey: "Baz" });
const otherTable = Object.assign(Object.create(myTable), { FooKey: "Qux" });  // its prototype is myTable

console.log(myTable.staticString("FooKey"));    // Bar
console.log(otherTable.staticString("FooKey")); // Qux: its own entry shadows myTable's
console.log(otherTable.staticString("BarKey")); // Baz: found on myTable through the chain
console.log(myTable.staticString("OtherKey"));  // undefined: a missing key shows up at runtime
const detached = otherTable.staticString;
detached("FooKey");                             // TypeError: a detached method loses `this`
```

In Python, a class's attributes are looked up by name, and a class is itself a value, so the same lookup can
choose a type:

```python
class MyTable:
    FooKey = "Bar"
    BarKey = "Baz"
    Error = ValueError  # a class is a value, so the same lookup can choose a type

class OtherTable:
    FooKey = "Qux"

def static_string_for(table, key):
    return getattr(table, key)  # looked up by name when the call runs

print(static_string_for(MyTable, "FooKey"))     # Bar
print(static_string_for(OtherTable, "FooKey"))  # Qux
print(static_string_for(MyTable, "Error").__name__)  # ValueError
static_string_for(OtherTable, "BarKey")         # AttributeError, raised only when this line runs
```

**Caching makes dictionary lookup fast without removing it.** Inline caches record the receiver's shape at a call
site, and polymorphic inline caches record several
([Hölzle, Chambers, and Ungar, ECOOP '91](https://bibliography.selflanguage.org/pics.html)); V8's hidden classes give
objects of one layout a shared shape to cache on ([V8, *Maps (Hidden Classes)*](https://v8.dev/docs/hidden-classes)).
These reduce the cost; they do not rank whole programs.

### Dictionaries passed as arguments

**Type classes pass a dictionary of methods to generic code.** Wadler and Blott's
[*How to make ad-hoc polymorphism less ad hoc*](https://homepages.inf.ed.ac.uk/wadler/topics/type-classes.html)
(POPL 1989) defines type classes by this translation:

```haskell
{-# LANGUAGE MultiParamTypeClasses #-}

data FooKey = FooKey
data MyTable = MyTable

class HasStaticStringFor key table where
  staticString :: key -> table -> String

instance HasStaticStringFor FooKey MyTable where
  staticString _ _ = "Bar"

-- The constraint is passed to `twice` as a dictionary argument ...
twice :: HasStaticStringFor FooKey t => t -> String
twice t = staticString FooKey t ++ staticString FooKey t

-- ... which this version writes out by hand.
newtype Dict t = Dict { staticStringD :: t -> String }

twiceD :: Dict t -> t -> String
twiceD d t = staticStringD d t ++ staticStringD d t

main :: IO ()
main = do
  putStrLn (twice MyTable)                       -- BarBar
  putStrLn (twiceD (Dict (const "Bar")) MyTable)  -- BarBar
```

An existential wrapper stores the dictionary with each value for a runtime choice, which the probe checks.
[Type classes](type-classes.md) carries the full account.

### Choosing on several arguments

**Multiple dispatch chooses a method from the runtime types of every argument**, as in CLOS and Julia
([Julia manual, *Methods*](https://docs.julialang.org/en/v1/manual/methods/)), so the keyed lookup is one generic
function dispatched on the table and the key:

```julia
struct MyTable end
struct OtherTable end
struct FooKey end
struct BarKey end

static_string(::MyTable, ::FooKey) = "Bar"
static_string(::MyTable, ::BarKey) = "Baz"
static_string(::OtherTable, ::FooKey) = "Qux"

for (table, key) in [(MyTable(), FooKey()), (MyTable(), BarKey()), (OtherTable(), FooKey())]
    println(static_string(table, key))  # Bar, Baz, Qux: chosen by both runtime types
end
```

### What every family shares

**The common shape is a lookup keyed by the receiver, whose result is code.** The families differ on four
attributes:

| Family | Key known | Table lives | Table can change | Result can be a type |
| --- | --- | --- | --- | --- |
| Tag and `match` | at runtime, among fixed cases | in one `match` | no | no |
| Function-pointer table | slot at compile time, table at runtime | one per type | no | no; types fixed in the object's type |
| Dictionary chain | name at runtime | on each object | yes | yes, as a class value checked at runtime |
| Passed dictionary | at compile time, passed at runtime | one per instance | no | not compared here |
| Multiple dispatch | at runtime, on every argument | one generic function | yes, by adding methods | no |
| CGP wiring | at compile time | on the context's type | no, fixed at build | yes, checked at every use |

## How CGP expresses it

**CGP's wiring is a table on the context, keyed by the component and read by the compiler.** Each entry of
`delegate_components!` is one impl of the table trait, the keyed lookup of
[type-level tables](../cgp/concepts/type-level-tables.md) under CGP's names:

```rust
delegate_components! {
    Rectangle {
        AreaCalculatorComponent: RectangleArea,
    }
}

// expands to the table entry:
// impl DelegateComponent<AreaCalculatorComponent> for Rectangle {
//     type Delegate = RectangleArea;
// }
```

`Rectangle` here is a **value context**, the shape whose area is computed. A component's provider trait carries a
blanket impl that reads a type's entry for the component's key and asks the value found there, which may be another table, so a chain of tables answers as a JavaScript prototype chain does:

```rust
impl<__Provider__, __Context__> Greeter<__Context__> for __Provider__
where
    __Provider__: DelegateComponent<GreeterComponent>
        + IsProviderFor<GreeterComponent, __Context__, ()>,
    <__Provider__ as DelegateComponent<GreeterComponent>>::Delegate: Greeter<__Context__>,
{
    fn greet(__context__: &__Context__) -> String {
        <__Provider__ as DelegateComponent<GreeterComponent>>::Delegate::greet(__context__)
    }
}
```

This is the expansion of `#[cgp_component(Greeter)]`, and the fixed-key blanket impl of `HasStaticStringFor<FooKey>` in
[type-level tables](../cgp/concepts/type-level-tables.md#prototype-chains) is the same impl in plain Rust. The
component marker is the fixed key, which lets the blanket impl coexist with every provider; the consumer blanket
impl, `impl<__Context__> CanGreet for __Context__ where __Context__: Greeter<__Context__>`, makes the context the first
object in the chain. A [component](../cgp/reference/macros/cgp_component.md) is the interface, a
[provider](../cgp/reference/macros/cgp_impl.md) an implementation, and
[aggregate providers](../cgp/concepts/aggregate-providers.md) and [namespaces](../cgp/concepts/namespaces.md) the
tables in the middle of the chain.

### Calls on a generic receiver

**A provider reads like duck-typed code, but its trust is discharged at compile time.** It calls methods on `self`
without naming a concrete type:

```rust
#[cgp_impl(new GreetHello)]
#[uses(HasName)]
impl Greeter {
    fn greet(&self) -> String {
        format!("Hello, {}!", self.name())
    }
}

#[cgp_fn]
pub fn greet_implicitly(&self, #[implicit] name: &str) -> String {
    format!("Hello, {name}!")
}
```

A duck-typed program finds out at runtime whether the object responds. CGP finds out when the component is used or
checked, because `#[uses(HasName)]` and the `#[implicit]` field are trait bounds. A wiring entry alone checks
nothing, so [`check_components!`](../cgp/reference/macros/check_components.md) forces the check. The `Person` greeted
here is a **value context**: it carries the `name` field.

### Compile-time prototype chains

**Delegation through an aggregate provider keeps the original context, as prototype delegation keeps `self`:**

```rust
delegate_components! {
    new Defaults {
        GreeterComponent: GreetHello,
        ErrorTypeProviderComponent: UseType<String>,
    }
}

#[derive(HasField)]
pub struct Person {
    pub name: String,
}

delegate_components! {
    Person {
        [GreeterComponent, ErrorTypeProviderComponent]: Defaults,
    }
}

check_components! {
    Person {
        GreeterComponent,
        ErrorTypeProviderComponent,
    }
}
```

`person.greet()` resolves from `Person` through `Defaults` to `GreetHello`, and `GreetHello` reads `Person`'s `name`:
the context is `Person` at every step, which is delegation in
[Lieberman's](https://web.media.mit.edu/~lieber/Lieberary/OOP/Delegation/Delegation.html) sense rather than
forwarding. The guarantee belongs to the chain: a provider called directly, as
`<GreetHello as Greeter<Robot>>::greet(&Robot)`, receives whatever context its caller passes, checked against its
bounds. [`UseContext`](../cgp/reference/providers/use_context.md) points the other way, letting a provider route a
call back to the context's own wiring.

### Choosing types too

**The same chain chooses an associated type.** `Defaults` wires `ErrorTypeProviderComponent` to `UseType<String>`, so
`Person: HasErrorType<Error = String>` holds through the same lookup that chose `GreetHello`. A slot table cannot do
this, because a trait object fixes its associated types; a dynamic language can, but its class value is checked when
the code runs. CGP's chosen type is a type the compiler checks at every use.

### Answer or delegate

**A type either answers a component itself or delegates it, never both.** A type with both an entry and its own
provider impl overlaps the blanket impl with `E0119`, as the
[type-level tables](../cgp/concepts/type-level-tables.md#prototype-chains) fixture shows. A JavaScript own property
shadows an inherited one; CGP refuses the second implementation, because coherence forbids two impls that could both
apply.

### Namespaces and inheritance

**A namespace is a shared table many contexts inherit, and it shares the same rule: a bound key cannot be
overridden.** Joining a namespace generates a forwarding impl for every key it answers, so a direct entry for one of
them overlaps with `E0119` ([namespaces](../cgp/concepts/namespaces.md);
[override conflict](../cgp/errors/wiring/namespace-override-conflict.md)). A context fills a path the namespace
leaves unbound:

```rust
cgp_namespace! {
    new AppDefaults: AppNamespace {
        @app.FarewellComponent: SayGoodbye,
    }
}

delegate_components! {
    AppA {
        namespace AppDefaults;

        @app.GreeterComponent: GreetHello,
    }
}

cgp_namespace! {
    new QuietDefaults: AppDefaults {
        @app.GreeterComponent: GreetQuietly,
    }
}
```

`AppA` and the contexts that join `QuietDefaults` are **environmental contexts**. The lookup is the
[`RedirectLookup`](../cgp/reference/providers/redirect_lookup.md) provider tracing a type-level path, and the closer
object-oriented analogy is an abstract base class with abstract slots, since a child cannot redefine a concrete
inherited member.

### Runtime values inside a context

**Static wiring coexists with runtime dispatch.** A dyn-compatible consumer trait can be used as `dyn Trait`,
including in a heterogeneous collection of CGP contexts, each still using its own static wiring inside the call, and a
context may hold trait objects or enums for choices made at runtime.

## What users like and dislike

Users of dynamic dispatch value the openness it gives, in their own documentation's words:

- **Duck typing:** the Python glossary describes the style as one that "does not look at an object's type to
  determine if it has the right interface", which allows polymorphic substitution
  ([duck-typing](https://docs.python.org/3/glossary.html#term-duck-typing);
  [EAFP](https://docs.python.org/3/glossary.html#term-EAFP)).
- **Runtime change:** prototype chains and classes can be rewired and patched while the program runs, which powers
  proxies and fallbacks such as `__getattr__`.
- **Runtime choice:** vtables and interfaces let one collection hold values of many types.

The costs are stated in the same sources:

- **Runtime failures:** a missing method fails only when the call runs, as `TypeError` or `AttributeError`.
- **`this` binding:** a detached JavaScript method loses its receiver, because `this` depends on how the function is
  called (MDN).
- **Lookup cost:** dictionary lookup needs caches and hidden classes to run fast (V8), and indirect calls can limit
  optimization, though devirtualization may recover a direct call.
- **Refactoring:** the [2024 Typed Python survey](https://engineering.fb.com/2024/12/09/developer-tools/typed-python-2024-survey-meta/),
  which over 1,000 people answered about type hints, reports that respondents "value the ability to catch potential
  bugs early and the ease of refactoring code"; it measures developers who use type hints, not those who do not.

## How CGP compares

**Runtime dispatch supports runtime choice, and CGP does not.** Static wiring cannot discover plugins, replace a
provider on a live value, or handle an undeclared operation. CGP moves the choice into compilation and pays for it in
declarations, wiring, compile-time work, and the cycle limit, where a lookup that needs its own answer overflows the
solver. Its raw diagnostics expose generated traits and types; `cargo cgp check` leads with the root cause for the
classes it recognizes, and the tool does not yet reshape every class. The
[modularity hierarchy](../cgp/concepts/modularity-hierarchy.md) compares these costs with traits, generics, and trait
objects.

### Where the other approach fits

Runtime dispatch fits implementations chosen while the program runs: heterogeneous collections, runtime-selected
services, plugins, and live rebinding. An enum fits a small closed set. Plugin loading also needs a loading and
interface mechanism; a vtable alone does not provide it. CGP wiring fits choices known at build time, where reusable
providers justify the tables.

## Presenting CGP

- **The question first:** present dispatch families before CGP, and name static generics as the baseline, so CGP is
  not credited with static dispatch itself.
- **The prototype framing:** CGP's chain is a prototype chain walked by the compiler; state its limits beside it: it
  neither shadows an inherited entry nor changes at runtime.
- **The vtable analogy:** use it only for the compiled result, where the chain has been flattened to direct calls.
- **Types:** CGP chooses types through the same lookup; concede that dynamic languages choose classes as values, and
  draw the contrast as compile-time checking.
- **The receiver:** say that the chain keeps the original context, not that no call can detach it.
- **The running example:** the keyed lookup of *Type-level tables*, `MyTable` answering `FooKey` with `"Bar"`,
  replaces the canonical examples here, because it carries over from that page and runs in every language compared;
  prototypes appear only in the JavaScript example.
- **Avoid:** performance rankings without measurements, and a lineage claim from Self to JavaScript.

## Sources

The public version of this document is the website's
[dynamic-dispatch comparison page](https://contextgeneric.dev/docs/comparisons/dynamic-dispatch), ported per the
[comparison page guide](../website/writing-guides/related-work.md); a change here updates that page in the same
change.

The foreign snippets ran as written with Node 25.4.0, Python 3.14.10, GCC 15.3.1 (`-std=c++23`), Go 1.27.4, GHC
9.12.4, and Julia 1.13.4, the last three from nixpkgs; the Java behavior was checked with OpenJDK 25.0.5 and is stated
in prose. The Rust snippets ran with rustc 1.100.0, and the CGP snippets against `cgp` 0.8.0, with a
`check_components!` assertion per wired context, in the website's `example-code` mirror.

- [*Dynamic dispatch* (Wikipedia)](https://en.wikipedia.org/wiki/Dynamic_dispatch): late binding, single and multiple
  dispatch, and Smalltalk's method-dictionary send.
- [Itanium C++ ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html): the vtable layout GCC and Clang use.
- [JVM specification](https://docs.oracle.com/javase/specs/): method selection (§5.4.6) and `invokevirtual` (§6.5).
- [The Rust Reference, *Trait object types*](https://doc.rust-lang.org/reference/types/trait-object.html) and
  [Rust 1.86.0](https://blog.rust-lang.org/2025/04/03/Rust-1.86.0/): the vtable's contents and upcasting.
- [Russ Cox, *Go Data Structures: Interfaces*](https://research.swtch.com/interfaces) and the
  [Go specification](https://go.dev/ref/spec): itabs, embedding, and method sets.
- [ECMAScript, ordinary objects](https://tc39.es/ecma262/multipage/ordinary-and-exotic-objects-behaviours.html),
  [V8, *Understanding the ECMAScript spec, part 2*](https://v8.dev/blog/understanding-ecmascript-part-2), and
  [MDN, `this`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this): prototype lookup,
  the unchanged receiver, and call-dependent `this`.
- [Python descriptor guide](https://docs.python.org/3/howto/descriptor.html),
  [data model](https://docs.python.org/3/reference/datamodel.html), [*The Python 2.3 MRO*](https://docs.python.org/3/howto/mro.html),
  and [glossary](https://docs.python.org/3/glossary.html): attribute lookup, special method lookup, C3, duck typing,
  and EAFP.
- [Lieberman, *Using Prototypical Objects to Implement Shared Behavior in Object-Oriented Systems* (OOPSLA 1986)](https://web.media.mit.edu/~lieber/Lieberary/OOP/Delegation/Delegation.html):
  delegation, and `self` staying bound to the original receiver.
- [Hölzle, Chambers, and Ungar, ECOOP '91](https://bibliography.selflanguage.org/pics.html) and
  [V8, *Maps (Hidden Classes)*](https://v8.dev/docs/hidden-classes): inline caches and hidden classes.
- [Wadler and Blott, POPL 1989](https://homepages.inf.ed.ac.uk/wadler/topics/type-classes.html): type classes by
  dictionary passing.
- [Julia manual, *Methods*](https://docs.julialang.org/en/v1/manual/methods/): multiple dispatch.
- [2024 Typed Python survey](https://engineering.fb.com/2024/12/09/developer-tools/typed-python-2024-survey-meta/):
  what developers who use type hints value.
