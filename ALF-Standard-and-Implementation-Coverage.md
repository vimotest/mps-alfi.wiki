# Alf standard and implementation coverage

ALFI targets **OMG Alf 1.1 (July 2017)**. At the inspected revision, authors can model classes, datatypes, activities, control flow and a substantial expression subset in MPS. ALFI generates Alf text and has Java, C++ and C# backends. Coverage varies by construct and target. This inventory makes **no formal conformance claim**, including at the Minimum level. [Project baseline][readme] · [Core language reference](Core-Language-Reference) · [Generation plans](Devkits-and-Generation-Plans)

The earlier **Alf 1.0.1 (October 2013)** uses the same broad organization. Edition matters when looking up individual features. Real literals (§7.8.6), null-coalescing expressions (§8.6.9) and the dedicated real-function subsection (§11.4.4) appear in 1.1. The tables use 1.1 numbering throughout. [2013 contents](https://www.omg.org/spec/ALF/1.0.1/PDF#page=5) · [2017 contents](https://www.omg.org/spec/ALF/1.1/PDF#page=5)

## What conformance requires

**Syntactic conformance** covers text input, lexical processing, grammar and static semantics. Minimum covers designated productions in clauses 8 and 9. Full covers all expressions and statements there. Extended adds the structural definitions in clause 10. ALFI's editor builds typed MPS nodes and binds references directly. TextGen writes those nodes as Alf. A model that prints valid Alf demonstrates an output case. Acceptance of arbitrary input text and the static rules in clauses 12–15 require separate evidence. [2017 §2](https://www.omg.org/spec/ALF/1.1/PDF#page=15) · [2013 §2](https://www.omg.org/spec/ALF/1.0.1/PDF#page=19) · [Editor and typesystem](Editor-Typesystem-and-Constraints)

**Semantic conformance** concerns observable effects. A tool can interpret, compile to executable fUML or translate to another platform. Each approach must reproduce the effects specified by the fUML mapping in clauses 16–19 for the supported syntax. **Template semantics** (§6.3) and **library implementation** (clause 11) are additional mandatory points. For example, two bindings of the same template with identical substitutions must denote the same bound element. An editor that stores both argument lists demonstrates only one part of that requirement. [2017 §§2.3–2.4](https://www.omg.org/spec/ALF/1.1/PDF#page=16) · [2017 §6.3](https://www.omg.org/spec/ALF/1.1/PDF#page=20)

## Reading the matrix

**Supported** means the indicated form exists at the layer described. **Partial** identifies a specific missing form, check or translation. **Absent** means the core inventory or library lacks the indicated construct. **Outside scope** marks text-processing or UML-environment responsibilities delegated or omitted by ALFI. These are implementation ratings. An editor cell establishes authoring support, a stored node establishes representation, and generated source establishes a translation example. Runtime evidence requires executing a particular case. [Pinned core structure][structure] · [Historical implementation checklist][checklist] · [Known problems][problems]

### 7 · Lexical structure

| Alf 1.1 clause | Coverage | What the author can enter or generate |
|---|---|---|
| 7.1–7.4 Input, line endings, tokens, whitespace | Outside scope | MPS edits cells. Layout and TextGen supply token boundaries, spaces and newlines. Free-form input tokenization is outside that workflow. |
| 7.5.1–7.5.3 Comments | Partial | Line and block comments occupy their own list entries. Documentation attaches to a documented element. Arbitrary inter-token placement is unavailable. |
| 7.6–7.7 Names and reserved words | Supported in editor | Validators distinguish ordinary identifiers and quoted unrestricted names. Ordinary identifiers exclude reserved words and Boolean literals. |
| 7.8.1–7.8.6 Primitive literals | Partial | Boolean, natural, unbounded, string and real forms exist. Binary and hex prefixes use lowercase, hex letters uppercase, real exponents lowercase. All three target generators reject an unbounded runtime literal. |
| 7.9–7.10 Punctuation and operators | Outside scope as tokens | Editors project punctuation and operator spellings for the available nodes. Operator coverage follows clause 8. |

[OMG §7](https://www.omg.org/spec/ALF/1.1/PDF#page=27) · [Name validation][names] · [Literal expressions and editor examples](Expressions-and-Sequences)

### 8 · Expressions

| Alf 1.1 clause | Coverage | Model, editor or target boundary |
|---|---|---|
| 8.1 Names and assigned sources | Partial | Block scope uses preceding statements. Declaration by assignment and propagation of assignments out of branches and loops remain limitations. |
| 8.2 Qualified names | Partial | Referenced segments support `::` and positional template arguments. General dot-qualified names and named template substitutions lack equivalent core forms. |
| 8.3.1–8.3.6 Primaries | Supported in model | Literals, name references, `this`, parentheses and property access have concrete nodes. Literal restrictions follow §7.8. |
| 8.3.7–8.3.12 Calls, tuples and creation | Partial | Behavior, feature, super and constructor calls take positional tuples. Named tuples and named datatype constructor arguments are unavailable. |
| 8.3.13–8.3.14 Links and class extents | Absent | Neither a link operation nor a class-extent expression is available. |
| 8.3.15–8.3.17 Sequences | Partial | Construction accepts element lists, omitting range elements. Access and operation calls exist. Sequence-valued returns and index handling vary by target. |
| 8.3.18–8.3.23 Reduction and expansion | Absent | No reduction or expansion node, including `select`, `reject`, `collect`, `iterate`, `forAll`, `exists`, `one` and `isUnique`. |
| 8.4 Increment and decrement | Absent | No prefix or postfix increment/decrement node. |
| 8.5.1–8.5.5 Unary operations and casts | Supported in model | Boolean negation, bit complement, numeric signs and casts have authored forms. |
| 8.5.6 Isolation | Absent | No isolation expression. |
| 8.6.1–8.6.4, 8.6.6–8.6.9 Binary operations | Supported in model | Arithmetic, shifts, comparisons, equality, logical, conditional logical and coalescing operators exist. Numeric conversion and object equality can differ on targets. |
| 8.6.5 Classification | Absent | No classification-test expression. |
| 8.7 Conditional test | Supported | A persisted ternary has a Boolean guard and two result branches, a type rule and a generated Alf example. |
| 8.8 Assignment | Partial | Targets include names, features and parenthesized left-hand sides. Indexed assignment targets are missing. |

[OMG §8](https://www.omg.org/spec/ALF/1.1/PDF#page=37) · [Expression examples and target differences](Expressions-and-Sequences) · [Ternary fixture][ternary] · [Conditional type rule][conditional]

### 9 · Statements

| Alf 1.1 clause | Coverage | Model, editor or target boundary |
|---|---|---|
| 9.1, 9.4–9.5, 9.7 Sequences, blocks, empty and expression statements | Supported in model | Ordered blocks contain statements and comments. An explicit empty statement has its own node. Scope limits follow §8.1. |
| 9.2–9.3 Annotated and in-line statements | Absent | Statement documentation is available. Statement annotations and embedded in-line code lack core forms. |
| 9.6 Local declarations | Partial | Name-first `let` supports expression initializers. Type-first spelling and shorthand initializers are missing. |
| 9.8 Branching | Partial | Groups of guards and a final else are modeled. The tracked Java, C++ and C# examples lower concurrent `or if` guards to ordered branches. |
| 9.9 Switch | Absent | No switch statement. |
| 9.10–9.11, 9.13–9.14 While, do, break and return | Supported in model | Fixtures show pre-test and post-test loops, early loop exit and return values. |
| 9.12 For | Partial | Typed, inferred and range variables exist. The structure admits multiple variables. C++ and C# use one variable and require a typed variable for non-range sequence loops. |
| 9.15–9.16 Accept and classify | Absent | Neither statement is present. |

[OMG §9](https://www.omg.org/spec/ALF/1.1/PDF#page=103) · [Statement fixtures and generated branches](Statements-and-Control-Flow) · [C# loop translation](Target-CSharp)

### 10 · Units, classifiers and features

| Alf 1.1 clause | Coverage | Model, editor or target boundary |
|---|---|---|
| 10.1 Units | Partial | Units, subunits, imports and annotations exist. Imports lack an alias role. Annotations can carry literal tagged values. |
| 10.2–10.3 Namespaces and packages | Partial | Owned members, visibility, import lookup, stubs and implementations exist. Protected lookup currently behaves like package visibility. Virtual-package translation has known limits. |
| 10.4.1–10.4.2 Classifiers and classes | Partial | Classes support specialization, abstract declarations and classifier template parameters. A class editor projects the abstract modifier. General template expansion remains unverified. |
| 10.4.3, 10.4.5, 10.4.7 Active classes, associations and signals | Absent | No corresponding classifier definitions. |
| 10.4.4, 10.4.6 Datatypes and enumerations | Supported in model | Datatypes own typed properties. Enumerations own named literals. Datatype construction is positional. |
| 10.4.8 Activities | Partial | Activities own parameters, an optional return and a body. Formal directions include `out` and `inout`. Copying results back to callers is a recorded target limitation. |
| 10.5.1–10.5.3.3 Features, properties and operations | Partial | Attributes, initializers, operation redefinitions and lifecycle stereotypes exist. The checklist records limits on explicit default-constructor and default-super-destructor calls. |
| 10.5.4 Receptions | Absent | Classes have no reception feature. |

[OMG §10](https://www.omg.org/spec/ALF/1.1/PDF#page=133) · [Unit and class examples](Units-Classifiers-and-Features) · [Class editor][abstract] · [Positional template instance][binding] · [Tagged-value instance][tag]

### 11 · Standard Model Library

| Alf 1.1 clause | Coverage | Declaration and executable mapping |
|---|---|---|
| 11.1 Organization | Partial | The ALFI solution models five packages under `Alf::Library`. Execution also needs mappings and target implementations. |
| 11.2 ActionLanguage profile | Outside scope | ALFI stores stereotype annotations. It omits the standard UML profile implementation. |
| 11.3.1–11.3.3 Primitive types | Partial | All seven types are declared. Integer, Natural, UnlimitedNatural and BitString share a bounded integer representation on the three targets. |
| 11.4.1–11.4.8 Primitive behaviors | Partial | Five numeric or Boolean packages supply `ToString`. String functions and 25 capitalized sequence functions are declared, but their names and parameter directions differ from the standard. For example, ALFI has mutating `Add` with an `inout` sequence, while the standard has `Including` with an input sequence and a result. The shipped mapping definitions lack rules for those string functions and capitalized sequence functions. |
| 11.5 Basic I/O | Partial | Target wrappers implement simplified `ReadLine` and `WriteLine` signatures. The standard also exposes fUML I/O and common classes. |
| 11.6 Collection functions | Partial | Of 25 modeled lower-case operations, 18 have active Java mapping rules, seven C++ and twelve C#. For example, all three map `size`, while only Java maps `includesAll`. |
| 11.7.1–11.7.10 Collection classes | Partial | The model includes Bag, Collection, List, Map, OrderedSet, Queue and Set. It spells Deque as `Dequeue`, omits Entry and adds ArrayList and LinkedList. Available target classes and methods vary. |

[OMG §11](https://www.omg.org/spec/ALF/1.1/PDF#page=169) · [Library declarations][library] · [Shipped mapping rules][maps] · [Per-operation and per-class target matrix](Standard-Library-and-Primitive-Mapping)

## What a generated example establishes

Consider a lookup on an empty sequence. The core types an ordinary indexed result as optional. In the tracked Java example, a call to `List.get` can throw before a subsequent fallback runs. The C++ wrapper checks bounds and can return `std::nullopt`. The C# wrapper guards the upper bound but a negative translated index can reach the list indexer. A supported expression and three translation paths therefore leave observable edge cases worth testing separately. [Core type rule][access] · [Java lookup](Target-Java) · [C++ lookup](Target-Cpp) · [C# lookup](Target-CSharp)

The comparison plan names 13 activities and four executors. It documents which cases the harness can compare. A passing run establishes agreement for the exercised inputs and observed output. This source review did not execute those programs. In particular, the historical checklist's checked entries for `for`, primitive behaviors and I/O must be read with their limits above, while its unchecked ternary and collection entries omit concrete implementations. [Comparison plan][plan] · [Historical checklist][checklist] · [Known limitations](Known-Limitations)

[readme]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/README.md#L19
[structure]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps
[checklist]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/documentation/implemented.md
[problems]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/documentation/knownProblems.md
[names]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.util.mps#L293
[ternary]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3607
[conditional]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.typesystem.mps#L5197
[binding]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L6807
[tag]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.annotationSandbox.mps#L55
[abstract]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.editor.mps#L5129
[library]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/alfStandardModelLibrary.mps
[maps]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/mappings.mps
[access]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.typesystem.mps#L5068
[plan]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/scripts/alfCompareTest/compitest_testplan.json
