# `node:test`: Referenced by name, not by call

Use the project’s Node version, supported extensions, runner arguments and discovery patterns to identify the files actually run. Start at their module initialization, runnable `test()`/`it()` callbacks, subtests and applicable lifecycle hooks.

- `node --test` with no arguments selects test-source files by name pattern (`*.test.*`, `*-test.*`, `*_test.*`, `test-*.*`, `test.*`) and test-source files under a `test/` directory.
