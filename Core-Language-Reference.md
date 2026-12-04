# Core ALFI structure reference

The core `alfi` language declares 99 concrete concepts, 20 abstract concepts, 15 interfaces, 10 enumerations and 7 constrained literal datatypes. A model can have two kinds of ALFI root. A `Unit` owns one namespace definition and may carry imports and a containing namespace. A `PredefinedStereotypes` root defines reusable annotation names. [Core structure model](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps)

## Reading the declarations

Each row gives the members declared on that type. Follow the superclass and interfaces to find inherited members. For example, an activity gets `ownedMember` from `NamespaceDefinition`, `name` through `NamespaceMember` and `AlfNamedConcept`, and `returnParameter` through `IHasReturnParameter`. Parameters belong in `ownedMember`, while the return parameter uses its own role.

A **property** stores a scalar or enumerated value. A **child** is contained by its owner. A **reference** points to a separate node. The four link cardinalities are `[1]`, `[0..1]`, `[0..*]` and `[1..*]`. A classifier or interface named in a base column can come from MPS itself, for example `BaseConcept`, `ScopeProvider` or `ITestCase`. An alias is the string recorded in the structure declaration. The editor defines the complete presentation.

The **use** column distinguishes authored syntax and syntax parts, shared bases and contracts, enumerated choices, literal validation, project metadata, editor helpers, internal types and legacy declarations. Each declaration link opens its exact XML line. Example links point to persisted instances in the test models, sandboxes or standard library.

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

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`DocumentedElement`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L259) | Interface contract | — | Child `documentation` `DocumentedElementCommentContent[0..1]` | — |
| [`DocumentedElementCommentContent`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L295) | Documentation content | `BaseConcept` | Child `documentationLines` `Line[1..*]` | [SequenceHolder](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4805) |
| [`SyntaxElement`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L290) | Shared base / blank editor cell | `BaseConcept` | — | [UnaryExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L433) |

## lexical

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`AlfNamedConcept`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L103) | Interface contract | extends `INamedConcept`<br>extends `IResolveInfo` | — | — |

## lexical.comments

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`EndOfLineComment`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L246) | Authored syntax | `LexicalComment` | Child `commentText` `Line[0..1]`<br>Alias `//` | [UnaryExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L426) |
| [`InLineComment`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L269) | Authored syntax | `LexicalComment` | Child `commentText` `Line[0..*]`<br>Alias `/*` | [TestA](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.sandbox3.mps#L153) |
| [`LexicalComment`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L283) | Abstract base | `SyntaxElement` | — | — |

## units

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`ImportDeclaration`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1509) | Authored syntax | `BaseConcept`<br>implements `ScopeProvider` | Property `visibility` `Visibility`<br>Property `isPackageImport` `boolean`<br>Child `referent` `QualifiedName[1]`<br>Alias `import` | [CarsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4687) |
| [`NamespaceDeclaration`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1450) | Syntax part | `BaseConcept`<br>implements `ScopeProvider` | Child `namespace` `QualifiedName[1]`<br>Alias `namespace` | [SequenceHolder](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4877) |
| [`NamespaceDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L198) | Abstract base | `NamespaceMember`<br>implements `ScopeProvider` | Child `ownedMember` `NamespaceMember[0..*]` | — |
| [`NamespaceMember`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L167) | Abstract base | `BaseConcept`<br>implements `AlfNamedConcept`<br>implements `DocumentedElement` | Property `visibility` `Visibility`<br>Property `isStub` `boolean`<br>Child `stereotypeAnnotation` `StereotypeAnnotation[0..*]` | — |
| [`PackageDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1402) | Authored syntax | `NamespaceDefinition`<br>implements `ICanHaveEmptyLineNamespaceMember` | Alias `package` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3727) |
| [`SupportedStereotypes`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1556) | Value choices | — | `primitive`<br>`external`<br>`ModelLibrary`<br>`Create`<br>`Destroy` | — |
| [`Unit`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1468) | Compilation unit root | `BaseConcept`<br>implements `INamedConcept`<br>implements `ITestCase` | Child `namespaceDeclaration` `NamespaceDeclaration[0..1]`<br>Child `namespaceDefinition` `NamespaceDefinition[1]`<br>Child `imports` `ImportDeclaration[0..*]`<br>Property `decoupleVirtualPackage` `boolean` | [WhileStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L293) |
| [`Visibility`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1428) | Value choices | — | `public` (declared default)<br>`protected`<br>`package`<br>`private` | — |

## units.annotation

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`AlfSupportedStereotypeName`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1929) | Syntax part | `StereotypeName` | Property `stereotype` `SupportedStereotypes`<br>Alias `ALF supported stereotype` | [SeqRow](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L6920) |
| [`CustomStereotypeName`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1955) | Syntax part | `StereotypeName`<br>implements `INamedConcept` | Alias `custom stereotype` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3747) |
| [`PredefinedStereotypes`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2076) | Annotation catalog root | `BaseConcept`<br>implements `INamedConcept` | Child `definitions` `PredefinedStereotypeDefinition[0..*]`<br>Alias `predefined stereotypes` | [MyStereotypes](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.annotationSandbox.mps#L45) |
| [`QualifiedNameStereotypeName`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1941) | Syntax part | `StereotypeName` | Child `qualifiedName` `QualifiedName[1]`<br>Alias `qualified stereotype` | — |
| [`StereotypeAnnotation`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1536) | Authored syntax | `BaseConcept` | Child `stereotypeName` `StereotypeName[1]`<br>Child `taggedValues` `TaggedValueList[0..1]`<br>Alias `@` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3746) |
| [`StereotypeName`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1922) | Abstract base | `BaseConcept` | — | — |

## units.annotation.predefined

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`PredefinedStereotypeDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2119) | Annotation catalog entry | `BaseConcept`<br>implements `INamedConcept` | Alias `predefined stereotype` | [MyStereotypes](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.annotationSandbox.mps#L47) |
| [`PredefinedStereotypeName`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2060) | Syntax part | `StereotypeName`<br>implements `INamedConcept` | Reference `ref` `PredefinedStereotypeDefinition[1]`<br>Alias `predefined stereotype` | [MyPackage](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.annotationSandbox.mps#L56) |

## units.annotation.taggedvalues

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`TaggedValue`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2165) | Syntax part | `SyntaxElement`<br>implements `INamedConcept` | Child `expression` `LiteralExpression[1]`<br>Alias `tagged value` | [MyPackage](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.annotationSandbox.mps#L60) |
| [`TaggedValueList`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2151) | Syntax part | `SyntaxElement` | Child `values` `TaggedValue[0..*]`<br>Alias `tagged values` | [MyPackage](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.annotationSandbox.mps#L59) |

## units.classifiers

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`ActivityDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L142) | Authored syntax | `ClassifierDefinition`<br>implements `IHasReturnParameter`<br>implements `IMainClass`<br>implements `ITestCase`<br>implements `ITestMethod` | Child `body` `Block[0..1]`<br>Alias `activity` | [WhileStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L294) |
| [`ClassDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1822) | Authored syntax | `ClassifierDefinition`<br>implements `ITypeDefinition`<br>implements `ICanHaveEmptyLineNamespaceMember`<br>implements `ITestCase`<br>implements `IClassLikeClassifierDefinition` | Alias `class` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3730) |
| [`ClassifierDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L215) | Abstract base | `NamespaceDefinition`<br>implements `ICanBeAbstract` | Child `templateParameters` `ClassifierTemplateParameter[0..*]`<br>Child `specializations` `QualifiedName[0..*]` | — |
| [`DataTypeDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1581) | Authored syntax | `ClassifierDefinition`<br>implements `ITypeDefinition`<br>implements `ICanHaveEmptyLineNamespaceMember`<br>implements `IClassLikeClassifierDefinition` | Alias `datatype` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4121) |
| [`EnumerationDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2129) | Authored syntax | `ClassifierDefinition`<br>implements `ITypeDefinition` | Alias `enum` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4112) |
| [`EnumerationLiteralName`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2139) | Syntax part | `NamespaceMember` | Alias `enum literal` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4114) |
| [`FormalParameter`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1739) | Syntax part | `TypedElementDefinition` | Property `direction` `ParameterDirection`<br>Property `isReference` `boolean`<br>Property `isConst` `boolean` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3736) |
| [`IClassLikeClassifierDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2182) | Interface contract | — | — | — |
| [`ITypeDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1977) | Interface contract | extends `AlfNamedConcept` | — | — |
| [`ParameterDirection`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1766) | Value choices | — | `in`<br>`out`<br>`inout`<br>`return` | — |

## units.classifiers.templates

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`ClassifierTemplateParameter`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2003) | Syntax part | `ClassifierDefinition` | — | [CollectionFunctions](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/alfStandardModelLibrary.mps#L643) |

## units.common

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`ICanBeAbstract`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1901) | Interface contract | — | Property `isAbstract` `boolean` | — |
| [`IHasReturnParameter`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1911) | Interface contract | — | Child `returnParameter` `FormalParameter[0..1]` | — |

## units.features

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`IFeature`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1972) | Interface contract | — | — | — |

## units.features.attributes

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`AttributeDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1873) | Authored syntax | `PropertyDefinition`<br>implements `IFeature` | Child `initializerExpression` `Expression[0..1]`<br>Alias `attribute` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3832) |

## units.features.operations

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`OperationDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1841) | Authored syntax | `NamespaceDefinition`<br>implements `ICanBeAbstract`<br>implements `IHasReturnParameter`<br>implements `IFeature`<br>implements `ITestMethod` | Child `body` `Block[0..1]`<br>Child `redefinitionClauses` `QualifiedName[0..*]`<br>Alias `operation` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3733) |

## units.features.properties

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`PropertyDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1889) | Abstract base | `TypedElementDefinition` | Property `isComposite` `boolean` | — |

## units.features.properties.typedElementDefinition

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`AdHocTypedElementDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2039) | Type-system helper | `TypedElementDefinition` | — | — |
| [`EmptyMultiplicityRange`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1685) | Syntax part | `BaseConcept`<br>implements `MultiplictyRange` | Alias `[]` | [TestVariableAndWriteLine](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.sandbox.mps#L304) |
| [`MultiplictyRange`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1680) | Interface contract | — | — | — |
| [`NonUniqueFlag`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1802) | Syntax part | `BaseConcept`<br>implements `OrderingAndUniqnessFlag` | Alias `nonunique` | — |
| [`OnesidedMultiplicityRange`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1696) | Syntax part | `BaseConcept`<br>implements `MultiplictyRange` | Child `upperBound` `LiteralExpression[1]`<br>Alias `[` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4024) |
| [`OrderedFlag`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1792) | Syntax part | `BaseConcept`<br>implements `OrderingAndUniqnessFlag` | Alias `ordered` | — |
| [`OrderingAndUniqnessFlag`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1787) | Interface contract | — | — | — |
| [`SequenceFlag`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1812) | Syntax part | `BaseConcept`<br>implements `OrderingAndUniqnessFlag` | Alias `sequence` | [SequenceHolder](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4727) |
| [`TwosidedMultiplicityRange`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1714) | Syntax part | `BaseConcept`<br>implements `MultiplictyRange` | Child `lowerBound` `LiteralExpression[1]`<br>Child `upperBound` `LiteralExpression[1]`<br>Alias `[..]` | [SequenceHolder](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4830) |
| [`TypedElementDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1626) | Abstract base | `NamespaceMember` | Child `typeName` `TypeName[1]`<br>Child `_multiplicityRange` `MultiplictyRange[0..1]`<br>Child `_orderingAndUniqueness` `OrderingAndUniqnessFlag[0..1]`<br>Property `lowerBound` `string`<br>Property `upperBound` `string`<br>Property `isOrdered` `boolean`<br>Property `isNonunique` `boolean`<br>Property `forceOptional` `boolean` | — |

## units.util

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`EmptyLineNamespaceMember`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1985) | Editor formatting | `NamespaceMember` | Child `comment` `LexicalComment[0..1]`<br>Alias `empty line` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3786) |
| [`ICanHaveEmptyLineNamespaceMember`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1998) | Interface contract | — | — | — |
| [`IsTestSourceAttribute`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2319) | Test metadata | `NodeAttribute` | Attribute `isTestSource` on `BaseConcept` (multiple allowed)<br>Alias `isTestSource` | — |

## statements

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`Block`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L124) | Syntax part | `BaseConcept`<br>implements `ScopeProvider` | Child `statements` `SyntaxElement[0..*]`<br>Alias `{` | [WhileStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L298) |
| [`BlockStatement`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L639) | Authored syntax | `Statement` | Child `block` `Block[1]`<br>Alias `{` | [TestVariableAndWriteLine](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.sandbox.mps#L221) |
| [`BreakStatement`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L619) | Authored syntax | `Statement` | Alias `break` | [BreakStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L2010) |
| [`DoStatement`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L598) | Authored syntax | `Statement` | Child `condition` `Expression[1]`<br>Child `body` `Block[1]`<br>Alias `do` | [DoStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L1768) |
| [`EmptyStatement`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L239) | Authored syntax | `Statement` | Alias `;` | — |
| [`ExpressionStatement`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L335) | Authored syntax | `Statement` | Child `expression` `Expression[1]` | [WhileStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L325) |
| [`LocalNameDeclarationStatement`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L480) | Authored syntax | `Statement`<br>implements `AlfNamedConcept`<br>implements `IHasMultiplicity` | Property `inferType` `boolean`<br>Property `isReference` `boolean`<br>Child `expression` `Expression[1]`<br>Child `typeName` `TypeName[1]`<br>Alias `let` | [WhileStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L299) |
| [`ReturnStatement`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L626) | Authored syntax | `Statement` | Child `expression` `Expression[0..1]`<br>Alias `return` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3791) |
| [`Statement`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L114) | Abstract base | `SyntaxElement`<br>implements `DocumentedElement` | — | — |
| [`WhileStatement`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L577) | Authored syntax | `Statement` | Child `condition` `Expression[1]`<br>Child `body` `Block[1]`<br>Alias `while` | [WhileStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L310) |

## statements.for

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`ForStatement`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L653) | Authored syntax | `Statement`<br>implements `ScopeProvider` | Child `variableDefinitions` `LoopVariableDefinition[1..*]`<br>Child `body` `Block[1]`<br>Alias `for` | [ForStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L1694) |
| [`InferredTypeLoopVariableDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L687) | Syntax part | `LoopVariableDefinition` | Child `expression` `Expression[1]` | — |
| [`LoopVariableDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L677) | Abstract base | `SyntaxElement`<br>implements `AlfNamedConcept` | — | — |
| [`RangeLoopVariableDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L700) | Syntax part | `LoopVariableDefinition` | Child `expression1` `Expression[1]`<br>Child `expression2` `Expression[1]` | [ForStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L1695) |
| [`TypedLoopVariableDefinition`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L720) | Syntax part | `LoopVariableDefinition` | Child `expression` `Expression[1]`<br>Child `typeName` `TypeName[1]` | [SequencesTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L5038) |

## statements.if

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`ConcurrentClause`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L563) | Syntax part | `BaseConcept` | Child `clauses` `NonFinalClause[1..*]` | [LiteralExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L900) |
| [`IfStatement`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L523) | Authored syntax | `Statement` | Child `nonFinalClauses` `ConcurrentClause[1..*]`<br>Child `finalClause` `Block[0..1]`<br>Alias `if` | [LiteralExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L899) |
| [`NonFinalClause`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L543) | Syntax part | `BaseConcept` | Child `condition` `Expression[1]`<br>Child `body` `Block[1]` | [LiteralExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L901) |

## expressions

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`Expression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L307) | Abstract base | `SyntaxElement` | — | — |

## expressions.assignment

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`AssigmentOperator`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1124) | Value choices | — | `SimpleAssignment` `=` (declared default)<br>`PlusCompoundAssignment` `+=`<br>`MinusCompoundAssignment` `-=`<br>`MultiplicationCompoundAssignment` `*=`<br>`ModuloCompoundAssignment` `%=`<br>`DivisionCompoundAssignment` `/=`<br>`AndCompoundAssignment` `&=`<br>`OrCompoundAssignment` `\|=`<br>`XorCompoundAssignment` `^=`<br>`LeftShiftCompoundAssigment` `<<=`<br>`SignedRightShiftCompoundAssigment` `>>=`<br>`UnsignedRightShiftCompoundAssignment` `>>>=` | — |
| [`Assignment_FeatureLeftHandSide`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1084) | Syntax part | `Assignment_LeftHandSide` | Child `feature` `FeatureReference[1]` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3774) |
| [`Assignment_LeftHandSide`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1077) | Abstract base | `BaseConcept` | — | — |
| [`Assignment_NameLeftHandSide`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1097) | Syntax part | `Assignment_LeftHandSide` | Child `target` `QualifiedName[1]` | [WhileStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L327) |
| [`Assignment_ParenthesizedLeftHandSide`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1110) | Syntax part | `Assignment_LeftHandSide` | Child `inner` `Assignment_LeftHandSide[1]`<br>Alias `(` | [Test1](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.sandbox2.mps#L199) |
| [`AssignmentExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1052) | Authored syntax | `Expression` | Child `leftHandSide` `Assignment_LeftHandSide[1]`<br>Child `rightHandSide` `Expression[1]`<br>Property `operator` `AssigmentOperator` | [WhileStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L326) |

## expressions.binary

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`ArithmeticExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1211) | Authored syntax | `BinaryExpression` | Property `operator` `ArithmeticOperator` | [WhileStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L334) |
| [`ArithmeticOperator`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1222) | Value choices | — | `MultiplicationOperator` `*`<br>`DivisionOperator` `/`<br>`ModuloOperator` `%`<br>`PlusOperator` `+`<br>`MinusOperator` `-` | — |
| [`BinaryExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1190) | Abstract base | `Expression` | Child `operand1` `Expression[1]`<br>Child `operand2` `Expression[1]` | — |
| [`ConditionalLogicalExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1391) | Authored syntax | `BinaryExpression` | Property `operator` `ConditionalLogicalOperator` | [BinaryExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3421) |
| [`ConditionalLogicalOperator`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1376) | Value choices | — | `ConditionalAnd` `&&`<br>`ConditionalOr` `\|\|` | — |
| [`EqualityExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1334) | Authored syntax | `BinaryExpression` | Property `operator` `EqualityOperator` | [LiteralExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L902) |
| [`EqualityOperator`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1319) | Value choices | — | `EqualTo` `==`<br>`NotEqualTo` `!=` | — |
| [`LogicalExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1365) | Authored syntax | `BinaryExpression` | Property `operator` `LogicalOperator` | [BinaryExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3137) |
| [`LogicalOperator`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1345) | Value choices | — | `And` `&`<br>`InclusiveOr` `\|`<br>`ExlusiveOr` `^` | — |
| [`NullCoalescingExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2053) | Authored syntax | `BinaryExpression` | Alias `??` | [SequencesTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L5298) |
| [`RelationalExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1308) | Authored syntax | `BinaryExpression` | Property `operator` `RelationalOperator` | [WhileStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L311) |
| [`RelationalOperator`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1283) | Value choices | — | `LessThan` `<`<br>`GreaterThen` `>`<br>`LessThanOrEqual` `<=`<br>`GreatherThanOrEqual` `>=` | — |
| [`ShiftExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1252) | Authored syntax | `BinaryExpression` | Property `operator` `ShiftOperator` | [BinaryExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L2250) |
| [`ShiftOperator`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1263) | Value choices | — | `LeftShift` `<<`<br>`SignedRightShift` `>>`<br>`UnsignedRightShift` `>>>` | — |

## expressions.names

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`AnyTypeName`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1616) | Syntax part | `SyntaxElement`<br>implements `TypeName` | Alias `any` | [SequencesTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L6711) |
| [`IHasMultiplicity`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2212) | Interface contract | — | Property `hasMultiplicity` `boolean` | — |
| [`NameBinding`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L396) | Syntax part | `SyntaxElement` | Reference `nameRef` `AlfNamedConcept[1]`<br>Child `templateBinding` `TemplateBinding[0..1]` | [WhileStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L305) |
| [`QualifiedName`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L370) | Syntax part | `SyntaxElement`<br>implements `ScopeProvider`<br>implements `ExtendOrExpression` | Child `names` `NameReference[0..*]`<br>Child `nameBinding` `NameBinding[0..*]` | [WhileStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L314) |
| [`QualifiedTypeName`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1607) | Syntax part | `QualifiedName`<br>implements `TypeName` | — | [WhileStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L304) |
| [`TypeName`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1597) | Interface contract | — | Property `isAny` `boolean` | — |

## expressions.names._depr

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`NameReference`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1412) | Legacy name reference | `BaseConcept` | Reference `target` `AlfNamedConcept[1]` | — |

## expressions.names.template

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`PositionalTemplateBinding`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2305) | Syntax part | `TemplateBinding` | Child `argumentName` `QualifiedName[1..*]`<br>Alias `<T>` | [SequencesTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L6807) |
| [`TemplateBinding`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2298) | Abstract base | `SyntaxElement` | — | — |

## expressions.other

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`ConditionalTestExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2336) | Authored syntax | `Expression` | Child `operand1` `Expression[1]`<br>Child `operand2` `Expression[1]`<br>Child `operand3` `Expression[1]`<br>Alias `?:` | [BinaryExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3607) |

## expressions.primary

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`NameExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L464) | Authored syntax | `Expression`<br>implements `PrimaryExpression` | Child `name` `QualifiedName[1]` | [WhileStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L313) |
| [`ParenthesizedExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L740) | Authored syntax | `Expression`<br>implements `PrimaryExpression` | Child `expression` `Expression[1]`<br>Alias `(` | [BinaryExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L2249) |
| [`PrimaryExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L938) | Interface contract | extends `ExtendOrExpression` | — | — |
| [`PropertyAccessExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L946) | Authored syntax | `Expression`<br>implements `PrimaryExpression`<br>implements `IHasFeatureInvocationTarget` | Child `featureReference` `FeatureReference[1]` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3762) |
| [`ThisExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L348) | Authored syntax | `Expression`<br>implements `PrimaryExpression` | Alias `this` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3764) |

## expressions.primary.invocation

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`BehaviorInvocationExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L451) | Authored syntax | `InvocationExpression` | Child `target` `QualifiedName[1]` | [WhileStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L350) |
| [`ExtendOrExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2033) | Interface contract | — | — | — |
| [`FeatureInvocationExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L965) | Authored syntax | `InvocationExpression`<br>implements `IHasFeatureInvocationTarget` | Child `target` `FeatureInvocationTarget[1]` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3905) |
| [`FeatureInvocationTarget`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1004) | Abstract base | — | — | — |
| [`FeatureReference`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L981) | Syntax part | `FeatureInvocationTarget`<br>implements `ScopeProvider` | Child `expression` `PrimaryExpression[1]`<br>Child `nameBinding` `NameBinding[1]` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3763) |
| [`IHasFeatureInvocationTarget`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2146) | Interface contract | — | — | — |
| [`InstanceCreationExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1026) | Authored syntax | `InvocationExpression` | Child `constructor` `QualifiedName[1]`<br>Alias `new` | [CarsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4176) |
| [`InvocationExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L414) | Abstract base | `Expression`<br>implements `PrimaryExpression` | Child `tuple` `Tuple[1]` | — |
| [`PositionalTuple`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L438) | Syntax part | `Tuple` | Child `expression` `Expression[0..*]` | [WhileStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L356) |
| [`SuperInvocationExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1010) | Authored syntax | `InvocationExpression`<br>implements `ScopeProvider` | Child `target` `QualifiedName[0..1]`<br>Alias `super` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L3922) |
| [`ThisFeatureReference`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1965) | Syntax part | `FeatureInvocationTarget` | Alias `this` | [InvocationDemoPackage](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.classSandbox.mps#L207) |
| [`Tuple`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L431) | Abstract base | `SyntaxElement` | — | — |

## expressions.primary.invocation.sequence

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`SequenceAccessExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2243) | Authored syntax | `Expression` | Child `primary` `PrimaryExpression[1]`<br>Child `index` `Expression[1]`<br>Property `unsafe` `boolean`<br>Alias `SequenceAccessExpression` | [SequencesTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L6492) |
| [`SequenceConstructionExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2187) | Authored syntax | `Expression`<br>implements `ScopeProvider`<br>implements `IHasMultiplicity` | Child `typeName` `QualifiedName[0..1]`<br>Child `elements` `SequenceElements[0..1]`<br>Alias `SequenceConstructionExpression` | [SequencesTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L6336) |
| [`SequenceElements`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2222) | Abstract base | `SyntaxElement` | — | — |
| [`SequenceExpressionList`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2229) | Syntax part | `SequenceElements` | Child `expression` `Expression[0..*]`<br>Alias `sequence expression list` | [SequencesTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L6343) |
| [`SequenceOperationExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2009) | Authored syntax | `InvocationExpression`<br>implements `ScopeProvider` | Child `primary` `ExtendOrExpression[1]`<br>Child `operation` `QualifiedName[1]`<br>Alias `SequenceOperationExpression` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4084) |

## expressions.primary.literal

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`BinaryLiteral`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L914) | Literal validation | — | Pattern `[0-1_]*` | — |
| [`BinaryLiteralExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L830) | Authored syntax | `NaturalLiteralExpression` | Property `valueText` `BinaryLiteral`<br>Alias `0b` | [LiteralExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L768) |
| [`BooleanLiteralExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L324) | Authored syntax | `LiteralExpression` | Property `value` `boolean` | [UnaryExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L436) |
| [`DecimalLiteral`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L920) | Literal validation | — | Pattern `[0-9_]*` | — |
| [`DecimalLiteralExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L819) | Authored syntax | `NaturalLiteralExpression` | Property `valueText` `DecimalLiteral` | [WhileStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L301) |
| [`HexadecimalLiteral`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L932) | Literal validation | — | Pattern `[0-9A-F_]*` | — |
| [`HexadecimalLiteralExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L856) | Authored syntax | `NaturalLiteralExpression` | Property `valueText` `HexadecimalLiteral`<br>Alias `0x` | [LiteralExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L809) |
| [`LiteralExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L314) | Abstract base | `Expression`<br>implements `PrimaryExpression` | — | — |
| [`MultiLineStringLiteralExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2272) | Authored syntax | `LiteralExpression` | Child `content` `StringLiteralExpression[1..*]`<br>Property `newLineSeparator` `string`<br>Alias `"""` | [LiteralExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L941) |
| [`NaturalLiteralExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L812) | Abstract base | `LiteralExpression` | — | — |
| [`NullExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L2046) | Authored syntax | `LiteralExpression` | Alias `null` | [SequencesTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L5583) |
| [`OctalLiteral`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L926) | Literal validation | — | Pattern `[0-7_]*` | — |
| [`OctalLiteralExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L843) | Authored syntax | `NaturalLiteralExpression` | Property `valueText` `OctalLiteral`<br>Alias `0o` | [LiteralExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L850) |
| [`RealLiteral_ExponentPart`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1046) | Literal validation | — | Pattern `-?[1-9][0-9]*` | — |
| [`RealLiteral_FractionalPart`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L908) | Literal validation | — | Pattern `[0-9]*` | — |
| [`RealLiteral_IntegerPart`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1040) | Literal validation | — | Pattern `[1-9]?[0-9]*` | — |
| [`RealLiteralExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L877) | Authored syntax | `LiteralExpression` | Property `integerPart` `RealLiteral_IntegerPart`<br>Property `fractionalPart` `RealLiteral_FractionalPart`<br>Property `exponent` `RealLiteral_ExponentPart`<br>Property `showFractionalPart` `boolean`<br>Property `showExponent` `boolean` | [UnboxingAssertSample](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/sandbox/models/alfi.testingSandbox.mps#L534) |
| [`StringLiteralExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L358) | Authored syntax | `LiteralExpression` | Property `value` `string`<br>Alias `"` | [WhileStatementTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L391) |
| [`UnboundedValueLiteralExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L869) | Authored syntax | `LiteralExpression` | Alias `*` | [Cars](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L4025) |

## expressions.unary

| Declaration | Use | Direct superclass and interfaces | Declared members | Example instance |
| --- | --- | --- | --- | --- |
| [`BitStringUnaryExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L778) | Authored syntax | `UnaryExpression` | Alias `~` | [UnaryExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L514) |
| [`BooleanUnaryExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L771) | Authored syntax | `UnaryExpression` | Alias `!` | [UnaryExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L461) |
| [`CastExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L799) | Authored syntax | `UnaryExpression` | Child `typeName` `TypeName[1]` | [UnaryExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L513) |
| [`NumericUnaryExpression_Minus`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L792) | Authored syntax | `UnaryExpression` | Alias `-` | [UnaryExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L593) |
| [`NumericUnaryExpression_Plus`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L785) | Authored syntax | `UnaryExpression` | Alias `+` | [UnaryExpressionsTest](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/models/alfi.compitest.mps#L561) |
| [`UnaryExpression`](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L757) | Abstract base | `Expression` | Child `operand` `Expression[1]` | — |
