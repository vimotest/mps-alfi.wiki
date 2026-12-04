# Reference scope and verification

This reference describes the source revisions linked below. It distinguishes declared language support, checked-in generated output and behavior verified by executing tests.

## Source baselines

| Source | Inspected baseline | Coverage |
|---|---|---|
| [MPS ALFI](https://github.com/vimotest/mps-alfi/tree/08797f7418fb6ca51455b86f955985b76edec9cd) | MPS 2026.2 migration | All 20 module descriptors, 64 persisted model files, source helpers, build scripts, workflows and checked-in comparison output |
| [MPS ALFI Samples](https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452) | MPS 2026.2 snapshot | All 10 module descriptors, 25 persisted model files, runtime libraries, both sandbox models and target project scripts |
| [OMG ALF 1.0.1](https://www.omg.org/spec/ALF/1.0.1) | formal/2013-09-01, October 2013 | Earlier language edition used for comparison |
| [OMG ALF 1.1](https://www.omg.org/spec/ALF/1.1) | formal/2017-07-04, July 2017 | Normative edition used for implementation coverage |

The core `.mps/modules.xml` registers 18 modules. The `alfi.toText` language and `TestSandbox` solution exist in the source tree but are absent from that registration. They are still documented. [Core manifest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/.mps/modules.xml) · [Auxiliary reference](Auxiliary-Language-Reference)

The samples manifest contains a directory-case mismatch for `AlfiSamples.genplan`. The registration can resolve on Windows while failing on a case-sensitive filesystem. See the [build caveat and exact sources](Getting-Started-and-Building#case-sensitive-samples-checkouts).

## Declaration and example coverage

The language references cover all 218 declarations, including their inheritance, properties, child and reference roles, cardinalities, enumeration values and constrained datatype patterns.

| Structure | Entries | Documentation |
|---|---:|---|
| `alfi` | 151: 99 concrete concepts, 20 abstract concepts, 15 interfaces, 10 enumerations, 7 constrained datatypes | [Core language reference](Core-Language-Reference) |
| `alfi.PrimitiveMapping` | 4 | [Auxiliary language reference](Auxiliary-Language-Reference) |
| `alfi.toCppBaseLanguage` | 1 | [Auxiliary language reference](Auxiliary-Language-Reference) |
| Other ALFI auxiliary structures | 0 declared elements in four empty structure aspects | [Auxiliary language reference](Auxiliary-Language-Reference) |
| `HamsterSimulatorLanguage` | 36 | [Auxiliary language reference](Auxiliary-Language-Reference), [Hamster sample](Sample-Hamster-Simulator) |
| `SoftwareComponentLanguage` | 26 | [Auxiliary language reference](Auxiliary-Language-Reference), [Software Component sample](Sample-Software-Components) |

The core table links persisted examples for 91 of its 99 concrete concepts. All 20 compiler-comparison units and 23 roots in the six registered core sandbox models are inventoried. The samples inventory covers all eight roots in the two sample sandbox models, including their tests and standalone ALFI data units. Readable reconstructions are labeled where the MPS editor contains a graphical projection. [Core examples](Core-Examples-and-Sandboxes) · [Samples inventory](Samples-and-Examples)

## Verification and execution limits

Declaration tables were checked against the source models. Each linked example was checked to be an instance of the documented concept. Source paths, line references and internal wiki links were validated. The language and sample models were also inspected in MPS 2026.2, including the HelloWorld, Cars and SequencesTest editor projections and all eight sample sandbox roots.

`prepareMps` completed successfully for both repositories. Some built language descriptors were stale, so current structure declarations remained the source of truth for the metamodel reference.

A complete regeneration and build of both language projects, the compiler comparison suite and the Java/C++/C#/ALF sample test suites were **not rerun for this reference**. Expected outputs follow from the inspected models and checked-in generated artifacts. See [Testing and validation](Testing-and-Validation) for the available suites and commands, and [Known limitations](Known-Limitations) for observed discrepancies.
