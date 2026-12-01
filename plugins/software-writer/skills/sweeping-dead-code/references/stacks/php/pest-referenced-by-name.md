# Pest: Referenced by name, not by call

Identify test files from the active suite configuration and discovery suffixes (commonly `tests/**/*Test.php`). Start at loaded suite setup and runnable `test()` / `it()` closures and applicable hooks. Follow named dataset references to their providers; unrelated helpers in a loaded file need a reachable use.

- `dataset('name', [...])` is referenced by `->with('name')`.
- `Pest.php` attaches base classes and traits by directory (`pest()->extend(TestCase::class)->in('Feature')`, `uses(...)->in(...)`).
