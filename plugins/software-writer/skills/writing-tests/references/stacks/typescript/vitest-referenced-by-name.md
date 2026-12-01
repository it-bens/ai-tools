# Vitest: Referenced by name, not by call

Use the active project’s `include`/`exclude` patterns and runner selection (commonly `*.test.*` and `*.spec.*`). Start at collected module initialization, runnable tests, applicable hooks and configured setup files. For in-source tests, classify the guarded test block separately from the production definitions in the same file.

- `vi.mock(path)` names a module by string and is hoisted; without a factory it uses a same-named file in an adjacent `__mocks__` folder (the project-root `__mocks__` for dependencies).
- Config `setupFiles` references files by path.
