# Ginkgo and Gomega: Referenced by name, not by call

Identify suite files from `*_test.go` and the `go test` entry calling `RunSpecs`. Follow the suite tree during registration and runnable spec callbacks, including registrations in imported test-support packages; an ordinary helper is not a spec just because it shares a file.

- `BeforeEach`, `AfterEach`, `JustBeforeEach`, and `It` closures are stored during tree construction; trace the callbacks the runner can execute; the suite starts from `RunSpecs` in an ordinary `Test*` function.
