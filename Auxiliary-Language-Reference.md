# Auxiliary and sample language structures

Eight languages accompany the core ALFI language across the two repositories. Their structure models declare 67 concepts, interfaces and enumerations in total. The six ALFI auxiliary languages contribute five declarations, the Hamster Simulator contributes 36 and the Software Component language contributes 26. The [core language reference](Core-Language-Reference) covers the 151 declarations in `alfi.structure`. For worked models and generated output, see [Samples and examples](Samples-and-Examples).

## Language modules

| Language descriptor | Declarations | Listed in its MPS project | Structure source |
| --- | ---: | --- | --- |
| [`alfi.PrimitiveMapping`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.PrimitiveMapping/alfi.PrimitiveMapping.mpl) | 4 | Yes | [Structure model](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.PrimitiveMapping/models/alfi.PrimitiveMapping.structure.mps) |
| [`alfi.simplifyAlfiLanguage`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.simplifyAlfiLanguage/alfi.simplifyAlfiLanguage.mpl) | 0 | Yes | [Structure model](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.simplifyAlfiLanguage/models/alfi.simplifyAlfiLanguage.structure.mps) |
| [`alfi.toCppBaseLanguage`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCppBaseLanguage/alfi.toCppBaseLanguage.mpl) | 1 | Yes | [Structure model](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCppBaseLanguage/models/alfi.toCppBaseLanguage.structure.mps) |
| [`alfi.toCsBaseLanguage`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCsBaseLanguage/alfi.toCsBaseLanguage.mpl) | 0 | Yes | [Structure model](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCsBaseLanguage/models/alfi.toCsBaseLanguage.structure.mps) |
| [`alfi.toJavaBaseLanguage`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toJavaBaseLanguage/alfi.toJavaBaseLanguage.mpl) | 0 | Yes | [Structure model](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toJavaBaseLanguage/models/alfi.toJavaBaseLanguage.structure.mps) |
| [`alfi.toText`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toText/alfi.toText.mpl) | 0 | No | [Structure model](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toText/models/alfi.toText.structure.mps) |
| [`HamsterSimulatorLanguage`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/HamsterSimulatorLanguage.mpl) | 36 | Yes | [Structure model](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps) |
| [`SoftwareComponentLanguage`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/SoftwareComponentLanguage.mpl) | 26 | Yes | [Structure model](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps) |

The core project manifest omits the `alfi.toText` language descriptor and the separate `TestSandbox` solution descriptor. `TestSandbox` contains example code. Both sample DSL descriptors appear in the companion project manifest. [ALFI project manifest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/.mps/modules.xml) · [TestSandbox descriptor](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/TestSandbox/TestSandbox.msd) · [Sample project manifest](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/.mps/modules.xml)

## Reading a declaration

Each name links to the declaration in the pinned model. **Root** gives the concept’s explicitly declared rootable flag. An em dash in that column marks a datatype or interface. Follow the direct superclass and interfaces for inherited members. For example, `PrimitiveMappingDefinition` inherits `name` from MPS `INamedConcept`. A property holds a scalar or enum value, a child is owned by its parent, and a reference points to an existing node. Link cardinalities are exactly one `[1]`, optional `[0..1]`, zero or more `[0..*]` and one or more `[1..*]`. Alias is the structure-level presentation hint.

| Imported structure model | Names used in these declarations |
| --- | --- |
| `alfi.structure` | `ActivityDefinition`, `ClassDefinition`, `InvocationExpression`, `NamespaceMember`, `ThisExpression`, `Unit` |
| `jetbrains.mps.lang.core.structure` | `BaseConcept`, `IGenericComment`, `INamedConcept`, `boolean`, `integer`, `string` |
| `jetbrains.mps.lang.text.structure` | `Line`, `Text` |
| `jetbrains.mps.execution.util.structure` | `IMainClass` |
| `jetbrains.mps.baseLanguage.unitTest.structure` | `ITestCase`, `ITestMethod` |

## alfi.PrimitiveMapping

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`Language`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.PrimitiveMapping/models/alfi.PrimitiveMapping.structure.mps#L72) | enum | — | — | Members `java`, `cpp`, `cs` |
| [`MappingGroup`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.PrimitiveMapping/models/alfi.PrimitiveMapping.structure.mps#L55) | concept | yes | `BaseConcept`<br>implements `INamedConcept` | Child `mappings: MappingRule[0..*]`<br>Alias `group` |
| [`MappingRule`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.PrimitiveMapping/models/alfi.PrimitiveMapping.structure.mps#L88) | concept | no | `BaseConcept` | Reference `from: NamespaceMember[1]`<br>Reference `to: INamedConcept[1]`<br>Alias `map` |
| [`PrimitiveMappingDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.PrimitiveMapping/models/alfi.PrimitiveMapping.structure.mps#L106) | concept | yes | `BaseConcept`<br>implements `INamedConcept` | Property `targetLanguage: Language`<br>Child `groups: MappingGroup[0..*]`<br>Alias `PMD` |

## alfi.toCppBaseLanguage

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`CMakeFile`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi.toCppBaseLanguage/models/alfi.toCppBaseLanguage.structure.mps#L40) | concept | yes | `BaseConcept`<br>implements `INamedConcept` | Child `content: Text[1]`<br>Alias `cmake` |

## HamsterSimulatorLanguage

### HamsterSimulator · top level

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`HamsterProgram`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L86) | concept | yes | `BaseConcept`<br>implements `INamedConcept`, `ITopLevelCommandListDefinition`, `IMainClass` | Child `territory: TerritorySetup[1]`<br>Child `body: CommandList[1]`<br>Child `definitions: RoutineDefinition[0..*]` |

### HamsterSimulator · command

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`AbstractCommand`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L221) | abstract concept | no | `BaseConcept` | — |
| [`CommandList`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L229) | concept | no | `AbstractCommand` | Child `commands: AbstractCommand[0..*]` |
| [`ITopLevelCommandListDefinition`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L660) | interface | — | — | — |

### HamsterSimulator · command.control

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`IfStatement`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L279) | concept | no | `AbstractCommand` | Child `condition: AbstractLogicalExpression[1]`<br>Child `trueBranch: CommandList[1]`<br>Child `falseBranch: CommandList[1]`<br>Alias `if` |
| [`Repeat`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L324) | concept | no | `AbstractCommand` | Property `count: integer`<br>Child `body: CommandList[1]`<br>Alias `repeat` |
| [`While`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L403) | concept | no | `AbstractCommand` | Child `condition: AbstractLogicalExpression[1]`<br>Child `body: CommandList[1]`<br>Alias `while` |

### HamsterSimulator · command.general

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`CommentLine`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L243) | concept | no | `AbstractCommand`<br>implements `IGenericComment` | Child `line: Line[1]`<br>Alias `#` |
| [`EmptyLine`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L269) | final concept | no | `AbstractCommand` | Alias `<empty>` |
| [`IHasDirection`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L665) | interface | — | — | Property `direction: Direction` |

### HamsterSimulator · command.hamster

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`AbstractHamsterCommand`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L425) | abstract concept | no | `AbstractCommand` | — |
| [`MoveCommand`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L382) | concept | no | `AbstractHamsterCommand` | Alias `move` |
| [`PickGrainCommand`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L316) | concept | no | `AbstractHamsterCommand` | Alias `pickGrain` |
| [`PutGrainCommand`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L261) | concept | no | `AbstractHamsterCommand` | Alias `putGrain` |
| [`TurnLeftCommand`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L308) | concept | no | `AbstractHamsterCommand` | Alias `turnLeft` |
| [`WriteCommand`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L390) | concept | no | `AbstractHamsterCommand` | Property `message: string`<br>Alias `write` |

### HamsterSimulator · command.routines

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`RoutineCall`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L344) | concept | no | `AbstractCommand` | Reference `definition: RoutineDefinition[1]` |
| [`RoutineDefinition`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L357) | concept | no | `BaseConcept`<br>implements `INamedConcept`, `ITopLevelCommandListDefinition` | Property `isMethod: boolean`<br>Child `body: CommandList[1]`<br>Alias `routine` |

### HamsterSimulator · logical

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`AbstractLogicalExpression`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L177) | abstract concept | no | `BaseConcept` | — |
| [`Direction`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L185) | enum | — | — | Members `north`, `east`, `south`, `west`<br>Default `east` |
| [`IsDirectionExpression`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L153) | concept | no | `AbstractLogicalExpression`<br>implements `IHasDirection` | Alias `isDirection` |
| [`IsFrontClearExpression`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L170) | concept | no | `AbstractLogicalExpression` | Alias `isFrontClear` |
| [`IsGrainAvailableExpression`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L163) | concept | no | `AbstractLogicalExpression` | Alias `isGrainAvailable` |
| [`IsMouthEmptyExpression`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L433) | concept | no | `AbstractLogicalExpression` | Alias `isMouthEmpty` |
| [`Not`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L207) | concept | no | `AbstractLogicalExpression` | Child `original: AbstractLogicalExpression[1]`<br>Alias `not` |

### HamsterSimulator · territory

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`CellState`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L581) | concept | no | `BaseConcept` | Property `grainCount: integer`<br>Property `isWall: boolean`<br>Alias `cell` |
| [`GrainRowState`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L598) | concept | no | `BaseConcept` | Child `grainCells: CellState[1..*]`<br>Alias `grains` |
| [`HamsterState`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L636) | concept | no | `BaseConcept`<br>implements `IHasDirection` | Property `x: integer`<br>Property `y: integer`<br>Property `grainsInMouth: integer` |
| [`TerritorySetup`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L560) | concept | no | `BaseConcept` | Child `hamsterState: HamsterState[1]`<br>Child `grainState: TerritoryState[1]`<br>Alias `territory` |
| [`TerritoryState`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L612) | concept | no | `BaseConcept` | Property `columnsCount: integer`<br>Property `rowsCount: integer`<br>Child `rows: GrainRowState[1..*]`<br>Alias `territory state` |

### HamsterSimulator · tests

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`HamsterProgramTestCase`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L483) | concept | no | `BaseConcept`<br>implements `ITestMethod` | Child `assertions: HamsterTestCaseAssertion[0..*]`<br>Reference `hamsterProgram: HamsterProgram[0..1]`<br>Alias `test case` |
| [`HamsterProgramTestSuite`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L440) | concept | yes | `BaseConcept`<br>implements `ITestCase` | Child `testCases: HamsterProgramTestCase[0..*]`<br>Alias `Hamster Tests` |

### HamsterSimulator · tests.assertions

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`GrainsInMouthAssertion`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L527) | concept | no | `HamsterTestCaseAssertion` | Property `expectedGrains: integer`<br>Alias `assert grains in mouth` |
| [`GrainsOnFieldAssertion`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L505) | concept | no | `HamsterTestCaseAssertion` | Property `x: integer`<br>Property `y: integer`<br>Property `expectedGrains: integer`<br>Alias `assert grains on field` |
| [`HamsterTestCaseAssertion`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L539) | abstract concept | no | `BaseConcept` | — |
| [`WrittenMessagesAssertion`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/HamsterSimulatorLanguage/models/HamsterSimulatorLanguage.structure.mps#L546) | concept | no | `HamsterTestCaseAssertion` | Child `expectedMessages: Line[0..*]`<br>Alias `assert written messages` |

## SoftwareComponentLanguage

### SoftwareComponent · component

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`IComponentContent`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L183) | interface | — | — | — |
| [`SoftwareComponent`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L85) | concept | no | `SoftwareComponentBase` | Child `providedInterfaceImplementations: IInterfaceOperationBehavior[0..*]`<br>Child `state: EmbeddedAlfClassUnit[0..1]`<br>Alias `component` |
| [`SoftwareComponentBase`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L325) | abstract concept | no | `BaseConcept`<br>implements `INamedConcept`, `IPackageContent`, `ISoftwareComponentContext` | Child `contents: IComponentContent[0..*]` |

### SoftwareComponent · component.alf

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`ComponentStateExpression`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L541) | concept | no | `ThisExpression` | Alias `state` |
| [`EmbeddedAlfActivity`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L449) | concept | no | `ActivityDefinition` | — |
| [`EmbeddedAlfActivityUnit`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L433) | concept | no | `Unit`<br>implements `IInterfaceOperationBehavior` | Reference `innerActivity: EmbeddedAlfActivity[1]`<br>Alias `behavior for operation` |
| [`EmbeddedAlfClass`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L535) | concept | no | `ClassDefinition` | — |
| [`EmbeddedAlfClassUnit`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L523) | concept | no | `Unit` | Reference `innerClass: EmbeddedAlfClass[1]` |
| [`InterfaceOperationInvocationExpression`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L587) | concept | no | `InvocationExpression` | Reference `forInterface: ComponentInterfaceBase[1]`<br>Reference `forOperation: Operation[1]`<br>Alias `call interface operation` |
| [`ISoftwareComponentContext`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L636) | interface | — | — | — |

### SoftwareComponent · component.composite

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`ComponentReference`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L373) | concept | no | `BaseConcept`<br>implements `IComponentContent`, `INamedConcept` | Reference `componentRef: SoftwareComponentBase[1]`<br>Alias `component ref` |
| [`InterfaceConnection`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L288) | concept | no | `BaseConcept`<br>implements `IComponentContent` | Property `flip: boolean`<br>Reference `providingComponent: ComponentReference[0..1]`<br>Reference `provided: ProvidedInterface[1]`<br>Reference `requiringComponent: ComponentReference[0..1]`<br>Reference `required: RequiredInterface[1]`<br>Alias `connection` |
| [`SoftwareComponentComposite`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L188) | concept | no | `SoftwareComponentBase` | Child `providedInterfaceDelegates: InterfaceOperationDelegate[0..*]`<br>Alias `composite` |

### SoftwareComponent · component.interface

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`ComponentInterfaceBase`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L270) | abstract concept | no | `BaseConcept`<br>implements `IComponentContent`, `INamedConcept` | Reference `type: InterfaceDeclaration[0..1]` |
| [`IInterfaceOperationBehavior`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L548) | interface | — | — | Reference `forInterface: ProvidedInterface[1]`<br>Reference `forOperation: Operation[1]` |
| [`InterfaceDeclaration`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L478) | concept | no | `BaseConcept`<br>implements `IPackageContent`, `INamedConcept` | Child `operations: Operation[0..*]`<br>Alias `interface` |
| [`InterfaceOperationDelegate`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L565) | concept | no | `BaseConcept`<br>implements `IInterfaceOperationBehavior` | Reference `toInterface: ComponentInterfaceBase[1]`<br>Reference `toOperation: Operation[1]`<br>Alias `delegate` |
| [`Operation`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L455) | concept | no | `BaseConcept`<br>implements `INamedConcept` | Child `parameters: Parameter[0..*]`<br>Child `returns: Parameter[0..1]`<br>Alias `operation` |
| [`ProvidedInterface`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L256) | concept | no | `ComponentInterfaceBase` | Alias `provided interface` |
| [`RequiredInterface`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L263) | concept | no | `ComponentInterfaceBase` | Alias `required interface` |

### SoftwareComponent · component.parameter

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`Parameter`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L392) | concept | no | `BaseConcept`<br>implements `INamedConcept` | Property `type: ParameterType`<br>Property `isMany: boolean` |
| [`ParameterType`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L411) | enum | — | — | Members `int`, `string`, `float`, `boolean`<br>Default `int` |

### SoftwareComponent · package

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`IPackageContent`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L178) | interface | — | — | — |
| [`Package`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L130) | concept | yes | `BaseConcept`<br>implements `INamedConcept` | Property `notes: string`<br>Child `contents: IPackageContent[0..*]`<br>Alias `package` |

### SoftwareComponent · test

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`ComponentTest`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L606) | concept | yes | `BaseConcept`<br>implements `ISoftwareComponentContext`, `IMainClass`, `INamedConcept` | Child `operationInvocations: InterfaceOperationInvocationExpression[0..*]`<br>Reference `targetComponent: SoftwareComponentBase[1]`<br>Alias `component test` |

### SoftwareComponent · util

| Declaration | Kind | Root | Direct superclass and interfaces | Declared members and alias |
| --- | --- | --- | --- | --- |
| [`EmptyLine`](https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps#L239) | concept | no | `BaseConcept`<br>implements `IComponentContent`, `IPackageContent` | Property `drawLine: boolean` |
