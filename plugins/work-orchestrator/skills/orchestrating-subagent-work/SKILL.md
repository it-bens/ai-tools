---
name: orchestrating-subagent-work
version: 5.1.3
allowed-tools: Skill(llm-author:prompt-engineering)
description: Use for substantial implementation or review work — multi-file changes, review rounds, verification passes; invoke before the first codex dispatch, subagent spawn, or inline write. Takes the task plus the project's gates and fences; returns a stated strategy, the dispatched work, and per-item results each carrying its confirmation status. Routes every checkpoint to a GPT tier or to a duty definition on a Claude tier dispatched with an explicit model and reasoning effort, fences every worker write, and confirms every load-bearing result with a second independent worker. Does not dispatch before the strategy is stated, run without codex unless consent is on record in the conversation, or let a single-source result stand as final.
---

# Orchestrating Subagent Work

The session is the orchestrator: it owns specs, triage, adjudication, git, and write authority — and it conserves its own context by not re-doing worker verification. Workers never write by default; a worker writes only inside a write scope its checkpoint explicitly fences, and every worker-written change is diff-reviewed by an independent worker before it stands. Dispatched workers (codex and claude subagents) are stateless specialists that receive self-contained prompts; their results are confirmed by a second, independent worker, not by the orchestrator. A result confirmed by two workers (codex counts as a worker) is final — the orchestrator verifies something itself only when a deviation routes it there. No worker is dispatched before the workflow below reaches "Execute next strategy step".

## Workflow

```dot
digraph orchestrating_subagent_work {
    "Task needs dispatched workers" [shape=doublecircle];
    "Run codex pre-flight" [shape=box];
    "codex available?" [shape=diamond];
    "Codex-less consent on record in this conversation?" [shape=diamond];
    "Ask user: proceed without codex, or halt?" [shape=box];
    "User consents to codex-less run?" [shape=diamond];
    "HALT: blocked on codex" [shape=octagon, style=filled, fillcolor=red];
    "Build task strategy in conversation" [shape=box];
    "Derive worker-prompt rules for the assigned models" [shape=box];
    "Execute next strategy step" [shape=box];
    "Deviation or unforeseen problem?" [shape=diamond];
    "Adapt strategy and announce the delta" [shape=box];
    "Adaptation drops codex from a checkpoint?" [shape=diamond];
    "Adaptation restores codex to a checkpoint?" [shape=diamond];
    "Adaptation assigns a model the ruleset does not cover?" [shape=diamond];
    "All checkpoints closed?" [shape=diamond];
    "Verify and report" [shape=box];
    "Task complete" [shape=doublecircle];

    "Task needs dispatched workers" -> "Run codex pre-flight";
    "Run codex pre-flight" -> "codex available?";
    "codex available?" -> "Build task strategy in conversation" [label="yes"];
    "codex available?" -> "Codex-less consent on record in this conversation?" [label="no"];
    "Codex-less consent on record in this conversation?" -> "Build task strategy in conversation" [label="yes"];
    "Codex-less consent on record in this conversation?" -> "Ask user: proceed without codex, or halt?" [label="no"];
    "Ask user: proceed without codex, or halt?" -> "User consents to codex-less run?";
    "User consents to codex-less run?" -> "Build task strategy in conversation" [label="yes"];
    "User consents to codex-less run?" -> "HALT: blocked on codex" [label="no"];
    "Build task strategy in conversation" -> "Derive worker-prompt rules for the assigned models";
    "Derive worker-prompt rules for the assigned models" -> "Execute next strategy step";
    "Execute next strategy step" -> "Deviation or unforeseen problem?";
    "Deviation or unforeseen problem?" -> "All checkpoints closed?" [label="no"];
    "Deviation or unforeseen problem?" -> "Adapt strategy and announce the delta" [label="yes"];
    "Adapt strategy and announce the delta" -> "Adaptation drops codex from a checkpoint?";
    "Adaptation drops codex from a checkpoint?" -> "Codex-less consent on record in this conversation?" [label="yes"];
    "Adaptation drops codex from a checkpoint?" -> "Adaptation restores codex to a checkpoint?" [label="no"];
    "Adaptation restores codex to a checkpoint?" -> "Run codex pre-flight" [label="yes"];
    "Adaptation restores codex to a checkpoint?" -> "Adaptation assigns a model the ruleset does not cover?" [label="no"];
    "Adaptation assigns a model the ruleset does not cover?" -> "Derive worker-prompt rules for the assigned models" [label="yes"];
    "Adaptation assigns a model the ruleset does not cover?" -> "Execute next strategy step" [label="no"];
    "All checkpoints closed?" -> "Execute next strategy step" [label="no"];
    "All checkpoints closed?" -> "Verify and report" [label="yes"];
    "Verify and report" -> "Task complete";
}
```

### Run codex pre-flight

Run this node at task entry before any planning or dispatch, and again whenever an adaptation proposes restoring codex to a checkpoint. Ping codex as a fresh non-implementer dispatch per `references/codex-dispatch.md`, on GPT tier 1 from the mapping table in `references/model-routing.md` at `low` effort, with the prompt `Reply with pong.` Codex is available when the dispatch exits zero; otherwise it is unavailable, and the report names the error line. Do not use `codex login status` as the check: it can report `Not logged in` while codex requests work. Report the pre-flight result in one line before continuing.

### Codex-less consent on record in this conversation?

Search the current conversation for an explicit user statement authorizing work without codex. It counts only when it names this task or is an unqualified general authorization; when it is unclear whether an earlier, narrower statement covers the current task, the answer is no. Only statements in this conversation count — memory files, prior sessions, and inferred preferences never do.

### Ask user: proceed without codex, or halt?

Use AskUserQuestion. Present exactly two options: proceed without codex (name the substitutions from the routing table that will apply), or halt (restore codex). Dispatch nothing — including claude-only workers for "independent" parts of the task — while this question is open. Partial dispatch before consent is a violation.

### HALT: blocked on codex

Report the pre-flight evidence verbatim (command, exit code, error line) and stop the task. Do not start reduced-scope work as a substitute.

### Build task strategy in conversation

Read `references/model-routing.md` and apply it. State the strategy as a compact chat message — never write it to a file. One line per checkpoint; no explanations, no justifications. It covers:

1. The checkpoints (review rounds, fix batches, verification passes, sweeps).
2. Per checkpoint: actor (codex model / duty definition and claude model / session), effort, and dispatch order (codex dispatches sequential; read-only subagent fan-outs may run parallel to a background codex run) — plus any routing-table optional pass being omitted, and, per checkpoint whose actor's definition permits the Agent tool, whether its dispatch delegates nested subagents. Nested delegation is off by default; declare it on only when the user asked for it in this conversation or the checkpoint's scope makes the delegable legwork plain, and name that reason. Either way the dispatch states the choice explicitly.
3. Verification: which independent worker confirms which output. Default shape: every load-bearing result reaches two-worker confirmation — producer plus an independent confirmer. A result is load-bearing when it feeds a write to the tree, a reported conclusion, or a checkpoint closure; when unsure, it is load-bearing. Sandbox gate claims are re-run outside the sandbox by a worker, not the orchestrator.
4. Named assumptions whose breach triggers adaptation — always including any stated deadline or token/quota budget.

Dispatch immediately after stating the strategy; do not wait for approval or acknowledgement. The first arrival at this node always produces the full strategy message — including when it was reached through the consent gate. Only on re-entry after a mid-task adaptation does the announced delta serve as the strategy amendment; update the affected checkpoints and do not restate the rest.

### Derive worker-prompt rules for the assigned models

Invoke `llm-author:prompt-engineering` in Ruleset mode once, after the strategy has named its actors; one invocation covers every model the strategy assigned. Coverage is per model, not per vendor: a ruleset derived for Sonnet 5.5 and Opus 5.5 does not cover Fable 5.2. On re-entry after an adaptation assigns a model the file does not cover, invoke Ruleset mode again for the uncovered models only and append the result to the same file. State all three inputs it resolves so it asks for none:

- The model families in play. GPT tiers map to `gpt-6-luna` (GPT-6), `gpt-6.1-terra` and `gpt-6.1-sol` (GPT-6.1), and `gpt-6.3-astra` (GPT-6.3). Claude tiers map to the `haiku` alias (Haiku 5.5, a Claude 5 release), the `sonnet` alias (Sonnet 5.5, a later Claude 5 release whose effort names are recalibrated against Sonnet 5's), the `opus` alias (Opus 5.5, a later Claude 5 release whose effort names are not calibrated the same way Opus 5's are), and the `fable` alias (Fable 5.2, a Claude 5 release); where the environment maps an alias to an older model, treat that actor as the family it resolves to. For a model `prompt-engineering`'s guides do not name, state the closest family they do name.
- The dispatch path per family: a CLI process receiving a piped string for codex, a subagent spawn for a claude worker. Neither takes API parameters.
- The two artifact types to be authored: review prompts and implementer prompts, per `references/worker-prompts.md`.

Require of the ruleset:

- The lever order per family. Claude actors: set the effort first, then adapt wording only where behavior still misses at that effort. GPT-6 actors: check the prompt for a missing success criterion, dependency rule, tool-routing rule, or verification loop before raising the rung.
- Leanness as each instruction stated once with contradictions removed — never as a dropped block.
- A worker's verification duties are never removed; they come from `references/worker-prompts.md` and the agent definition.

Write the returned ruleset to a non-permanent file outside the repository and state its path in one line. The file is session-scoped: never committed, never placed under a project path, never reused across tasks.

### Execute next strategy step

Dispatch the current checkpoint's worker per the strategy.

Read `references/worker-prompts.md` before the first dispatch of any checkpoint and build the prompt from it. It governs every worker — codex and subagent alike — and a codex-less run keeps every block; skipping it dispatches implementers with no fence and no gates. Read `references/revalidation-loop.md` before the first fix round that follows a review.

Adjudicate on the worker's final verdict — per-item status, deviations, the not-verified list, anything the designs did not account for, and any reach outside the fence.

Read the derived ruleset file before building each worker prompt, and phrase the prompt per its rules for the family this checkpoint's actor belongs to. The blocks and their content do not change with the family.

- Codex dispatches: additionally read `references/codex-dispatch.md` for invocation hygiene. Codex runs through the CLI only (`codex exec`); never through an MCP transport.
- Subagent spawns: set `subagent_type` to the duty definition the routing table names (`work-orchestrator:<definition>`), and pass the row's effective model and effort as the spawn's `model` and `effort` arguments on every spawn — the definitions pin neither, so an omitted argument runs on whatever the session supplies. Spawn the worker without a name — a named worker's final message does not arrive on its own. A checkpoint that genuinely needs a named worker states sending the final message as that worker's last action, inside its prompt's output contract (REPORT for implementers, OUT otherwise). When a worker finishes and its final message has not arrived, extract only the final assistant block from that worker's persisted transcript under `~/.claude/projects/<project-slug>/<session-id>/subagents/`; never read such a transcript whole. A worker's claim to have sent its final message never substitutes for the message itself. Every subagent dispatch carries the nested-subagent directive per `references/worker-prompts.md` §Nested subagents — the strategy's per-checkpoint declaration picks the form, and absent a declaration the form is spawn-none. Include the honesty and fail-hard directives the worker must follow; workers inherit nothing from the session. The orchestrator stays the sole file writer unless a checkpoint explicitly fences a worker's write scope.
- Any result handed to the user mid-task carries an explicit per-item confirmation status (dual-confirmed / single-source / unverified); single-source and unverified items are labeled as such and never presented as final.

### Deviation or unforeseen problem?

Check after every dispatch returns and whenever new information arrives between dispatches. Deviation triggers: dispatch failure or timeout; codex auth/quota loss; results contradicting a named strategy assumption; scope larger than decomposed; gate failure; a worker returning empty, off-profile, or out-of-scope output; a worker finishing without its final message arriving; a worker having written files it was not fenced to write; the user's time or budget constraint no longer fitting the remaining strategy; codex availability regained (a user statement or restored access) during a codex-less run; producer and confirmer disagreeing about a result; a result unable to obtain its second confirmation; orchestrator-observed evidence of a defect in a result already marked final.

### Adapt strategy and announce the delta

Revise the affected checkpoint assignments (actor, model, effort, order, scope) against the routing table. Announce the delta in the conversation — what changed, why, and what stays — before the next dispatch. Never continue silently on a changed plan. For a disputed or unconfirmable result, the escalation ladder is: a third worker, then a tier-4 worker, then direct orchestrator verification of that item — the only route by which the orchestrator verifies anything itself. Time pressure adapts scope, never verification: shrinking a checkpoint is announced like any other delta; skipping verification is not an available adaptation. Adaptation may also restore codex to remaining checkpoints; announce a proposed restoration as conditional on its pre-flight, which runs next. If results contradict the task's own premise, stop and surface to the user instead of adapting around it.

### Adaptation assigns a model the ruleset does not cover?

When an adaptation assigns a model the ruleset file does not cover — a tier-4 escalation, or codex restored mid-run to a tier the ruleset lacks — take the yes branch into §Derive worker-prompt rules for the assigned models and derive rules for the uncovered models only. Otherwise execute the next strategy step.

### Verify and report

A result confirmed by two workers — producer plus an independent confirmer (codex counts as a worker) — is final; the orchestrator must not verify it again. Before closing, check the confirmation ledger: every load-bearing result is dual-confirmed or was resolved through the deviation path — labeling never substitutes for either; only non-load-bearing results may close as labeled single-source or unverified. Finding verdicts use the vocabulary confirmed / mechanism confirmed / adjudicated / not verified / disputed. The orchestrator's own closing work is adjudication and reporting: merge confirmed results, resolve accepted-decision triage, close checkpoints. Reporting to the user counts as acting: every reported item carries its confirmation status. Report the outcome, per-checkpoint results, and any consent decisions taken.
