# Getting started and building

Choose **mps-alfi-samples** to open the Hamster Simulator or Software Components DSL with a released ALFI plugin. Choose **mps-alfi** to edit the ALFI language, generators or standard library. Each checkout prepares its own MPS installation and opens its own project. You can build the samples without cloning the language repository. [ALFI build](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/build.gradle) · [Samples build](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/build.gradle)

## Open a project

Install a **JDK 21** and point `JAVA_HOME` at its installation directory. The checked-in Gradle 8.10.2 wrapper runs on this JDK. MPS 2026.2 and its Ant tasks use a separate JetBrains Runtime (JBR) **25.0.4.1-b508.41** that the preparation task installs. Using Java 25 to launch the wrapper produced `Unsupported class file major version 69` during setup. Both CI workflows launch Gradle with Temurin 21. [Wrapper configuration](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/gradle/wrapper/gradle-wrapper.properties) · [Runtime selection](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/gradle/run-mps-ant.gradle)

From the chosen repository root, run these commands in order. In PowerShell, replace `./gradlew` with `.\gradlew.bat`. The last command opens the project directory in the prepared IDE.

```sh
./gradlew --version
./gradlew prepareMps
./gradlew openProjectInMps
```

The first preparation downloads MPS, the OS-specific JBR and the plugins below. The download script selects Windows x64, Linux x64, or macOS x64/ARM64. MPS and JBR archives are shared under `GRADLE_USER_HOME/caches/mps-downloads` and linked or copied into each checkout's `build/download`. Custom plugin ZIPs stay in `build/download/plugins`. The script records their URLs in `downloaded.txt` and extracts the plugins into `build/mps-bundle/dependencies`. The launcher reads that directory through its VM options. [Bundle preparation script](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/gradle/download-mps.gradle)

| Dependency | Checkout | Gradle URL property | Default release asset |
|---|---|---|---|
| TextGenGen | ALFI | `textGenGenPluginUrl` | [TextGenGen.zip, 2026.2.0](https://github.com/Fumapps/textGenGen/releases/download/2026.2.0/TextGenGen.zip) |
| ALFI | Samples | `alfiPluginUrl` | [alfi.zip, 2026.2.1](https://github.com/vimotest/mps-alfi/releases/download/2026.2.1/alfi.zip) |
| CppBaseLanguage | Both | `cppBaseLanguagePluginUrl` | [CppBaseLanguage.zip, 2026.2.0](https://github.com/Fumapps/CppBaseLanguage/releases/download/2026.2.0/CppBaseLanguage.zip) |
| CsBaseLanguage | Both | `csBaseLanguagePluginUrl` | [CsBaseLanguage.zip, 2026.2.0](https://github.com/Fumapps/CsBaseLanguage/releases/download/2026.2.0/CsBaseLanguage.zip) |

To try a locally built ALFI plugin in the samples, supply a file URL, for example `./gradlew prepareMps -PalfiPluginUrl=file:///work/mps-alfi/build/artifacts/alfi-build/alfi.zip`. Substitute the absolute URL of your archive. Keep the override in the samples checkout's local Gradle configuration or pass it again to tasks that prepare the bundle. Give a rebuilt ZIP a distinct URL to trigger a fresh download. [Samples plugin configuration](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/build.gradle)

If a Java download fails certificate validation on a Windows machine that trusts the issuing CA in the Windows root store, set `$env:JAVA_TOOL_OPTIONS = '-Djavax.net.ssl.trustStoreType=Windows-ROOT'` for that PowerShell session and retry. This resolved the observed certificate error while retaining TLS validation.

## Build and test from the command line

After `prepareMps`, follow the same order as CI. On a headless Linux machine, run the MPS tests with an X display, for example `xvfb-run -a ./gradlew mpsTest`. [ALFI CI workflow](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/.github/workflows/workflow-build.yaml) · [Samples CI workflow](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/.github/workflows/workflow-build.yaml)

| Command | Output to inspect |
|---|---|
| `./gradlew mpsBuild` in ALFI | Generates and builds the MPS modules, then packages `build/artifacts/alfi-build/alfi.zip`. Generation first compiles the helper JAR in `solutions/alfi.GeneratorUtils/lib`. |
| `./gradlew mpsBuild` in samples | Generates the sample modules and produces `build/artifacts/mps-alfi-samples/mps-alfi-samples.zip`. |
| `./gradlew mpsTest` in either repository | Runs the MPS Ant `check` target and collects matching JUnit XML under `build/mps-tests`. |
| `./gradlew packageGeneratedCode` in samples, after `mpsBuild` | Extracts source JARs and adds build/test scripts under `build/code-gen/{hamster,swc,standardModelLibrary}`. Re-running replaces this directory. |

The ALFI build model defines the plugin layout and includes the standard library and generator helpers. The samples build model packages both DSLs with their sandboxes. A tag matching `*.*.*` invokes each repository's build workflow and stages its ZIP in a draft prerelease. [ALFI build model](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.build/models/alfi.build.mps) · [Samples build model](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/solutions/mps-alfi-samples.build/models/mps-alfi-samples.build.mps)

## Run generated samples

After packaging, run the tasks in each row from the samples root using the wrapper. The Hamster commands are shown in execution order. For Software Components, replace `Hamster` with `SoftwareComponent` in Java, C++ and C# task names. Its textual ALF task is `executeAlfSwcTests`. [Sample execution scripts](https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/gradle/alfi) · [Target build projects](https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/scripts)

| Target | Tools | Hamster tasks |
|---|---|---|
| Textual ALF | Java and Alf Reference Implementation 1.1.0k. The task installs it into `build/alf`. | `executeAlfHamsterTests` |
| Java | JDK 21 and Gradle wrapper. The sample project uses Java 8 source compatibility and JUnit Platform. | `buildJavaHamsterProject`, then `executeJavaHamsterTests` |
| C++ | C++17 compiler, CMake and CTest. CI selects CMake 3.17.x. Set `CMAKE_PATH` or `CTEST_PATH` for executables outside PATH. | `buildCppHamsterProject`, then `executeCppHamsterTests` |
| C# | .NET 9 SDK. Sample projects target `net9.0`. | `buildCsHamsterProject`, then `executeCsHamsterTests` |

## Compare ALFI target behavior

In the language checkout, `compiTest` combines the MPS build and comparison runner. For all four executors, CI also builds the C++ and C# binaries and installs Alf. After `mpsBuild`, its local equivalent on Linux is:

```sh
cmake -S solutions/alfi.compitest -B solutions/alfi.compitest/build
cmake --build solutions/alfi.compitest/build
./gradlew generateCsprojFiles
dotnet build solutions/alfi.compitest/dotnet-build/Compitest.sln
./gradlew installAlf
COMPITEST_JAVA="$PWD/build/mps-bundle/mps/jbr/bin/java" ./gradlew compitestRunTests
```

The last command copies the target binaries, runs the configured test plan and writes its comparison files under `build/compitest`. It selects Java 25 for the generated bytecode while Gradle continues to use JDK 21. The comparison runner calls Bash and uses a Unix Java classpath separator, so Linux matches the CI execution environment. [Comparison runner](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/scripts/alfCompareTest/CompareTestMain.groovy) · [CI build and comparison stages](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/.github/workflows/workflow-build.yaml)


### Case-sensitive samples checkouts

The pinned samples snapshot registers `solutions/AlfiSamples.Genplan/AlfiSamples.genplan.msd`, but the actual directory is `solutions/AlfiSamples.genplan` (lowercase `g`). The build model and generated Ant script also contain the uppercase variant. Windows can resolve these spellings to the same directory; case-sensitive checkouts can fail to resolve the generation-plan module or its generated paths. Align those paths before relying on a Linux build of this exact snapshot. This wiki update documents the issue without changing the source repositories. [Module registration](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/.mps/modules.xml#L12) · [Actual descriptor](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/solutions/AlfiSamples.genplan/AlfiSamples.genplan.msd) · [Generated Ant paths](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/build.xml#L639-L649)
