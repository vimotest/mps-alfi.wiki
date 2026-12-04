# Core ALFI structure reference

The core `alfi` language declares 99 concrete concepts, 20 abstract concepts, 15 interfaces, 10 enumerations and 7 constrained literal datatypes. A model can have two kinds of ALFI root. A `Unit` owns one namespace definition and may carry imports and a containing namespace. A `PredefinedStereotypes` root defines reusable annotation names. [Core structure model](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps)

## Reading the declarations

Each row gives the members declared on that type. Follow the superclass and interfaces to find inherited members. For example, an activity gets `ownedMember` from `NamespaceDefinition`, `name` through `NamespaceMember` and `AlfNamedConcept`, and `returnParameter` through `IHasReturnParameter`. Parameters belong in `ownedMember`, while the return parameter uses its own role.

A **property** stores a scalar or enumerated value. A **child** is contained by its owner. A **reference** points to a separate node. The four link cardinalities are `[1]`, `[0..1]`, `[0..*]` and `[1..*]`. A classifier or interface named in a base column can come from MPS itself, for example `BaseConcept`, `ScopeProvider` or `ITestCase`. An alias is the string recorded in the structure declaration. The editor defines the complete presentation.

The **use** column distinguishes authored syntax and syntax parts, shared bases and contracts, enumerated choices, literal validation, project metadata, editor helpers, internal types and legacy declarations. Each declaration link opens its exact XML line. Example links point to persisted instances in the test models, sandboxes or standard library. The source IDs in those links are MPS persistence IDs.

## From a model to its nodes

The compiler-test activity declares an integer, compares it with ten, and assigns the incremented value inside the loop. The `nameRef` references on its `NameBinding` nodes point back to the same local declaration. The checked-in text includes a call to `WriteLine` after the assignment. [WhileStatementTest model](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L293) · [Generated Alf](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/WhileStatementTest.alf#L5)

```alf
let a: Integer = 0;
while (a < 10) {
  a = a + 1;
  WriteLine(IntegerFunctions::ToString(a));
}
```

The call `WriteLine(true ? "val1" : "val2")` stores its conditional under a positional tuple. The conditional has three children, one Boolean literal and two string literals. [ConditionalTestExpression instance](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3607)

In the annotation sandbox, the package `MyPackage` owns a stereotype annotation. Its `PredefinedStereotypeName.ref` points to the definition named `Entity`. Its tagged-value list contains `CustomName` with the string literal `"ThePackage"`. In the collection fixture, each argument of `Map<String, String>` is a qualified name held by a positional template binding. [Annotation instance](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.annotationSandbox.mps#L55) · [Template-binding instance](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L6807)

## Coverage notes

The historical checklist leaves conditional tests unchecked and excludes templates and stereotype parameters. The examples above establish concrete support for ternary expressions, positional template bindings and named literal tag values in persisted models. The structure defines one concrete tuple form (`PositionalTuple`), one concrete sequence-elements form (`SequenceExpressionList`) and three assignment left-hand-side forms (name, feature and parenthesized). The model declares no switch statement, active-class definition, association definition, signal definition or sequence-reduction expression. Generator coverage for a given target is a separate question. [Implementation checklist](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/documentation/implemented.md) · [Structure model](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps)

ALFI also models target-oriented flags. A local may request inference or reference semantics, a formal parameter may request reference or const semantics, and a typed element can force optional treatment. Sequence access can request a single result using `unsafe`. A multiline string owns one or more string-literal children and specifies a newline separator. These declarations describe intent. Actual handling depends on the selected generator. [Local declaration](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L480) · [Sequence access and multiline strings](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2243)

## Core

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `DocumentedElement`<br>[`2SMO68r_Hx$`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L259) | Interface contract | — | Child `documentation` `DocumentedElementCommentContent[0..1]` | — |
| `DocumentedElementCommentContent`<br>[`sSER0D5QAH`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L295) | Documentation content | `BaseConcept` | Child `documentationLines` `Line[1..*]` | [`KFNIOv$PLv`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4805) |
| `SyntaxElement`<br>[`2SMO68r_I0M`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L290) | Shared base / blank editor cell | `BaseConcept` | — | [`2HakVwV1XPJ`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L433) |

## lexical

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `AlfNamedConcept`<br>[`6ldY1Si$Wi5`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L103) | Interface contract | extends `INamedConcept`<br>extends `IResolveInfo` | — | — |

## lexical.comments

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `EndOfLineComment`<br>[`2SMO68r_3QK`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L246) | Authored syntax | `LexicalComment` | Child `commentText` `Line[0..1]`<br>Alias `//` | [`2HakVwV1XPG`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L426) |
| `InLineComment`<br>[`2SMO68rC03P`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L269) | Authored syntax | `LexicalComment` | Child `commentText` `Line[0..*]`<br>Alias `/*` | [`4BdRpMvgAx6`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.sandbox3.mps#L153) |
| `LexicalComment`<br>[`2SMO68rCwpT`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L283) | Abstract base | `SyntaxElement` | — | — |

## units

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `ImportDeclaration`<br>[`1KdBIfWJWns`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1509) | Authored syntax | `BaseConcept`<br>implements `ScopeProvider` | Property `visibility` `Visibility`<br>Property `isPackageImport` `boolean`<br>Child `referent` `QualifiedName[1]`<br>Alias `import` | [`7tDI0mOvOBz`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4687) |
| `NamespaceDeclaration`<br>[`6OepWIVJVXP`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1450) | Syntax part | `BaseConcept`<br>implements `ScopeProvider` | Child `namespace` `QualifiedName[1]`<br>Alias `namespace` | [`6sZBH0rRdza`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4877) |
| `NamespaceDefinition`<br>[`2SMO68r$0GW`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L198) | Abstract base | `NamespaceMember`<br>implements `ScopeProvider` | Child `ownedMember` `NamespaceMember[0..*]` | — |
| `NamespaceMember`<br>[`2SMO68r$0GM`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L167) | Abstract base | `BaseConcept`<br>implements `AlfNamedConcept`<br>implements `DocumentedElement` | Property `visibility` `Visibility`<br>Property `isStub` `boolean`<br>Child `stereotypeAnnotation` `StereotypeAnnotation[0..*]` | — |
| `PackageDefinition`<br>[`7bDXsfCi5L0`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1402) | Authored syntax | `NamespaceDefinition`<br>implements `ICanHaveEmptyLineNamespaceMember` | Alias `package` | [`46wqe1xgFgZ`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3727) |
| `SupportedStereotypes`<br>[`1KdBIfWTSLt`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1556) | Value choices | — | `primitive`<br>`external`<br>`ModelLibrary`<br>`Create`<br>`Destroy` | — |
| `Unit`<br>[`6OepWIVJVYV`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1468) | Compilation unit root | `BaseConcept`<br>implements `INamedConcept`<br>implements `ITestCase` | Child `namespaceDeclaration` `NamespaceDeclaration[0..1]`<br>Child `namespaceDefinition` `NamespaceDefinition[1]`<br>Child `imports` `ImportDeclaration[0..*]`<br>Property `decoupleVirtualPackage` `boolean` | [`2HakVwV1Vt0`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L293) |
| `Visibility`<br>[`6OepWIVA92D`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1428) | Value choices | — | `public` (declared default)<br>`protected`<br>`package`<br>`private` | — |

## units.annotation

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `AlfSupportedStereotypeName`<br>[`1_2cgM8_TK2`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1929) | Syntax part | `StereotypeName` | Property `stereotype` `SupportedStereotypes`<br>Alias `ALF supported stereotype` | [`2jVOGaCWDwP`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L6920) |
| `CustomStereotypeName`<br>[`1_2cgM8_ViH`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1955) | Syntax part | `StereotypeName`<br>implements `INamedConcept` | Alias `custom stereotype` | [`2SV$eY85rMw`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3747) |
| `PredefinedStereotypes`<br>[`37zNn5KVuI3`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2076) | Annotation catalog root | `BaseConcept`<br>implements `INamedConcept` | Child `definitions` `PredefinedStereotypeDefinition[0..*]`<br>Alias `predefined stereotypes` | [`5jkMFwwLkRt`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.annotationSandbox.mps#L45) |
| `QualifiedNameStereotypeName`<br>[`1_2cgM8_Vi_`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1941) | Syntax part | `StereotypeName` | Child `qualifiedName` `QualifiedName[1]`<br>Alias `qualified stereotype` | — |
| `StereotypeAnnotation`<br>[`1KdBIfWTSLq`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1536) | Authored syntax | `BaseConcept` | Child `stereotypeName` `StereotypeName[1]`<br>Child `taggedValues` `TaggedValueList[0..1]`<br>Alias `@` | [`2SV$eY85rLA`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3746) |
| `StereotypeName`<br>[`1_2cgM8_TK1`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1922) | Abstract base | `BaseConcept` | — | — |

## units.annotation.predefined

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `PredefinedStereotypeDefinition`<br>[`37zNn5KVxwQ`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2119) | Annotation catalog entry | `BaseConcept`<br>implements `INamedConcept` | Alias `predefined stereotype` | [`5jkMFwwLkRu`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.annotationSandbox.mps#L47) |
| `PredefinedStereotypeName`<br>[`37zNn5KVuAN`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2060) | Syntax part | `StereotypeName`<br>implements `INamedConcept` | Reference `ref` `PredefinedStereotypeDefinition[1]`<br>Alias `predefined stereotype` | [`5jkMFwx0sq8`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.annotationSandbox.mps#L56) |

## units.annotation.taggedvalues

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `TaggedValue`<br>[`5jkMFwwfPkB`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2165) | Syntax part | `SyntaxElement`<br>implements `INamedConcept` | Child `expression` `LiteralExpression[1]`<br>Alias `tagged value` | [`5jkMFwx0spW`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.annotationSandbox.mps#L60) |
| `TaggedValueList`<br>[`5jkMFwwfPkA`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2151) | Syntax part | `SyntaxElement` | Child `values` `TaggedValue[0..*]`<br>Alias `tagged values` | [`5jkMFwx0spV`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.annotationSandbox.mps#L59) |

## units.classifiers

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `ActivityDefinition`<br>[`2SMO68r$0GL`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L142) | Authored syntax | `ClassifierDefinition`<br>implements `IHasReturnParameter`<br>implements `IMainClass`<br>implements `ITestCase`<br>implements `ITestMethod` | Child `body` `Block[0..1]`<br>Alias `activity` | [`2HakVwV1Vt4`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L294) |
| `ClassDefinition`<br>[`2HeY20H4nQy`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1822) | Authored syntax | `ClassifierDefinition`<br>implements `ITypeDefinition`<br>implements `ICanHaveEmptyLineNamespaceMember`<br>implements `ITestCase`<br>implements `IClassLikeClassifierDefinition` | Alias `class` | [`2SV$eY85rA2`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3730) |
| `ClassifierDefinition`<br>[`2SMO68r$0GZ`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L215) | Abstract base | `NamespaceDefinition`<br>implements `ICanBeAbstract` | Child `templateParameters` `ClassifierTemplateParameter[0..*]`<br>Child `specializations` `QualifiedName[0..*]` | — |
| `DataTypeDefinition`<br>[`1KdBIfX5Okr`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1581) | Authored syntax | `ClassifierDefinition`<br>implements `ITypeDefinition`<br>implements `ICanHaveEmptyLineNamespaceMember`<br>implements `IClassLikeClassifierDefinition` | Alias `datatype` | [`5jkMFwxGbNe`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4121) |
| `EnumerationDefinition`<br>[`3_puicMj8j7`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2129) | Authored syntax | `ClassifierDefinition`<br>implements `ITypeDefinition` | Alias `enum` | [`5jkMFwyygyB`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4112) |
| `EnumerationLiteralName`<br>[`3_puicMjdEb`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2139) | Syntax part | `NamespaceMember` | Alias `enum literal` | [`5jkMFwyygF1`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4114) |
| `FormalParameter`<br>[`1KdBIfXOvM_`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1739) | Syntax part | `TypedElementDefinition` | Property `direction` `ParameterDirection`<br>Property `isReference` `boolean`<br>Property `isConst` `boolean` | [`7lsupuWlDME`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3736) |
| `IClassLikeClassifierDefinition`<br>[`5jkMFwxRsM2`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2182) | Interface contract | — | — | — |
| `ITypeDefinition`<br>[`3pX5J2Sf3Wu`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1977) | Interface contract | extends `AlfNamedConcept` | — | — |
| `ParameterDirection`<br>[`1KdBIfXPktv`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1766) | Value choices | — | `in`<br>`out`<br>`inout`<br>`return` | — |

## units.classifiers.templates

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `ClassifierTemplateParameter`<br>[`2SV$eY8tB1O`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2003) | Syntax part | `ClassifierDefinition` | — | [`2SV$eY8xbA$`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/alfStandardModelLibrary.mps#L643) |

## units.common

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `ICanBeAbstract`<br>[`75cQW_tm8S5`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1901) | Interface contract | — | Property `isAbstract` `boolean` | — |
| `IHasReturnParameter`<br>[`75cQW_toIc6`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1911) | Interface contract | — | Child `returnParameter` `FormalParameter[0..1]` | — |

## units.features

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `IFeature`<br>[`3m3bKNZ_Ved`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1972) | Interface contract | — | — | — |

## units.features.attributes

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `AttributeDefinition`<br>[`2HeY20H6tuG`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1873) | Authored syntax | `PropertyDefinition`<br>implements `IFeature` | Child `initializerExpression` `Expression[0..1]`<br>Alias `attribute` | [`5k6WBrra2aD`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3832) |

## units.features.operations

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `OperationDefinition`<br>[`2HeY20H4nQA`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1841) | Authored syntax | `NamespaceDefinition`<br>implements `ICanBeAbstract`<br>implements `IHasReturnParameter`<br>implements `IFeature`<br>implements `ITestMethod` | Child `body` `Block[0..1]`<br>Child `redefinitionClauses` `QualifiedName[0..*]`<br>Alias `operation` | [`7lsupuWlDMf`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3733) |

## units.features.properties

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `PropertyDefinition`<br>[`2HeY20H6x$5`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1889) | Abstract base | `TypedElementDefinition` | Property `isComposite` `boolean` | — |

## units.features.properties.typedElementDefinition

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `AdHocTypedElementDefinition`<br>[`4D6i1lAC2_1`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2039) | Type-system helper | `TypedElementDefinition` | — | — |
| `EmptyMultiplicityRange`<br>[`1KdBIfXLfKR`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1685) | Syntax part | `BaseConcept`<br>implements `MultiplictyRange` | Alias `[]` | [`7GHN9f_nrWd`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.sandbox.mps#L304) |
| `MultiplictyRange`<br>[`1KdBIfXLfIO`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1680) | Interface contract | — | — | — |
| `NonUniqueFlag`<br>[`5rdMfD7yu81`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1802) | Syntax part | `BaseConcept`<br>implements `OrderingAndUniqnessFlag` | Alias `nonunique` | — |
| `OnesidedMultiplicityRange`<br>[`1KdBIfXLfR5`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1696) | Syntax part | `BaseConcept`<br>implements `MultiplictyRange` | Child `upperBound` `LiteralExpression[1]`<br>Alias `[` | [`5jkMFwxG8PW`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4024) |
| `OrderedFlag`<br>[`5rdMfD7ytWJ`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1792) | Syntax part | `BaseConcept`<br>implements `OrderingAndUniqnessFlag` | Alias `ordered` | — |
| `OrderingAndUniqnessFlag`<br>[`5rdMfD7ytV2`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1787) | Interface contract | — | — | — |
| `SequenceFlag`<br>[`5rdMfD7yuh4`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1812) | Syntax part | `BaseConcept`<br>implements `OrderingAndUniqnessFlag` | Alias `sequence` | [`6sZBH0s2jqp`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4727) |
| `TwosidedMultiplicityRange`<br>[`1KdBIfXLj3I`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1714) | Syntax part | `BaseConcept`<br>implements `MultiplictyRange` | Child `lowerBound` `LiteralExpression[1]`<br>Child `upperBound` `LiteralExpression[1]`<br>Alias `[..]` | [`RZKkt7wE8j`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4830) |
| `TypedElementDefinition`<br>[`1KdBIfXLcw$`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1626) | Abstract base | `NamespaceMember` | Child `typeName` `TypeName[1]`<br>Child `_multiplicityRange` `MultiplictyRange[0..1]`<br>Child `_orderingAndUniqueness` `OrderingAndUniqnessFlag[0..1]`<br>Property `lowerBound` `string`<br>Property `upperBound` `string`<br>Property `isOrdered` `boolean`<br>Property `isNonunique` `boolean`<br>Property `forceOptional` `boolean` | — |

## units.util

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `EmptyLineNamespaceMember`<br>[`31Th1WS4yT2`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1985) | Editor formatting | `NamespaceMember` | Child `comment` `LexicalComment[0..1]`<br>Alias `empty line` | [`31Th1WS5zTk`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3786) |
| `ICanHaveEmptyLineNamespaceMember`<br>[`2SV$eY8gJiu`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1998) | Interface contract | — | — | — |
| `IsTestSourceAttribute`<br>[`45CbWX$YivZ`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2319) | Test metadata | `NodeAttribute` | Attribute `isTestSource` on `BaseConcept` (multiple allowed)<br>Alias `isTestSource` | — |

## statements

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `Block`<br>[`2SMO68r$0y0`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L124) | Syntax part | `BaseConcept`<br>implements `ScopeProvider` | Child `statements` `SyntaxElement[0..*]`<br>Alias `{` | [`2HakVwV1Vt5`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L298) |
| `BlockStatement`<br>[`6cBsaQxA5m5`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L639) | Authored syntax | `Statement` | Child `block` `Block[1]`<br>Alias `{` | [`3LigvclY9s$`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.sandbox.mps#L221) |
| `BreakStatement`<br>[`6cBsaQx_cem`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L619) | Authored syntax | `Statement` | Alias `break` | [`2HakVwV1UkU`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L2010) |
| `DoStatement`<br>[`6cBsaQx$jop`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L598) | Authored syntax | `Statement` | Child `condition` `Expression[1]`<br>Child `body` `Block[1]`<br>Alias `do` | [`2HakVwV1Use`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L1768) |
| `EmptyStatement`<br>[`2SMO68r_3Qs`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L239) | Authored syntax | `Statement` | Alias `;` | — |
| `ExpressionStatement`<br>[`2kuSLC0kNKj`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L335) | Authored syntax | `Statement` | Child `expression` `Expression[1]` | [`2HakVwV1Vth`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L325) |
| `LocalNameDeclarationStatement`<br>[`6cBsaQxe3SA`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L480) | Authored syntax | `Statement`<br>implements `AlfNamedConcept`<br>implements `IHasMultiplicity` | Property `inferType` `boolean`<br>Property `isReference` `boolean`<br>Child `expression` `Expression[1]`<br>Child `typeName` `TypeName[1]`<br>Alias `let` | [`2HakVwV1Vt6`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L299) |
| `ReturnStatement`<br>[`6cBsaQx_LTk`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L626) | Authored syntax | `Statement` | Child `expression` `Expression[0..1]`<br>Alias `return` | [`5k6WBrra2hc`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3791) |
| `Statement`<br>[`2SMO68r$0w3`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L114) | Abstract base | `SyntaxElement`<br>implements `DocumentedElement` | — | — |
| `WhileStatement`<br>[`6cBsaQxzFlf`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L577) | Authored syntax | `Statement` | Child `condition` `Expression[1]`<br>Child `body` `Block[1]`<br>Alias `while` | [`2HakVwV1Vta`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L310) |

## statements.for

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `ForStatement`<br>[`6cBsaQxChVb`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L653) | Authored syntax | `Statement`<br>implements `ScopeProvider` | Child `variableDefinitions` `LoopVariableDefinition[1..*]`<br>Child `body` `Block[1]`<br>Alias `for` | [`2HakVwV1UU6`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L1694) |
| `InferredTypeLoopVariableDefinition`<br>[`6cBsaQxChVf`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L687) | Syntax part | `LoopVariableDefinition` | Child `expression` `Expression[1]` | — |
| `LoopVariableDefinition`<br>[`6cBsaQxChVc`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L677) | Abstract base | `SyntaxElement`<br>implements `AlfNamedConcept` | — | — |
| `RangeLoopVariableDefinition`<br>[`6cBsaQxChW2`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L700) | Syntax part | `LoopVariableDefinition` | Child `expression1` `Expression[1]`<br>Child `expression2` `Expression[1]` | [`2HakVwV1UU7`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L1695) |
| `TypedLoopVariableDefinition`<br>[`6cBsaQxChXm`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L720) | Syntax part | `LoopVariableDefinition` | Child `expression` `Expression[1]`<br>Child `typeName` `TypeName[1]` | [`US4hCmlYY7`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L5038) |

## statements.if

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `ConcurrentClause`<br>[`6cBsaQxgWyP`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L563) | Syntax part | `BaseConcept` | Child `clauses` `NonFinalClause[1..*]` | [`4xJPu9gkXhA`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L900) |
| `IfStatement`<br>[`6cBsaQxgGNc`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L523) | Authored syntax | `Statement` | Child `nonFinalClauses` `ConcurrentClause[1..*]`<br>Child `finalClause` `Block[0..1]`<br>Alias `if` | [`4xJPu9gkXh$`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L899) |
| `NonFinalClause`<br>[`6cBsaQxgGNd`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L543) | Syntax part | `BaseConcept` | Child `condition` `Expression[1]`<br>Child `body` `Block[1]` | [`4xJPu9gkXhC`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L901) |

## expressions

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `Expression`<br>[`2kuSLC0kNK2`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L307) | Abstract base | `SyntaxElement` | — | — |

## expressions.assignment

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `AssigmentOperator`<br>[`6cBsaQygTbL`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1124) | Value choices | — | `SimpleAssignment` `=` (declared default)<br>`PlusCompoundAssignment` `+=`<br>`MinusCompoundAssignment` `-=`<br>`MultiplicationCompoundAssignment` `*=`<br>`ModuloCompoundAssignment` `%=`<br>`DivisionCompoundAssignment` `/=`<br>`AndCompoundAssignment` `&=`<br>`OrCompoundAssignment` `\|=`<br>`XorCompoundAssignment` `^=`<br>`LeftShiftCompoundAssigment` `<<=`<br>`SignedRightShiftCompoundAssigment` `>>=`<br>`UnsignedRightShiftCompoundAssignment` `>>>=` | — |
| `Assignment_FeatureLeftHandSide`<br>[`6cBsaQybPpv`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1084) | Syntax part | `Assignment_LeftHandSide` | Child `feature` `FeatureReference[1]` | [`5k6WBrra28n`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3774) |
| `Assignment_LeftHandSide`<br>[`6cBsaQybPpu`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1077) | Abstract base | `BaseConcept` | — | — |
| `Assignment_NameLeftHandSide`<br>[`6cBsaQybPpI`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1097) | Syntax part | `Assignment_LeftHandSide` | Child `target` `QualifiedName[1]` | [`2HakVwV1Vtj`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L327) |
| `Assignment_ParenthesizedLeftHandSide`<br>[`6cBsaQycCYZ`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1110) | Syntax part | `Assignment_LeftHandSide` | Child `inner` `Assignment_LeftHandSide[1]`<br>Alias `(` | [`4Vswoj0GfS1`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.sandbox2.mps#L199) |
| `AssignmentExpression`<br>[`6cBsaQybPie`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1052) | Authored syntax | `Expression` | Child `leftHandSide` `Assignment_LeftHandSide[1]`<br>Child `rightHandSide` `Expression[1]`<br>Property `operator` `AssigmentOperator` | [`2HakVwV1Vti`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L326) |

## expressions.binary

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `ArithmeticExpression`<br>[`6cBsaQylkJk`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1211) | Authored syntax | `BinaryExpression` | Property `operator` `ArithmeticOperator` | [`2HakVwV1Vtm`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L334) |
| `ArithmeticOperator`<br>[`6cBsaQylkJl`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1222) | Value choices | — | `MultiplicationOperator` `*`<br>`DivisionOperator` `/`<br>`ModuloOperator` `%`<br>`PlusOperator` `+`<br>`MinusOperator` `-` | — |
| `BinaryExpression`<br>[`6cBsaQylkIo`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1190) | Abstract base | `Expression` | Child `operand1` `Expression[1]`<br>Child `operand2` `Expression[1]` | — |
| `ConditionalLogicalExpression`<br>[`6cBsaQyo9wy`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1391) | Authored syntax | `BinaryExpression` | Property `operator` `ConditionalLogicalOperator` | [`2HakVwV1VQ_`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3421) |
| `ConditionalLogicalOperator`<br>[`6cBsaQyo9wt`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1376) | Value choices | — | `ConditionalAnd` `&&`<br>`ConditionalOr` `\|\|` | — |
| `EqualityExpression`<br>[`6cBsaQyn5Yc`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1334) | Authored syntax | `BinaryExpression` | Property `operator` `EqualityOperator` | [`4xJPu9gkXmD`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L902) |
| `EqualityOperator`<br>[`6cBsaQyn5Y7`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1319) | Value choices | — | `EqualTo` `==`<br>`NotEqualTo` `!=` | — |
| `LogicalExpression`<br>[`6cBsaQynBvW`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1365) | Authored syntax | `BinaryExpression` | Property `operator` `LogicalOperator` | [`2HakVwV1VOC`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3137) |
| `LogicalOperator`<br>[`6cBsaQynBvN`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1345) | Value choices | — | `And` `&`<br>`InclusiveOr` `\|`<br>`ExlusiveOr` `^` | — |
| `NullCoalescingExpression`<br>[`2SUSvesnB$R`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2053) | Authored syntax | `BinaryExpression` | Alias `??` | [`2SUSvesq7zy`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L5298) |
| `RelationalExpression`<br>[`6cBsaQym$Ve`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1308) | Authored syntax | `BinaryExpression` | Property `operator` `RelationalOperator` | [`2HakVwV1Vtb`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L311) |
| `RelationalOperator`<br>[`6cBsaQymy$q`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1283) | Value choices | — | `LessThan` `<`<br>`GreaterThen` `>`<br>`LessThanOrEqual` `<=`<br>`GreatherThanOrEqual` `>=` | — |
| `ShiftExpression`<br>[`6cBsaQylUEj`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1252) | Authored syntax | `BinaryExpression` | Property `operator` `ShiftOperator` | [`2HakVwV1VIV`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L2250) |
| `ShiftOperator`<br>[`6cBsaQylUEk`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1263) | Value choices | — | `LeftShift` `<<`<br>`SignedRightShift` `>>`<br>`UnsignedRightShift` `>>>` | — |

## expressions.names

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `AnyTypeName`<br>[`1KdBIfXINXy`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1616) | Syntax part | `SyntaxElement`<br>implements `TypeName` | Alias `any` | [`4SovtwKRbt7`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L6711) |
| `IHasMultiplicity`<br>[`5jkMFwCz7PH`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2212) | Interface contract | — | Property `hasMultiplicity` `boolean` | — |
| `NameBinding`<br>[`2kuSLC0oTxk`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L396) | Syntax part | `SyntaxElement` | Reference `nameRef` `AlfNamedConcept[1]`<br>Child `templateBinding` `TemplateBinding[0..1]` | [`2HakVwV22eq`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L305) |
| `QualifiedName`<br>[`2kuSLC0oTxh`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L370) | Syntax part | `SyntaxElement`<br>implements `ScopeProvider`<br>implements `ExtendOrExpression` | Child `names` `NameReference[0..*]`<br>Child `nameBinding` `NameBinding[0..*]` | [`2HakVwV1Vtd`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L314) |
| `QualifiedTypeName`<br>[`1KdBIfXINNb`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1607) | Syntax part | `QualifiedName`<br>implements `TypeName` | — | [`2HakVwV22eo`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L304) |
| `TypeName`<br>[`1KdBIfXINz6`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1597) | Interface contract | — | Property `isAny` `boolean` | — |

## expressions.names._depr

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `NameReference`<br>[`7qCenb1KL$4`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1412) | Legacy name reference | `BaseConcept` | Reference `target` `AlfNamedConcept[1]` | — |

## expressions.names.template

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `PositionalTemplateBinding`<br>[`4xrdFydVgSk`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2305) | Syntax part | `TemplateBinding` | Child `argumentName` `QualifiedName[1..*]`<br>Alias `<T>` | [`6Nin$ih8SAe`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L6807) |
| `TemplateBinding`<br>[`4xrdFydVgSh`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2298) | Abstract base | `SyntaxElement` | — | — |

## expressions.other

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `ConditionalTestExpression`<br>[`20D8auLbZ4Q`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2336) | Authored syntax | `Expression` | Child `operand1` `Expression[1]`<br>Child `operand2` `Expression[1]`<br>Child `operand3` `Expression[1]`<br>Alias `?:` | [`13h_j7ZjxC_`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3607) |

## expressions.primary

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `NameExpression`<br>[`2kuSLC0pg7e`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L464) | Authored syntax | `Expression`<br>implements `PrimaryExpression` | Child `name` `QualifiedName[1]` | [`2HakVwV1Vtc`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L313) |
| `ParenthesizedExpression`<br>[`6cBsaQxI2w6`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L740) | Authored syntax | `Expression`<br>implements `PrimaryExpression` | Child `expression` `Expression[1]`<br>Alias `(` | [`2HakVwV1VIU`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L2249) |
| `PrimaryExpression`<br>[`6cBsaQxVRAv`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L938) | Interface contract | extends `ExtendOrExpression` | — | — |
| `PropertyAccessExpression`<br>[`6cBsaQxVRAH`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L946) | Authored syntax | `Expression`<br>implements `PrimaryExpression`<br>implements `IHasFeatureInvocationTarget` | Child `featureReference` `FeatureReference[1]` | [`5k6WBrra28i`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3762) |
| `ThisExpression`<br>[`2kuSLC0lpD9`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L348) | Authored syntax | `Expression`<br>implements `PrimaryExpression` | Alias `this` | [`5k6WBrra28k`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3764) |

## expressions.primary.invocation

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `BehaviorInvocationExpression`<br>[`2kuSLC0p549`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L451) | Authored syntax | `InvocationExpression` | Child `target` `QualifiedName[1]` | [`2HakVwV1Vts`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L350) |
| `ExtendOrExpression`<br>[`6sZBH0rPq57`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2033) | Interface contract | — | — | — |
| `FeatureInvocationExpression`<br>[`6cBsaQxWHjR`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L965) | Authored syntax | `InvocationExpression`<br>implements `IHasFeatureInvocationTarget` | Child `target` `FeatureInvocationTarget[1]` | [`1z1MMtqs2Fd`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3905) |
| `FeatureInvocationTarget`<br>[`6cBsaQy2Fnk`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1004) | Abstract base | — | — | — |
| `FeatureReference`<br>[`6cBsaQxWHjS`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L981) | Syntax part | `FeatureInvocationTarget`<br>implements `ScopeProvider` | Child `expression` `PrimaryExpression[1]`<br>Child `nameBinding` `NameBinding[1]` | [`5k6WBrra28j`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3763) |
| `IHasFeatureInvocationTarget`<br>[`64vLWnJke9d`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2146) | Interface contract | — | — | — |
| `InstanceCreationExpression`<br>[`6cBsaQy4_LI`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1026) | Authored syntax | `InvocationExpression` | Child `constructor` `QualifiedName[1]`<br>Alias `new` | [`46wqe1xweRu`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4176) |
| `InvocationExpression`<br>[`2kuSLC0oUio`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L414) | Abstract base | `Expression`<br>implements `PrimaryExpression` | Child `tuple` `Tuple[1]` | — |
| `PositionalTuple`<br>[`2kuSLC0oUiq`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L438) | Syntax part | `Tuple` | Child `expression` `Expression[0..*]` | [`2HakVwV1Vtv`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L356) |
| `SuperInvocationExpression`<br>[`6cBsaQy3gyT`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1010) | Authored syntax | `InvocationExpression`<br>implements `ScopeProvider` | Child `target` `QualifiedName[0..1]`<br>Alias `super` | [`5k6WBrra2yY`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3922) |
| `ThisFeatureReference`<br>[`6cBsaQxYZpm`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1965) | Syntax part | `FeatureInvocationTarget` | Alias `this` | [`3m3bKNZ_1CX`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.classSandbox.mps#L207) |
| `Tuple`<br>[`2kuSLC0oUip`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L431) | Abstract base | `SyntaxElement` | — | — |

## expressions.primary.invocation.sequence

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `SequenceAccessExpression`<br>[`6LCMmpRdR$2`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2243) | Authored syntax | `Expression` | Child `primary` `PrimaryExpression[1]`<br>Child `index` `Expression[1]`<br>Property `unsafe` `boolean`<br>Alias `SequenceAccessExpression` | [`6LCMmpRk2TK`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L6492) |
| `SequenceConstructionExpression`<br>[`5jkMFwCz6_T`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2187) | Authored syntax | `Expression`<br>implements `ScopeProvider`<br>implements `IHasMultiplicity` | Child `typeName` `QualifiedName[0..1]`<br>Child `elements` `SequenceElements[0..1]`<br>Alias `SequenceConstructionExpression` | [`5jkMFwE71gl`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L6336) |
| `SequenceElements`<br>[`5jkMFwCzbjU`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2222) | Abstract base | `SyntaxElement` | — | — |
| `SequenceExpressionList`<br>[`5jkMFwCzbk1`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2229) | Syntax part | `SequenceElements` | Child `expression` `Expression[0..*]`<br>Alias `sequence expression list` | [`5jkMFwE71kV`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L6343) |
| `SequenceOperationExpression`<br>[`6sZBH0rPpO$`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2009) | Authored syntax | `InvocationExpression`<br>implements `ScopeProvider` | Child `primary` `ExtendOrExpression[1]`<br>Child `operation` `QualifiedName[1]`<br>Alias `SequenceOperationExpression` | [`5jkMFwxG8XR`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4084) |

## expressions.primary.literal

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `BinaryLiteral`<br>[`6cBsaQxV_4W`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L914) | Literal validation | — | Pattern `[0-1_]*` | — |
| `BinaryLiteralExpression`<br>[`6cBsaQxLp7a`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L830) | Authored syntax | `NaturalLiteralExpression` | Property `valueText` `BinaryLiteral`<br>Alias `0b` | [`2HakVwV1XqS`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L768) |
| `BooleanLiteralExpression`<br>[`2kuSLC0kNK4`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L324) | Authored syntax | `LiteralExpression` | Property `value` `boolean` | [`2HakVwV1XPL`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L436) |
| `DecimalLiteral`<br>[`6cBsaQxVCql`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L920) | Literal validation | — | Pattern `[0-9_]*` | — |
| `DecimalLiteralExpression`<br>[`6cBsaQxKOaW`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L819) | Authored syntax | `NaturalLiteralExpression` | Property `valueText` `DecimalLiteral` | [`2HakVwV1Vt7`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L301) |
| `HexadecimalLiteral`<br>[`6cBsaQxVJhi`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L932) | Literal validation | — | Pattern `[0-9A-F_]*` | — |
| `HexadecimalLiteralExpression`<br>[`6cBsaQxMzfK`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L856) | Authored syntax | `NaturalLiteralExpression` | Property `valueText` `HexadecimalLiteral`<br>Alias `0x` | [`2HakVwV1Xrb`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L809) |
| `LiteralExpression`<br>[`2kuSLC0kNK3`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L314) | Abstract base | `Expression`<br>implements `PrimaryExpression` | — | — |
| `MultiLineStringLiteralExpression`<br>[`6RKU0s8QXra`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2272) | Authored syntax | `LiteralExpression` | Child `content` `StringLiteralExpression[1..*]`<br>Property `newLineSeparator` `string`<br>Alias `"""` | [`6RKU0s8ZaHY`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L941) |
| `NaturalLiteralExpression`<br>[`6cBsaQxKO4O`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L812) | Abstract base | `LiteralExpression` | — | — |
| `NullExpression`<br>[`74z8RZk6PrV`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2046) | Authored syntax | `LiteralExpression` | Alias `null` | [`6CIUUG_txKB`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L5583) |
| `OctalLiteral`<br>[`6cBsaQxVFPz`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L926) | Literal validation | — | Pattern `[0-7_]*` | — |
| `OctalLiteralExpression`<br>[`6cBsaQxLYgA`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L843) | Authored syntax | `NaturalLiteralExpression` | Property `valueText` `OctalLiteral`<br>Alias `0o` | [`2HakVwV1Xrs`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L850) |
| `RealLiteral_ExponentPart`<br>[`6cBsaQyaYz$`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1046) | Literal validation | — | Pattern `-?[1-9][0-9]*` | — |
| `RealLiteral_FractionalPart`<br>[`6cBsaQxTO6c`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L908) | Literal validation | — | Pattern `[0-9]*` | — |
| `RealLiteral_IntegerPart`<br>[`6cBsaQy56s8`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1040) | Literal validation | — | Pattern `[1-9]?[0-9]*` | — |
| `RealLiteralExpression`<br>[`6cBsaQxTozH`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L877) | Authored syntax | `LiteralExpression` | Property `integerPart` `RealLiteral_IntegerPart`<br>Property `fractionalPart` `RealLiteral_FractionalPart`<br>Property `exponent` `RealLiteral_ExponentPart`<br>Property `showFractionalPart` `boolean`<br>Property `showExponent` `boolean` | [`7z3b8JROBKT`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.testingSandbox.mps#L534) |
| `StringLiteralExpression`<br>[`2kuSLC0lUpG`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L358) | Authored syntax | `LiteralExpression` | Property `value` `string`<br>Alias `"` | [`2HakVwV1VtI`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L391) |
| `UnboundedValueLiteralExpression`<br>[`6cBsaQxSYjy`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L869) | Authored syntax | `LiteralExpression` | Alias `*` | [`5jkMFwxG8Qv`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4025) |

## expressions.unary

| Declaration and source ID | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| `BitStringUnaryExpression`<br>[`6cBsaQxIPPg`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L778) | Authored syntax | `UnaryExpression` | Alias `~` | [`2HakVwV1XQo`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L514) |
| `BooleanUnaryExpression`<br>[`6cBsaQxIwp5`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L771) | Authored syntax | `UnaryExpression` | Alias `!` | [`2HakVwV1XPY`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L461) |
| `CastExpression`<br>[`6cBsaQxIPPj`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L799) | Authored syntax | `UnaryExpression` | Child `typeName` `TypeName[1]` | [`2HakVwV1XQl`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L513) |
| `NumericUnaryExpression_Minus`<br>[`6cBsaQxIPPi`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L792) | Authored syntax | `UnaryExpression` | Alias `-` | [`2HakVwV1XQT`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L593) |
| `NumericUnaryExpression_Plus`<br>[`6cBsaQxIPPh`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L785) | Authored syntax | `UnaryExpression` | Alias `+` | [`2HakVwV1XQF`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L561) |
| `UnaryExpression`<br>[`6cBsaQxIpev`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L757) | Abstract base | `Expression` | Child `operand` `Expression[1]` | — |
