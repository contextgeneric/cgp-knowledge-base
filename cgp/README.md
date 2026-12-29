# The `cgp` library

This directory documents the CGP language extension: what each construct does, the code that it
expands to, how the constructs work together, and how the macros are built. It is one member section
of the [CGP knowledge base](../README.md). Its project is
[`cgp`](https://github.com/contextgeneric/cgp), whose source decides every claim here.

Context-Generic Programming (CGP) is a language extension for Rust, with pluggable trait
implementations at compile-time. In ordinary Rust a trait has one implementation per type; CGP lets
one trait have many interchangeable implementations and lets each context choose which one it uses,
through a small wiring table the compiler resolves statically. The flexibility costs nothing at
runtime, apart from a component that a context wires to [`UseDyn`](reference/providers/use_dyn.md),
which calls the provider held in a field through its vtable. It is an ordinary library on stable
Rust that desugars to plain traits and impls, adopted one component at a time, and it reaches beyond
swappable implementations to abstract types each context picks for itself, extensible records and
variants, and a family of composable handlers.

The documents assume the vocabulary of the `/cgp` skill, such as consumer trait, provider, and
wiring, so read the skill first. Check CGP code with
[`cargo cgp check`](../cargo-cgp/reference/usage.md) in place of `cargo check` when it fails to
compile or may do so. The tool leads with the cause of a wiring error, and [its own
section](../cargo-cgp/README.md) documents it.

## Which documents a task needs

Each kind of task starts from one document, and a task that covers two rows reads both:

| Task | Documents |
| --- | --- |
| Use a construct | its document, from [the list by job](reference/README.md#constructs) |
| Choose between constructs, or shape a component | [the table of recommendations](guides/README.md#summary), then the guide that its row links |
| Learn an idea that spans several constructs | its document, from [the concepts](concepts/README.md#the-catalog) |
| Import a name that is not in the prelude, or build `cgp` without `std` | [Crates and features](reference/crates-and-features.md) |
| Find out why CGP code does not compile | [Debugging CGP compile errors](guides/debugging.md), then the class, from [the table by code](errors/README.md#the-classes-by-code) |
| Change a macro | the construct's reference document; its entry point and its AST stack, from [the implementation catalog](implementation/README.md#catalog); [the framework of the macros](implementation/framework.md) and [spans](implementation/spans.md); [what a macro may check](https://github.com/contextgeneric/cgp/blob/main/crates/macros/README.md#keep-the-macros-simple) and [the rules for the generated code](https://github.com/contextgeneric/cgp/blob/main/crates/macros/README.md#rules-for-the-generated-code); and the error class, when an error changes |
| Review a macro | [Reviewing a CGP macro](implementation/review.md), then the documents of the row above |
| Add a class of error | [What needs a class](errors/writing-guide.md#what-needs-a-class), then the rest of that guide |
| Write or correct a document | the writing guide: [reference, concepts, and guides](writing-guide.md), [errors](errors/writing-guide.md), or [implementation](implementation/writing-guide.md) |

A change to a construct also changes its documents and the skill, as [the synchronization
rule](../AGENTS.md#the-synchronization-rule) says.

## How it is organized

Each of the five directories answers one question:

- [reference/](reference/README.md): what does this construct mean, and what does it expand to? One
  document covers one construct completely.
- [concepts/](concepts/README.md): what is this idea, and why does CGP work this way? One document
  explains an idea across several constructs, and links the reference for the details.
- [guides/](guides/README.md): which form should I write? A guide recommends a choice, names its
  trade-offs, and mostly shows code before and after it.
- [errors/](errors/README.md): what does this compiler error mean? The catalog covers the errors of
  code that a macro accepted, by the kind of mistake.
- [implementation/](implementation/README.md): how does this macro work inside? Its documents serve
  whoever reviews, debugs, or extends the macros.

## What lives elsewhere

These sources serve the whole ecosystem, so they are not in this section:

- [examples/](../examples/README.md): the worked examples, each a program in a sibling project
  with a summary of what it demonstrates.
- [related-work/](../related-work/README.md): the comparisons with the ideas that CGP resembles.
- [communication-strategy/](../communication-strategy/README.md): the guidance for writing about CGP
  in public.
- [`cgp-skills`](https://github.com/contextgeneric/cgp-skills): the `/cgp` skill, which is deployed
  on its own and so cannot link into a local copy of this base.
