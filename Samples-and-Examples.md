# Sample DSLs, models and executable projects

The companion project shows two ways to build on ALFI. The Hamster Simulator translates a new command language and supplies a runtime written in ALFI. The Software Component language describes ports, components and wiring while letting authors insert ALFI expressions, activities and state directly into the DSL. Both generate textual ALF, Java, C++ and C#. The inventory below follows the source models and checked-in output at `ff39e9468e911549c8fe143f8294597e74644452`. Runtime observations are expectations derived from those files. [Sample repository][Repo] · [MPS project modules][Modules]

## Models to open in MPS

| Sandbox model | Root | MPS node ID | What to look for |
|---|---|---|---|
| `HamsterSimulatorLanguage.sandbox` | `HelloPaule` | `5ZmQMJIfz$H` | A 2 × 2 territory and a single write command. |
| Same | `Demo` | `5ZmQMJIhPtP` | An 8 × 8 territory, conditional logic, loops, a method and a routine. |
| Same | `HamsterTests` (`HamsterProgramTestSuite`), virtual package `tests` | `5X3Rsv9jHoe` | One test case referencing Demo, with three domain assertion nodes. |
| `SoftwareComponentLanguage.sandbox` | `MyPackage` | `2Cg1yFhsolx` | A small example of state, operation implementation and two levels of delegation. |
| Same | `Order` | `5U0hG6j8oBa` | Webstore composite, four component implementations and four service interfaces. |
| Same | `Webstore_ComponentTest` (`ComponentTest` for Webstore) | `1dnKNhSB$li` | A single invocation of `OnlineShopping::addProduct(1)`. |
| Same | ALFI unit defining `ProductStock` | `6CIUUG_qQGt` | Data class with `name: String`, `id: Integer`, `amount: Integer`. |
| Same | ALFI unit defining `OrderInfo` | `5aQe$98O6of` | Data class with `productId: Integer`, `amount: Integer`. |

The three Hamster roots begin at lines 117, 153 and 507. The five SWC roots begin at lines 218, 445, 2121, 2133 and 2163. Search the IDs in their respective model files to locate them independently of line numbers. [Hamster sandbox][Ham] · [SWC sandbox][Swc]

## Hamster Simulator

### HelloPaule

The editor projection below is reconstructed from the model and the published screenshot. The bracketed grid description stands in for the editor’s tile graphics. The upper-left tile contains both the hamster and the stored wall flag. The program performs no movement there. [Editor screenshot][HamImage] · [Editor declarations][HamEdit] · [HelloPaule output][Hello]

```text
territory
  grains w: 2 h: 2
    [2 × 2 grid, Paule at the upper left]
  paule at (0, 0)
    with grains in mouth: 0
    and looking: east

hamster program HelloPaule begin
  write 'Hello Paule'
end
```

The generated `HelloPauleMain` activity creates a `HelloPauleHamsterProgram` and calls `execute()`. Its constructor builds the territory, sets the wall, resolves the initial cell and initializes the hamster. Execution prints `Hello Paule` and appends the same text to `writtenMessages`. Compare the adjacent `.alf`, `.java`, `.cpp`/`.h` and `.cs` artifacts by basename. [Program][Hello] · [Runtime write operation][HLibAlf] · [Generated source directory][HamOut]

### Demo

Demo starts at (1, 1) facing east with zero grains. The full outer border of the eight-by-eight territory is a wall. One grain is at (5, 1). The following body and routine projections reconstruct the DSL from the model and editors, with whitespace normalized. `isMethod` makes calls to `turnRight` appear as `paule.turnRight`. The unqualified `writeIfMouthIsEmpty` is a routine. [Demo model][Ham] · [Source notation][HamEdit] · [Generated behavior][Demo]

```text
hamster program Demo begin
  while not isGrainAvailable do
    paule.move
  end

  writeIfMouthIsEmpty
  paule.pickGrain
  write 'paule got a grain'
  writeIfMouthIsEmpty
  paule.putGrain
  write 'paule put the grain back'
  writeIfMouthIsEmpty

  repeat 3 times
    paule.turnRight
    paule.move
  end
end

method turnRight begin
  # to turn right, simply call 3x turn left
  repeat 3 times
    paule.turnLeft
    if isDirection north do
      write 'Looking to north!'
    end
  end
end

routine writeIfMouthIsEmpty begin
  if isMouthEmpty do
    write 'mouth is empty!'
  end
end
```

After walking four cells east, Paule picks up and replaces the grain. Three right turns interleaved with moves take Paule south, west and north, ending at (4, 1) facing north. The seven messages explicitly written by the program are shown below. The runtime also prints movement, turning and grain-transfer diagnostics. Only calls to `write` contribute to the asserted sequence. [Generated Demo][Demo] · [Hamster library][HLibAlf] · [Suite assertions][HamTest]

```text
mouth is empty!
paule got a grain
paule put the grain back
mouth is empty!
Looking to north!
Looking to north!
Looking to north!
```

The suite models zero grains in the mouth, zero grains at **(1, 5)** and the seven messages in order. The grain that Paule handles is at **(5, 1)**. The generated ALF, C++ and C# suites check the two zero expectations. In the checked-in Java suite both grain assertions compare the observed value with itself. Its message count and content assertions retain their explicit expectations. [Test model][Ham] · [ALF suite][HamTest] · [Java suite][HamTestJava] · [C++ suite][HamTestCpp] · [C# suite][HamTestCs]

### Language and runtime reference

| Area | Declared concepts or types | Meaning |
|---|---|---|
| Program and organization | `HamsterProgram`, `ITopLevelCommandListDefinition`, `AbstractCommand`, `CommandList`, `EmptyLine`, `CommentLine` | A program owns a territory, command body and routine definitions. Command lists order executable and editorial entries. |
| Actions | `AbstractHamsterCommand`, `MoveCommand`, `TurnLeftCommand`, `PickGrainCommand`, `PutGrainCommand`, `WriteCommand` | Move forward, rotate left, transfer one grain, or emit text. |
| Flow | `IfStatement`, `While`, `Repeat`, `RoutineDefinition`, `RoutineCall` | Branch, loop while a predicate holds, repeat a fixed count or call a named body. |
| Predicates and direction | `AbstractLogicalExpression`, `Not`, `IsDirectionExpression`, `IsFrontClearExpression`, `IsMouthEmptyExpression`, `IsGrainAvailableExpression`, `IHasDirection`, `Direction` | Inspect the facing direction, the cell ahead, mouth contents or the current tile. Negation wraps another predicate. |
| Territory | `TerritorySetup`, `HamsterState`, `TerritoryState`, `GrainRowState`, `CellState` | Dimensions, rows, wall and grain data, initial position, mouth contents and direction. |
| Tests | `HamsterProgramTestSuite`, `HamsterProgramTestCase`, `HamsterTestCaseAssertion`, `GrainsOnFieldAssertion`, `GrainsInMouthAssertion`, `WrittenMessagesAssertion` | Execute a selected program and assert domain observations. |

The editor supplies a grid and conditional projections. Model checks report mismatched row and column counts and supply repair actions. The territory intention `SurroundTerritoryWithWalls` edits the boundary cells. Runnable/test-related behavior is in the behavior model, including the program’s `getUnitName` and the test suite’s test-method mapping. [Structure][HamStructure] · [Behavior, constraints, intentions and typesystem][HamAspects]

The runtime model `HamsterSimulatorLanguage.runtime.runtime` contains seven ALFI unit roots. The package root `2HeY20H4keE` declares stubs in `HamsterLibrary`. Its six implementations are below. [Runtime model][HRuntime] · [Generated library][HamLib]

| Unit root ID | Definition | Runtime behavior |
|---|---|---|
| `2CGYajy$AJt` | `Hamster` | Holds the current cell, direction, mouth count and messages. An absent constructor cell gets a fresh cell. Blocked movement logs why it failed. Empty pick/put attempts log a failure and leave the counts intact. |
| `2CGYajy_ibq` | `Territory` | Allocates rows and connects vertical neighbors. `getCellAt(x, y)` converts zero-based coordinates to ALF sequence positions via `y + 1` and `x + 1`. |
| `31Th1WS1uwa` (class), `31Th1WS1uwb` (unit) | `Cell` | Four optional neighbor references, `isWall = false` and `grainCount = 0`. |
| `31Th1WS1uwv` | `Row` | Creates cells and connects horizontal neighbors. |
| `74z8RZkfIzM` | `HamsterProgramBase` | Holds `territory` and `hamster` and declares abstract `execute()`. |
| `3_puicMDzaC` | `Direction` | `EAST`, `SOUTH`, `WEST`, `NORTH`. Turning left from east yields north. |

## Software Components

### MyPackage

`MyInterface` declares `GenerateInt(offset: int)` and `MyFactor()`, both returning an integer. `NumberComponent.SupportInt` implements them using private `bar = 3`, public `foo = 1` and a factor of 42. `RandomProvider.ProvideRandomNumber` delegates both operations to its required `GetNumber` interface. `MyComposite` constructs both components, connects `RandomProvider.GetNumber` to `NumberComponent.SupportInt`, and exposes `RandomNumber`. Its `GenerateInt` routes through RandomProvider while `MyFactor` routes directly to NumberComponent. Despite the names, the example computes a deterministic result. [Package model][Swc] · [Generated package][MyPackage]

The first call with offset zero returns 45. For later calls, distinguish the persisted expression tree from checked-in target text. In the model the multiplication has `foo` as its left operand and the addition `bar + MyFactor()` as its right operand. The tracked ALF, Java, C++ and C# sources print `foo * bar + MyFactor()` without parentheses. With zero offset on a second call those groupings yield 2025 and 177, respectively. The model contains no component test of this package. [Source model, first package][Swc] · [Java assignment][Num] · [Other target files][MyPackage]

### Order and Webstore

| Component and MPS ID | Provides | Requires | Behavior |
|---|---|---|---|
| `Webstore` · `5U0hG6ja9tJ` | `ProductSearch: SearchInterface`, `OnlineShopping: ShoppingInterface` | — | Constructs Searching, ShoppingCart, Inventory and Ordering and connects them. Delegates online shopping to ShoppingCart and product search directly to Inventory. |
| `ShoppingCart` · `5U0hG6j8oBb` | `Shopping: ShoppingInterface` | `OrderManagement: OrderManagementInterface` | Keeps an ordered sequence of product IDs. Orders one unit for each ID, delegates completion, clears the cart and logs progress. |
| `Searching` · `5U0hG6ja9tt` | `Search: SearchInterface` | `SearchInventory: InventoryInterface` | Queries inventory IDs and names. Returns the matching ID or −1. |
| `Inventory` · `5U0hG6ja_WU` | `ManageInventory: InventoryInterface`, `SearchProducts: SearchInterface` | — | Stores `ProductStock` entries. Changes the quantity of a matching entry. Lookup defaults are 0 for missing amount or search ID and the empty string for a missing name. |
| `Ordering` · `5U0hG6j9sbi` | `ManageOrders: OrderManagementInterface` | `ManageInventory: InventoryInterface` | Stores `OrderInfo` entries, subtracts quantities on checkout, logs and clears the order list. The example passes `order.amount` to the product-name lookup when logging. |

The concrete connections are ShoppingCart.OrderManagement → Ordering.ManageOrders, Searching.SearchInventory → Inventory.ManageInventory and Ordering.ManageInventory → Inventory.ManageInventory. Webstore routes its public search to `Inventory.SearchProducts`, whose missing-result value is 0. [Model][Swc] · [Webstore constructor and delegates][Webstore] · [Order implementations][Order] · [Ordering lookup][Ordering]

| Interface | Operations |
|---|---|
| `ShoppingInterface` | `addProduct(productId: int)`, `removeProduct(productId: int)`, `orderProducts()` |
| `SearchInterface` | `searchProduct(productName: string) → int` |
| `OrderManagementInterface` | `addOrder(productId: int, amount: int)`, `removeOrder(productId: int)`, `orderProducts()` |
| `InventoryInterface` | `addProductItems(productId: int, amount: int)`, `removeProductItems(productId: int, amount: int)`, `getProductIds() → int[0..*]`, `getProductName(productId: int) → string`, `getProductItemsAmount(productId: int) → int` |

The following ShoppingCart excerpt reconstructs the editor projection with icons and spacing simplified. The first two lines introduce ports. The activity body uses ALFI statements and a DSL-specific invocation that selects an operation on a port. The generated class replaces `state` with `this` and carries a dependency field for `OrderManagement`. [Screenshot][SwcImage] · [Editor declarations][SwcEdit] · [Generated ShoppingCart][Shop]

```text
component ShoppingCart
  provided interface Shopping -> ShoppingInterface
  required interface OrderManagement -> OrderManagementInterface

  behavior for Shopping::orderProducts()
  {
    for (Integer productId : state.products) {
      call interface operation OrderManagement::addOrder(productId, 1);
    }
    call interface operation OrderManagement::orderProducts();
    state.products->clear();
    WriteLine("Ordered products");
  }
```

The Webstore component test constructs the composite and calls `addProduct(1)`, which prints `Added product 1`. Generation adds a constant-true assertion after the call, so the case checks whether construction and invocation complete. It does not inspect the cart or run checkout or search. The ALF script then prints `FINISHED`. [Input case][Swc] · [Generated case][SwcTest] · [ALF entry activity][SAlf]

### Language and runtime reference

| Area | Declared concepts or types | Meaning |
|---|---|---|
| Containment | `Package`, `IPackageContent`, `IComponentContent`, `EmptyLine`, `SoftwareComponentBase`, `SoftwareComponent`, `SoftwareComponentComposite` | The package groups named components, composites and interfaces. Components own contents and embedded behavior/state. Composites assemble referenced components. |
| Contracts | `InterfaceDeclaration`, `Operation`, `Parameter`, `ParameterType`, `ComponentInterfaceBase`, `ProvidedInterface`, `RequiredInterface` | Declare typed operations and ports. Parameter types are `int` (default), `string`, `float` and `boolean`. The optional many flag displays `[0..*]`. |
| Assembly | `ComponentReference`, `InterfaceConnection`, `IInterfaceOperationBehavior`, `InterfaceOperationDelegate` | Reference a component, connect compatible ports, then define or delegate operations. |
| Embedded ALFI | `EmbeddedAlfActivityUnit`, `EmbeddedAlfActivity`, `EmbeddedAlfClassUnit`, `EmbeddedAlfClass`, `ComponentStateExpression`, `InterfaceOperationInvocationExpression`, `ISoftwareComponentContext` | Specialize ALFI Unit, ActivityDefinition, ClassDefinition, ThisExpression and InvocationExpression to bring component names, state and ports into ALFI logic. |
| Verification | `ComponentTest` | Names a target component and owns an ordered list of interface-operation invocations. |

Model checks catch missing and duplicate operation implementations, repeated connections to the same required port, endpoint omissions, and embedded activity signature mismatches. Quick fixes synchronize a signature and restore the return parameter name `__return__`. Editor intentions toggle a separator or flip the visual orientation of a connection. The runtime solution contains one ALFI unit `1YdqyHmHYPi` defining the empty `swcFramework` package. The components and data classes live in the sandbox. [Structure][SwcStructure] · [Checks and intentions][SwcAspects] · [Runtime model][SRuntime]

## Generation and project inventory

The project registers ten modules. Each DSL has a language, devkit, sandbox and runtime solution. Both share the generation-plan solution and the build solution. Across these modules are 25 tracked MPS model files. [Module list][Modules] · [Repository tree][Repo]

| Location | Models and responsibilities |
|---|---|
| `languages/HamsterSimulatorLanguage` | Six aspect models named `structure`, `editor`, `behavior`, `constraints`, `intentions`, `typesystem`. The seventh model is `generator/templates/HamsterSimulatorLanguage.generator.templates@generator.mps`. |
| `languages/SoftwareComponentLanguage` | The same six language aspects and `generator/templates/SoftwareComponentLanguage.generator.templates@generator.mps`. |
| The two `languages/*.sandbox/models` directories | One sample model each, eight roots in total. Both sandbox modules carry checked-in target output under `source_gen`. |
| `solutions/HamsterSimulatorLanguage.runtime/models` and `languages/SoftwareComponentLanguage.runtime/models` | One runtime model each. |
| `solutions/AlfiSamples.genplan/models` | Six plan models named `hamsterMain@genplan`, `swcMain@genplan`, `toAlf@genplan`, `toJava@genplan`, `toCpp@genplan` and `toCs@genplan`. |
| `solutions/mps-alfi-samples.build/models` | The MPS build project, root `5ZmQMJIlsk6`. |
| `devkits`, `scripts`, `gradle/alfi` | Devkit descriptors, per-example build/test project files and wrappers, generation packaging and execution tasks. |

Both devkits extend `alfi.all.devkit`, export their own DSL, runtime and the shared generation-plan solution, and select the corresponding main plan. The main plan forks textual ALF, C++ and C# and includes Java on the main branch. All four branches transform the DSL first. Textual ALF then applies `alfi`. C++ and C# use `alfi.simplifyAlfiLanguage` and their target backend. Java uses `alfi.toJavaBaseLanguage` followed by the MPS BaseLanguage/unit-test stage. [Devkit descriptors][Devkits] · [All six plans][Plan]

- The Hamster mapping configuration `5ZmQMJIfj66` maps each program to an ALFI class and main activity. Switches cover commands, logical expressions, directions and test assertions. Cell initialization and routine definitions have dedicated templates. The test-suite rule maps the test root to an ALFI suite. [Hamster generator][HamGen]
- The SWC mapping configuration `2Cg1yFhs3wL` maps packages, component bases, interfaces and component tests. Templates build interface operations and parameters, convert embedded activities, create required-interface fields, instantiate child components and assign the dependency connections. Imports are repaired in a postprocessing script. [SWC generator][SwcGen]
- Both sample generators have setup and runtime-copy scripts and handling for primitive annotations. Setup configures Java generation of optional references without `java.util.Optional`. The checked-in sample output includes testing definitions and model-specific runtime artifacts. [Hamster generator][HamGen] · [SWC generator][SwcGen] · [Generated Hamster files][HamOut] · [Generated SWC files][SwcOut]

## Build and run

Run these commands from the **samples repository**. Use `./gradlew` on Unix or `.\gradlew.bat` on Windows. The checked-in wrapper is Gradle 8.10.2. The build selects MPS 2026.2 and ALFI, CppBaseLanguage and CsBaseLanguage 2026.2.0. Gradle project properties `alfiPluginUrl`, `cppBaseLanguagePluginUrl` and `csBaseLanguagePluginUrl` override the sample build’s three plugin archive URLs. [Build definition][Build] · [Wrapper version][Wrapper]

```sh
./gradlew prepareMps
./gradlew mpsBuild
./gradlew mpsTest
./gradlew packageGeneratedCode
```

`openProjectInMps` opens the project with the prepared bundle. Packaging recreates `build/code-gen` with `hamster`, `swc` and `standardModelLibrary` directories. It extracts the two sandbox source JARs and the ALFI Standard Model Library source JAR, adds the matching scripts/project files, moves Java tests under `src/test/java` and prepares ALF testing units. You can also extract the matching generated-code artifact into `build/code-gen`, preserving all three top-level directories. [Packaging task][Pack] · [MPS build model][MpsBuild] · [Published build workflow][Workflow]

| Target | Hamster Gradle tasks, in order | Software Component Gradle tasks, in order | Expected entry or framework |
|---|---|---|---|
| ALF | `executeAlfHamsterTests` | `executeAlfSwcTests` | Alf Reference Implementation 1.1.0k. The Gradle task installs it, runs the test activity and requires output to contain `FINISHED` and to omit `FAILED`. |
| Java | `buildJavaHamsterProject`, `executeJavaHamsterTests` | `buildJavaSoftwareComponentProject`, `executeJavaSoftwareComponentTests` | Gradle `assemble` and `check`, JUnit Platform. |
| C++ | `buildCppHamsterProject`, `executeCppHamsterTests` | `buildCppSoftwareComponentProject`, `executeCppSoftwareComponentTests` | Build runs configure first and supplies the Standard Model Library path. CMake, C++17, GoogleTest and CTest. |
| C# | `buildCsHamsterProject`, `executeCsHamsterTests` | `buildCsSoftwareComponentProject`, `executeCsSoftwareComponentTests` | .NET 9 and MSTest. The Hamster solution also includes Hello and Demo executable projects. |

Each task is defined in `gradle/alfi/run-alfi-samples-{alf,java,cpp,cs}.gradle`. CI configures Java 21, .NET 9.0.x and CMake 3.17.x. Both CMake projects fetch GoogleTest v1.17.0. The handwritten ALF activities call `HamsterTestSuite.Demo()` and `Webstore_ComponentTest.testCase()`. A direct ALF invocation from the interpreter installation directory uses `-m <code-gen>/hamster/alf HamsterTestSuiteActivity` for Hamster and `-m <code-gen>/swc/alf Webstore_ComponentTestActivity` for SWC. The former corrects the example directory in the samples README. [Task scripts][Gradle] · [Target project files][Scripts] · [ALF runner][AlfTasks] · [Hamster entry][HAlf] · [SWC entry][SAlf] · [CI configuration][Workflow]

The README describes `alfi-samples-code.zip` and two Editor2PDF bundles, `alfi-samples-hamster-pdfs.zip` and `alfi-samples-swc-pdfs.zip`. Availability varies by release. The common workflow uploads the generated-code directory as a CI artifact and the plugin ZIP separately. The tag release workflow explicitly attaches `mps-alfi-samples.zip` to a draft prerelease. The checked-in source and screenshot links above remain available independently of release assets. [Artifact descriptions][Readme] · [CI artifacts][Workflow] · [Release workflow][Release]

[Repo]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452
[Modules]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/.mps/modules.xml
[Ham]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/models/HamsterSimulatorLanguage.sandbox.mps
[Swc]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/models/SoftwareComponentLanguage.sandbox.mps
[HamStructure]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps
[SwcStructure]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps
[HamAspects]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models
[SwcAspects]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models
[HamEdit]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.editor.mps
[SwcEdit]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.editor.mps
[HamImage]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/documentation/figures/hamster_dsl.png
[SwcImage]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/documentation/figures/swc_dsl.png
[HamGen]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/generator/templates/HamsterSimulatorLanguage.generator.templates@generator.mps
[SwcGen]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/generator/templates/SoftwareComponentLanguage.generator.templates@generator.mps
[HamOut]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox
[SwcOut]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/source_gen/SoftwareComponentLanguage/sandbox
[Hello]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox/HelloPauleHamsterProgram.alf
[Demo]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox/DemoHamsterProgram.alf
[HamTest]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox/HamsterTestSuite.alf
[HamTestJava]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox/HamsterTestSuite_Test.java#L13-L24
[HamTestCpp]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox/HamsterTestSuite.cpp
[HamTestCs]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox/HamsterTestSuite.cs
[HRuntime]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/solutions/HamsterSimulatorLanguage.runtime/models/HamsterSimulatorLanguage.runtime.runtime.mps
[SRuntime]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.runtime/models/SoftwareComponentLanguage.runtime.mps
[HamLib]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox/HamsterLibrary
[HLibAlf]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox/HamsterLibrary/Hamster.alf
[MyPackage]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/source_gen/SoftwareComponentLanguage/sandbox/MyPackage
[Num]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/source_gen/SoftwareComponentLanguage/sandbox/MyPackage/NumberComponent.java#L7-L20
[Order]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/source_gen/SoftwareComponentLanguage/sandbox/Order
[Shop]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/source_gen/SoftwareComponentLanguage/sandbox/Order/ShoppingCart.alf
[Webstore]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/source_gen/SoftwareComponentLanguage/sandbox/Order/Webstore.alf
[SwcTest]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/source_gen/SoftwareComponentLanguage/sandbox/Webstore_ComponentTest.alf
[Ordering]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/source_gen/SoftwareComponentLanguage/sandbox/Order/Ordering.alf
[Devkits]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/devkits
[Plan]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/solutions/AlfiSamples.genplan/models
[Build]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/build.gradle
[MpsBuild]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/solutions/mps-alfi-samples.build/models/mps-alfi-samples.build.mps
[Scripts]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/scripts
[Gradle]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/gradle/alfi
[Pack]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/gradle/alfi/package-generated-code.gradle
[Workflow]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/.github/workflows/workflow-build.yaml
[Release]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/.github/workflows/github-actions-release.yaml
[AlfTasks]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/gradle/alfi/run-alfi-samples-alf.gradle
[HAlf]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/scripts/hamster/alf/HamsterTestSuiteActivity.alf
[SAlf]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/scripts/swc/alf/Webstore_ComponentTestActivity.alf
[HCpp]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/scripts/hamster/cpp/CMakeLists.txt
[Wrapper]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/gradle/wrapper/gradle-wrapper.properties
[Readme]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/README.md


### Case-sensitive samples checkouts

The pinned samples snapshot registers `solutions/AlfiSamples.Genplan/AlfiSamples.genplan.msd`, but the actual directory is `solutions/AlfiSamples.genplan` (lowercase `g`). The build model and generated Ant script also contain the uppercase variant. Windows can resolve these spellings to the same directory; case-sensitive checkouts can fail to resolve the generation-plan module or its generated paths. Align those paths before relying on a Linux build of this exact snapshot. This wiki update documents the issue without changing the source repositories. [Module registration](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/.mps/modules.xml#L12) · [Actual descriptor](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/solutions/AlfiSamples.genplan/AlfiSamples.genplan.msd) · [Generated Ant paths](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/build.xml#L639-L649)
