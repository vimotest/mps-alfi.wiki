# Standard library and primitive mapping

An ALFI call such as `sequenceHolder.names->size()` resolves to an activity in the `alfi.StandardModelLibrary` solution. The Java, C++ and C# generators use that declaration to select a native method, property or wrapper. In the checked-in sequence example, the same expression becomes `sequenceHolder.names.size()` in Java, `sequenceHolder->names.size()` in C++ and `sequenceHolder.names.Count` in C#. [ALF example][seq] · [Java output][jout] · [C++ output][pout] · [C# output][sout]

## What the library declares

Open the `alfStandardModelLibrary` model in MPS. Its root package `Alf` owns `Library`. The five packages below each have a separate defining unit. The solution also contains a top-level `Testing` package, stereotype definitions, target mapping definitions and three wrapper models. The implementation checklist marks the collection chapters incomplete and describes primitive behaviors as limited to `ToString`. The model also declares string and sequence functions. Whether a call generates depends on the selected backend. [Library units][lib] · [Implementation checklist][status] · [Solution models][models]

| Package under `Alf::Library` | Available declarations |
| --- | --- |
| `PrimitiveTypes` | `Boolean`, `Integer`, `String`, `UnlimitedNatural`, `Real`, `Natural`, `BitString`. The model makes `Natural` a specialization of both `Integer` and `UnlimitedNatural`. |
| `PrimitiveBehaviors` | `BooleanFunctions`, `IntegerFunctions`, `RealFunctions`, `UnlimitedNaturalFunctions` and `BitStringFunctions` each declare `ToString`. `StringFunctions` declares `Concat(x, y)`, `Size(x)` and `Substring(x, lower, upper)`. `SequenceFunctions` declares the 25 capitalized operations described below. |
| `BasicInputOutput` | `ReadLine() : String` and `WriteLine(value : String)`. Both use a target wrapper. Neither takes an `errorStatus` argument. |
| `CollectionClasses` | Nine single-parameter classifiers and the two-parameter `Map<Key, Value>`. See the class table below. |
| `CollectionFunctions` | 25 lower-case activity names for queries and updates. Read the parameter directions and multiplicities when translating a call. For example, `at` takes an integer and returns `T[0..1]`, while `add` declares its sequence parameter `inout`. |

### Primitive types and behaviors

| ALFI type | Java mapping target | C++ type | C# type |
| --- | --- | --- | --- |
| `Boolean` | `Boolean` | `bool` | `bool` |
| `Integer`, `Natural`, `UnlimitedNatural`, `BitString` | `Integer` | `int` | `int` |
| `Real` | `Double` | `double` | `double` |
| `String` | `String` | `std::string` | `string` |

Java’s mapping definition points at the named JDK declarations. The C++ and C# helpers select built-in types directly. For the five `ToString` declarations, Java uses `Boolean.toString`, `Integer.toString` or `Double.toString`. C++ uses a Boolean wrapper and `std::to_string` for the numeric cases. C# uses its Boolean wrapper and `Convert.ToString`. The three mapping definitions contain no rules for the named `StringFunctions` activities. [Java mapping][jm] · [C++ mapping][pm] · [C# mapping][sm] · [C++ type helper][pt] · [C# type helper][st]

### Collection classes

Each entry names the referenced target classifier. A dash in either table means the shipped definition has no active mapping rule for that source declaration. A target interface such as Java’s `Set` identifies the mapped type only. Construction and available methods also depend on the target generator and concrete container. [Class declarations][classes] · [Java rules][jm] · [C++ rules][pm] · [C# rules][sm]

| ALFI class | Java (`java.util`) | C++ (`std`) | C# (`System.Collections.Generic`) |
| --- | --- | --- | --- |
| `Collection<T>`, `Bag<T>` | — | — | — |
| `Set<T>` | `Set` | `set` | `ISet` |
| `OrderedSet<T>` | — | `set` | — |
| `List<T>`, `ArrayList<T>` | `ArrayList` | `vector` | `List` |
| `LinkedList<T>` | `LinkedList` | `list` | `LinkedList` |
| `Queue<T>` | — | `queue` | — |
| `Dequeue<T>` | `Deque` | — | `LinkedList` |
| `Map<Key, Value>` | `Map` | `map` | `IDictionary` |

### Collection operations

The rules below reference the lower-case declarations in `CollectionFunctions`. The separate `PrimitiveBehaviors::SequenceFunctions` package uses the same names with the first letter capitalized, such as `Size`, `IndexOf` and `RemoveAt`. Its sequence signatures use `any`, and the corresponding collection activities carry template parameter `T`. None of the three mapping definitions points to the capitalized declarations. These declarations also differ from the Alf 1.1 sequence library: the standard uses operations such as `Including` and `Union` with input sequences and returned results, while ALFI declares mutating `Add` and `AddAll` with `inout` sequences. The count of modeled functions is not a count of conforming standard operations. A matching name alone cannot select a rule. [Alf 1.1 §11.4.8](https://www.omg.org/spec/ALF/1.1/PDF#page=178) · [Collection signatures][coll] · [Sequence signatures][sequence] · [Lookup by source declaration][resolver]

| ALFI operation | Java | C++ | C# |
| --- | --- | --- | --- |
| `size` | `size` | `size` | `Count` property |
| `includes` | `contains` | — | `Contains` |
| `isEmpty` | `isEmpty` | `empty` | `IsEmpty` wrapper |
| `includesAll` | `containsAll` | — | — |
| `equals` | `equals` | — | `Equals` |
| `at` | `List.get` | `at` wrapper | `At` wrapper |
| `indexOf` | `indexOf` | — | `IndexOf` |
| `first`, `last` | `LinkedList.getFirst`, `LinkedList.getLast` | — | — |
| `add` | `add` | `push_back` | `Add` |
| `addAll` | `addAll` | — | `AddRange` |
| `addAt` | indexed `add` | — | `Insert` |
| `addAllAt` | indexed `addAll` | — | — |
| `remove` | `remove(Object)` | `remove` wrapper | `Remove` |
| `removeAll` | `removeAll` | — | — |
| `removeAt` | `remove(int)` | `removeAt` wrapper | `RemoveAt` |
| `replaceAt` | `set` | — | — |
| `clear` | `clear` | `clear` | `Clear` |
| `excludes`, `count`, `notEmpty`, `excludesAll`, `removeOne`, `replace`, `replaceOne` | — | — | — |

The matrix contains 18 active Java rules, 7 C++ rules and 12 C# rules. Commented-out rules in the model are excluded. A rule provides a target reference. The call generator can still adapt arguments or choose a more specific implementation. For example, the ALF fixture calls `names->removeAt(1)` and its C# output calls `names.RemoveAt(0)`. The call removes the first element in both representations. The project records limitations for sequence-valued return operations. [Java rules][jm] · [C++ rules][pm] · [C# rules][sm] · [ALF call][seq] · [Generated C# call][sout] · [Known limitations][limits]

**Position semantics need separate checks.** The shared call adapter subtracts one from the first argument of `at`, `addAt` and `removeAt`. It does not adapt Java `addAllAt` or `replaceAt`, whose mappings forward their positions directly to zero-based `List.addAll` and `List.set`. Java and C# `indexOf` likewise expose native zero-based results and `-1` for absence. These behaviors follow from the inspected templates and mappings; they were not runtime-tested for this reference. A populated mapping cell therefore means a translation rule exists, rather than a guarantee of Alf-equivalent indexing. [Argument adapter](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.GeneratorUtils/models/alfi.commonGeneratorHelper.mps#L1854-L1940) · [Java indexed mappings](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/mappings.mps#L201-L261) · [C# index lookup](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/mappings.mps#L647-L648)

## Extending a primitive

1. **Declare the ALFI contract.** Add an activity or data type to the appropriate library unit. Mark it `primitive` and specify the parameter directions, types, multiplicities and return type. The mapping editor offers primitive namespace members from the model and its imports, plus children of a package named `CollectionClasses`. For built-in collection classes the generator recognizes the actual library package by node reference. [Core language reference](Core-Language-Reference) · [Mapping constraints][constraints] · [Shared resolver][resolver]
2. **Choose the target implementation.** Use an existing named declaration when its signature and semantics fit. Otherwise model a wrapper in the target language and import its model into the mappings model. Java’s wrapper implements console input and output. C++ supplies Boolean conversion, console I/O and vector access/removal helpers. C# supplies Boolean conversion, console I/O and collection helpers including `At` and `StructAt`. [Java wrappers][jw] · [C++ wrappers][pw] · [C# wrappers][sw]
3. **Add a rule to each relevant target definition in `mappings`.** Target helpers already reference `PMD for java`, `PMD for cpp` and `PMD for cs`. Each `PrimitiveMappingDefinition` selects a target language and owns named groups. Each `MappingRule` has a required `from` namespace member and a required `to` named declaration. Completion filters target declarations by language and excludes sources already mapped in the same definition. The editor intention **Add all siblings** creates missing sibling rules in the current group with their source references filled in. Select the destination for each rule. [Language structure][struct] · [Editor scopes and completed rules][behavior] · [Sibling intention][intention] · [Java helper][jt] · [C++ helper][pt] · [C# helper][st]
4. **Exercise the normal call path.** The mapping language’s own generator contains an empty `main` mapping configuration. The backend performs the transformation and the common helper looks up the rule by ALFI node identity. Add a backend rule if the call needs special treatment, such as turning a sequence index into a zero-based index or handling an optional result. Use a compiler-test activity to check both the generated call and its behavior on the intended receiver. [Mapping generator][gen] · [Shared resolver][resolver] · [Sequence fixture][seq]

## Testing and C++ generation annotations

The top-level `Testing` package defines `AssertEqual(expected, actual)`, `AssertTrue(expected)` and `AssertFalse(expected)`. Each also has a `WithMessage` variant with a final `String` parameter. Equality accepts `any` values, and the truth assertions take a `Boolean`. The `TestingStereotypes` root defines `TestSuite`, `TestCase`, `BeforeTest` and `AfterTest`. The testing sandbox shows these annotations on a suite and its operations. [Testing declarations][test] · [Testing sandbox][sandbox]

Java handles the six assertion activities in generator templates. C++ maps the three basic assertions to GoogleTest’s `EXPECT_EQ`, `EXPECT_TRUE` and `EXPECT_FALSE`, and handles the message variants in templates. C# maps all six to MSTest’s `AreEqual`, `IsTrue` and `IsFalse` overloads. [Java assertion templates][jtests] · [C++ mapping][pm] · [C++ message templates][ptests] · [C# mapping][sm]

The six assertion activities carry the custom stereotype `@onlyToAlf`. Their ALFI implementations remain available for textual Alf execution. Each native backend keeps references usable during transformation, then removes marked generated definitions in its `dropOnlyToAlfNodes` postprocessor; call sites use the target test framework. Java assertion conversion has a known boxed-integer limitation described in the [Java target validation notes](Target-Java#validation). [Marked assertions](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/testing.mps#L300-L310) · [Java postprocessor](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toJavaBaseLanguage/generator/templates/alfi.toJavaBaseLanguage.generator.templates%40generator.mps#L10264-L10399) · [C++ postprocessor](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCppBaseLanguage/generator/templates/alfi.toCppBaseLanguage.generator.templates%40generator.mps#L11602) · [C# postprocessor](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCsBaseLanguage/generator/templates/alfi.toCsBaseLanguage.generator.templates%40generator.mps#L12381)

The separate `generationAnnotations` model contains the `CppAnnotations` root. Its four stereotype definitions are `CustomCppNamespace`, `CustomCppFolderPath`, `CustomCppFileNameWithoutExtension` and `CppHeaderOnlyFile`. They customize the namespace, output folder, filename stem and header-only generation respectively. [Annotation definitions][anno] · [C++ generation](Target-Cpp)

[seq]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/SequencesTest.alf#L8-L26
[jout]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivitySequencesTest.java#L22-L36
[pout]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivitySequencesTest.cpp#L14-L31
[sout]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivitySequencesTest.cs#L12-L29
[lib]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/alfStandardModelLibrary.mps
[status]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/documentation/implemented.md#standard-model-library-11
[models]: https://github.com/vimotest/mps-alfi/tree/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models
[jm]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/mappings.mps#L52-L270
[pm]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/mappings.mps#L272-L519
[sm]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/mappings.mps#L520-L756
[pt]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCppBaseLanguage/generator/templates/alfi.toCppBaseLanguage.generator.cpphelper.mps
[st]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCsBaseLanguage/generator/templates/alfi.toCsBaseLanguage.generator.cshelper.mps
[classes]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/alfStandardModelLibrary.mps#L1940-L2111
[coll]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/alfStandardModelLibrary.mps#L615-L1940
[sequence]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/alfStandardModelLibrary.mps#L2292
[resolver]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.GeneratorUtils/models/alfi.commonGeneratorHelper.mps#L2200-L2435
[limits]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/documentation/knownProblems.md
[constraints]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.PrimitiveMapping/models/alfi.PrimitiveMapping.constraints.mps
[jw]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/wrappers.javaWrappers.mps
[pw]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/wrappers.cppWrappers.mps
[sw]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/wrappers.cswrappers.mps
[struct]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.PrimitiveMapping/models/alfi.PrimitiveMapping.structure.mps
[behavior]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.PrimitiveMapping/models/alfi.PrimitiveMapping.behavior.mps
[intention]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.PrimitiveMapping/models/alfi.PrimitiveMapping.intentions.mps
[jt]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toJavaBaseLanguage/generator/templates/alfi.toJavaBaseLanguage.generator.helper.mps
[gen]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.PrimitiveMapping/generator/templates/alfi.PrimitiveMapping.generator.templates@generator.mps
[test]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/testing.mps
[sandbox]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.testingSandbox.mps
[jtests]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toJavaBaseLanguage/generator/templates/alfi.toJavaBaseLanguage.generator.templates@generator.mps#L9550-L10485
[ptests]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCppBaseLanguage/generator/templates/alfi.toCppBaseLanguage.generator.templates@generator.mps#L15865-L16218
[anno]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/generationAnnotations.mps
