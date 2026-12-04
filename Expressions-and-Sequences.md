# Expressions and sequences

ALFI stores an expression as an MPS tree. In `IntegerFunctions::ToString(car.distance)`, the outer node invokes a behavior, its positional tuple contains one argument, and that argument reads a property of the object bound to `car`. Selecting the appropriate node determines what the editor can complete and which declaration the generator sees. The examples below use the spelling of the generated Alf with whitespace normalized. [Cars activity][cars] · [Core structure reference](Core-Language-Reference)

## Literals

| Value | Examples | Representation and checks |
|---|---|---|
| Boolean | `true`, `false` | One Boolean property. |
| Natural number | `12309`, `0b10111`, `012307`, `0xA09F` | Four concepts hold decimal, binary, octal and hexadecimal digits. Their digit fields accept underscores. Hexadecimal digits use uppercase A–F. Each has inferred type `Integer`. |
| Real | `3.5`, `1.5e2` | Separate integer, fractional and exponent fields with switches for showing the latter two. At least a fractional part or exponent must be present. The checker verifies that the result parses as a double. |
| String | `"Test"`, `""` | A quoted string. A separate multiline concept holds one or more string-literal children and a separator. In the literal fixture, three lines export as `"Line1\nLine2\nLine3"`. |
| Null | `null` | Represents absence of a value. The sequence fixture uses it for an optional object and as the initializer of a many-valued local. |
| Unbounded | `*` | A literal for an unlimited value, used for example as a multiplicity upper bound. In a binary arithmetic expression the same glyph denotes multiplication. |

The octal concept has the completion alias `0o`, but its editor and generated Alf use a leading zero. The decimal checker rejects an extra leading zero, and the natural-literal checker reports digits that fail the model's integer conversion. [Literal editor][literal-editor] · [Validation][literal-check] · [Primitive type rules][literal-types] · [Generated literals][literals]

## Names, members and calls

A simple name binds to a declaration. A qualified name has an ordered list of bindings, one per segment separated by `::`. Each `NameBinding.nameRef` points to an `AlfNamedConcept`. The scope for later segments depends on the preceding segment. A binding can own positional template arguments that are themselves qualified names, as in `Map<String, String>`. The structure also retains a legacy `NameReference` list. [Binding structure][bindings] · [Scope behavior][scope] · [Template example][seq]

| Form | Example | What it selects |
|---|---|---|
| Name expression | `car`, `Car::ModelKind::Limousine` | Reads a named value, including a local or an enumeration literal. |
| Current object and property access | `this.marked`, `car.model.Name` | `this` denotes the current instance. Each dot selects a feature on the preceding expression. The checker directs feature reads through an instance and reports an operation used as a property. |
| Parenthesized expression | `(121 << 2)` | Wraps one expression and preserves its type. Use it when the intended grouping should be visible. |
| Behavior invocation | `WriteLine("ready")`, `IntegerFunctions::ToString(1)` | Calls a behavior by qualified name. |
| Feature invocation | `car.setColor("Red")` | Calls an operation on a receiver. The model also provides a dedicated `this` invocation target for a constructor call. |
| Super invocation | `super.defaultStartEngine()` | Calls an inherited implementation. The editor also permits the targetless `super(...)` constructor form. |
| Instance creation | `new Cars::Car()`, `new SeqRow(false)` | Supplies the constructor's qualified name and arguments. Distinguish the parentheses here from braces around sequence elements. |

Every invocation owns a tuple. The one concrete tuple, `PositionalTuple`, holds an ordered list of zero or more expressions. Thus `car.drive()` still has a tuple, while `new Car::Model("My Model", Car::ModelKind::Limousine)` supplies two arguments in declaration order. Core ALFI has no named-argument tuple. [Tuple editor][tuple] · [Feature checks][features] · [Cars activity][cars] · [Super call][super]

## Operators

| Family | Forms | Example or meaning |
|---|---|---|
| Unary | `!`, `~`, unary `+`, unary `-` | Boolean negation, bit-string complement, numeric sign. |
| Cast | `(Type)operand` | `(Integer)~i`. The cast owns a type name and an operand. |
| Arithmetic | `*`, `/`, `%`, `+`, `-` | `121 % 5` gives the remainder. For a string-literal left operand, the arithmetic checker offers an explicit `ToString` conversion for a non-string right operand. |
| Shift | `<<`, `>>`, `>>>` | Left shift, signed right shift, unsigned right shift. The fixture casts the shift result to `Integer`. |
| Comparison | `<`, `<=`, `>`, `>=`, `==`, `!=` | Relational and equality nodes. Examples include `5 <= 9`, `"a" != "ab"` and `rowAt1 != null`. |
| Logical | `&`, `^`, `\|` | And, exclusive or, inclusive or. The binary fixture exercises both operands as Booleans. |
| Conditional logical | `&&`, `\|\|` | Short-circuit and/or. The left operand determines whether the right operand is needed. |
| Null-coalescing | `value ?? fallback` | Uses the fallback when the left side has no value. ALFI derives the result type from the left operand, with standard single multiplicity. |
| Conditional test | `condition ? yes : no` | Selects one of two result expressions. The type rule constrains the condition to Boolean. The fixture includes nested tests. |
| Assignment | `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `\|=`, `^=`, `<<=`, `>>=`, `>>>=` | Writes the right-hand result to a name, feature or parenthesized assignment target. Compound forms combine an operation with the write. |

For example, `this.rows->at(rowIndex).marked = true` assigns a property of the retrieved object. The three left-hand-side concepts do not provide an indexed assignment such as `rows[i] = replacement`. Use a collection operation with a suitable target mapping when changing an element by position. [Assignment declarations][assign] · [Property assignment][holder] · [Unary examples][unary] · [Binary examples][binary] · [Coalescing rule][coalesce] · [Conditional rule][cond]

## Sequences and multiplicity

```alf
let names: String[] = new String[] {"A", "B"};
WriteLine(names[1] ?? "missing");
names->removeAt(1);
WriteLine(IntegerFunctions::ToString(names->size()));
```

Under Alf sequence semantics, the first call reads `"A"` and removing position 1 leaves one element. In the checked-in Java backend, this literal becomes the fixed-size list returned by `Arrays.asList`, so `removeAt(1)` instead throws `UnsupportedOperationException`. Use a growable collection when mutating Java output; see [Java sequences](Target-Java#sequences-and-collections). The example combines construction, access and library calls exercised in the sequence fixture. A positional expression list inside braces preserves element order. Supply an empty list (`new String[] {}`) for an empty sequence. Omitting the elements node triggers an editor check even though the structural role is optional. [Sequence fixture][seq] · [Construction and validation][construction]

A many-valued local uses `T[]`. The example class declares a sequence attribute as `String [*]sequence` and an optional scalar attribute as `SeqRow [0..1]`. Bracket access takes a primary expression and an index expression. The default type rule changes the element multiplicity to optional. Turning on **unsafe access** in the inspector changes it to single. The Alf generator has a rewrite for unsafe access that can insert a type-specific fallback in the exported text. [Attribute declarations][holder] · [Index editor][index-editor] · [Access type rule][access] · [Alf generator][alf-gen]

**Indexing starts at 1.** Both `names[1]` and `names->at(1)` select the first element in the fixture. The Java output translates them to `get(1 - 1)`. Java's generated call can throw on an out-of-range index before `??` evaluates its fallback. For Java output, check the index against the size when bounds are uncertain. [Generated Java][java]

In `primary->operation(arguments)`, the primary supplies the operation's first input, and the positional tuple holds the remaining inputs. The bundled `CollectionFunctions` declarations include the following lowercase names. The library also contains capitalized `SequenceFunctions` declarations. Select the intended declaration when binding the operation. [Collection functions][operations] · [Sequence functions][sequence-functions]

| Purpose | Collection operations |
|---|---|
| Size and membership | `size`, `isEmpty`, `notEmpty`, `includes`, `excludes`, `count`, `includesAll`, `excludesAll`, `equals` |
| Read by position or value | `at`, `indexOf`, `first`, `last` |
| Add | `add`, `addAll`, `addAt`, `addAllAt` |
| Remove or replace | `remove`, `removeAll`, `removeOne`, `removeAt`, `replace`, `replaceOne`, `replaceAt`, `clear` |

Target mappings determine which calls generate executable code. For example, the Java mapping connects `includes` to `Collection.contains`, but has no active mapping for `excludes`, `count`, `notEmpty`, `excludesAll`, `removeOne`, `replace` or `replaceOne`. Creating a parameterized collection and calling its methods are also separate capabilities. The fixture demonstrates construction of `Map<String, String>` and `Set<Integer>` and flags collection-class method support as incomplete. [Primitive mappings][mappings] · [Collection construction][seq]

## Boundaries of Alf 1.1 coverage

Core ALFI has no concrete concepts for link operations, class extents, sequence ranges within construction, sequence reductions or expansions (including `select`, `reject`, `collect`, `iterate`, `forAll`, `exists`, `one` and `isUnique`), increment/decrement, isolation, or classification tests. A range loop is a separate statement construct. The historical checklist also leaves general assigned-source analysis unchecked. Its unchecked conditional-test entry has since been overtaken by the ternary concept, type rule and generated examples above. [Implementation checklist][coverage] · [Core concept inventory](Core-Language-Reference) · [Generated conditional tests][binary]

[cars]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/CarsTest.alf
[literal-editor]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.editor.mps#L2282
[literal-check]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.typesystem.mps#L576
[literal-types]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.typesystem.mps#L2973
[literals]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/LiteralExpressionsTest.alf
[bindings]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L370
[scope]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.behavior.mps#L1857
[seq]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/SequencesTest.alf
[tuple]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.editor.mps#L1399
[features]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.typesystem.mps#L4155
[super]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Cars.alf#L49
[assign]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.structure.mps#L1052
[holder]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/Sequences/SequenceHolder.alf
[unary]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/UnaryExpressionsTest.alf
[binary]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/BinaryExpressionsTest.alf
[coalesce]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.typesystem.mps#L4091
[cond]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.typesystem.mps#L5197
[construction]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.typesystem.mps#L5328
[index-editor]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.editor.mps#L7672
[access]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/models/alfi.typesystem.mps#L5068
[alf-gen]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/languages/alfi/generator/templates/alfi.toAlf.templates@generator.mps#L193
[java]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.compitest/source_gen/alfi/compitest/ActivitySequencesTest.java#L156
[operations]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/alfStandardModelLibrary.mps#L616
[sequence-functions]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/alfStandardModelLibrary.mps#L2293
[mappings]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.StandardModelLibrary/models/mappings.mps#L145
[coverage]: https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/documentation/implemented.md
