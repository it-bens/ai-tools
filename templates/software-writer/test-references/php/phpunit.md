# PHPUnit: Referenced by name, not by call

Use the configured testsuite directories, suffixes and explicit file selections (commonly `*Test.php`), plus the configured bootstrap. Start at runnable public `TestCase` methods named `test*` or marked as tests by the installed runner’s metadata (`#[Test]` or `@test` where supported), and at applicable lifecycle methods. In PHPUnit 10 and 11, check annotation metadata on a method only when its PHPUnit attribute metadata is empty. Follow provider and dependency names from the resulting tests.

- `#[DataProvider('name')]`, `#[DataProviderExternal(Cls::class, 'name')]`, `#[Depends('name')]`, and `#[DependsExternal(...)]` name methods as strings; older versions use the `@dataProvider` and `@depends` docblock forms.
- Trace applicable lifecycle methods by convention (`setUpBeforeClass`, `setUp`, `assertPreConditions`, `assertPostConditions`, `tearDown`, `tearDownAfterClass`) and by metadata supported by the installed version. Where the runner reads annotations, check `@beforeClass` and `@afterClass` on static methods, plus `@before`, `@after`, `@preCondition` and `@postCondition`; attribute-based versions use `#[BeforeClass]`, `#[AfterClass]`, `#[Before]`, `#[After]`, `#[PreCondition]` and `#[PostCondition]`.
- `#[CoversClass]` and `#[UsesClass]` name a production class without calling it; they are test-side references.
