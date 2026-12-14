# Dynamic dispatch

Dynamic dispatch answers one question at runtime: which code does this call run? Languages answer it
in several ways: a name looked up in the receiver and along a chain of dictionaries, a table of
function pointers chosen by the receiver's type, and a choice made on several arguments. CGP answers
the same question at compile time. A context's wiring is a table keyed by the component, which the
compiler reads for each context, and its providers read the context's fields by type-level names. It
serves choices known when the program is built, beside runtime dispatch rather than in place of it,
and a component can hand the choice back to runtime: its context then reads a trait object from a
field and calls through the vtable.

## Purpose

Dynamic dispatch decouples a call site from the implementation it invokes, so one piece of code works over many
implementations chosen later. Readers who know objects, vtables, prototypes, or dynamic languages already hold most
of CGP's structure under other names. This document explains each family of dispatch as its users know it, then
places CGP among them.

The framing: CGP is a static dispatch system that chooses methods at compile time, for polymorphic
behavior usually written with dynamic dispatch. The boundary comes with it: CGP's wiring does not
choose at runtime, so runtime choice stays with the mechanisms below, which a CGP context can hold.
One of them, a trait object in a field, can serve as a component's provider through `#[derive_dyn]`
and `UseDyn`, as [Runtime values inside a context](#runtime-values-inside-a-context) shows. The
type-system side of duck typing, structural against nominal typing, is in [row
polymorphism](row-polymorphism.md), dictionary passing is in [type classes](type-classes.md) and
[Rust's own proposals](rust-language-proposals.md), and runtime field access is in
[reflection](reflection.md).

## The concept in depth

**Dynamic dispatch chooses the code a call runs from a value known only at runtime, and dynamic typing is a separate
question.** Dynamic typing decides when a call's validity is checked: Rust's `dyn Trait` dispatches dynamically and
is checked statically, while Python checks and dispatches at runtime
([*Dynamic dispatch*, Wikipedia](https://en.wikipedia.org/wiki/Dynamic_dispatch);
[*Duck typing*, Python glossary](https://docs.python.org/3/glossary.html#term-duck-typing)).

**Ordinary Rust generics dispatch statically.** A call through `T: CanGreet` is compiled once per concrete type and
calls the implementation directly. CGP's contribution is therefore not static dispatch itself but a choice recorded
per context in a table.

**The examples share one running case, a greeting.** `greet_hello` reads `name`, and `greet_formally` reads
`salutation` and `last_name`. `Person` and `PersonWithAge` use the first, `FormalPerson` and `FormalPersonWithEmail`
the second, whatever other fields they carry, and `Member` has the fields for both. Giving `Person` the formal greeter
is the mistake each approach reports at a different time. Each snippet is copied from a probe that ran against the
toolchain named in [Sources](#sources).

### Names looked up along a chain of dictionaries

**A dictionary-based language looks a method up by name, in the object and then along a chain, while the call
runs.** The chain is data, so the program can change it:

- **JavaScript:** `[[Get]]` checks the object's own properties, then asks its `[[Prototype]]`.
  - **Objects as dictionaries:** "One can think of an object as an associative array"
    ([MDN, *Property accessors*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Property_accessors)),
    so `person["name"]` and `person.name` read the same entry.
  - **Rule:** `[[Get]]` calls `OrdinaryGet`, which passes the original receiver down unchanged
    ([ECMAScript, ordinary objects](https://tc39.es/ecma262/multipage/ordinary-and-exotic-objects-behaviours.html);
    [V8, *Understanding the ECMAScript spec, part 2*](https://v8.dev/blog/understanding-ecmascript-part-2)).
  - **`this`:** "the value of `this` depends on how the function is called"
    ([MDN, `this`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)), so a
    detached method loses its receiver.
  - **Change at runtime:** `Object.setPrototypeOf` rewires a chain, and `Object.create` makes an object whose
    prototype is an existing object
    ([MDN, `Object.create`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/create)).
- **Python:** lookup searches data descriptors along the class's MRO, the instance's `__dict__`, other class
  attributes, then `__getattr__`.
  - **Sources:** the [descriptor guide](https://docs.python.org/3/howto/descriptor.html) and the
    [data model](https://docs.python.org/3/reference/datamodel.html#customizing-attribute-access); C3 linearization
    orders multiple inheritance ([*The Python 2.3 MRO*](https://docs.python.org/3/howto/mro.html)).
  - **Methods:** a function retrieved from a class through an instance becomes a bound method, with the instance as
    `__self__` ([data model, instance methods](https://docs.python.org/3/reference/datamodel.html#instance-methods)).
  - **Fields by name:** `getattr(object, name)` reads an attribute named by a string
    ([`getattr`](https://docs.python.org/3/library/functions.html#getattr)).
- **Smalltalk and Self:** a Smalltalk message send consults the receiver's class method dictionary at call time, and
  Self shares behavior by delegation to prototype objects, the model
  [Lieberman (1986)](https://web.media.mit.edu/~lieber/Lieberary/OOP/Delegation/Delegation.html) described, which
  JavaScript's lookup rule also follows. Neither source traces JavaScript's design to Self, so state the resemblance,
  not a lineage.

**A JavaScript function reads the fields it names from whatever receiver calls it, so objects of different shapes
share it.** The wrong greeter reads missing fields as `undefined`, and a missing method throws only when the call runs:

```js
function greetHello() { return `Hello, ${this.name}!`; }
function greetFormally() { return `Good day, ${this.salutation} ${this.lastName}.`; }

const person = { name: "Ada", greet: greetHello };
const personWithAge = { name: "Bob", age: 30, greet: greetHello };
const formalPerson = { salutation: "Dr.", lastName: "Lovelace", greet: greetFormally };
const formalPersonWithEmail = { salutation: "Mr.", lastName: "Babbage", email: "cb@example.com", greet: greetFormally };

console.log(person.greet());                 // Hello, Ada!
console.log(personWithAge.greet());          // Hello, Bob!
console.log(formalPerson.greet());           // Good day, Dr. Lovelace.
console.log(formalPersonWithEmail.greet());  // Good day, Mr. Babbage.

console.log(person["name"]);                 // Ada: a field is an entry under a string key
console.log(person["greet"] === greetHello); // true: so is a method

const wrong = { name: "Eve", greet: greetFormally };
console.log(wrong.greet());                  // Good day, undefined undefined.
({ name: "Eve" }).greet();                   // TypeError, raised only when this line runs
```

**A Python function stored on a class serves any instance that has the attributes it reads.** This is duck typing,
and the wrong greeter raises `AttributeError` when it runs:

```python
def greet_hello(context):
    return f"Hello, {context.name}!"  # trusts the context to have a name

def greet_formally(context):
    return f"Good day, {context.salutation} {context.last_name}."

class Person:
    greet = greet_hello
    def __init__(self, name):
        self.name = name

class FormalPerson:
    greet = greet_formally
    def __init__(self, salutation, last_name):
        self.salutation, self.last_name = salutation, last_name

class Wrong:
    greet = greet_formally            # has no salutation
    def __init__(self, name):
        self.name = name

print(Person("Ada").greet())                    # Hello, Ada!
print(FormalPerson("Dr.", "Lovelace").greet())  # Good day, Dr. Lovelace.
print(getattr(Person("Ada"), "name"))           # Ada: a field is looked up by a string
Wrong("Eve").greet()                            # AttributeError, raised only when this line runs
```

**A prototype answers what its object lacks, with the original receiver as `this`.** This is the one prototype example
in this document, at one level, without shadowing:

```js
const personPrototype = {
  greet() { return `Hello, ${this.name}!`; },
};

const person = Object.create(personPrototype);  // person asks personPrototype for what it lacks
person.name = "Ada";

console.log(person.greet());  // Hello, Ada!: greet is found on personPrototype, with `this` as person
```

**Caching makes dictionary lookup fast without removing it.** Inline caches record the receiver's shape at a call
site, and polymorphic inline caches record several
([Hölzle, Chambers, and Ungar, ECOOP '91](https://bibliography.selflanguage.org/pics.html)); V8's hidden classes give
objects of one layout a shared shape to cache on ([V8, *Maps (Hidden Classes)*](https://v8.dev/docs/hidden-classes)).
These reduce the cost; they do not rank whole programs.

### Function pointers chosen by the type

**A slot table gives each method a fixed position, and each implementation supplies a table of function pointers.**
The call site knows the position at compile time and reads the pointer at runtime. A C struct of function pointers
is the same idea written by hand:

- **C++:** each object of a class with a virtual function holds a pointer to its class's vtable.
  - **Layout:** under the [Itanium C++ ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html), which GCC and Clang
    use on Linux, the vtable also stores offset-to-top and RTTI; the standard fixes neither.
  - **Size:** a class with a virtual method is one pointer larger than the same fields without one, on GCC 15.3.1.
  - **Templates:** a C++ template chooses at compile time instead, which [policy-based design](policy-based-design.md)
    compares with CGP.
- **Java:** an instance method that is neither private nor static dispatches on the receiver.
  - **Selection:** the receiver's class, then its superclasses, then a maximally specific default method of an
    interface ([JVM specification](https://docs.oracle.com/javase/specs/), §5.4.6 and `invokevirtual` in §6.5).
  - **Implementation:** HotSpot's vtables and itables are details the specification leaves open.
  - **Compact source files:** final in JDK 25 ([JEP 512](https://openjdk.org/jeps/512)), so the example needs
    neither imports nor a wrapping class, and `IO.println` comes from `java.lang`.
- **Rust `dyn Trait`:** a `&dyn Trait` is a pointer to the value and a pointer to a vtable for the concrete type.
  - **Vtable:** it holds "for each method of SomeTrait and its supertraits that T implements, a pointer to T's
    implementation" ([Reference, trait objects](https://doc.rust-lang.org/reference/types/trait-object.html)).
  - **Dyn compatibility:** a method without a receiver keeps a trait from being a trait object, with `E0038`;
    trait-object upcasting is stable since [Rust 1.86](https://blog.rust-lang.org/2025/04/03/Rust-1.86.0/).
- **Go:** an interface value pairs a pointer to the data with an itab of method pointers for that pair of interface
  and concrete type ([Russ Cox, *Go Data Structures: Interfaces*](https://research.swtch.com/interfaces)), and a type
  satisfies an interface by having its methods.

**Java checks at compile time that every `CanGreet` has a `greet`, and chooses the code at runtime from the
receiver's class.** Each class writes its own body, because each reads its own fields:

```java
interface CanGreet {
    String greet();
}

record Person(String name) implements CanGreet {
    public String greet() { return "Hello, " + name + "!"; }
}

record FormalPerson(String salutation, String lastName) implements CanGreet {
    public String greet() { return "Good day, " + salutation + " " + lastName + "."; }
}

void main() {
    CanGreet person = new Person("Ada");
    CanGreet formalPerson = new FormalPerson("Dr.", "Lovelace");

    IO.println(person.greet());        // Hello, Ada!
    IO.println(formalPerson.greet());  // Good day, Dr. Lovelace.
}
```

**A Rust trait object calls through its vtable,** so each value here is held as a `&dyn CanGreet`:

```rust
pub trait CanGreet {
    fn greet(&self) -> String;
}

pub struct Person { pub name: String }
pub struct FormalPerson { pub salutation: String, pub last_name: String }

impl CanGreet for Person {
    fn greet(&self) -> String { format!("Hello, {}!", self.name) }
}

impl CanGreet for FormalPerson {
    fn greet(&self) -> String { format!("Good day, {} {}.", self.salutation, self.last_name) }
}

fn main() {
    let person: &dyn CanGreet = &Person { name: "Ada".into() };
    let formal_person: &dyn CanGreet =
        &FormalPerson { salutation: "Dr.".into(), last_name: "Lovelace".into() };

    println!("{}", person.greet());        // Hello, Ada!
    println!("{}", formal_person.greet()); // Good day, Dr. Lovelace.
}
```

**A Go interface value carries the itab for its concrete type:**

```go
package main

import "fmt"

type CanGreet interface{ Greet() string }

type Person struct{ Name string }
type FormalPerson struct{ Salutation, LastName string }

func (p Person) Greet() string       { return "Hello, " + p.Name + "!" }
func (p FormalPerson) Greet() string { return "Good day, " + p.Salutation + " " + p.LastName + "." }

func main() {
	var person CanGreet = Person{"Ada"}
	var formalPerson CanGreet = FormalPerson{"Dr.", "Lovelace"}

	fmt.Println(person.Greet())       // Hello, Ada!
	fmt.Println(formalPerson.Greet()) // Good day, Dr. Lovelace.
}
```

**A method table reuses a method across types only through what the types share.** An interface value or a trait
object exposes methods but no fields, so a method reads only the fields its own type declares. Sharing a method
between types with different fields, when it is chosen at runtime, takes another language feature: a shared base type
that holds the fields, a dynamic cast to an interface the object did not declare, or [reflection](reflection.md),
which reads a field by its name. The probes behind this claim fail at runtime on the wrong type: a Java cast throws
`ClassCastException`, a Java reflective read throws `NoSuchMethodException`, and a Rust `Any` downcast returns `None`; a
field read through `&dyn CanGreet` fails to compile with `E0609`. Languages with structural record types or rows,
such as TypeScript and PureScript, check a function's field requirements without those declarations, which
[row polymorphism](row-polymorphism.md) covers.

### Choosing on several arguments

**Multiple dispatch chooses a method from the runtime types of every argument**, as in CLOS and Julia
([Julia manual, *Methods*](https://docs.julialang.org/en/v1/manual/methods/)), rather than the receiver's alone.

### What every family shares

**The common shape is a lookup keyed by the receiver, whose result is code.** The families differ in what chooses the
code, when a missing method shows up, and whether the choice can change:

| Family | Code chosen by | A missing method | Can change |
| --- | --- | --- | --- |
| Dictionary (JavaScript, Python) | A name looked up in the receiver | Found when the line runs | Yes |
| Method table (Java, C++, Rust `dyn`, Go) | The receiver's class or vtable | A compile error | No |
| Multiple dispatch (CLOS, Julia) | The runtime types of every argument | Found when the line runs | Yes, by adding methods |
| CGP wiring | The context's table, read by the compiler | A compile error once used or checked | No, fixed at build |
| CGP `UseDyn` entry | A trait object in the context's field, through its vtable | A compile error once used or checked | Yes, by assigning the field |

## How CGP expresses it

**CGP splits the greeting into a consumer trait and providers, each provider written against a context it does not
name.** Every context in this section is a **value context**, the value being greeted. `GreetHello` reads `name` as
`greet_hello` does, but its `#[implicit]` argument is a requirement the compiler checks, and both providers read
fields by type-level names rather than strings ([components](../cgp/reference/macros/cgp_component.md);
[implicit arguments](../cgp/concepts/implicit-arguments.md);
[impl-side dependencies](../cgp/concepts/impl-side-dependencies.md)):

```rust
#[cgp_component(Greeter)]
pub trait CanGreet {
    fn greet(&self) -> String;
}

#[cgp_impl(new GreetHello)]
impl Greeter {
    fn greet(&self, #[implicit] name: &str) -> String {
        format!("Hello, {name}!")
    }
}

#[cgp_impl(new GreetFormally)]
impl Greeter {
    fn greet(&self, #[implicit] salutation: &str, #[implicit] last_name: &str) -> String {
        format!("Good day, {salutation} {last_name}.")
    }
}
```

### A table on the context

**Each context names its provider in a table keyed by the component, and the compiler reads it.** Each entry of
`delegate_components!` is one impl of the table trait, the keyed lookup of
[type-level tables](../cgp/concepts/type-level-tables.md) under CGP's names. A context derives its field access once
and picks any provider its fields satisfy, without an interface per greeter:

```rust
#[derive(HasField)]
pub struct Person { pub name: String }

#[derive(HasField)]
pub struct PersonWithAge { pub name: String, pub age: u8 }

#[derive(HasField)]
pub struct FormalPerson { pub salutation: String, pub last_name: String }

#[derive(HasField)]
pub struct FormalPersonWithEmail { pub salutation: String, pub last_name: String, pub email: String }

#[derive(HasField)]
pub struct Member { pub name: String, pub salutation: String, pub last_name: String }

delegate_components! { Person                { GreeterComponent: GreetHello } }
delegate_components! { PersonWithAge         { GreeterComponent: GreetHello } }
delegate_components! { FormalPerson          { GreeterComponent: GreetFormally } }
delegate_components! { FormalPersonWithEmail { GreeterComponent: GreetFormally } }
delegate_components! { Member                { GreeterComponent: GreetFormally } } // either would do

check_components! { Person { GreeterComponent } }
check_components! { PersonWithAge { GreeterComponent } }
check_components! { FormalPerson { GreeterComponent } }
check_components! { FormalPersonWithEmail { GreeterComponent } }
check_components! { Member { GreeterComponent } }
```

```rust
let person = Person { name: "Ada".to_owned() };
let formal = FormalPerson { salutation: "Dr.".to_owned(), last_name: "Lovelace".to_owned() };

println!("{}", person.greet()); // Hello, Ada!
println!("{}", formal.greet()); // Good day, Dr. Lovelace.
```

The probe also asserts with `#[check_providers(GreetHello, GreetFormally)]` that `Member` suits both providers.

**A wiring entry alone checks nothing; the check rejects the wrong greeter when the program is built.** Wiring
`Person` to `GreetFormally` is the mistake that printed `undefined` in JavaScript and threw in Python:

```rust
#[derive(HasField)]
pub struct Person { pub name: String }

delegate_components! { Person { GreeterComponent: GreetFormally } }

// error[E0277]: the trait bound `Person: CanUseComponent<GreeterComponent>` is not satisfied
check_components! { Person { GreeterComponent } }
```

`cargo cgp check` reports "`[CGP-E001]` missing fields `salutation` and `last_name` on `Person`", with the chain from
`CanGreet` through `GreetFormally` to both fields ([check traits](../cgp/concepts/check-traits.md)).

| Approach | A greeter reads a field by | Each context declares | The wrong greeter |
| --- | --- | --- | --- |
| JavaScript | Its name, at runtime | Nothing | Prints `undefined` |
| Python | Its name, at runtime | Nothing | `AttributeError` when it runs |
| CGP | Its name, as a type | `#[derive(HasField)]` | A compile error once used or checked |

**A context without an entry fails the same check**, where JavaScript found an object without `greet` only when the
call ran:

```rust
#[derive(HasField)]
pub struct Stranger {
    pub name: String,
}

// error[E0277]: the trait bound `Stranger: CanUseComponent<GreeterComponent>` is not satisfied
check_components! { Stranger { GreeterComponent } }
```

`cargo cgp check` reports "`[CGP-E001]` missing wiring for `GreeterComponent` on `Stranger`".

### Compile-time prototype chains

**An aggregate provider is a wiring table that other tables can name, so it plays a prototype's part.** `Person`
delegates its greeter to `PersonPrototype`, as `person` asks `personPrototype`
([aggregate providers](../cgp/concepts/aggregate-providers.md)):

```rust
delegate_components! {
    new PersonPrototype {
        GreeterComponent: GreetHello,
    }
}

#[derive(HasField)]
pub struct Person {
    pub name: String,
}

delegate_components! {
    Person {
        GreeterComponent: PersonPrototype,
    }
}

check_components! { Person { GreeterComponent } }
```

```rust
let person = Person { name: "Ada".to_owned() };
println!("{}", person.greet()); // Hello, Ada!: GreetHello reads Person's name
```

| In JavaScript | In CGP |
| --- | --- |
| `personPrototype = { greet() { ... } }` | `new PersonPrototype { GreeterComponent: GreetHello }` |
| `person = Object.create(personPrototype)` | `Person { GreeterComponent: PersonPrototype }` |
| `this` | The context, `Person` at every step |

**The context stays `Person` at every step**, which is delegation in Lieberman's sense rather than forwarding. A
component's provider trait carries a blanket impl that reads a type's entry for the component's key and asks the value
found there; the fixed-key blanket impl of `HasStaticStringFor<FooKey>` in
[type-level tables](../cgp/concepts/type-level-tables.md#prototype-chains) is the same impl in plain Rust. The two
lookups differ in reach and in time: a JavaScript prototype answers every property the object lacks and can change
while the program runs, while a CGP table delegates each component it names and is fixed when the program is built.
`PersonPrototype` is not a context, so `Person`'s check verifies it.

**A type either answers a component itself or delegates it, never both.** A type with both an entry and its own
provider impl overlaps the blanket impl with `E0119`, as the
[type-level tables](../cgp/concepts/type-level-tables.md#prototype-chains) fixture shows, so CGP refuses the override a
JavaScript own property would make.

### Runtime values inside a context

**Static wiring coexists with runtime dispatch.** A dyn-compatible consumer trait can be used as
`dyn Trait`, including in a heterogeneous collection of CGP contexts, each still using its own
static wiring inside the call, as the probe's `Vec<Box<dyn CanGreet>>` shows, and a context may hold
trait objects or enums for choices made at runtime.

**A trait object in a field can also be a component's provider.** Marking the component with
[`#[derive_dyn]`](../cgp/reference/attributes/derive_dyn.md) generates `DynGreeter<Context>`, a
dyn-compatible trait implemented for [`AsDyn<Provider>`](../cgp/reference/providers/as_dyn.md), the
value form of every provider. `Member`, which has the fields of both greeters, stores one as a trait
object and wires the component to [`UseDyn`](../cgp/reference/providers/use_dyn.md) over that field:

```rust
#[cgp_component(Greeter)]
#[derive_dyn]
pub trait CanGreet {
    fn greet(&self) -> String;
}

#[derive(HasField)]
pub struct Member {
    pub name: String,
    pub salutation: String,
    pub last_name: String,
    pub greeter: Box<dyn DynGreeter<Member>>,
}

delegate_components! {
    Member {
        GreeterComponent: UseDyn<Symbol!("greeter")>,
    }
}

check_components! { Member { GreeterComponent } }

check_components! {
    #[check_trait(CheckMemberGreeters)]
    #[check_providers(GreetHello, GreetFormally)]
    Member { GreeterComponent }
}
```

```rust
let mut member = Member {
    name: "Ada".to_owned(),
    salutation: "Dr.".to_owned(),
    last_name: "Lovelace".to_owned(),
    greeter: Box::new(AsDyn::<GreetHello>::new()),
};
println!("{}", member.greet()); // Hello, Ada!

member.greeter = Box::new(AsDyn::<GreetFormally>::new());
println!("{}", member.greet()); // Good day, Dr. Lovelace.
```

`member.greet()` reads the field and makes the one indirect call, through the vtable. The greeter it
reaches reads `Member`'s fields by type-level names, as under static wiring. The field can change
while the program runs, as a JavaScript object's `greet` can. Its values, though, come only from
providers compiled into the program, each converted for `Member`. The second check names both
greeters, so a greeter whose fields `Member` lacks fails at the build rather than when it is chosen.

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

- **Runtime failures:** a missing method fails only when the call runs, as `TypeError` or `AttributeError`, and a
  missing JavaScript field reads as `undefined` without an error.
- **`this` binding:** a detached JavaScript method loses its receiver, because `this` depends on how the function is
  called (MDN).
- **Lookup cost:** dictionary lookup needs caches and hidden classes to run fast (V8), and indirect calls can limit
  optimization, though devirtualization may recover a direct call.
- **Refactoring:** the [2024 Typed Python survey](https://engineering.fb.com/2024/12/09/developer-tools/typed-python-2024-survey-meta/),
  which over 1,000 people answered about type hints, reports that respondents "value the ability to catch potential
  bugs early and the ease of refactoring code"; it measures developers who use type hints, not those who do not.

## How CGP compares

**Runtime dispatch supports runtime choice, and CGP's static wiring does not.** Static wiring cannot
discover plugins, replace a provider on a live value, or handle an undeclared operation. A `UseDyn`
entry replaces a provider on a live value, by assigning the field, but only among values whose types
the program was built with, and it covers only the operations the component declares. CGP moves the
choice into compilation and pays for it in declarations, wiring, compile-time work, and the cycle
limit, where a lookup that needs its own answer overflows the solver. Field names become
dependencies, as [implicit arguments](../cgp/concepts/implicit-arguments.md) states: renaming a
field breaks the providers that read it, the struct does not list those providers, and Rust cannot
tell whether two fields with the same name and type mean the same thing. Its raw diagnostics expose
generated traits and types; `cargo cgp check` leads with the root cause for the classes it
recognizes, and the tool does not yet reshape every class. The [modularity
hierarchy](../cgp/concepts/modularity-hierarchy.md) compares these costs with traits, generics, and
trait objects.

### Where the other approach fits

**Runtime dispatch fits implementations chosen while the program runs:** heterogeneous collections,
runtime-selected services, plugins, and live rebinding. An enum fits a small closed set. Plugin
loading also needs a loading and interface mechanism; a vtable alone does not provide it. Runtime
field access also reaches types the program does not own. CGP reads a field only where the context
derives `HasField`, and the orphan rule rejects that impl for a type from another crate (`E0117`),
so such a type needs a local wrapper that holds its fields. Java's reflection and dynamic languages
read the fields of objects whose classes the program does not own. CGP wiring fits choices known at
build time, where reusable providers justify the tables, and a `UseDyn` entry fits a choice among
those providers made from configuration or while the program runs.

## Presenting CGP

- **The question first:** present dispatch families before CGP, and name static generics as the baseline, so CGP is
  not credited with static dispatch itself.
- **The running example:** the greeter, the canonical example, extended with `GreetFormally` and contexts that carry
  extra fields, so one story shows method lookup, field reads, the wrong greeter, and the prototype.
- **The prototype framing:** CGP's chain is a prototype chain walked by the compiler; state its limits beside it: it
  neither shadows an inherited entry nor changes at runtime. Show one level, in JavaScript only.
- **Field reuse:** state that statically typed method tables reuse a method only through shared declarations, and
  name the features that go further (base types, casts, reflection) without showing them as dispatch.
- **The vtable analogy:** use it only for the compiled result, where the chain has been flattened to direct calls.
- **Runtime choice in CGP:** a `UseDyn` entry calls a trait object in a field through its vtable;
  say that the providers it can reach are those the program was built with, and that everything
  behind the call stays static.
- **The receiver:** say that the chain keeps the original context, not that no call can detach it.
- **The page's scope:** the website page leaves out C++ and multiple dispatch, which this document keeps in prose.
- **Avoid:** performance rankings without measurements, and a lineage claim from Self to JavaScript.

## Sources

The public version of this document is the website's
[dynamic-dispatch comparison page](https://contextgeneric.dev/docs/comparisons/dynamic-dispatch), ported per the
[comparison page guide](../website/writing-guides/related-work.md); a change here updates that page in the same
change.

The foreign snippets ran as written with Node 25.4.0, Python 3.14.10, OpenJDK 25.0.5, and Go 1.27.4,
the last from nixpkgs; the C++ size claim was checked with GCC 15.3.1 (`-std=c++23`). The Rust
snippets ran with rustc 1.100.0, and the CGP snippets against `cgp` 0.8.0, with a
`check_components!` assertion per wired context, in the website's `example-code` mirror, apart from
the `UseDyn` snippet, which ran against `cgp` 0.9.0; the `cargo cgp check` reports come from
`cargo-cgp` 0.1.0.

- [*Dynamic dispatch* (Wikipedia)](https://en.wikipedia.org/wiki/Dynamic_dispatch): late binding, single and multiple
  dispatch, and Smalltalk's method-dictionary send.
- [MDN, *Property accessors*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Property_accessors),
  [MDN, `Object.create`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/create),
  and [MDN, `this`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this): objects as
  associative arrays, prototypes, and call-dependent `this`.
- [ECMAScript, ordinary objects](https://tc39.es/ecma262/multipage/ordinary-and-exotic-objects-behaviours.html) and
  [V8, *Understanding the ECMAScript spec, part 2*](https://v8.dev/blog/understanding-ecmascript-part-2): prototype
  lookup and the unchanged receiver.
- [Python descriptor guide](https://docs.python.org/3/howto/descriptor.html),
  [data model](https://docs.python.org/3/reference/datamodel.html), [*The Python 2.3 MRO*](https://docs.python.org/3/howto/mro.html),
  [`getattr`](https://docs.python.org/3/library/functions.html#getattr), and
  [glossary](https://docs.python.org/3/glossary.html): attribute lookup, bound methods, C3, attributes by name, duck
  typing, and EAFP.
- [Lieberman, *Using Prototypical Objects to Implement Shared Behavior in Object-Oriented Systems* (OOPSLA 1986)](https://web.media.mit.edu/~lieber/Lieberary/OOP/Delegation/Delegation.html):
  delegation, and `self` staying bound to the original receiver.
- [Hölzle, Chambers, and Ungar, ECOOP '91](https://bibliography.selflanguage.org/pics.html) and
  [V8, *Maps (Hidden Classes)*](https://v8.dev/docs/hidden-classes): inline caches and hidden classes.
- [Itanium C++ ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html): the vtable layout GCC and Clang use.
- [JVM specification](https://docs.oracle.com/javase/specs/): method selection (§5.4.6) and `invokevirtual` (§6.5);
  [JEP 512](https://openjdk.org/jeps/512): compact source files, delivered in JDK 25.
- [The Rust Reference, *Trait object types*](https://doc.rust-lang.org/reference/types/trait-object.html) and
  [Rust 1.86.0](https://blog.rust-lang.org/2025/04/03/Rust-1.86.0/): the vtable's contents and upcasting.
- [Russ Cox, *Go Data Structures: Interfaces*](https://research.swtch.com/interfaces) and the
  [Go specification](https://go.dev/ref/spec): itabs and method sets.
- [Julia manual, *Methods*](https://docs.julialang.org/en/v1/manual/methods/): multiple dispatch.
- [2024 Typed Python survey](https://engineering.fb.com/2024/12/09/developer-tools/typed-python-2024-survey-meta/):
  what developers who use type hints value.
