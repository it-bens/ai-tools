# Mocha: Referenced by name, not by call

Check the project’s supported runner invocations and configurations: positional files/globs, `spec`, extensions, recursion and exclusions, or the default discovery under `test/`. Start at executed suite registration, runnable tests and applicable hooks for the selected interface, and configured bootstrap/root hook plugins.

- `.mocharc.*` (or the `package.json` `mocha` key) selects test files by `spec` globs and loads modules by path through `require` entries.
