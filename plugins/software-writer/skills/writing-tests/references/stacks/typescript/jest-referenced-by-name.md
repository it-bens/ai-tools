# Jest: Referenced by name, not by call

Use the project’s `roots`, `testMatch` or `testRegex`, exclusions and runner arguments to identify test files (commonly `__tests__/`, `*.test.*`, `*.spec.*`). Trace module initialization and `describe` callbacks during collection: `describe.skip` still executes its suite definition, not the nested test bodies. Follow runnable `test`/`it` callbacks, applicable lifecycle hooks and configured setup modules.

- `jest.mock('path')` names a module by string; a `__mocks__/` file adjacent to a module is used when that module is mocked, and `__mocks__/` adjacent to `node_modules` mocks node modules automatically.
- Config `setupFiles`, `setupFilesAfterEnv`, `globalSetup`, and `moduleNameMapper` reference files by path or pattern.
