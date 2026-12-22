# Known limitations

ALFI is a research prototype. Check the [ALF coverage matrix](ALF-Standard-and-Implementation-Coverage) for language scope and the target pages for translation details. A persisted concept, an editor, generated text, successful compilation and equivalent runtime behavior are different kinds of evidence. The checked-in output is useful for study but does not establish that it was regenerated or executed during this documentation update.

## Language and semantics

The historical [implemented checklist](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/documentation/implemented.md) and [known problems](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/documentation/knownProblems.md) remain useful issue inventories, but parts are stale. The actual models contain a conditional-test expression, positional template bindings and tagged stereotype arguments. Their presence does not imply full template or stereotype semantics. [Core inventory and evidence](Core-Language-Reference)

| Area | Practical boundary |
|---|---|
| Complete ALF support | Active classes, associations, signals, receptions, link operations, class extents, several sequence expansion/reduction forms and several statements are absent from the documented subset. Use the clause matrix for precise scope. |
| Automatic declaration by assignment | The known-problems document lists assigning to an as-yet undeclared name as unsupported. Prefer an explicit typed local declaration. |
| Scopes and assigned sources | ALF's variable visibility and assigned-source semantics need more than target language block scoping. The historical notes call out locals assigned in branches and loops; do not assume target scoping is equivalent. |
| Parameter modes | The model can represent directions, but the known-problems document lists `out`/`inout` target handling as unfinished. A structural direction field is not evidence that target copy-in/copy-out semantics work. |
| Numeric behavior | Natural, UnlimitedNatural and BitString target representations are bounded machine values. The notes flag integer/real conversion and division differences. All three target generators reject an unbounded runtime `*` literal; multiplicity bounds such as `[*]` remain supported. |
| Collection semantics | Not every declared function has a mapping for every backend. Returning sequences and advanced operations need particular care. Ordered uniqueness and optionality may use different target containers. |
| Unit layout | Historical notes report incorrect Java/C++ transformation of virtual packages, [issue 9](https://github.com/vimotest/mps-alfi/issues/9). Inspect the generated namespace and folder when arranging units. |

For authoring checks and their actual scope, see [Editor, typesystem and constraints](Editor-Typesystem-and-Constraints). For primitive and collection mapping coverage, see [Standard library and primitive mapping](Standard-Library-and-Primitive-Mapping).

## Target differences

- **Java:** equality uses `Objects.equals`; datatype classes do not automatically gain value equality. Sequence literals in the inspected output use `Arrays.asList`, so adding or removing elements through that list can fail. Index conversion preserves ALF's one-based API, but the inspected `get` operations can throw on an absent index before a later null fallback is reached. See [Java target and concrete artifacts](Target-Java).
- **C++:** class values use shared pointers, optional values can add `std::optional`, and generated code depends on the wrapper headers and the target container mapping. For example, mapping an ordered set to `std::set` imposes the C++ comparator's order. See [C++ target](Target-Cpp).
- **C#:** sequence lookup wrappers check the upper bound but not negative indexes. An ALFI position of `0` becomes a C# index of `-1` and can throw. See [C# target](Target-CSharp).

C++ and C# loops use one loop variable and require an explicit type for a non-range sequence variable. The editor also offers inferred and multiple-variable forms that these backends do not fully implement. See [loop forms and target restrictions](Statements-and-Control-Flow#branches-and-loops).

Mapped collection operations can also retain target indexing conventions. See [collection operation semantics](Standard-Library-and-Primitive-Mapping#collection-operations) before relying on `indexOf`, `addAllAt` or `replaceAt`.

## Sample snapshot discrepancies

The [complete samples inventory](Samples-and-Examples) records the source links for these findings:

- Previously, in the checked-in Java Hamster test suite, two grain assertions compared each observed value to itself. This was fixed in `mps-alfi` commit [`3ff1c2e`](https://github.com/vimotest/mps-alfi/commit/3ff1c2e) (release `2026.2.1`, [vimotest/mps-alfi#18](https://github.com/vimotest/mps-alfi/issues/18)) and regenerated in `mps-alfi-samples` commit [`4486379`](https://github.com/vimotest/mps-alfi-samples/commit/4486379) (release `2026.2.1`), so the Java suite now compares against the expected `Integer.valueOf(0)`.
- The Hamster Demo places a grain at `(5, 1)`, while the modeled field assertion checks `(1, 5)`. That assertion concerns a different cell.
- In the Software Component `MyPackage` example, the model groups a calculation as `foo * (bar + MyFactor())`, while the four tracked text artifacts spell `foo * bar + MyFactor()`. The first call happens to agree; later calls can diverge. Treat source model intent and tracked text behavior separately.
- The samples README's direct Hamster ALF command points at `swc/alf`; the scripts use `hamster/alf`. Follow the corrected commands in [Samples and examples](Samples-and-Examples).

These observations describe the pinned snapshots, rather than a fresh generator diagnosis. The [validation record](Reference-Coverage-and-Validation) states the checks actually completed for this wiki.

## Text and editor constraints

MPS persists an abstract syntax tree and projects an editor for it. It is not a free-form ALF parser: arbitrary whitespace and comments at every lexical position are not equivalent editing operations. The older checklist restricts comments to their own line and records case restrictions for numeric literals. TextGen spacing is also a known issue. Regenerating TextGen from editors requires the ALFI postprocessing action. See [Text generation and formatting](Text-Generation-and-Formatting).

The samples snapshot also has a case mismatch between the registered `AlfiSamples.Genplan` path and the actual `AlfiSamples.genplan` directory. See [the build caveat](Getting-Started-and-Building#case-sensitive-samples-checkouts) for its source and effects on case-sensitive checkouts.
