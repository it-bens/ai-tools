# pytest: Referenced by name, not by call

Use configured collection paths and `python_files`, `python_classes` and `python_functions` patterns (default modules `test_*.py` and `*_test.py`), plus explicit selections. Start at runnable test bodies, module initialization and applicable hooks in loaded plugins and `conftest.py`. Follow fixture requests, dependencies and applicable autouse fixtures by scope; defining a fixture alone does not request it.

- Fixtures are injected by parameter name; `conftest.py` fixtures need no import; `autouse=True` fixtures are never requested.
- `@pytest.mark.usefixtures("name")` names a fixture as a string; `pytest_*` hook functions are found by name; `pytest_plugins` lists modules as strings.
