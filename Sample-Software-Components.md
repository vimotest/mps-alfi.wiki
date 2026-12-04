# Software Components sample

A shopping cart can submit an order before its author has chosen an ordering component. The component declares a required port, calls an operation on it, and leaves the choice of provider to the enclosing composite. In the Software Component language, MPS models describe these contracts and connections. ALFI supplies the statements, expressions and state inside a component. The generator brings both parts together as classes and operation calls. [Language structure][SwcStructure] · [Generator templates][SwcGen]

Open `SoftwareComponentLanguage.sandbox` in the companion project. Start with `MyPackage` to trace a single dependency, then open `Order` to follow a checkout through three components. The same model contains the Webstore component test and two ordinary ALFI units defining `ProductStock` and `OrderInfo`. Examples and generated sources on this page refer to sample commit `ff39e9468e911549c8fe143f8294597e74644452`. [Sample repository][Repo] · [Sandbox model][Swc]

## Reading a component in the editor

![MPS editor showing ShoppingCart's two ports, three operation bodies and private product sequence](https://raw.githubusercontent.com/vimotest/mps-alfi-samples/ff39e9468e911549c8fe143f8294597e74644452/documentation/figures/swc_dsl.png)

**Reconstructed editor notation.** This excerpt reproduces the port declarations, checkout behavior and state from the screenshot, with spacing simplified and the other two behaviors omitted. `Shopping` names a port on this instance. `ShoppingInterface` names the reusable contract. The body uses an ALFI loop and sequence operations alongside the domain-specific `call interface operation` expression. [Editor model][SwcEdit] · [ShoppingCart source model][Swc]

```text
component ShoppingCart
  provided interface Shopping -> ShoppingInterface
  required interface OrderManagement -> OrderManagementInterface

  internal behaviors
  behavior for Shopping::orderProducts()
  {
    for (Integer productId : state.products) {
      call interface operation OrderManagement::addOrder(productId, 1);
    }
    call interface operation OrderManagement::orderProducts();
    state.products->clear();
    WriteLine("Ordered products");
  }
  internal state
  state
    private products : Integer [*] sequence <no initializer>;
```

**Actual generated ALF excerpt** from `ShoppingCart.alf`. The component's ordered product IDs become an instance field, and the required port becomes an interface-typed dependency field. The composite assigns that field during construction. [Generated ShoppingCart][Shop] · [Webstore constructor][Webstore]

```alf
    this.dependency_OrderManagement.orderProducts (  );

    this.products->clear (  );

    WriteLine ( "Ordered products" );
```

## Language concepts

| Concepts | What an author models |
|---|---|
| `Package`, `IPackageContent`, `IComponentContent`, `EmptyLine` | Packages group declarations. The two content interfaces identify legal entries. An empty line can display a separator. |
| `SoftwareComponentBase`, `SoftwareComponent`, `SoftwareComponentComposite` | A component exposes ports. A concrete component can own activity implementations and state. A composite assembles referenced components and delegates operations. |
| `InterfaceDeclaration`, `Operation`, `Parameter`, `ParameterType` | A contract declares operations with inputs and optional results. The parameter choices are `int` (default), `string`, `float` and `boolean`. The many flag projects as `[0..*]`. |
| `ComponentInterfaceBase`, `ProvidedInterface`, `RequiredInterface` | Each port names and references a contract. A provider offers its operations. A consumer uses them through a required port. |
| `ComponentReference`, `InterfaceConnection`, `IInterfaceOperationBehavior`, `InterfaceOperationDelegate` | A composite names component instances and connects required ports to providers. A delegate identifies which operation serves an exposed operation. |
| `EmbeddedAlfActivityUnit`, `EmbeddedAlfActivity`, `EmbeddedAlfClassUnit`, `EmbeddedAlfClass` | Specializations of ALFI units, activities and classes house operation bodies and component state. |
| `ComponentStateExpression`, `InterfaceOperationInvocationExpression`, `ISoftwareComponentContext` | Specializations of ALFI's this-expression and invocation expression give behavior access to `state` and named port operations in the component context. |
| `ComponentTest` | Selects a component and records the port-operation invocations to execute in order. |

Model checks report missing or duplicate implementations, incomplete connections, repeated wiring of a required port and mismatches between an embedded activity and its contract. Quick fixes synchronize the activity signature or restore the return parameter name `__return__`. The generator's parameter-type switch selects `Integer`, `String` and `Real` for `int`, `string` and `float`. Its `boolean` branch also selects `Integer` in this revision. The runtime solution declares an empty `swcFramework` package. The sandbox supplies the concrete state and behavior. [Structure][SwcStructure] · [Checks and editor intentions][SwcAspects] · [Generator][SwcGen] · [Runtime unit][SRuntime]

## MyPackage and stateful delegation

`MyInterface` declares two integer-returning operations, `GenerateInt(offset: int)` and `MyFactor()`. `NumberComponent.SupportInt` implements both. Its public `foo` starts at 1, its private `bar` at 3 and `MyFactor()` returns 42. Each call to `GenerateInt` updates `foo`, then returns `foo + offset`. `RandomProvider.ProvideRandomNumber` forwards both operations to its required `GetNumber` port. [Sandbox model][Swc] · [MyPackage output][MyPackage]

`MyComposite` constructs one instance of each component and connects `RandomProvider.GetNumber` to `NumberComponent.SupportInt`. On the composite's provided `RandomNumber` port, `GenerateInt` goes through RandomProvider while `MyFactor` goes directly to NumberComponent. With offset zero the first call to `GenerateInt` yields 45. On a second call to the same instance, the persisted tree groups the update as `foo * (bar + MyFactor())`, yielding 2025. The checked-in ALF, Java, C++ and C# print `foo * bar + MyFactor()`, yielding 177 with ordinary precedence. These values follow from the two representations. The sandbox has no test for this package. [Persisted expression][Swc] · [Java assignment][Num] · [All four outputs][MyPackage]

## Order and Webstore

| Contract | Operations |
|---|---|
| `ShoppingInterface` | `addProduct(productId: int)`, `removeProduct(productId: int)`, `orderProducts()` |
| `SearchInterface` | `searchProduct(productName: string) → int` |
| `OrderManagementInterface` | `addOrder(productId: int, amount: int)`, `removeOrder(productId: int)`, `orderProducts()` |
| `InventoryInterface` | `addProductItems(productId: int, amount: int)`, `removeProductItems(productId: int, amount: int)`, `getProductIds() → int[0..*]`, `getProductName(productId: int) → string`, `getProductItemsAmount(productId: int) → int` |

Webstore constructs ShoppingCart, Ordering, Searching and Inventory. Its constructor makes three connections. The two inventory clients share one Inventory instance. [Webstore constructor and public operations][Webstore]

| Client's required port | Provider's port |
|---|---|
| `ShoppingCart.OrderManagement` | `Ordering.ManageOrders` |
| `Ordering.ManageInventory` | `Inventory.ManageInventory` |
| `Searching.SearchInventory` | `Inventory.ManageInventory` |

**Shopping.** Webstore delegates its public `OnlineShopping` operations to `ShoppingCart.Shopping`. Adding or removing a product changes an ordered sequence of IDs and logs the action. At checkout the cart adds one order of quantity 1 per ID, calls Ordering to finish, clears its own sequence and logs `Ordered products`. Ordering stores each request in an `OrderInfo` with integer fields `productId` and `amount`. It can remove the first matching order by ID. On completion it subtracts each amount from inventory and clears its orders. Its log looks up the product name using `order.amount`, so the displayed name can belong to a different product. [ShoppingCart][Shop] · [Ordering][Ordering] · [Data units][Swc]

**Inventory and search.** Inventory holds `ProductStock` entries with `name: String`, `id: Integer` and `amount: Integer`. Both quantity operations update the first matching entry. A missing ID leaves stock unchanged. Quantity lookup defaults to 0 and name lookup to the empty string. Searching's `Search` port retrieves IDs and checks their names, returning −1 for a miss. Webstore delegates its public `ProductSearch` directly to `Inventory.SearchProducts`, whose own search returns 0 for a miss. [Order implementations][Order] · [Webstore search delegate][Webstore]

## Generating and running the smoke test

The component test constructs Webstore and calls only `OnlineShopping::addProduct(1)`. The generated code logs `Added product 1` and reaches a constant-true assertion if the call completes. Cart contents, checkout, inventory updates and both search paths receive no assertions. The handwritten ALF entry activity invokes the generated case and then prints `FINISHED`. [Generated test][SwcTest] · [Entry activity][SAlf]

The SWC generator maps contracts to abstract ALFI classes, component state to fields and embedded behaviors to operations. The shared generation plans route the result to textual ALF, Java via MPS BaseLanguage, or C++ and C# via ALFI simplification and their respective backends. Compare files by basename in the sandbox's `source_gen/SoftwareComponentLanguage/sandbox` directory. [Plans][Plan] · [Generated files][SwcOut]

From the **samples repository**, run the preparation and packaging tasks in order. On Windows use `.\gradlew.bat`. Packaging writes target projects under `build/code-gen/swc` alongside the shared Standard Model Library. Then run the tasks for the desired target with the same wrapper. [Build definition][Build] · [Packaging task][Pack] · [Target runners][Gradle]

```sh
./gradlew prepareMps
./gradlew mpsBuild
./gradlew packageGeneratedCode
```

| Target | Gradle tasks in order | Execution |
|---|---|---|
| ALF | `executeAlfSwcTests` | Alf Reference Implementation executes `Webstore_ComponentTestActivity` from `swc/alf`. The runner checks for `FINISHED` and treats `FAILED` as a failure. |
| Java | `buildJavaSoftwareComponentProject`, `executeJavaSoftwareComponentTests` | Gradle builds the project and runs the JUnit Platform tests. |
| C++ | `buildCppSoftwareComponentProject`, `executeCppSoftwareComponentTests` | CMake configures and builds the C++17 project. CTest runs the GoogleTest case. |
| C# | `buildCsSoftwareComponentProject`, `executeCsSoftwareComponentTests` | .NET 9 builds the solution and runs the MSTest case. |

[Repo]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452
[Swc]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/models/SoftwareComponentLanguage.sandbox.mps
[SwcStructure]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.structure.mps
[SwcAspects]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models
[SwcEdit]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/models/SoftwareComponentLanguage.editor.mps
[SwcGen]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage/generator/templates/SoftwareComponentLanguage.generator.templates@generator.mps
[SwcOut]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/source_gen/SoftwareComponentLanguage/sandbox
[SRuntime]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.runtime/models/SoftwareComponentLanguage.runtime.mps
[MyPackage]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/source_gen/SoftwareComponentLanguage/sandbox/MyPackage
[Num]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/source_gen/SoftwareComponentLanguage/sandbox/MyPackage/NumberComponent.java#L7-L20
[Order]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/source_gen/SoftwareComponentLanguage/sandbox/Order
[Shop]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/source_gen/SoftwareComponentLanguage/sandbox/Order/ShoppingCart.alf
[Webstore]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/source_gen/SoftwareComponentLanguage/sandbox/Order/Webstore.alf
[SwcTest]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/source_gen/SoftwareComponentLanguage/sandbox/Webstore_ComponentTest.alf
[Ordering]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/languages/SoftwareComponentLanguage.sandbox/source_gen/SoftwareComponentLanguage/sandbox/Order/Ordering.alf
[Plan]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/solutions/AlfiSamples.genplan/models
[Build]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/build.gradle
[Gradle]: https://github.com/vimotest/mps-alfi-samples/tree/ff39e9468e911549c8fe143f8294597e74644452/gradle/alfi
[Pack]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/gradle/alfi/package-generated-code.gradle
[Workflow]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/.github/workflows/workflow-build.yaml
[SAlf]: https://github.com/vimotest/mps-alfi-samples/blob/ff39e9468e911549c8fe143f8294597e74644452/scripts/swc/alf/Webstore_ComponentTestActivity.alf
