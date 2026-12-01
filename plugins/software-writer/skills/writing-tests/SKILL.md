---
name: writing-tests
version: 3.2.0
description: Use when authoring, editing, deleting, or reviewing automated tests, individual cases, or their fixtures.
---

# Writing Tests

Apply the checks to each test or case you judge, including unchanged tests in a review. In review, report findings and proposed changes without editing or mutating files unless edits are authorized. Do not copy a failing pattern into new tests.

## Workflow

The workflow below can be extended by content earlier in context. Two shapes are recognized:

1. **Pre-Step / Post-Step instructions.** Before executing Step N, check whether earlier context contains a section headed `## Pre-Step-N`. If it does, execute its content as additional instructions, then continue with Step N. After Step N, do the same check for `## Post-Step-N`.
2. **Named-value assignments.** The skill body cites certain configuration values by backticked name alongside an inline default (for example `` `tests.parallelism` ``). When such a name appears, check whether earlier context assigns a value to it. If yes, use the assigned value; otherwise use the inline default.

Both checks default to no-op. When earlier context contains no matching section or assignment, the skill runs entirely on the defaults documented inline. Extension content may cite project files by path; read a cited file when the step that cites it runs, not before.

```dot
digraph writing_tests {
    node [shape=box];
    start [shape=doublecircle,label="Start per subject"]; done [shape=doublecircle,label="Done for this subject"];
    stack [label="1. Detect stack and framework"]; classify [label="2. Trace subject, callers and public contract"];
    policy [shape=diamond,label="Subject matches project skip policy?"]; skip [label="Report policy and uncovered behavior"];
    subject [shape=diamond,label="Subject and test access?"]; stop [label="Report candidate and evidence; write no test"];
    behavior [shape=diamond,label="Behavior observable through a public surface?"]; seam [shape=diamond,label="Independently needed production seam?"];
    introduce [label="Introduce the authorized production seam"]; data [label="3. Source arrange data"]; reachable [shape=diamond,label="Production path reaches state?"];
    body [label="4. Structure body and choose independent oracle"]; independence [label="5. Guard independence"]; gate [shape=diamond,label="6. Quality checks?"];
    deletion [shape=diamond,label="Existing test or case proposed for deletion?"]; preserve [shape=diamond,label="Loss of a necessary control, invariant or regression check?"];
    proof [shape=diamond,label="Claim duplicate coverage?"]; survivor [label="Verify named survivor fails targeted mutation"];
    verified [shape=diamond,label="Mutation result?"]; cleanup [label="Check remaining detectors; clean test dependencies and report drift"];
    halt [shape=octagon,style=filled,fillcolor=red,label="Stop workflow; report failed restoration"];
    start -> stack -> classify -> policy; policy -> skip [label="yes: routine new test"]; skip -> done;
    policy -> subject [label="no, explicit request, or existing test (report match in review)"];
    subject -> behavior [label="unknown: report unresolved access; judge behavior"]; subject -> stop [label="dead production candidate"]; subject -> classify [label="test-defined helper: reframe at real subject"]; subject -> behavior [label="live or entry point; reframe test-only export at live caller"];
    stop -> deletion; behavior -> data [label="yes; check existing seams, keep real boundaries including filesystem"]; behavior -> seam [label="no"];
    seam -> done [label="needed but unauthorized: propose and defer test"]; seam -> introduce [label="needed and authorized"]; introduce -> data; seam -> deletion [label="no public behavior to test"];
    data -> reachable; reachable -> body [label="yes"]; reachable -> stop [label="no: recommend removal or retention for narrowing"]; reachable -> done [label="unresolved: report unknown reachability"];
    body -> independence -> gate; gate -> done [label="pass"]; gate -> done [label="report-only repair: recommend change"]; gate -> classify [label="authorized: reframe or add coverage"]; gate -> data [label="authorized: isolate guard"]; gate -> body [label="authorized: repair assertion"]; gate -> deletion [label="remove or consolidate"]; gate -> stop [label="redundant production code"]; gate -> halt [label="restore failed"];
    deletion -> done [label="no"]; deletion -> preserve [label="yes"]; preserve -> done [label="yes: keep or replace first"]; preserve -> proof [label="no"];
    proof -> done [label="duplicate proof unavailable: keep and report"]; proof -> survivor [label="yes: authorized and safe to run"]; survivor -> verified; verified -> halt [label="restore failed"]; verified -> done [label="restored, wrong or no failure: keep and report"]; verified -> cleanup [label="restored, survivor caught defect"];
    proof -> cleanup [label="no: nonbehavior or explicit coverage loss"]; cleanup -> done [label="delete only if authorized and checks pass; otherwise report"];
}
```

### Step 1: Detect stack and framework

Detect the stack from the file(s) being edited: file extension plus project signals such as `go.mod`, `pyproject.toml`, `tsconfig.json`, or `composer.json`. `project.stacks` overrides detection; default if not otherwise stated: detect from the files and project signals.

Then detect the **test framework** within that stack. Read the dependency manifest and the test configuration, and confirm against an existing test file's imports; the framework a project declares is authoritative over the one its file extensions suggest. `tests.frameworks` names the project's frameworks and runners; default if not otherwise stated: detect as described. When a project runs more than one framework (a unit runner plus an end-to-end runner, or a legacy suite alongside a current one), select per file being edited.

Load the matching reference — `references/stacks/<stack>/<framework>.md`:

| Stack | Framework references |
|---|---|
| `go` | `stdlib-testing.md`, `testify.md`, `ginkgo-gomega.md` |
| `python` | `pytest.md`, `unittest.md` |
| `typescript` | `vitest.md`, `jest.md`, `node-test.md`, `mocha.md` |
| `php` | `phpunit.md`, `pest.md` |
| `bash` | `bats.md` |

When the detected framework has no reference file, apply the universal rules plus any project content earlier in context, and do not substitute a sibling framework's file.

### Step 2: Identify the single behavior

Trace each test's subject, even when reviewing a test nobody changed. Search its name and `references/stacks/<stack>/indirect-references.md` for production callers and declared entry points (published APIs, routes, commands, framework registrations). Trace the symbol and its export separately. Discount test-side references, including the forms in `references/stacks/<stack>/<framework>-referenced-by-name.md`. Where a reference is unavailable, check names, configuration and manifests and report unchecked forms.

`tests.skip_subjects` lists project-defined subject path patterns or subject kinds; default: empty. Match any entry against the production subject, never the test path. Match path globs against the full slash-separated path relative to the project root: `*` stays within one segment; `**` spans segments. Match a subject kind by the observable criteria the project defines. For a routine new test, continue authoring when no entry matches or a match is uncertain. On a confirmed match, decline the new test and report the matched policy and the behavior left uncovered. An explicit request to test that subject overrides the skip, not the remaining quality checks. Continue repairs, edits and deletion checks on existing tests regardless of a match. In review, report the match and continue judging the existing test; do not delete it on policy alone. Do not infer skip policy from cost.

- If dynamic access (such as a computed attribute name) or missing evidence leaves a possible caller unresolved, report what could not be traced. Do not classify the subject as dead, recommend deletion or decline an explicitly requested test on that basis. Continue judging observable behavior and apply the remaining checks.
- No production caller or declared entry point: report the dead-code candidate and the searches performed. Preserve declared entry points even without local callers.
- Production uses the helper internally but only tests need its export: report the unnecessary export, not a dead helper. Exercise the behavior through the live caller.
- Subject defined in test code: do not count tests of the helper itself as coverage of production. Exercise the real subject instead. Do not report the test helper as dead production code.

Name one observable behavior. Load `references/behavior.md` to distinguish a public outcome from an implementation detail. Inspect existing injection points as well as proposed ones: for an in-process double with no independent production need for the seam, report both the double and the seam; exercise the real collaborator. Retain genuine boundaries (network, clock, filesystem, external processes); use a temporary directory when real filesystem behavior matters. Reframe at a live public surface before considering a new seam. If production independently needs a new seam, introduce it only with production-edit authorization. Without it, propose the seam and defer the test; do not write against a nonexistent API. Never delete production code here. If no public behavior remains, decline a new test or send the existing test or case to the Step 6 deletion branch.

### Step 3: Source the arrange data

Choose one source from the acceptable sources in `references/data.md`. A project fixture helper named by `tests.fixture_sources` is also a source; default if not otherwise stated: the universal list only.

`tests.scale_gating` names the project's pattern for production-scale gated tests; default if not otherwise stated: none — do not invent a gated tier.

Trace a guard's inputs through the real subject and its production callers, including untyped external inputs. A cast that bypasses a type or a mock of the subject itself is a reason to check reachability, not proof either way. Cover a reachable guard using a real input path. If no production path reaches it, report the callers and recommend deleting the guard, or retaining it untested if required for type narrowing. Do not manufacture a fixture. If reachability remains uncertain, report what is unknown rather than calling the guard dead.

Load `references/data.md` for the acceptable and flagged sources, the external-tool stub rule, the helper rule, and the scale-gating pairing.

### Step 4: Structure the body

Pick the shape: an arrange/act/assert body, or a table-driven / parametrized case (the table construct the framework reference names).

Assertion scope: multiple assertions are acceptable only when they verify one logical behavior — unrelated claims in one body are Assertion Roulette. Assertion strength: assert the behavior, not volatile exact counts or generated-output snapshots; source specified expectations independently of the implementation. If the contract says 60 and production returns 59, expect 60 and report the defect; do not pin 59 unless explicitly characterizing current behavior.

Load `references/shape.md` for the AAA rule, the conditional-logic carve-outs, the one-outcome rule, refusal assertions, and the CLI-output rules.

### Step 5: Guard independence

Ask: would randomized order, running a single test alone, or parallel execution change the outcome? If yes, the test depends on state outside its body.

`tests.parallelism` states the project's parallel-execution facts; default if not otherwise stated: none stated — guard independence as if tests could run in any order and concurrently.

Load `references/independence.md` for the leak vectors, the scoped-restore rule, and the hermetic rule.

### Step 6: Final quality gate

Check the drafted or reviewed test against the following:

- **Redundancy.** Identify the distinct boundary, invariant or regression each case protects. For any proposed removal or consolidation, including a single parameter row, use the deletion branch below.
- **Guard isolation.** Follow the sequential-guard check in `references/behavior.md`. Fix an earlier short circuit in the arrange, not in the expectation.
- **Falsifiability.** Name the realistic defect the test detects. Verify that every claim in the name is asserted. For a state change, distinguish the result from the pre-act state; for absence, show the detector can observe a real occurrence. With edit permission, run the passing test, temporarily break the behavior, require failure for the intended reason and verify restoration as below. In review without edit permission, report missing evidence rather than claiming an unrun check. If removing production logic changes nothing on any reachable input, report the redundant-code candidate and the path providing the same behavior; do not remove production code.
- **Coverage.** Cover each reachable guard, refusal, option, default and blocking rule added or changed. Test what an omitted registration does to a caller rather than asserting two tables match (`references/behavior.md`). Reframe missing behavior at Step 2, fix the arrange at Step 3 or correct weak assertions at Step 4. In report-only review, report the recommended repair and finish judging that test without entering an edit loop.

#### Deletion branch

Use this branch before deleting or recommending deletion of any existing test or case, whatever step identified it. Leave removal of tests whose production subject was deleted to `writing-code`.

1. Identify what would be lost: a positive control for an absence/zero assertion, an ordering guarantee, invariant, guard, boundary or regression (`references/behavior.md`, preservation check). Keep the case or establish replacement coverage first if it supplies a necessary check. Verify the remaining absence/zero cases cannot all pass with a broken detector: exercise the same detector on a known positive input and require it to observe the event.
2. If claiming duplicate coverage, name a surviving test or row. Run that survivor green, introduce a targeted production mutation that recreates the defect, and run the survivor alone: it must fail for that defect, not because setup or compilation failed. Restore and verify before interpreting the result. If the mutation cannot be authorized or safely run, or the restored survivor did not demonstrate the intended failure under mutation, keep the case and report missing proof. Failed restoration stops the workflow, not just this case. Do not demand a survivor mutation for a case that tested no behavior, or for deliberately accepted coverage loss; state which applies and name any coverage lost.
3. With authorization, remove the case and only its now-unused test helpers, providers and fixtures; check framework references by name. Correct surviving test names, helper logic and comments that assumed the case remained, and run the affected tests. In review, report these changes instead. Report stale production code, documentation or architecture decisions to their owner rather than editing them here.

**Mutation and restoration (both checks).** Capture the exact pre-mutation contents of every file to be changed, including uncommitted edits, and its `git diff -- <file>`. Restore those contents even on test failure; verify bytes and diff match the captured state and rerun the original passing check. Never reset a file to HEAD. If restoration fails, stop and report the affected path; do not delete the case.
