# Generating C++ from ALFI

The C++ devkit translates ALFI activities and classifiers into CppBaseLanguage models. Its generation plan runs the ALFI simplifier first, then the C++ generator. The compiler-test solution shows what this produces for a C++17 consumer: headers to include, implementations to compile, entry points for executable activities, and a CMake fragment that connects them. The examples below come from the checked-in output at the linked revision. [C++ devkit][devkit] · [Generation plan][plan] · [Compiler-test target list][targets]

## What goes in each file

An activity becomes a free function. For example, the generated `ActivityHelloWorld.h` declares `void HelloWorld();`. Its implementation includes that header and the library header used by its body. A main-program activity also receives a separate `_main.cpp` file. In this example, `main()` calls `HelloWorld()` and returns zero. This lets another translation unit call the same activity without linking a second entry point. [Activity implementation][hello] · [Generated entry point][hello-main] · [Main-program rule][main-rule]

A class header holds its declaration, base classes, members and access sections. The generator checks for operation bodies when deciding whether a class needs a source file. In the Cars example, `IHasColor.h` declares a defaulted virtual destructor and a pure virtual `getColor()`. `Car.h` derives publicly from `Vehicle` and `IHasColor`, marks redefinitions with `override`, and keeps its `color` field private. `Car.cpp` defines `Car::getColor()` and the other operation bodies inside `namespace Cars`. [Source-file rule][source-rule] · [Interface header][interface] · [Car header][car-h] · [Car implementation][car-cpp]

Nested classifiers live inside their enclosing declaration. In `Car.h`, `Wheel` is a class, `ModelKind` is a scoped enum and `Model` is a struct. Their spelling depends on where they are used. The following two lines come from the generated activity outside the `Cars` namespace. The first constructs a data value. The second stores that value on a car accessed through a shared pointer. [Generated Cars activity][cars-test]

```cpp
Cars::Car::Model model = { std::string("My Model"), Cars::Car::ModelKind::Limousine };
car->model = model;
```

For activities, the `CppHeaderOnlyFile` stereotype selects a header-only template. Its filename normally ends in `.hpp`. The generator's `GenerateOnlyCppH` context option changes that suffix to `.h`. The generation-annotation model also defines `CustomCppNamespace`, `CustomCppFolderPath` and `CustomCppFileNameWithoutExtension`. [Activity file rules][file-rules] · [Filename helper][filenames] · [C++ generation annotations][annotations]

## How to read generated types

| ALFI value or declaration | C++ representation |
| --- | --- |
| Boolean, Integer, Real, String | `bool`, `int`, `double`, `std::string`, respectively |
| Natural, UnlimitedNatural, BitString | `int` for all three |
| Reference to a class instance such as `SeqRow` | `std::shared_ptr<SeqRow>`, constructed with `std::make_shared` |
| Sequence of strings | `std::vector<std::string>` |
| Optional row | `std::optional<std::shared_ptr<SeqRow>>` |
| Optional sequence of rows | `std::optional<std::vector<std::shared_ptr<SeqRow>>>` |

The last row distinguishes an absent sequence from a present, empty vector. The typed-element template consults the shared multiplicity translator and can wrap the entire vector when `forceOptional` is set. Named collection mappings also matter: `List` and `ArrayList` use `std::vector`, `LinkedList` uses `std::list`, and `Set` and `OrderedSet` both use `std::set`. Code that observes the iteration order of an `OrderedSet` therefore sees the C++ set's ordering. [Primitive resolver][primitives] · [Typed-element template][typed] · [SequenceHolder header][holder] · [Named collection mappings][mappings]

## Optional navigation and sequence operations

For a chained access such as reading the first value of the first row, the simplifier can lift intermediate expressions into ALFI helper variables. The C++ output obtains an optional row, tests `has_value()`, and reads its `values` through `value()->values` on the present branch. The absent branch supplies an empty string vector. The next lookup returns an optional string. In this example, `value_or(std::string("null"))` supplies the text passed to `WriteLine`. The fallback belongs to the calling expression. [Simplification rules][simplify] · [Generated access chain][chain]

Indexing crosses a language boundary. For example, the Alf fixture calls `removeAt(1)` on the names sequence, and the generated C++ passes `0` to `CollectionFunctions::removeAt`. The C++ wrapper checks the index against the vector size before erasing. Its `at` operation returns `std::nullopt` for an out-of-range lookup. Other operations lower directly to standard-library calls such as `push_back` and `size`. [Alf sequence activity][alf-sequence] · [C++ sequence activity][chain] · [C++ wrapper model][wrappers]

## Generation, formatting and compilation

The backend's local TextGen declaration emits the contents of a `CMakeFile`. A separate Make facet processes generated `.h`, `.hpp` and `.cpp` text units with `CppFormatter`, which defaults to two-space indentation. The compiler-test CMake project includes both its own `source_gen` directory and the standard-library solution's generated `wrappers/cppWrappers` directory. That second include root supplies headers such as `alf/library/BasicInputOutput.hpp`. The repository tracks the compiler-test C++ examples and the wrapper **model**. Generate the wrapper headers before compiling from a fresh checkout. [CMake TextGen][textgen] · [Formatter facet][facet] · [Formatter][formatter] · [Compiler-test CMake project][cmake]

From the repository root, the following commands reproduce the configure and compile steps in CI after the MPS build has generated the runtime headers. To build just the example, append `--target alfi.compitest.ActivityHelloWorld` to the second command. [CI build sequence][ci] · [Generated targets][targets]

```sh
cmake -S solutions/alfi.compitest -B solutions/alfi.compitest/build
cmake --build solutions/alfi.compitest/build
```

The fixture demonstrates specific translations. The project records partial support for operations that return sequences, and a limitation in Java/C++ virtual-package translation. The C++ literal template explicitly reports an error for an unbounded value literal, even though the primitive resolver gives variables of type `UnlimitedNatural` an `int` representation. [Known problems][limits] · [Unbounded literal rule][unbounded]

**Related pages.** [Architecture and generation pipeline](Architecture-and-Generation-Pipeline) · [Devkits and generation plans](Devkits-and-Generation-Plans) · [Standard library and primitive mapping](Standard-Library-and-Primitive-Mapping) · [Testing and validation](Testing-and-Validation) · [Java target](Target-Java) · [C# target](Target-CSharp)

[devkit]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/devkits/alfi.cpp.devkit/alfi.cpp.devkit.devkit
[plan]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.genplan/models/alfi.genplan.alfi.toCppBaseLanguage@genplan.mps#L34-L50
[targets]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/alfi.compitest.cmake
[hello]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivityHelloWorld.cpp
[hello-main]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivityHelloWorld_main.cpp
[main-rule]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCppBaseLanguage/generator/templates/alfi.toCppBaseLanguage.generator.templates@generator.mps#L1536-L1567
[source-rule]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCppBaseLanguage/generator/templates/alfi.toCppBaseLanguage.generator.cpphelper.mps#L3005-L3053
[interface]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Cars/IHasColor.h
[car-h]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Cars/Car.h
[car-cpp]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Cars/Car.cpp
[cars-test]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivityCarsTest.cpp#L23-L33
[file-rules]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCppBaseLanguage/generator/templates/alfi.toCppBaseLanguage.generator.templates@generator.mps#L1381-L1529
[filenames]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCppBaseLanguage/generator/templates/alfi.toCppBaseLanguage.generator.cpphelper.mps#L933-L1091
[annotations]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/generationAnnotations.mps#L21-L35
[primitives]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCppBaseLanguage/generator/templates/alfi.toCppBaseLanguage.generator.cpphelper.mps#L524-L744
[typed]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCppBaseLanguage/generator/templates/alfi.toCppBaseLanguage.generator.templates@generator.mps#L1836-L2033
[holder]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Sequences/SequenceHolder.h
[mappings]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/mappings.mps#L307-L334
[simplify]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.simplifyAlfiLanguage/generator/templates/alfi.simplifyAlfiLanguage.generator.templates@generator.mps#L257-L355
[chain]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivitySequencesTest.cpp#L15-L44
[alf-sequence]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/SequencesTest.alf#L7-L26
[wrappers]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/wrappers.cppWrappers.mps#L290-L608
[textgen]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCppBaseLanguage/models/alfi.toCppBaseLanguage.textGen.mps#L44-L60
[facet]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCppBaseLanguage/models/alfi.toCppBaseLanguage.plugin.mps#L187-L324
[formatter]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.GeneratorUtils/java_src/alfi/GeneratorUtils/CppFormatter.java#L11-L49
[cmake]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/CMakeLists.txt
[ci]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/.github/workflows/workflow-build.yaml#L31-L66
[limits]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/documentation/knownProblems.md#L5-L13
[unbounded]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCppBaseLanguage/generator/templates/alfi.toCppBaseLanguage.generator.templates@generator.mps#L3532-L3538
