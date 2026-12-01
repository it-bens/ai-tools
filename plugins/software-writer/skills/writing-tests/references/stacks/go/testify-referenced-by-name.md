# testify: Referenced by name, not by call

Start at runnable tests in `*_test.go`. Follow `suite.Run(t, &MySuite{})` to the tests and lifecycle methods of that suite, including inherited methods; a method on an unregistered suite is not a root by naming alone.

- `SetupSuite`, `SetupTest`, `TearDownTest`, `SetupSubTest`, and `Test*` methods can run through `suite.Run` without a call naming them.
