# Testing and validation

Use `mpsTest` to check the language's validation helpers and run MPS model checks. Use `compitestRunTests` with built artifacts to compare generated Java, C++ and C# program output against the same activity executed by the Alf Reference Implementation. The companion samples project has a third test setup for its generated DSL applications. [Core task definitions][tasks] · [Comparison runner][runner] · [Samples workflow][sampleci]

## What mpsTest checks

The Ant `check` target reaches `test.alfi.test`, which loads `alfi.test.jar` into the MPS test launcher. Two test models define four test-case roots with 15 test methods or node tests. Gradle reads the launcher XML files, reports individual failures and errors, and moves the reports to `build/mps-tests/`. [Ant test target][ant] · [Report parser][report]

| Test-case root | Cases and scope |
|---|---|
| `TestAlfNameValidation` | Four utility methods cover accepted and rejected identifiers and unrestricted names. Each category has a `testIsValid…Correct` and `testIsValid…Wrong` method. [Utility tests][util] |
| `TestAlfCommentTextValidation` | Six methods, one positive and one negative group each for documentation comments, end-of-line comments and inline comments. Examples include delimiters, newlines and a leading `@`. [Utility tests][util] |
| `TestAlfStringLiteralValidation` | Two methods cover accepted and rejected literal contents, including escape sequences, raw newlines, quotes and backslashes. [Utility tests][util] |
| `SandboxModelCheckerTests` | `ensureCompiTestHasNoWarningsAndErrors` and `ensureSandboxHasNoWarningsAndErrors` resolve their respective modules and visit models whose namespace equals `alfi`. `ensureStandardModelLibraryHasNoWarningsAndErrors` directly selects `alfStandardModelLibrary`. [Model tests][checks] |

The checker resolves each model in the MPS repository, runs the configured type-system, non-type-system, constraint, scope, target-concept, structure, used-language and suppression checks, and requires collected report items to have severity `OK`. The assertions include the model name and available node information to help locate a failure. A clean model check covers the authored graph. Behavior after generation is tested separately by executing activities. [Checker setup and assertions][checks]

## What compiTest compares

The JSON plan schedules 13 activities on four executors. A complete run with successful executions produces 52 process results and 39 stdout comparisons. The runner obtains expected stdout from the current ALF execution. There are no manually maintained expected-output files in the plan. [Plan][plan] · [Plan reader][parser] · [Comparison runner][runner]

| Executor | How a case named `Hello` runs |
|---|---|
| `AlfiAlf` | The runner extracts `alfi.compitest-src.jar` into `build/compitest/src`. It calls `bash alf.sh -m <extracted>/alfi/compitest Hello`. The wrapper runs `dist/alf.jar`, checks for interpreter errors and emits the text used as the reference. [Extractor][unzip] · [ALF wrapper][alfsh] |
| `AlfiJava` | Runs `alfi.compitest.ActivityHello` with `alfi.StandardModelLibrary.jar` and `alfi.compitest.jar` on the classpath. Java selection checks `COMPITEST_JAVA`, then `JAVA_HOME_25_X64`, then `java`. [Command templates][runner] |
| `AlfiCpp` | Launches the compiled executable `tests/compitest-cpp-binaries/alfi.compitest.ActivityHello` under `build/artifacts/alfi-build`. [Command templates][runner] · [CMake project][cmake] |
| `AlfiCs` | Runs `dotnet` on `tests/compitest-cs-binaries/ActivityHello.dll` in the same artifact tree. The generated .NET solution targets `net9.0`. [Command templates][runner] · [C# project generation][csproj] |

For each case, the executor writes the plan input as UTF-8 lines and redirects the program's stdout and stderr separately. Only `Hello` receives input, a single line containing `good`. Process success means exit code zero. The runner compares the full stdout strings using equality, so an extra line, a different value or different whitespace can fail the test. A nonzero process exit sets suite failure code 2. A mismatch sets code 1 if no process failure has taken precedence. [Plan][plan] · [Process execution][executor] · [Comparison logic][runner]

### Scheduled cases

| Cases | Observable behavior |
|---|---|
| `HelloWorld`, `Hello` | Constant output and an input-dependent greeting. |
| `LiteralExpressionsTest` | Decimal, binary, hex and octal integers, Boolean and string output, empty strings, escaped and multiline text. |
| `UnaryExpressionsTest`, `BinaryExpressionsTest` | Logical, bitwise and numeric unary operators, then arithmetic, shifts, relations, equality, logical and conditional expressions. |
| `BreakStatementTest`, `DoStatementTest`, `WhileStatementTest` | Loop body order, exit thresholds, break behavior and the final loop variable. |
| `ForStatementTest`, `IfStatementTest` | Iteration over `5 .. 9` and conditional grouping with `else if`, `or if` and `else`. |
| `CarsTest` | Virtual calls, shared state through a base reference, color change, nested classifiers and wheel collection. |
| `SequencesTest` | One-based access, iteration and mutation, optional access and assignment, sequence creation and empty sequence detection. |
| `EnumTest` | Assignments, comparison of traffic-light literals and a call to a conversion activity. |

These cases check only paths reached with the scheduled inputs. For example, `Hello` has an alternative response for other input, and `EnumTrafficLightColorToString` has a yellow branch that `EnumTest` never calls. `SequencesTest` constructs a map and a set without exercising operations on them. `CollectionsTest` has generated code for constructing a list but no plan entry. A difference shared by the textual ALF and all compiled targets could also produce equal stdout. [Plan][plan] · [Hello][hello] · [Enum client][enum] · [Enum conversion][convert] · [Sequences][seq] · [Collections][coll]

### Running the core suites

The following commands follow the Linux CI build order. The build job uses Java 21, a display provided by Xvfb for MPS tests, CMake 3.17.x and .NET 9.0.x. The comparison job runs Gradle with Java 21 and selects Java 25 for the generated Java program. Set `COMPITEST_JAVA` to that Java executable when reproducing this split locally. The runner constructs a colon-separated classpath and starts the ALF wrapper with Bash. [Workflow][ci] · [Comparison runner][runner]

```bash
sh ./gradlew prepareMps
sh ./gradlew mpsBuild
# Use an existing display, or start Xvfb as in CI.
sh ./gradlew mpsTest

cmake -S solutions/alfi.compitest -B solutions/alfi.compitest/build
cmake --build solutions/alfi.compitest/build
sh ./gradlew generateCsprojFiles
dotnet build solutions/alfi.compitest/dotnet-build/Compitest.sln
sh ./gradlew installAlf
COMPITEST_JAVA="$PWD/build/mps-bundle/mps/jbr/bin/java" sh ./gradlew compitestRunTests
```

`compitestRunTests` depends on the tasks that copy the C++ and C# binaries. Native compilation and interpreter installation are separate prerequisites. The aggregate `compiTest` task adds `mpsBuild` ahead of comparison. The integration workflow invokes the reusable build on selected branch pushes or manual dispatch. The release workflow reuses it on version-tag pushes. [Task dependencies][tasks] · [Copy tasks][copy] · [Interpreter installer][install] · [Integration][integration] · [Release][release]

### Investigating a difference

For a failure in `AlfiCs_Hello`, open `build/compitest/AlfiCs_Hello_cmd.txt`, `_stdin.txt`, `_stdout.txt` and `_exit_code.txt` using the same basename. Compare the output with `AlfiAlf_Hello_stdout.txt`, then open the matching `.alf` and `.cs` files. A nonempty stderr file is retained, and a successful run removes an empty one. The executor waits up to ten seconds before calling `exitValue()`. A still-running process can therefore surface as an exception before an exit-code file is written. CI configures its results upload for `build/compitest/results`, while the executor writes the files directly under `build/compitest`. [Executor][executor] · [Workflow][ci] · [Generated source tree][outputs]

To extend comparison coverage, put the input and observable output in an activity in `alfi.compitest`, then add its name and any input lines to the JSON plan. The runner substitutes that name into each executor's launch command. Use the existing `Hello` model, plan entry and generated launchers as a working shape. For a validator change, add accepted and rejected examples in the corresponding `alfi.utiltests@tests` root. [Model][model] · [Plan][plan] · [Utility tests][util]

## Tests in the samples repository

The companion project runs its generated Hamster and Software Component tests through target-specific frameworks. Java uses Gradle and the JUnit Platform, C++ uses GoogleTest through CTest, and C# uses MSTest through `dotnet test`. Its ALF tasks run handwritten entry activities and check output markers (`FINISHED` present and `FAILED` absent). These are separate task families in the samples checkout. For entry activities and per-target commands, see [Samples and examples](Samples-and-Examples). For the complete set of core units and sandbox roots, see [Core examples and sandboxes](Core-Examples-and-Sandboxes). [Samples runner scripts][samplerun] · [Samples CI][sampleci]

[tasks]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/build.gradle
[runner]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/scripts/alfCompareTest/CompareTestMain.groovy
[ant]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/build.xml#L4702-L4732
[report]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/gradle/run-mps-ant.gradle#L112-L156
[util]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.test/models/alfi.utiltests@tests.mps
[checks]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.test/models/alfi.modeltests@tests.mps
[plan]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/scripts/alfCompareTest/compitest_testplan.json
[parser]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/scripts/alfCompareTest/testplan/TestPlanParser.groovy
[unzip]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/scripts/alfCompareTest/executors/AlfSourceFileUnzipper.groovy
[alfsh]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/alf.sh
[cmake]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/CMakeLists.txt
[csproj]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/gradle/compitest/generateCsProjFiles.gradle
[executor]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/scripts/alfCompareTest/executors/TestExecutor.groovy
[hello]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Hello.alf
[enum]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/EnumTest.alf
[convert]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/EnumTrafficLightColorToString.alf
[seq]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/SequencesTest.alf
[coll]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/CollectionsTest.alf
[ci]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/.github/workflows/workflow-build.yaml
[copy]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/gradle/compitest.gradle
[install]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/gradle/install-alf.gradle
[integration]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/.github/workflows/github-actions-integration.yaml
[release]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/.github/workflows/github-actions-release.yaml
[model]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps
[outputs]: https://github.com/vimotest/mps-alfi/tree/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/
[sampleci]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/.github/workflows/workflow-build.yaml
[samplerun]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/gradle/alfi
