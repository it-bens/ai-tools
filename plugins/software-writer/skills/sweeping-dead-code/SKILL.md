---
name: sweeping-dead-code
version: 3.2.0
description: Use when the user explicitly asks to find, list, audit, or sweep unused or dead code across a path, the repository, or a branch. Reports only and never edits code. Do NOT activate during implementation work; writing-code handles code an edit orphans.
---

# Sweeping Dead Code

This skill finds unused code in a stated scope and reports it. Never edit, delete, stage, or format a project file. Run only tool commands that are read-only by construction (the tool references' commands) or that the user approved for this sweep (`sweep.tools` commands, Step 4). Write the ledger in the system temporary directory, outside the repository.

## Workflow

The workflow below can be extended by content earlier in context. Two shapes are recognized:

1. **Pre-Step / Post-Step instructions.** Before executing Step N, check whether earlier context contains a section headed `## Pre-Step-N`. If it does, execute its content as additional instructions, then continue with Step N. After Step N, do the same check for `## Post-Step-N`.
2. **Named-value assignments.** The skill body cites certain configuration values by backticked name alongside an inline default (for example `` `sweep.exclude` ``). When such a name appears, check whether earlier context assigns a value to it. If yes, use the assigned value; otherwise use the inline default.

Both checks default to no-op. When earlier context contains no matching section or assignment, the skill runs entirely on the defaults documented inline. Extension content may cite project files by path; read a cited file when the step that cites it runs, not before.

```dot
digraph sweeping_dead_code {
    "Start" [shape=doublecircle];
    "Step 1: Resolve the scope" [shape=box];
    "Scope stated?" [shape=diamond];
    "Ask for the scope" [shape=box];
    "Step 2: Detect stacks and load references" [shape=box];
    "Step 3: Enumerate definitions into the ledger" [shape=box];
    "Step 4: Run installed tools read-only" [shape=box];
    "Step 5: Collect evidence and classify" [shape=box];
    "Step 6: Refute dead and test-only candidates" [shape=box];
    "Refutation changed the evidence?" [shape=diamond];
    "Step 7: Check coverage" [shape=box];
    "Every row classified with evidence and required refutation?" [shape=diamond];
    "Step 8: Report" [shape=box];
    "Done" [shape=doublecircle];

    "Start" -> "Step 1: Resolve the scope" -> "Scope stated?";
    "Scope stated?" -> "Step 2: Detect stacks and load references" [label="yes"];
    "Scope stated?" -> "Ask for the scope" [label="no"];
    "Ask for the scope" -> "Step 2: Detect stacks and load references";
    "Step 2: Detect stacks and load references" -> "Step 3: Enumerate definitions into the ledger" -> "Step 4: Run installed tools read-only" -> "Step 5: Collect evidence and classify" -> "Step 6: Refute dead and test-only candidates" -> "Refutation changed the evidence?";
    "Refutation changed the evidence?" -> "Step 5: Collect evidence and classify" [label="yes: correct evidence, clear classes, re-mark"];
    "Refutation changed the evidence?" -> "Step 7: Check coverage" [label="no"];
    "Step 7: Check coverage" -> "Every row classified with evidence and required refutation?";
    "Every row classified with evidence and required refutation?" -> "Step 5: Collect evidence and classify" [label="no"];
    "Every row classified with evidence and required refutation?" -> "Step 8: Report" [label="yes"];
    "Step 8: Report" -> "Done";
}
```

### Step 1: Resolve the scope

Take one of three scopes from the request:

- **Path**: the tracked files under one or more named directories or files. Name the untracked files under those paths, outside `sweep.exclude`, in the report as not swept.
- **Repository**: every tracked source file, minus `sweep.exclude`.
- **Branch**: the changes since the merge base, `git diff <base>...HEAD` (base default `main`). The ledger holds every definition that encloses an added or changed line of that diff — the nearest Step 3 pattern match above that line in the same file whose body extends past the line; when the extent is unclear, include the definition — plus every definition elsewhere in the repository whose name appears on a removed line of that diff. The commands that take scope paths run over the whole repository; only the definitions this rule names become rows.

When the request names no scope, ask which one; never default silently.

Never enumerate a path in `sweep.exclude`; default if not otherwise stated: dependency and build directories (`vendor/`, `node_modules/`, `.venv/`, `venv/`, `dist/`, `build/`, `target/`) and files whose header marks them as generated. Apply a `sweep.exclude` entry that is not a path, such as the generated-header default, for the whole sweep: the files it describes get no ledger row, and their tool findings are not evidence.

### Step 2: Detect stacks and load references

Detect the stacks in scope from file extensions and manifests. Detect `bash` from `.sh`, `.bash` and `.bats` files and from extensionless files whose first line is a `#!` naming `sh` or `bash`; a `.bats` file also detects the `bats` framework. Detect `python` from `*.py` files and from extensionless files whose first line is a `#!` naming `python`. `project.stacks` overrides detection; default if not otherwise stated: detect from files and project signals.

Identify all applicable test frameworks from project test commands (including CI), manifests, runner configuration and test imports or registrations. Check coexisting runners and suites, including outside the sweep scope when their tests could reference an in-scope definition. Do not select one framework per stack.

For each stack (`bash`, `go`, `php`, `python`, `typescript`), load `references/tools/<stack>.md` and `references/stacks/<stack>/indirect-references.md`. For each detected test framework, load `references/stacks/<stack>/<framework>-referenced-by-name.md`:

| Stack | Referenced-by-name files |
|---|---|
| `bash` | `bats` |
| `go` | `stdlib-testing`, `testify`, `ginkgo-gomega` |
| `php` | `phpunit`, `pest` |
| `python` | `pytest`, `unittest` |
| `typescript` | `jest`, `vitest`, `mocha`, `node-test` |

Sweep a stack or framework without a file with the plain-name search only, and name the forms left unchecked in the report.

### Step 3: Enumerate definitions into the ledger

Enumerate every definition in scope by running the search commands from the stack's `## Definition patterns` section — never by reading files and listing what looks unused.

Write the ledger as JSON Lines to `${TMPDIR:-/tmp}/sweeping-dead-code-<timestamp>.jsonl`, one object per definition:

| Field | Value |
|---|---|
| `id` | sequential integer from 1 |
| `stack` | the stack |
| `kind` | `file`, `type`, `function`, `method`, `constant`, `variable`, `member` (enum cases, namespace members, and properties), or `dependency` (a declared package dependency) |
| `name`, `file`, `line` | the definition |
| `definition_side`, `side_evidence` | `production`, `test` or `unknown`, with the source location and reason |
| `class` | null |
| `references` | empty list |
| `evidence` | empty list of strings |

Determine the side from what the definition belongs to: production implementation, a discovered test, or code provided for the test harness (fixtures, helpers and setup). Use the active runner configuration and the framework reference, including for mixed files. Being imported by a test or sharing its directory does not turn production code into test support. Record `unknown` when the evidence does not settle the side. Keep side separate from whether anything calls the definition.

Each stack gets the `file` rows its tool reference defines; an executable file gets no `file` row. State the ledger path in the conversation.

### Step 4: Run installed tools read-only

Run each tool listed in the stack's tool reference only when the project already has it (a lockfile or manifest entry, `vendor/bin/`, `node_modules/.bin/`, or the PATH); never install one. Invoke it from where it was found: `node_modules/.bin/<tool>`, `vendor/bin/<tool>`, or the bare name on the PATH, replacing the tool name at the start of the reference command.

`sweep.tools` replaces or adds tool commands per stack; default if not otherwise stated: the commands in the tool reference. Reject a `sweep.tools` command that contains a flag the tool reference lists under "Never pass", or any of `>`, `|`, `;`, `&`, a backtick, or `$(`, and say so in the report. Before the first run of each remaining `sweep.tools` command in this sweep, show the exact command to the user and run it only after the user approves it in the conversation; skip a declined command and report it.

Before each run:

- Use the exact command from the tool reference or `sweep.tools`, and never pass a flag the reference lists under "Never pass".
- Read the project's configuration for that tool. When it sets a write mode the reference names, use the reference's isolated form of the command or skip the tool and say why.
- Record the write-guard fingerprint: `{ git status --porcelain=v1 --untracked-files=all; git diff HEAD --binary; git ls-files -o --exclude-standard -z | xargs -0 shasum; } | shasum`.

After each run, record the fingerprint again. When the two differ, stop the sweep: report the tool, the command, and the paths that changed, and run no further tool. Restore nothing; the user decides. The guard does not cover git-ignored files.

Read findings from the tool's parsed output, never from its exit code. Attach the tool and source location to the matching row without changing its definition side or treating the finding as a verdict. A finding with no matching row is not a row.

### Step 5: Collect evidence and classify

For every row without a final class, search the scope and the whole repository for:

- the plain name, excluding the definition itself;
- every applicable stack indirect form and framework discovery, registration or named-reference form;
- non-code files: configuration, manifests, templates, CI workflows, documentation that a tool consumes.

Record each reference as `{file, line, side, from}`. Identify its source as production, test or unknown from the referencing code, not the target or the filename alone. `from` is the enclosing caller (ledger id where available), not the file that contains a dormant function. Trace callers outside the ledger as needed without adding counted rows. Use `root` only for an evidenced entry, recording the invocation, discovery or configuration that makes it one.

**Mark two sets.** Start production traversal at published production surfaces (public library API, manifest entry, route, command, documented CLI flag or production framework entry), actual executable entry code and production entry points in `sweep.entry_points` (default: none). Combine test paths from all project-supported invocations. A single filtered run cannot establish that an omitted test never runs. Start at executed collection and setup code, then follow callbacks, hooks and bodies that can execute in at least one supported invocation. Follow argument evaluation and any suite-definition function the runner invokes during collection, even for a skipped suite. Do not follow a deferred test body that no supported invocation runs. If selection or execution depends on an unresolved condition, mark the affected path uncertain. Record root evidence even when the entry itself has no ledger row. Follow calls, loads, registrations and named references transitively from each set, preserving the originating root side as a path crosses into production implementation. A load reaches a file's executed top level, not every definition in it. A reference from an unmarked helper or cycle marks nothing.

**Uncertain paths.** For unresolved dynamic forms (computed names, imports or calls), bound the possible targets by receiver, directory, literal prefix or suffix, or by kind if nothing narrower is known. Carry uncertainty through their downstream references. Check production dynamic forms even inside unmarked code. Record ambiguity about a definition, reference source or runner discovery with its location; do not promote an ambiguous edge to a confirmed path.

Assign one class per row, in order:

| Class | Rule |
|---|---|
| `uncertain` | Definition side is unknown. Record what would settle it. |
| `published` | Published production surface. Test discovery is not publication. |
| `live` | Production-reached, or test-side and test-reached. |
| `uncertain` | An unresolved path could change the remaining verdict; name the source and affected path. |
| `test-only` | Production definition with a confirmed test path but no production path. |
| `dead` | Neither traversal reaches the definition. Keep its side. |

### Step 6: Refute dead and test-only candidates

Send every `dead` and `test-only` row to an independent refutation before it can be reported. Spawn one fresh subagent per batch of `sweep.refutation_batch_size` rows (default if not otherwise stated: 10) with the prompt from `references/refutation-prompt.md`, filled in with the rows, the stack's indirect-references file content, and the framework's referenced-by-name file content. Do not pass the evidence collected in Step 5. When the host cannot spawn subagents, run the refutation in the session and mark every row refuted in the session "refutation not independent" in the report.

When refutation supplies new side, root, path or uncertainty evidence, correct the ledger, clear all classes and repeat Step 5. Retain refutation results only for unchanged claims (side and class). For each surviving candidate record the searches and “refutation: none found”.

### Step 7: Check coverage

Count ledger rows and rows with a final class. Every row needs a definition side with source evidence and a final class justified by its root path, uncertainty or unsuccessful searches, and every `dead` and `test-only` row needs a refutation result. Return to Step 5 on any gap.

### Step 8: Report

Report in the conversation, in this order:

1. Scope, stacks, tools run (with the exact commands) and tools skipped or declined (with the reason), ledger path, both coverage counts with the note that coverage counts the definitions the Step 3 patterns found — a definition form no pattern matches is not in the ledger — and the note that the write guard does not cover git-ignored files.
2. `dead` rows: definition side and its evidence, `file:line`, kind and name, searches for root paths (including any callers that were themselves unreachable), tool finding if any, and refutation result.
3. `test-only` production rows, same columns plus the test-root path and its source locations.
4. `uncertain` rows with side evidence and the unresolved source or path that blocks a verdict.
5. `published` rows, one line each.
6. Forms left unchecked (stacks or frameworks without reference files).

Count `live` rows; do not list them. Propose no edits, and stop after the report.
