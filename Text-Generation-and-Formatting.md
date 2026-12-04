# Text generation and formatting

Generating the compiler-test model with the all-target plan produces four views of the same activity. `HelloWorld.alf` shows the ALF spelling. The Java, C++ and C# files come from separate branches that transform the same MPS nodes into the corresponding BaseLanguage. To change the behavior across all four outputs, edit the activity in the model and regenerate it. [Compiler-test model][model] · [Architecture and generation pipeline](Architecture-and-Generation-Pipeline) · [Devkits and generation plans](Devkits-and-Generation-Plans)

## How an ALFI unit becomes a file

The core language declares the generator `alfi.toAlf`. Its rules prepare ALFI nodes for textual output. For example, the multiline-string rule joins its content using the expression’s newline separator, and the local-declaration rule can supply an inferred type. The core `alfi.textGen` aspect then spells out the supported constructs. The similarly named `alfi.toText` module declares a generate-into dependency on `alfi`. Its checked-in template contains only an empty `main` mapping configuration. The rules to edit for ALF output live in the core language. [Generator declaration][descriptor] · [ALF rules][rules] · [Core TextGen][aspect] · [toText descriptor][to-text] · [toText template][empty]

A `Unit` supplies the filename stem through its `name`. Its TextGen declaration uses the extension `alf` and constructs the directory from the nonempty model long name and the unit’s virtual package name, joining them with a slash and replacing dots with slashes. For model `alfi.compitest`, the result under the solution's output root is `source_gen/alfi/compitest/HelloWorld.alf`. A unit in the `Sequences` package appears one level deeper, for example `source_gen/alfi/compitest/Sequences/SequenceHolder.alf`. [Unit TextGen][unit] · [Path computation][path] · [Nested output][nested]

### Follow the HelloWorld activity

All files below are relative to `solutions/alfi.compitest/source_gen/alfi/compitest/`. The difference between Java’s `HelloWorld()` and C#’s `Execute()` is visible even though both targets use the same string and library operation.

| Output | Tracked files | What the activity emits |
|---|---|---|
| ALF | [HelloWorld.alf][alf] | `activity HelloWorld (  )` contains `WriteLine ( "Hello World" );`. |
| Java | [ActivityHelloWorld.java][java] | `HelloWorld()` calls `BasicInputOutput.WriteLine("Hello World");`. The class also supplies `main`. |
| C++ | [ActivityHelloWorld.h][h], [ActivityHelloWorld.cpp][cpp], [ActivityHelloWorld_main.cpp][entry] | The header declares the free function. Its body calls `alf::library::BasicInputOutput::WriteLine(std::string("Hello World"));`. The entry point calls `HelloWorld()`. |
| C# | [ActivityHelloWorld.cs][cs] | `Execute()` calls `BasicInputOutput.WriteLine("Hello World");`. `Main` calls `ActivityHelloWorld.Execute()`. |

C++ additionally emits a build fragment, `alfi.compitest.cmake`, for the model. The backend’s local TextGen declaration writes the `content` of a `CMakeFile` node. The target pages cover how each backend chooses the declarations and files to produce. [CMake TextGen][cmtext] · [Generated fragment][cmake] · [Java](Target-Java) · [C++](Target-Cpp) · [C#](Target-CSharp)

## Regenerating the ALF TextGen aspect

After changing the core editor definition, use the following maintenance sequence in MPS. Generating an application model uses the already-defined aspect.

1. Right-click the **alfi** language module and run **Generate TextGen (fum)**. TextGenGen derives the aspect from the projectional editor. Some editor elements carry the `ignoreTextGenGen` tag.
2. On the same module, run **Postprocess ALFI TextGen** (the action caption has a leading `__`). It opens the language’s TextGen aspect in a write action, appends a newline operation to the end-of-line comment generator, and sets the unit extension, output path and filename. Run it once per freshly generated aspect because the action appends the newline statement.
3. Make the language and regenerate a model using the ALF branch. A line comment followed by a statement exercises the newline fix. A namespaced unit exercises the filename and path rules. [Documented action sequence][workflow] · [Editor tag][editor] · [Action implementation][action]

## Formatting generated target files

The C++ and C# Make facets run after TextGen. Each consumes `TextGenOutcomeResource`, selects text units with status `Generated`, and resolves each path as the model’s generation output root plus the unit path and filename. A missing unit path defaults to the empty string. Only existing files with matching suffixes are queued. For each file, the facet calls its Java formatter. If that call throws an exception, the facet reports an error with the path and exception message, then continues with the remaining files. [C++ facet][cpp-facet] · [C# facet][cs-facet]

| Formatter | Files and defaults | Implementation details |
|---|---|---|
| [CppFormatter][cpp-fmt] | `.h`, `.hpp`, `.cpp`, two spaces | Keeps preprocessor directives at column zero, outdents access labels, and tracks braces outside strings, comments and raw string literals. |
| [CsFormatter][cs-fmt] | `.cs`, four spaces | Tracks C# verbatim strings across lines. Uses [FormatterUtils][util] for whitespace and label handling. |

Both formatters read and rewrite UTF-8 files in place, joining lines with LF and adding a final newline. Both accept an explicit nonnegative indentation width. Their APIs reject null files and unsupported extensions and propagate I/O errors to the caller. [C++ file handling][cpp-fmt] · [C# file handling][cs-fmt]

The build targets MPS 2026.2 and defaults the TextGenGen, CppBaseLanguage and CsBaseLanguage downloads to release 2026.2.0. Override their URLs with `textGenGenPluginUrl`, `cppBaseLanguagePluginUrl` and `csBaseLanguagePluginUrl`. The formatters themselves compile from `solutions/alfi.GeneratorUtils/java_src` with Java 11 source and target compatibility into `build/generatorUtils/classes`. The Gradle task `buildGeneratorUtils` packages them in `solutions/alfi.GeneratorUtils/lib/alfi.GeneratorUtils.java_src.jar`, which the MPS solution loads as a library. Both `mpsAntGenerate` and `openProjectInMps` depend on this task. [Build configuration][build] · [Formatter compilation and packaging][pack] · [Solution library][lib]

[model]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps
[descriptor]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/alfi.mpl#L15
[rules]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/generator/templates/alfi.toAlf.templates%40generator.mps#L191
[aspect]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.textGen.mps
[to-text]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toText/alfi.toText.mpl#L15
[empty]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toText/generator/templates/alfi.toText.generator.templates%40generator.mps#L20
[unit]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.textGen.mps#L3080
[path]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.plugin.mps#L670
[nested]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Sequences/SequenceHolder.alf
[alf]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/HelloWorld.alf
[java]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivityHelloWorld.java
[h]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivityHelloWorld.h
[cpp]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivityHelloWorld.cpp
[entry]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivityHelloWorld_main.cpp
[cs]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivityHelloWorld.cs
[cmtext]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCppBaseLanguage/models/alfi.toCppBaseLanguage.textGen.mps#L45
[cmake]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/alfi.compitest.cmake
[workflow]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/documentation/knownProblems.md#L43
[editor]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.editor.mps#L1550
[action]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.plugin.mps#L266
[cpp-facet]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCppBaseLanguage/models/alfi.toCppBaseLanguage.plugin.mps#L187
[cs-facet]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCsBaseLanguage/models/alfi.toCsBaseLanguage.plugin.mps#L185
[cpp-fmt]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.GeneratorUtils/java_src/alfi/GeneratorUtils/CppFormatter.java
[cs-fmt]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.GeneratorUtils/java_src/alfi/GeneratorUtils/CsFormatter.java
[util]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.GeneratorUtils/java_src/alfi/GeneratorUtils/FormatterUtils.java
[build]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/build.gradle
[pack]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/gradle/compile-generator-utils.gradle
[lib]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.GeneratorUtils/alfi.GeneratorUtils.msd#L8
