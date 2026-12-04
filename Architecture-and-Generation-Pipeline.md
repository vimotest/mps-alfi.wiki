# Architecture and generation pipeline

ALFI means **Action Language for foundational UML as an Intermediate Language**. It lets a language designer express a DSL's behavior and structure once, then reuse transformations to Java, C++ and C#. The models live in JetBrains MPS; their textual ALF representation is another output. The implementation is a research prototype and implements a subset of OMG ALF. [Project introduction](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/README.md)

```mermaid
flowchart LR
  DSL[Domain language model] -->|DSL-specific generator| ALFI[ALFI model]
  ALFI --> S[Optional-expression simplification]
  S --> J[Java BaseLanguage]
  ALFI -.->|sample Java plans| J
  S --> CPP[CppBaseLanguage]
  S --> CS[CsBaseLanguage]
  ALFI --> ALF[Textual .alf]
  J --> JAVA[.java]
  CPP --> CC[.h and .cpp]
  CS --> CSHARP[.cs]
```

The core ALFI target plans schedule simplification for all three languages. The two sample DSL Java plans use the direct path shown by the dashed arrow. [Plan details](Devkits-and-Generation-Plans)

The transformation boundary matters. A DSL generator creates `Unit`, classifier, operation, statement and expression nodes, and resolves references among them. It does not have to implement Java syntax or split a C++ class into a header and source file. Each target backend supplies that translation. Platform libraries still need explicit primitive mappings or target wrappers. [Core language](Core-Language-Reference) · [Primitive mapping](Standard-Library-and-Primitive-Mapping)

## Modules and their responsibilities

| Module | Responsibility | Reference |
|---|---|---|
| `alfi` | Core structure, editor, behavior, constraints, typesystem, intentions, ALF generator and TextGen | [Core language](Core-Language-Reference), [Editor and typesystem](Editor-Typesystem-and-Constraints) |
| `alfi.PrimitiveMapping` | Map ALFI primitive declarations and external facilities to target elements | [Library and mappings](Standard-Library-and-Primitive-Mapping) |
| `alfi.simplifyAlfiLanguage` | Scheduled by all three core target plans; rewrites optional chains and related conditions according to its rule guards | [Devkits and plans](Devkits-and-Generation-Plans) |
| `alfi.toJavaBaseLanguage` | Lower ALFI to MPS's Java BaseLanguage | [Java](Target-Java) |
| `alfi.toCppBaseLanguage` | Lower ALFI to Fumapps CppBaseLanguage | [C++](Target-Cpp) |
| `alfi.toCsBaseLanguage` | Lower ALFI to Fumapps CsBaseLanguage | [C#](Target-CSharp) |
| `alfi.toText` | Auxiliary text language and generator; see the exact declaration inventory for its role | [Auxiliary metamodel](Auxiliary-Language-Reference) |
| `alfi.StandardModelLibrary` | ALFI library declarations, wrappers, mappings, generation annotations and test support | [Library and mappings](Standard-Library-and-Primitive-Mapping) |
| `alfi.GeneratorUtils` | Shared generator helpers and Java-based target formatting utilities | [Text generation](Text-Generation-and-Formatting) |
| `alfi.genplan` | Main branching plan and the three backend plans | [Devkits and plans](Devkits-and-Generation-Plans) |
| `alfi.build` | MPS plugin packaging model | [Setup and build](Getting-Started-and-Building) |
| `alfi.test`, `alfi.compitest` | Model/unit tests and cross-target comparison fixtures | [Testing](Testing-and-Validation) |
| `alfi.sandbox`, `TestSandbox` | Authoring and transformation examples | [Core examples](Core-Examples-and-Sandboxes) |

The [language directories](https://github.com/vimotest/mps-alfi/tree/08797f7418fb6ca51455b86f955985b76edec9cd/languages), [solutions](https://github.com/vimotest/mps-alfi/tree/08797f7418fb6ca51455b86f955985b76edec9cd/solutions) and [devkits](https://github.com/vimotest/mps-alfi/tree/08797f7418fb6ca51455b86f955985b76edec9cd/devkits) define the checked-in project surface. Target BaseLanguages and TextGenGen are external plugin dependencies, configured in [build.gradle](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/build.gradle).

## How the branches run

`AlfiMain` forks into `AlfiToJavaBaselanguage`, `AlfiToCppBaselanguage` and `AlfiToCsBaselanguage`, then runs the core `alfi` transformation for textual ALF on its continuing branch. A model's generation plan therefore determines which target transformations participate. Importing a language or declaring an ALFI node alone does not select every target. [Main plan](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.genplan/models/alfi.genplan.alfi.main%40genplan.mps)

For inspection inside MPS, keep transient models and inspect the last result of each generation branch. Outside MPS, the wiki gives the concepts and contracts, while the linked source models identify exact nodes. Persisted `.mps` files encode concepts, role IDs and references; they are not ALF source text. [Original workflow documentation](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/README.md#usage)

## Two integration styles

The [Hamster sample](Sample-Hamster-Simulator) defines a domain command language and lowers commands into ALFI calls against an ALFI runtime. The [Software Component sample](Sample-Software-Components) defines architecture and ports, embeds ALFI behavior and lowers component wiring to classes and references. Both reuse the same target backends. [Samples inventory](Samples-and-Examples)

This decoupling reduces repeated target transformation logic. It does not guarantee that every ALF construct has the same behavior on every target. Consult [ALF coverage](ALF-Standard-and-Implementation-Coverage), [known limitations](Known-Limitations) and the target pages before relying on a construct.
