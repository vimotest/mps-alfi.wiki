# MPS ALFI reference

**Write a DSL-to-ALFI transformation once, then generate Java, C++ and C# through shared backends.** ALFI is a projectional implementation of a subset of OMG's Action Language for foundational UML in JetBrains MPS. Textual ALF is also generated for inspection and use with the Alf Reference Implementation. [Architecture and generation pipeline](Architecture-and-Generation-Pipeline)

This wiki gathers the implemented language, generators, runtime mappings, development workflow and both sample DSLs into a reference that can be read without MPS or an MCP connection. Examples distinguish authored models, reconstructed editor notation and checked-in generated output. ALFI remains a research prototype; a concept's presence does not establish full ALF conformance or equivalent behavior across targets.

## Start here

- [Architecture and generation pipeline](Architecture-and-Generation-Pipeline) — the idea, module boundaries and transformation stages.
- [Getting started and building](Getting-Started-and-Building) — MPS 2026.2, dependencies and build commands.
- [Devkits and generation plans](Devkits-and-Generation-Plans) — select outputs and integrate a new DSL.
- [ALF standard and implementation coverage](ALF-Standard-and-Implementation-Coverage) — the supplied 2013 and 2017 specifications, supported syntax and semantic limits.

## Language reference

- [Core language reference](Core-Language-Reference) — all **151 core declarations**: 99 concrete concepts, 20 abstract concepts, 15 interfaces, 10 enumerations and 7 constrained datatypes. Includes inheritance, properties, roles, cardinalities and linked model instances.
- [Expressions and sequences](Expressions-and-Sequences) — operators, calls, construction, nulls and multiplicities.
- [Statements and control flow](Statements-and-Control-Flow) — declarations, conditions, loops and returns.
- [Units, classifiers and features](Units-Classifiers-and-Features) — packages, imports, classes, datatypes, operations and annotations.
- [Editor, typesystem and constraints](Editor-Typesystem-and-Constraints) — authoring, scope resolution, inference, checks and all 22 core intentions.
- [Auxiliary language reference](Auxiliary-Language-Reference) — all 67 declarations outside the core, including the complete sample DSL metamodels; **218 declarations in total**.
- [Standard library and primitive mapping](Standard-Library-and-Primitive-Mapping) — available primitives, wrappers, collections, testing and extension points.

## Generation and execution

| Output | Implementation and behavior |
|---|---|
| Java | [Java target](Target-Java): MPS Java BaseLanguage, runtime wrappers and generated activities/classes |
| C++ | [C++ target](Target-Cpp): CppBaseLanguage, optional handling, headers/sources and CMake |
| C# | [C# target](Target-CSharp): CsBaseLanguage, nullable values, generated entry points and .NET |
| ALF text and formatting | [Text generation and formatting](Text-Generation-and-Formatting): ALF TextGen, TextGenGen and target formatters |

See [Testing and validation](Testing-and-Validation) for model tests, compiler comparisons and sample test frameworks, and [Known limitations](Known-Limitations) before depending on a construct.

## Examples

- [Core examples and sandboxes](Core-Examples-and-Sandboxes) — Hello, Cars, expressions, collections and all core model fixtures.
- [Samples and examples inventory](Samples-and-Examples) — all 25 models and eight sandbox roots in the companion project, generation and execution commands.
- [Hamster Simulator](Sample-Hamster-Simulator) — a domain command language, territory editor, ALFI runtime and domain tests.
- [Software Components](Sample-Software-Components) — structural components, ports and wiring with embedded ALFI behavior; MyPackage and Webstore examples.

## Evidence and scope

The reference describes the MPS 2026.2 source snapshots [mps-alfi `08797f7`](https://github.com/vimotest/mps-alfi/tree/08797f7418fb6ca51455b86f955985b76edec9cd) and [mps-alfi-samples `ff39e94`](https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452). Source links are pinned so that an explanation stays tied to the implementation inspected. The [coverage and validation record](Reference-Coverage-and-Validation) states what was inspected and what was executed.

The normative language reference is [OMG ALF 1.1](https://www.omg.org/spec/ALF/1.1), formal/2017-07-04. The earlier supplied formal/2013-09-01 is ALF 1.0.1. This wiki summarizes the relationship to the implementation; it does not reproduce either specification. The [ViMoTest wiki](https://github.com/vimotest/mps-vimotest/wiki) provided the organizational reference for a standalone metamodel and examples guide.
