# Reference coverage and validation

This reference was assembled from both source repositories, the two supplied OMG specifications, checked-in generated artifacts, and live MPS MCP inspection. It describes what exists at the revisions below. A source declaration, a generated artifact and a successful runtime test are reported as distinct evidence.

## Source baselines

| Source | Inspected baseline | Coverage |
|---|---|---|
| [MPS ALFI](https://github.com/vimotest/mps-alfi/tree/08797f7418fb6ca51455b86f955985b76edec9cd) | `08797f7418fb6ca51455b86f955985b76edec9cd`, MPS 2026.2 migration | All 20 module descriptors, 64 persisted model files, source helpers, build scripts, workflows and checked-in comparison output |
| [MPS ALFI Samples](https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452) | `ff39e9468e911549c8fe143f8294597e74644452` | All 10 module descriptors, 25 persisted model files, runtime libraries, both sandbox models and target project scripts |
| [OMG ALF 1.0.1](https://www.omg.org/spec/ALF/1.0.1) | formal/2013-09-01, October 2013 | All 455 physical PDF pages, organized locally into indexed chapters and sections |
| [OMG ALF 1.1](https://www.omg.org/spec/ALF/1.1) | formal/2017-07-04, July 2017 | All 407 physical PDF pages; primary standard comparison for this implementation |

The core `.mps/modules.xml` registers 18 modules. The `alfi.toText` language and `TestSandbox` solution exist in the source tree but are absent from that registration. They are still documented. Generator modules nested in language descriptors and runtime-generated models are counted separately by live MPS. [Core manifest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/.mps/modules.xml) · [Auxiliary reference](Auxiliary-Language-Reference)

The samples manifest contains a directory-case mismatch for `AlfiSamples.genplan`. The registration can resolve on Windows while failing on a case-sensitive filesystem. See the [build caveat and exact sources](Getting-Started-and-Building#case-sensitive-samples-checkouts).

## Declaration and example coverage

The declaration references contain **218 entries** with direct inheritance, interfaces, properties, containment and reference roles, target types and cardinalities. Enumeration values and constrained datatype patterns are included where declared.

| Structure | Entries | Documentation |
|---|---:|---|
| `alfi` | 151: 99 concrete concepts, 20 abstract concepts, 15 interfaces, 10 enumerations, 7 constrained datatypes | [Core language reference](Core-Language-Reference) |
| `alfi.PrimitiveMapping` | 4 | [Auxiliary language reference](Auxiliary-Language-Reference) |
| `alfi.toCppBaseLanguage` | 1 | [Auxiliary language reference](Auxiliary-Language-Reference) |
| Other ALFI auxiliary structures | 0 declared elements in four empty structure aspects | [Auxiliary language reference](Auxiliary-Language-Reference) |
| `HamsterSimulatorLanguage` | 36 | [Auxiliary language reference](Auxiliary-Language-Reference), [Hamster sample](Sample-Hamster-Simulator) |
| `SoftwareComponentLanguage` | 26 | [Auxiliary language reference](Auxiliary-Language-Reference), [Software Component sample](Sample-Software-Components) |

The core table links persisted examples for 91 of its 99 concrete concepts. All 20 compiler-comparison units and 23 roots in the six registered core sandbox models are inventoried. The samples inventory covers all eight roots in the two sample sandbox models, including their tests and standalone ALFI data units. Readable reconstructions are labeled where the MPS editor contains a graphical projection. [Core examples](Core-Examples-and-Sandboxes) · [Samples inventory](Samples-and-Examples)

## Live MPS inspection

Both repository setups completed `prepareMps` using Java 21 for Gradle and the configured JBR 25 runtime for MPS. The prepared distribution reports MPS **2026.2**, build **262.11879.701**, non-EAP. Inspection used repository-launched MPS instances with isolated temporary configurations.

For the core project, the MCP audit used `mps_mcp_list_open_projects`, `mps_mcp_get_project_structure` with models, dependencies, roots and complete ASTs, and `mps_mcp_get_concept_details` for all six registered ALFI languages. The dump contains **24 modules including generators, 75 loaded models, 903 roots and 58,749 AST nodes**. Concept details returned 138 concept/interface records: 134 core records, three primitive-mapping records and one C++ extension. Enumerations and constrained datatype declarations account for the difference between those records and the declaration tables.

The editor projections of `HelloWorld`, `Cars` and `SequencesTest` were also read through `mps_mcp_print_node`. The live HelloWorld projection contains `activity HelloWorld ()` with `WriteLine("Hello World")`, matching the documented example. The full AST audit includes all registered aspects and generator templates; the source inventory additionally covers unregistered models.

For the samples project, the same full-model and full-AST audit contains **12 modules including generators, 29 loaded models, 236 roots and 9,615 AST nodes**. Concept details returned 35 Hamster and 25 Software Component concept/interface records. Their two enumerations bring the source declaration count to 62. MCP editor projections were read for all eight sandbox roots: HelloPaule, Demo, HamsterTests, MyPackage, Order, Webstore_ComponentTest, ProductStock and OrderInfo. The full declaration and containment inventories were compared with the source-based reference.

MCP reported stale built descriptors for the core and sample languages. Its concept-detail tool can read current structure declarations in that situation. The audit therefore establishes model and declaration inspection, rather than a fresh, successful generation or semantic validation of every model.

## Review checks and execution limits

Twenty Astra 6.2 High subagents split the PDF conversion, inventories, language guides, backends, examples, build/test reference and independent review. The review checked every declaration entry and direct member against the pinned model XML, all 91 linked example-node IDs, pinned GitHub paths and line bounds, and internal page links. It caught and corrected a fixed-size Java list example, an output-directory error, an overgeneralized Java optional representation and out-of-range citation anchors.

The two specifications were converted to local agent-readable Markdown, with 781 bookmarks indexed across 862 pages. The full text and extracted images remain outside the wiki. The standards page contains original summaries and implementation comparisons. [ALF standard and implementation coverage](ALF-Standard-and-Implementation-Coverage)

The final documentation check passed for 25 Markdown pages, 886 pinned source links, 563 source line references, 158 internal wiki links, all 218 declaration entries and all 91 linked example-node IDs.

**Executed:** repository preparation, live MCP model/declaration inspection, selected editor projections, and documentation/source coverage validation. **Not executed for this reference:** a complete regeneration and build of both language projects, the compiler comparison suite, or the Java/C++/C#/ALF sample test suites. Expected output descriptions are derived from the inspected models and tracked generated artifacts. The exact test inventories and commands are documented in [Testing and validation](Testing-and-Validation).

The source repositories' language and sample models were not edited to repair the documented limitations. Consult [Known limitations](Known-Limitations) when using the reference as an implementation contract.
