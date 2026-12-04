# Core examples and sandboxes

Open the `alfi.compitest` model in MPS for examples you can follow from an ALFI unit to textual ALF, Java, C++ and C#. Start with `Hello` for console I/O, `CarsTest` for object identity and inheritance, or `SequencesTest` for ordered collections and optional values. The `alfi.sandbox` solution contains smaller models for exploring the editor, namespaces and test annotations. [MPS project modules][modules] · [Comparison model][model] · [Generated sources][outputs]

## Hello and HelloWorld

`HelloWorld` writes one line, `Hello World`. `Hello` adds interactive input. Here is its generated ALF with the layout condensed. [HelloWorld.alf][world] · [Hello.alf][hello]

```alf
activity Hello() {
  WriteLine("Hello!");
  WriteLine("How are you?");
  let input: String = ReadLine();
  if (input == "good") {
    WriteLine("Ok nice");
  } else {
    WriteLine("Ok");
  }
}
```

The plan supplies one line, `good`. The expected stdout lines are `Hello!`, `How are you?` and `Ok nice`. Java calls `ActivityHello.Hello()` from `main`, C++ uses a separate main translation unit to call the free function `Hello()`, and C# calls `ActivityHello.Execute()` from `Main`. Each uses its target's BasicInputOutput wrapper. Other input selects `Ok`, a branch outside the plan. [Plan][plan] · [Java][hj] · [C++][hc] · [C++ main][hm] · [C#][hs]

## Cars and shared object identity

`Cars` contains the abstract `Vehicle`, the color contract `IHasColor` and `Car`, which specializes both. Textual ALF expresses the contract as an abstract class with an abstract operation. In Java and C# it becomes an interface, and in C++ a class with a pure virtual getter. `Car` also owns a nested class `Wheel`, enumeration `ModelKind` and data type `Model`. The repository includes editor PDF renderings of the ALF, Java and C++ projections. [Cars.alf][cars] · [Java interface][ij] · [C++ header][ic] · [C# interface][is] · [Editor renderings][pdf]

```alf
let car: Cars::Car = new Cars::Car();
car.startEngine();
let vehicle: Cars::Vehicle = car;
vehicle.drive();
WriteLine(IntegerFunctions::ToString(car.distance));
```

This excerpt omits intervening print statements. Both variables refer to the same car. Calling `drive()` through `vehicle` increases `car.distance` from zero to one. The full activity also changes the color, creates a model record, checks its enum value and adds a wheel. Reading the activity and class bodies gives the following expected lines, in order. The comparison runner obtains its expected text by actually executing ALF. [CarsTest.alf][ct] · [Cars.alf][cars] · [Comparison runner][runner]

```text
Car engine started
Initial speed: 10
Vehicle engine started
0
1
1
2
Black
Red
My Model
Limousine
Adding wheel: 10
```

## Sequences and one-based indexing

`Sequences` declares two separately defined classes. `SequenceHolder` holds names and rows, and its `markAt` operation changes a selected row. `SeqRow` stores string values and a Boolean mark. The activity starts by adding three names, removing one by value, then removing the first remaining name by index. Only `Test3` remains. [Package][seqpkg] · [SequenceHolder.alf][holder] · [SeqRow.alf][row] · [SequencesTest.alf][st]

```alf
sequenceHolder.names->add("Test1");
sequenceHolder.names->add("Test2");
sequenceHolder.names->add("Test3");
sequenceHolder.names->remove("Test2");
sequenceHolder.names->removeAt(1);
```

The full activity prints the size and iterates before removal, then iterates again. Its first five output lines are therefore `3`, `Test1`, `Test2`, `Test3` and `Test3`. Further down, `rows->at(1).values->at(1) ?? "null"` selects `val1`, and `markAt(1)` updates the same object already held in a local variable. Inspect the Java output for the explicit `1 - 1` index conversion. The activity also constructs a sequence literal, tests emptiness, reads via bracket indexing and exercises optional Boolean and object properties. [ALF activity][st] · [Generated Java activity][sj]

## Comparison model inventory

Each listed name identifies the definition inside one MPS `Unit` root. There are 20 units and 20 checked-in `.alf` files, including the two files in the `Sequences/` subdirectory. To inspect generated implementations, open the matching `Activity<Name>` files for executable activities or the classifier directory for packaged types. [MPS model][model] · [Source tree][outputs] · [Executable plan][plan]

| Units | Role in the model and comparison |
|---|---|
| `HelloWorld`, `Hello` | Scheduled activities for constant output and conditional input/output. |
| `LiteralExpressionsTest`, `UnaryExpressionsTest`, `BinaryExpressionsTest` | Scheduled activities for literal encodings and escapes, unary operations, arithmetic, shifts, comparisons and conditionals. |
| `BreakStatementTest`, `DoStatementTest`, `ForStatementTest`, `IfStatementTest`, `WhileStatementTest` | Scheduled activities for loop exit, post-test and pre-test loops, inclusive ranges and conditional branches. |
| `Cars`, `CarsTest` | Classifier package and its scheduled client activity. The nested classifiers are members of the Cars unit. |
| `Sequences`, `Sequences/SequenceHolder`, `Sequences/SeqRow`, `SequencesTest` | Package declarations, two class definitions and their scheduled client. |
| `EnumTrafficLightColor`, `EnumTrafficLightColorToString`, `EnumTest` | Enum, conversion activity with an input and string return, and scheduled client. The client prints `GREEN`, `GREEN!`, `RED!`. |
| `CollectionsTest` | Activity constructing a `List<String>`. Generated files exist for all four targets. The current plan omits it. |

## Other models to open

The registered `alfi.sandbox` solution has six models and 23 roots. Names in the table identify unit definitions except for the stereotype declaration root. Qualified names show the owning namespace where it distinguishes similarly named declarations. Sandbox membership supplies model-check coverage as described in [Testing and validation](Testing-and-Validation). [Sandbox solution][sandbox] · [Project manifest][modules]

| Model | All root definitions | What to inspect |
|---|---|---|
| [alfi.sandbox][s1] | `TestVariablesArithmeticAndReturn`, `TestVariableAndWriteLine`, `TestVariableAndWriteLine::Test2a`, `TestVariableAndWriteLine::Test2a::Test2NestedActivity`, `TestVariableAndWriteLine::Test2a::Test2aNestedPackage`, `NestedPackageActivity`, `NestedPackageActivity::Foo1`, `NestedPackageActivity::Foo1::Foo1Activity`, `DecoupledPackageActivity` | Arithmetic and return, nested package declarations with separate definitions, and a unit whose virtual package `MyPackage` is decoupled. |
| [alfi.sandbox2][s2] | `Test1`, `Test2`, `Test2::Test2a` | Parameters, local declarations, primitive conversion and activity declarations inside a package. |
| [alfi.sandbox3][s3] | `TestA`, `TestB`, `TestC` | Comment placement, nested statements, a BitString return type and a Real parameter. |
| [alfi.classSandbox][sc] | `MyClass`, `InvocationDemoPackage` | An abstract class with an attribute and operations, then an invocation example involving `Base`, `Animal` and `Dog`. |
| [alfi.annotationSandbox][sa] | `MyStereotypes`, `MyPackage` | Defines `Entity` and applies it with the tagged value `CustomName`. |
| [alfi.testingSandbox][sts] | `MyTestSuite`, `MySingleTestCase`, `UnboxingAssertSample`, `OptionalAssertSample` | Before/after hooks, class and activity test cases, assertion variants with messages, primitive boxing and optional Boolean equality. |

The separate `solutions/TestSandbox` directory contains one BaseLanguage class root, `TestSandbox.a_model.Test`. Its `foo` and `main` methods reference the Java BasicInputOutput wrapper and Java collection APIs. The solution has a descriptor on disk but no entry in the project manifest or core comparison plan. The Hamster Simulator and Software Component examples belong to the separate [samples project](Samples-and-Examples). [TestSandbox model][ts] · [Solution descriptor][td] · [Project manifest][modules] · [Core plan][plan]

[modules]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/.mps/modules.xml
[model]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps
[outputs]: https://github.com/vimotest/mps-alfi/tree/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/
[world]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/HelloWorld.alf
[hello]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Hello.alf
[plan]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/scripts/alfCompareTest/compitest_testplan.json
[hj]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivityHello.java
[hc]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivityHello.cpp
[hm]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivityHello_main.cpp
[hs]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivityHello.cs
[cars]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Cars.alf
[ij]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Cars/IHasColor.java
[ic]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Cars/IHasColor.h
[is]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Cars/IHasColor.cs
[pdf]: https://github.com/vimotest/mps-alfi/tree/08797f7418fb6ca51455b86f955985b76edec9cd/documentation/compitest
[ct]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/CarsTest.alf
[runner]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/scripts/alfCompareTest/CompareTestMain.groovy
[seqpkg]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Sequences.alf
[holder]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Sequences/SequenceHolder.alf
[row]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Sequences/SeqRow.alf
[st]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/SequencesTest.alf
[sj]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivitySequencesTest.java
[sandbox]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/alfi.sandbox.msd
[s1]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.sandbox.mps
[s2]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.sandbox2.mps
[s3]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.sandbox3.mps
[sc]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.classSandbox.mps
[sa]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.annotationSandbox.mps
[sts]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.testingSandbox.mps
[ts]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/TestSandbox/models/TestSandbox.a_model.mps
[td]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/TestSandbox/TestSandbox.msd
