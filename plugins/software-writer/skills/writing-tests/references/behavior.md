# Behavior Under Test

## Behavior, not implementation, trivial, or internal

Tests verify observable behavior of the public API.

### Do test

- Return values and raised/returned errors
- Observable state changes (files written, records persisted, events emitted, streams closed)
- Computed or derived values (ordering, deduplication, formatting, aggregation)
- Validation logic — the explicit rejection paths a caller can trigger

### Do NOT test

- Calls into in-process dependencies. Assert the resulting state or output.
- Private/internal helpers via a dedicated test when the public API covers the behavior.
- Internal call order or algorithmic decomposition.
- Logic-free constructors, value-object round-trips, and readbacks of a config, manifest, or source literal. Test a constructor when it validates or transforms input. Distinguish reading a source file to assert it contains text from exercising the product and checking text or output shipped to the consumer.
- Accessors that return a field directly; test when the accessor computes a derived value.
- Setters that only assign; test when the setter validates or has side effects.
- Trivial type or enum assertions; test the behavior the type drives instead.
- Behavior a type checker, linter, or release gate already enforces.
- Pure delegation: a wrapper that forwards to a dependency without transforming input or output. Test when the wrapper transforms or branches.

### Carve-outs

- **Validating constructors.** A constructor that rejects bad input or normalizes its arguments has behavior; test the rejection and the normalization.
- **Error-path tests where the expectation is the act.** An expect-raises block wrapping the call *is* the act phase of an error-path test, not a structural violation.
- **Contractual order at a boundary.** Assert call order only if the external protocol requires it and neither the output nor an observable effect distinguishes the actual ordering defect. Do not prescribe an internal sequence.

## Registry and table parity

Flag tests that compare two registration tables, even when they change independently. Trace what an omitted entry does to the consumer: report the effect, when it occurs (for example at startup or first use), and whether it fails visibly or is silently skipped. Exercise that path and assert the resulting behavior. A test enumerating inputs from the implementation cannot detect an input missing from that enumeration.

## Production seams

| Boundary | Public observation |
|---|---|
| Writer supplied by a live caller | Capture the bytes written, not calls to the writer. |
| Clock or process supplied at a composition site | Control time or the external process result and observe the subject's decision. |
| Filesystem | Exercise reads and writes in a per-test directory when their semantics are part of the behavior. |

Do not treat an existing constructor parameter, swappable function, or helper export as evidence it belongs in the production API. Trace why production needs the substitution or exposure independently of the test.

## Single behavior per test

Split a test that shows any of these signs:

- The name contains "and"
- Comment banners split the body into phases (`# create`, `# update`, `# delete`)
- Multiple unrelated assertions follow distinct act steps

## Preservation check

| Indicator | Pattern |
|---|---|
| Regression marker in the name or id | `regression`, `bug`, `issue`, `#\d+` |
| Issue-tracker reference | `GH-`, `PR-`, a commit SHA |
| Comment at the site | "regression for #123", "prevents the ..." |
| Table-row or case id key | a case id citing a ticket or incident |

## Guard-clause isolation

When a test targets one early-return in a function with multiple sequential guards, the arrange satisfies every guard above the targeted one so the tested guard is the only possible exit.

1. Read the public function the test exercises.
2. Enumerate its sequential guard clauses.
3. If the function has 2+ guards and the test targets one, verify the arrange satisfies all guards above it.
4. If another guard would short-circuit with the current arrange, fix the arrange.

Does not apply when: the function has one guard; the test explicitly covers the all-preconditions-absent path; the guards produce distinguishable outcomes that the assertion discriminates.
