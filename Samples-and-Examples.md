# Sample DSLs, models and executable projects

The companion project shows two ways to build on ALFI. The Hamster Simulator translates a new command language and supplies a runtime written in ALFI. The Software Component language describes ports, components and wiring while letting authors insert ALFI expressions, activities and state directly into the DSL. Both generate textual ALF, Java, C++ and C#. The inventory below follows the source models and checked-in output at the inspected MPS 2026.2 revision. Runtime observations are expectations derived from those files. [Sample repository][Repo] · [MPS project modules][Modules]

## Models to open in MPS

| Sandbox model | Root | What to look for |
|---|---|---|
| `HamsterSimulatorLanguage.sandbox` | `HelloPaule` | A 2 × 2 territory and a single write command. |
| Same | `Demo` | An 8 × 8 territory, conditional logic, loops, a method and a routine. |
| Same | `HamsterTests` (`HamsterProgramTestSuite`), virtual package `tests` | One test case referencing Demo, with three domain assertion nodes. |
| `SoftwareComponentLanguage.sandbox` | `MyPackage` | A small example of state, operation implementation and two levels of delegation. |
| Same | `Order` | Webstore composite, four component implementations and four service interfaces. |
| Same | `Webstore_ComponentTest` (`ComponentTest` for Webstore) | A single invocation of `OnlineShopping::addProduct(1)`. |
| Same | ALFI unit defining `ProductStock` | Data class with `name: String`, `id: Integer`, `amount: Integer`. |
| Same | ALFI unit defining `OrderInfo` | Data class with `productId: Integer`, `amount: Integer`. |

Open the named examples in the Hamster or Software Component sandbox model. [Hamster sandbox][Ham] · [SWC sandbox][Swc]

## Hamster Simulator

The [Hamster Simulator walkthrough](Sample-Hamster-Simulator) shows HelloPaule and Demo, their DSL notation, ALFI lowering, expected behavior and domain tests. The tables below summarize the language and runtime.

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

The runtime model `HamsterSimulatorLanguage.runtime.runtime` contains seven ALFI unit roots. The `HamsterLibrary` package declares stubs for the runtime types. Its six implementations are below. [Runtime model][HRuntime] · [Generated library][HamLib]

| Definition | Runtime behavior |
|---|---|
| `Hamster` | Holds the current cell, direction, mouth count and messages. An absent constructor cell gets a fresh cell. Blocked movement logs why it failed. Empty pick/put attempts log a failure and leave the counts intact. |
| `Territory` | Allocates rows and connects vertical neighbors. `getCellAt(x, y)` converts zero-based coordinates to ALF sequence positions via `y + 1` and `x + 1`. |
| `Cell` | Four optional neighbor references, `isWall = false` and `grainCount = 0`. |
| `Row` | Creates cells and connects horizontal neighbors. |
| `HamsterProgramBase` | Holds `territory` and `hamster` and declares abstract `execute()`. |
| `Direction` | `EAST`, `SOUTH`, `WEST`, `NORTH`. Turning left from east yields north. |

## Software Components

The [Software Component walkthrough](Sample-Software-Components) explains MyPackage, Webstore's interfaces and connections, embedded ALFI behavior, and the smoke test. It also distinguishes the persisted expression grouping from the checked-in generated text.

### Language and runtime reference

| Area | Declared concepts or types | Meaning |
|---|---|---|
| Containment | `Package`, `IPackageContent`, `IComponentContent`, `EmptyLine`, `SoftwareComponentBase`, `SoftwareComponent`, `SoftwareComponentComposite` | The package groups named components, composites and interfaces. Components own contents and embedded behavior/state. Composites assemble referenced components. |
| Contracts | `InterfaceDeclaration`, `Operation`, `Parameter`, `ParameterType`, `ComponentInterfaceBase`, `ProvidedInterface`, `RequiredInterface` | Declare typed operations and ports. Parameter types are `int` (default), `string`, `float` and `boolean`. The optional many flag displays `[0..*]`. |
| Assembly | `ComponentReference`, `InterfaceConnection`, `IInterfaceOperationBehavior`, `InterfaceOperationDelegate` | Reference a component, connect compatible ports, then define or delegate operations. |
| Embedded ALFI | `EmbeddedAlfActivityUnit`, `EmbeddedAlfActivity`, `EmbeddedAlfClassUnit`, `EmbeddedAlfClass`, `ComponentStateExpression`, `InterfaceOperationInvocationExpression`, `ISoftwareComponentContext` | Specialize ALFI Unit, ActivityDefinition, ClassDefinition, ThisExpression and InvocationExpression to bring component names, state and ports into ALFI logic. |
| Verification | `ComponentTest` | Names a target component and owns an ordered list of interface-operation invocations. |

Model checks catch missing and duplicate operation implementations, repeated connections to the same required port, endpoint omissions, and embedded activity signature mismatches. Quick fixes synchronize a signature and restore the return parameter name `__return__`. Editor intentions toggle a separator or flip the visual orientation of a connection. The runtime solution contains one ALFI unit defining the empty `swcFramework` package. The components and data classes live in the sandbox. [Structure][SwcStructure] · [Checks and intentions][SwcAspects] · [Runtime model][SRuntime]

## Generation and project inventory

The project registers ten modules. Each DSL has a language, devkit, sandbox and runtime solution. Both share the generation-plan solution and the build solution. Across these modules are 25 tracked MPS model files. [Module list][Modules] · [Repository tree][Repo]

| Location | Models and responsibilities |
|---|---|
| `languages/HamsterSimulatorLanguage` | Six aspect models named `structure`, `editor`, `behavior`, `constraints`, `intentions`, `typesystem`. The seventh model is `generator/templates/HamsterSimulatorLanguage.generator.templates@generator.mps`. |
| `languages/SoftwareComponentLanguage` | The same six language aspects and `generator/templates/SoftwareComponentLanguage.generator.templates@generator.mps`. |
| The two `languages/*.sandbox/models` directories | One sample model each, eight roots in total. Both sandbox modules carry checked-in target output under `source_gen`. |
| `solutions/HamsterSimulatorLanguage.runtime/models` and `languages/SoftwareComponentLanguage.runtime/models` | One runtime model each. |
| `solutions/AlfiSamples.genplan/models` | Six plan models named `hamsterMain@genplan`, `swcMain@genplan`, `toAlf@genplan`, `toJava@genplan`, `toCpp@genplan` and `toCs@genplan`. |
| `solutions/mps-alfi-samples.build/models` | The MPS build project. |
| `devkits`, `scripts`, `gradle/alfi` | Devkit descriptors, per-example build/test project files and wrappers, generation packaging and execution tasks. |

Both devkits extend `alfi.all.devkit`, export their own DSL, runtime and the shared generation-plan solution, and select the corresponding main plan. The main plan forks textual ALF, C++ and C# and includes Java on the main branch. All four branches transform the DSL first. Textual ALF then applies `alfi`. C++ and C# use `alfi.simplifyAlfiLanguage` and their target backend. Java uses `alfi.toJavaBaseLanguage` followed by the MPS BaseLanguage/unit-test stage. [Devkit descriptors][Devkits] · [All six plans][Plan]

- The Hamster mapping configuration maps each program to an ALFI class and main activity. Switches cover commands, logical expressions, directions and test assertions. Cell initialization and routine definitions have dedicated templates. The test-suite rule maps the test root to an ALFI suite. [Hamster generator][HamGen]
- The SWC mapping configuration maps packages, component bases, interfaces and component tests. Templates build interface operations and parameters, convert embedded activities, create required-interface fields, instantiate child components and assign the dependency connections. Imports are repaired in a postprocessing script. [SWC generator][SwcGen]
- Both sample generators have setup and runtime-copy scripts and handling for primitive annotations. Setup configures Java generation of optional references without `java.util.Optional`. The checked-in sample output includes testing definitions and model-specific runtime artifacts. [Hamster generator][HamGen] · [SWC generator][SwcGen] · [Generated Hamster files][HamOut] · [Generated SWC files][SwcOut]

## Build and run

Run these commands from the **samples repository**. Use `./gradlew` on Unix or `.\gradlew.bat` on Windows. The checked-in wrapper is Gradle 8.10.2. The build selects MPS 2026.2, ALFI 2026.2.1, and CppBaseLanguage and CsBaseLanguage 2026.2.0. Gradle project properties `alfiPluginUrl`, `cppBaseLanguagePluginUrl` and `csBaseLanguagePluginUrl` override the sample build’s three plugin archive URLs. [Build definition][Build] · [Wrapper version][Wrapper]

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
[HamGen]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/generator/templates/HamsterSimulatorLanguage.generator.templates@generator.mps
[SwcGen]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/generator/templates/SoftwareComponentLanguage.generator.templates@generator.mps
[HamOut]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox
[SwcOut]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/source_gen/SoftwareComponentLanguage/sandbox
[HRuntime]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/solutions/HamsterSimulatorLanguage.runtime/models/HamsterSimulatorLanguage.runtime.runtime.mps
[SRuntime]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.runtime/models/SoftwareComponentLanguage.runtime.mps
[HamLib]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox/HamsterLibrary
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
[Wrapper]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/gradle/wrapper/gradle-wrapper.properties
[Readme]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/README.md


### Case-sensitive samples checkouts

The pinned samples snapshot registers `solutions/AlfiSamples.Genplan/AlfiSamples.genplan.msd`, but the actual directory is `solutions/AlfiSamples.genplan` (lowercase `g`). The build model and generated Ant script also contain the uppercase variant. Windows can resolve these spellings to the same directory; case-sensitive checkouts can fail to resolve the generation-plan module or its generated paths. Align those paths before relying on a Linux build of this exact snapshot. This wiki update documents the issue without changing the source repositories. [Module registration](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/.mps/modules.xml#L12) · [Actual descriptor](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/solutions/AlfiSamples.genplan/AlfiSamples.genplan.msd) · [Generated Ant paths](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/build.xml#L639-L649)
