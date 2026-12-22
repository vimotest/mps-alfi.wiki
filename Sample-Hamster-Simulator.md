# Sample DSL: Hamster Simulator

Paule is a hamster on a rectangular grid. A program gives Paule a starting tile, a direction and a sequence of instructions such as “move forward until there is a grain here.” The author draws the territory in MPS and writes commands using the same domain vocabulary. The Hamster generator translates these concepts to ALFI classes, operations and activities. ALFI then supplies the textual ALF, Java, C++ and C# targets. The two example programs and their test suite live in the companion project's `HamsterSimulatorLanguage.sandbox` model. [Sandbox model] · [Generator templates] · [Generation plan]

![MPS Hamster editor showing a territory grid alongside the program that controls Paule](https://raw.githubusercontent.com/vimotest/mps-alfi-samples/ff39e9468e911549c8fe143f8294597e74644452/documentation/figures/hamster_dsl.png)

## Start with HelloPaule

Open `HelloPaule` in the sandbox. Its territory is two cells wide and two high. Paule starts facing east at (0, 0), with an empty mouth. That starting tile also has its wall flag set. The sole command writes a greeting, so this program never attempts a move. Here is the reconstructed MPS editor notation, with brackets standing in for the graphical grid. [Sandbox model] · [Editor] · [HelloPaule ALF]

```text
territory
  grains w: 2 h: 2
    [2 × 2 grid, Paule on the upper-left tile]
  paule at (0, 0)
    with grains in mouth: 0
    and looking: east

hamster program HelloPaule begin
  write 'Hello Paule'
end
```

Generation creates `HelloPauleHamsterProgram`, a subclass of `HamsterProgramBase`, and the activity `HelloPauleMain`. The activity constructs the program and calls `execute()`. The constructor allocates the grid, sets the wall, resolves the starting cell and initializes Paule. The following lines come directly from the generated ALF. The write operation prints `Hello Paule` once and stores it as the first entry in Paule's message sequence. [HelloPaule entry point] · [HelloPaule ALF] · [Hamster operations]

```alf
  public execute (  ) {
    this.hamster.write ( "Hello Paule" );

  }
```

## From editor commands to ALFI

A `HamsterProgram` owns its `TerritorySetup`, command body and routine definitions. A `CommandList` keeps statements in execution order. `AbstractCommand` is the common command type, `AbstractHamsterCommand` groups hamster actions, and `AbstractLogicalExpression` is the common type for conditions. `ITopLevelCommandListDefinition` identifies definitions with a top-level body. `CommentLine` and `EmptyLine` provide comments and spacing. [Structure] · [Editor] · [Generator templates]

| Editor form | Generated behavior |
|---|---|
| `paule.move` | Calls `hamster.move()`. Paule advances one cell if the neighbor exists and is open. A wall or the edge leaves Paule in place and prints a diagnostic. |
| `paule.turnLeft` | Calls `hamster.turnLeft()` to rotate a quarter turn counterclockwise. |
| `paule.pickGrain`, `paule.putGrain` | Transfer one grain between the current tile and Paule's mouth. An empty source leaves both counts intact and prints a diagnostic. |
| `write 'text'` | Calls `hamster.write(text)`. Only explicit writes append to `writtenMessages`. |
| `isDirection north`, `isFrontClear` | Compare the current direction to the selected enum value, or call the runtime query that checks the forward neighbor and its wall flag. |
| `isMouthEmpty`, `isGrainAvailable`, `not` | Test whether the mouth contains zero grains or the current cell contains at least one. `not` negates a nested condition. |
| `if … do`, `while … do` | Generate an ALFI conditional with an optional else body, or a loop that evaluates its condition before each iteration. |
| `repeat N times` | Generate a range loop from 1 through the modeled count. |
| `method`, `routine` and their calls | A `RoutineDefinition` becomes a program operation. `RoutineCall` references the definition. Its `isMethod` flag determines whether the editor shows the `paule.` prefix. Both forms call an operation on the generated program. |

The initial layout is data. `TerritoryState` supplies the dimensions, `GrainRowState` orders the cells in a row, and each `CellState` stores a wall flag and grain count. `HamsterState` supplies the initial x, y and mouth count. It shares the `IHasDirection` property with the direction predicate. The editor checks row and column counts and offers repairs. The `SurroundTerritoryWithWalls` intention marks the outer tiles as walls. [Structure] · [Language aspects]

## Follow Demo through the grid

`Demo` starts at (1, 1), facing east in an 8 × 8 territory enclosed by walls. A single grain sits at (5, 1). The following reconstructed editor excerpt is the complete main body. The two named helpers are defined alongside it. [Sandbox model] · [Editor] · [Demo ALF]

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
```

Four moves east bring Paule to the grain. The routine `writeIfMouthIsEmpty` checks the mouth before pickup, after pickup and after replacement. Only the first and third calls write a message. The method `turnRight` performs three left turns, writing whenever an intermediate turn leaves Paule facing north. Three calls to that method, each followed by a move, take Paule to (5, 2), then (4, 2), then (4, 1). Paule finishes facing north with an empty mouth and one grain back at (5, 1). [Demo ALF] · [Hamster operations]

The expected `writtenMessages` trace follows. The console also reports moves, turns and grain transfers. [ALF suite] · [Hamster operations]

```text
mouth is empty!
paule got a grain
paule put the grain back
mouth is empty!
Looking to north!
Looking to north!
Looking to north!
```

## Runtime and test observations

The runtime is itself an ALFI model. The `HamsterLibrary` package declares the units. `Territory` creates rows and connects vertical neighbors. `Row` creates cells and connects horizontal neighbors. Each `Cell` starts with zero grains, a clear wall flag and up to four neighbors. `getCellAt(x, y)` converts zero-based grid coordinates into ALF sequence positions, selecting row `y + 1` and cell `x + 1`. The `Direction` enum has four values. `Hamster` holds the current cell, facing direction, mouth count and messages. `HamsterProgramBase` holds the territory and hamster and declares abstract `execute()`. [Runtime model] · [Runtime units]

Open the `HamsterTests` root (`HamsterProgramTestSuite`) under the sandbox's `tests` virtual package. Each `HamsterProgramTestCase` references a program. Generation constructs a fresh instance, executes it and evaluates its `HamsterTestCaseAssertion` nodes. `GrainsInMouthAssertion` checks the final mouth count. `GrainsOnFieldAssertion` checks a cell by coordinates. `WrittenMessagesAssertion` checks the sequence length and each message in order. [Sandbox model] · [ALF suite]

Two details matter when interpreting a passing Demo test. The modeled field expectation is **zero grains at (1, 5)**. To check that Paule returned the grain, the relevant expectation would be **one grain at (5, 1)**. The generated ALF, C++ and C# suites check the modeled zeros for the mouth and field. Previously, the checked-in Java suite compared each observed grain count with itself; this was fixed in `mps-alfi` [`3ff1c2e`](https://github.com/vimotest/mps-alfi/commit/3ff1c2e) (`2026.2.1`, [#18](https://github.com/vimotest/mps-alfi/issues/18)) and regenerated in `mps-alfi-samples` [`4486379`](https://github.com/vimotest/mps-alfi-samples/commit/4486379) (`2026.2.1`), so Java now also checks the modeled zeros (`Integer.valueOf(0)`). Its seven-message expectation still checks the count, text and order. [ALF suite] · [C++ suite] · [C# suite] · [Java suite]

## Run the four targets

From the companion repository root, prepare MPS, build the sample and stage the target projects in `build/code-gen`. The commands below use the Unix Gradle wrapper. On Windows use `.\gradlew.bat`. The CI environment uses JDK 21, CMake 3.17.x with a C++17 compiler, and .NET 9. On Unix make the wrapper executable for the nested Java build if needed. [CI workflow] · [Packaging] · [Target projects]

```sh
chmod +x gradlew
./gradlew prepareMps
./gradlew mpsBuild
./gradlew packageGeneratedCode
```

| Target | Command from the repository root | Runner |
|---|---|---|
| Textual ALF | `./gradlew executeAlfHamsterTests` | Installs the interpreter and runs `HamsterTestSuiteActivity`. |
| Java | `./gradlew buildJavaHamsterProject executeJavaHamsterTests` | Assembles the project and runs JUnit. |
| C++ | `./gradlew buildCppHamsterProject executeCppHamsterTests` | Configures and builds with CMake, then runs GoogleTest through CTest. |
| C# | `./gradlew buildCsHamsterProject executeCsHamsterTests` | Builds the solution and runs MSTest. |

To see Demo's console output on its own, run `dotnet run --project build/code-gen/hamster/cs/HamsterDemo.csproj` from the samples root after packaging. Substitute `HamsterHello.csproj` to run the greeting. [Gradle tasks] · [Target projects]

[Sandbox model]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/models/HamsterSimulatorLanguage.sandbox.mps
[Structure]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps
[Editor]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.editor.mps
[Language aspects]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models
[Generator templates]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/generator/templates/HamsterSimulatorLanguage.generator.templates@generator.mps
[Generation plan]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/solutions/AlfiSamples.genplan/models/hamsterMain@genplan.mps
[HelloPaule ALF]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox/HelloPauleHamsterProgram.alf
[HelloPaule entry point]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox/HelloPauleMain.alf
[Demo ALF]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox/DemoHamsterProgram.alf
[Runtime model]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/solutions/HamsterSimulatorLanguage.runtime/models/HamsterSimulatorLanguage.runtime.runtime.mps
[Runtime units]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox/HamsterLibrary
[Hamster operations]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox/HamsterLibrary/Hamster.alf
[ALF suite]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox/HamsterTestSuite.alf
[Java suite]: https://github.com/vimotest/mps-alfi-samples/blob/4486379/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox/HamsterTestSuite_Test.java#L9-L24
[C++ suite]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox/HamsterTestSuite.cpp
[C# suite]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage.sandbox/source_gen/HamsterSimulatorLanguage/sandbox/HamsterTestSuite.cs
[Target projects]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/scripts/hamster
[Gradle tasks]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/gradle/alfi
[Packaging]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/gradle/alfi/package-generated-code.gradle
[CI workflow]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/.github/workflows/workflow-build.yaml
