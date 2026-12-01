# stdlib `testing`: Referenced by name, not by call

Go builds `*_test.go` files for the test binary, not the production package. Start at initialization and runner-recognized `TestXxx`, benchmark, fuzz, runnable example and `TestMain` entry points; other functions in these files need a reachable use.

- An example name can encode the identifier it documents (`ExampleFoo_bar`); distinguish this naming reference from an example the runner executes (one with expected output).
