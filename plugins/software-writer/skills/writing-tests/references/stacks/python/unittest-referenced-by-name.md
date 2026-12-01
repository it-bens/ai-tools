# `unittest`: Referenced by name, not by call

Use the active loader and discovery start directory/pattern (default `test*.py`), explicit suites and `load_tests` where present. Start at runnable `TestCase` tests and applicable module, class and case lifecycle callbacks; follow their helper calls.

- `setUp`, `tearDown`, `setUpClass`, `tearDownClass`, and `test*` methods are called by the runner by name convention.
- `mock.patch("pkg.module.Name")` names a production symbol by string; a patch in a test is a test-side reference.
