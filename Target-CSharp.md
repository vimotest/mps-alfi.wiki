# C# target

Select `alfi.cs.devkit` on an ALFI model to generate C#. The devkit extends `alfi.core.devkit`, exports the C# backend and CsBaseLanguage, and selects the `AlfiToCsBaselanguage` plan. The plan applies ALFI simplification, then transforms the result into CsBaseLanguage. C# is an implemented target with checked-in output, although the older Cars example guide illustrates only Java and C++. [C# devkit](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/devkits/alfi.cs.devkit/alfi.cs.devkit.devkit) · [Generation plan](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.genplan/models/alfi.genplan.alfi.toCsBaseLanguage%40genplan.mps) · [Cars example guide](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/documentation/compitest/README.md) · [Generated Car.cs](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Cars/Car.cs)

## Calling an activity

The C# entry point for an ALFI activity is a public static method named `Execute`. For the main activity `HelloWorld`, the generator adds a forwarding `Main`, so a C# caller can invoke the same behavior that runs when the executable starts. The generated file imports `Alf.Library` for the console wrapper. [ALF activity](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/HelloWorld.alf) · [C# output](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivityHelloWorld.cs) · [Activity template](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCsBaseLanguage/generator/templates/alfi.toCsBaseLanguage.generator.templates%40generator.mps#L1494-L1797)

```csharp
using Alf.Library;

public class ActivityHelloWorld
{
    public static void Execute()
    {
        BasicInputOutput.WriteLine("Hello World");
    }

    public static void Main(string[] args)
    {
        ActivityHelloWorld.Execute();
    }
}
```

A parameterized activity can be called from another class. For example, `EnumTrafficLightColorToString.Execute(EnumTrafficLightColor.GREEN)` accepts the generated enum and returns the string `"GREEN"`. Its file contains just the callable method. Both activity classes in these examples live in the global namespace. [Generated conversion activity](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/EnumTrafficLightColorToString.cs)

## Classes, namespaces and data types

An ALFI package can supply the C# namespace. In the Cars example, C# callers construct a `Cars.Car` and can pass it as either `Cars.Vehicle` or `Cars.IHasColor`. The abstract base class declares `public abstract void startEngine()`. The subclass supplies a public override, calls `base.defaultStartEngine()` and overrides the protected `getSpeed()`. The interface exposes `getColor()`. The concrete class also has a private `color` field and a public setter method. These are ordinary C# calls with the operation names from the model. [Base class](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Cars/Vehicle.cs) · [Interface](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Cars/IHasColor.cs) · [Derived class](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Cars/Car.cs)

Nested definitions retain their enclosing type. For example, `Cars.Car.Wheel` is a class, `Cars.Car.ModelKind` is an enum, and `Cars.Car.Model` is a struct with a constructor accepting its name and kind. The modeled `wheels` property is a public list field initialized on each car. Adding a wheel through `addWheel` calls the list's `Add` method. [Generated Car.cs](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Cars/Car.cs)

## Types, multiplicity and sequence access

| ALFI type or declaration | C# representation in the backend |
| --- | --- |
| `Boolean` | `bool` |
| `Integer`, `Natural`, `UnlimitedNatural`, `BitString` | `int` for all four. Their modeled ranges cannot be inferred from the C# signature. |
| `Real` | `double` |
| `String` | `string` |
| Sequence of `T` | `System.Collections.Generic.List<T>` in generated fields, locals and parameters |
| Optional scalar | A nullable value type such as `int?` or `bool?`, or a reference that can hold `null` |

The distinction is visible in the sequence example. `optionalSpecialRow : SeqRow[0..1]` becomes a `Sequences.SeqRow` field with no initializer or nullable reference annotation. An optional integer lookup produces `int? firstInt`, and the generated activity uses `firstInt ?? -1` where the model supplies a fallback. The generated `names` and `rows` fields both start as empty lists. Assigning a new list through `setNames` stores the same list reference. [Primitive type helper](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCsBaseLanguage/generator/templates/alfi.toCsBaseLanguage.generator.cshelper.mps#L1180-L1399) · [SequenceHolder ALF](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Sequences/SequenceHolder.alf) · [SequenceHolder C#](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Sequences/SequenceHolder.cs) · [Generated sequence activity](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivitySequencesTest.cs)

ALFI uses one-based positions. For `this.rows->at(rowIndex)`, the C# code calls `this.rows.At(rowIndex - 1)`. The first element of an integer list is read as `integers.StructAt(0)`. The wrapper methods can return null when the index reaches or exceeds the list count. Their implementations check only the upper bound, so a negative C# index can still reach the underlying list indexer. Direct indexed access also appears in the generated activity as `sequenceHolder.names[0]`. [SequenceHolder method](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Sequences/SequenceHolder.cs) · [Generated lookups](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivitySequencesTest.cs) · [Collection wrappers](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/wrappers.cswrappers.mps)

The same activity demonstrates list literals, iteration, size, insertion and removal. It creates a `Dictionary<string, string>` through `IDictionary<string, string>` and a `HashSet<int>` through `ISet<int>`. Its source explicitly marks map and set operations such as add, get and includes as unfinished. The C# loop template also records a restriction to a single loop variable. [Collection examples](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivitySequencesTest.cs) · [For-loop template](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCsBaseLanguage/generator/templates/alfi.toCsBaseLanguage.generator.templates%40generator.mps#L3802-L3845)

## Runtime and tests

The standard library supplies C# wrappers for console I/O, lowercase boolean text and collection operations such as `IsEmpty`, `At` and `StructAt`. The generator's MPS make facet `CsharpFormatterFacet` runs `CsFormatter` on C# output. The formatter uses four-space indentation by default and preserves continuation lines inside verbatim strings. [Wrapper model](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/wrappers.cswrappers.mps) · [Formatter facet](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCsBaseLanguage/models/alfi.toCsBaseLanguage.plugin.mps#L185-L190) · [Formatter implementation](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.GeneratorUtils/java_src/alfi/GeneratorUtils/CsFormatter.java)

Modeled test suites and cases use MSTest. The templates produce `[TestClass]` and `[TestMethod]` and map before/after hooks to `[TestInitialize]` and `[TestCleanup]`. Primitive mappings connect modeled equality and boolean assertions to `Assert.AreEqual`, `Assert.IsTrue` and `Assert.IsFalse`, including the message-bearing variants. [Test templates](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCsBaseLanguage/generator/templates/alfi.toCsBaseLanguage.generator.templates%40generator.mps#L11779-L12349) · [Assertion mappings](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/mappings.mps#L728-L754)

The repository's **compitest** compares console programs across targets. After MPS generation, the workflow runs `generateCsprojFiles` to create a .NET 9 solution in `solutions/alfi.compitest/dotnet-build`. Each top-level `Activity*.cs` gets its own executable project and entry point. The project imports shared model sources from `alfi.compitest.sources.props` and references `AlfLibrary.csproj` for the generated wrappers. The workflow builds `Compitest.sln` with `dotnet build` and copies DLLs and runtime configuration files. The comparison plan selects named activities, and its `AlfiCs` executor launches each with `dotnet Activity<TestCase>.dll`. [Project generator](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/gradle/compitest/generateCsProjFiles.gradle) · [Shared source list](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/alfi.compitest.sources.props) · [Build workflow](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/.github/workflows/workflow-build.yaml) · [Artifact copy task](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/gradle/compitest.gradle) · [Comparison plan](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/scripts/alfCompareTest/compitest_testplan.json) · [Executor](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/scripts/alfCompareTest/CompareTestMain.groovy)

Related pages cover [Devkits and generation plans](Devkits-and-Generation-Plans), [Standard library and primitive mapping](Standard-Library-and-Primitive-Mapping), [Testing and validation](Testing-and-Validation), [Java](Target-Java) and [C++](Target-Cpp).
