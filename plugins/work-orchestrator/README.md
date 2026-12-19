# Work Orchestrator

Orchestrate implementation and review work through dispatched workers — the OpenAI Codex CLI (GPT-6 models) and Claude subagents — with a task-strategy workflow, model and reasoning-effort routing, fenced write scopes, and independent two-worker verification.

**This plugin is opinionated.** It encodes one way of dispatching work, not the way. Its directives come from three sources of unequal strength: vendor documentation, small local experiments recorded in `docs/`, and one maintainer's experience of what produced better results at lower cost on real work. Where those disagree, experience broke the tie. The goal is better, not optimal — if your work has a different shape, expect to disagree with some of it, and prefer copying the plugin over working around it.

## Overview

When significant implementation or review work runs through dispatched workers, the session becomes an orchestrator: it owns specs, triage, adjudication, git, and write authority, and it conserves its own context by not re-doing worker verification. The `orchestrating-subagent-work` skill pins that role down as a workflow:

- **Pre-flight and consent gate** — codex availability is checked before any planning or dispatch; a codex-less run requires explicit user consent in the current conversation.
- **Strategy before dispatch** — every task states its checkpoints, actors, efforts, dispatch order, verification shape, and named assumptions as a compact chat message before the first worker runs.
- **Model and effort routing**: checkpoints route to GPT tiers or to a Claude tier duty definition, spawned with the model and reasoning effort the routing table names, with codex-less substitutions; tier 4 is reachable only by escalation.
- **Fenced writes, bounded verdicts** — workers never write repo files by default; a worker writes only inside an explicitly fenced write scope, and every worker-written change is diff-reviewed by an independent worker. An implementer's final message carries only a bounded verdict.
- **Two-worker verification** — every load-bearing result reaches producer-plus-independent-confirmer confirmation; a dual-confirmed result is final and the orchestrator does not re-verify it. Time pressure adapts scope, never verification.
- **Deviation handling** — dispatch failures, contradicted assumptions, scope surprises, and disputed results route through an explicit adapt-and-announce loop instead of silent plan changes.

The skill is host-specific to Claude Code; the Codex CLI appears as a dispatched worker, not as the host.

## Installation

```bash
/plugin install work-orchestrator@itb-ai-tools
```

**Restart Claude Code** after installing or updating so the agent definitions load.

work-orchestrator requires Claude Code 2.1.293 or later. The skill passes model and reasoning effort as spawn arguments, and Claude tier 1 spawns require the `haiku` alias to resolve to Haiku 5.5.

The `llm-author` plugin is declared as a dependency and auto-installs with this one; its `prompt-engineering` skill supplies the per-family worker-prompt rules.

Codex CLI worker dispatch requires a `codex` binary whose pre-flight dispatch exits zero. The skill checks availability and asks for consent before running codex-less.

The skill runs on universal defaults: gates enumerated from the build configuration at dispatch time, the universal banned-command and conduct-rule lists, and the routing table as shipped.

## Skills

### orchestrating-subagent-work

**Triggers:** substantial implementation or review work — multi-file changes, review rounds, verification passes; before the first codex dispatch, subagent spawn, or inline write.

**References** (loaded on demand):

- `references/model-routing.md` — the tier mapping table, checkpoint-to-actor routing table, verification shape, effort ladder, severity-label calibration, and codex-less substitutions
- `references/worker-prompts.md` — the review, implementer, and single-worker prompt-block protocols every worker receives, the bounded implementer verdict, and the trust boundaries on worker output
- `references/codex-dispatch.md` — codex invocation hygiene and the `codex exec resume` mechanics
- `references/revalidation-loop.md` — the re-validation digraph, its fix rounds, and the codex-less re-validation rule

Worker-prompt phrasing is not written into the skill. Once the strategy has named its actors, the skill invokes `llm-author:prompt-engineering` in Ruleset mode for the model families in play, writes the returned ruleset to a session-scoped file outside the repository, and re-reads it before building each worker prompt. Every worker still receives the same blocks with the same content; only the wording adapts to the family the checkpoint routes to.


## Agents

The plugin ships 12 agent definitions, one per duty. A definition carries the duty contract (input, task, output, boundaries) and the tool restrictions; it pins no model and no reasoning effort. The orchestrating skill picks both per spawn through the Agent tool's `model` and `effort` arguments, following the routing table in `references/model-routing.md`, so one `implement` definition serves a fix batch whose items interact across files on Claude tier 2 at `high` and a cross-package rework on Claude tier 3 at `medium`.

| Definition | Duty | Agent tool | Routing table assignment |
|---|---|---|---|
| `search` | Locate code, symbols, convention instances | no | Claude tier 1, `low` |
| `extract` | Mechanical enumeration or extraction into a stated schema | no | Claude tier 1, `low` |
| `gate-run` | Run gate commands and transcribe the result | no | Claude tier 1, `low` |
| `lookup` | Answer one closed question from a stated scope | no | Claude tier 2, `low` |
| `source-read` | Read one source end to end and answer from its text | no | Claude tier 2, `medium` |
| `adversarial-check` | Try to refute a claim against its artifact, blind to the producer's reasoning | yes | Claude tier 2, `high` |
| `escalated-check` | Re-check a claim a cheaper check left thin | yes | Claude tier 3, `medium` |
| `review` | Review one scope against its contract and decisions | yes | Claude tier 2, `high` (codex-less review default) |
| `root-cause` | Establish the mechanism behind an observed behavior | yes | Claude tier 3, `high` |
| `source-conflict` | Decide which of two disagreeing sources holds | yes | Claude tier 3, `xhigh` |
| `design` | Produce an approach from fresh context | yes | Claude tier 3, `xhigh` |
| `implement` | Apply decided designs inside a fenced file list | yes | Claude tier 2 `medium` or `high`, Claude tier 3 `medium`, per checkpoint |

Each `description` is a selection contract (what the dispatch must supply, what comes back, what the agent can do, and what it reports instead of doing), so an orchestrating model picks on the contract rather than on matched examples. Every spawn passes `model` and `effort` explicitly. A spawn's `effort` overrides a definition's and is not replaced by `CLAUDE_CODE_SUBAGENT_EFFORT`, which applies only when nothing else names a level; `CLAUDE_CODE_EFFORT_LEVEL`, when set, overrides both a spawn's and a definition's `effort`, as the Claude Code subagent documentation states.

Seven definitions carry the Agent tool (`implement`, `review`, `adversarial-check`, `escalated-check`, `root-cause`, `source-conflict`, `design`), so a dispatched worker can spawn its own read-only subagents for legwork: locating call sites, sweeping conventions, answering closed side-questions. Nested delegation is opt-in per dispatch and always explicit: the strategy declares it per checkpoint, every dispatch to a subagent actor carries one of two directives, and the default form is "Spawn no subagents." A nested spawn names a leaf definition plus an explicit model and effort. A spawned subagent is part of the worker that spawned it and never serves as the independent confirmer. The five leaf definitions keep the Agent tool disallowed; the roster's reasoning is in `docs/nested-subagent-delegation.md`.

A spawn name is a dispatch-time argument that fails silently: it changes where the report goes without an error. A named worker is an addressable teammate whose report does not come back on its own. It finishes, writes a complete report as its final text, and delivers nothing unless it calls a message-sending tool. So the skill spawns workers unnamed, and contracts the send explicitly on the rare checkpoint that needs a name. The runs behind that are in `docs/subagent-delivery-mechanism.md`.

The routing table deliberately leaves cells empty. No row routes to `max`, which measures within noise of `xhigh` and is documented as prone to overthinking on bounded work. No row routes Claude tier 3 at `low`: a maintainer default holds that Claude tier 2 at `medium` covers that cell, extrapolated from a GPT-5 versus GPT-5-mini measurement and untested on Claude. Claude tier 3 rows outside implementation use three efforts rather than one because Opus 5 is the most effort-sensitive model measured: its own system card puts a 19-point spread across the ladder on an agentic benchmark, with the coding peak at `medium` rather than at the top. That measurement is Opus 5's; the `opus` alias resolves to Opus 5.5, which is unvalidated against it. Effort names are not calibrated the same way across the two, and Anthropic's own testing has Opus 5.5 at `medium` matching or beating Opus 5 at `high` on coding evaluations. `implement` on Claude tier 3 is capped at `medium`: on one fix batch, `medium`, `high`, and `xhigh` gave identical outcomes with about 26% and 84% more tokens at the higher two (n=2 per effort), in line with that vendor testing and with the maintainer's experience that higher efforts take longer for similar results. `implement` on Claude tier 2 is floored at `medium`: on the same batch, Sonnet 5.5 at `low` left an out-of-fence site unreported in 2 of 2 runs, where `medium` reported it in 2 of 2 (2 runs per effort, every run under an implementer prompt that carried Anthropic's Sonnet 5.5 scope and verification paragraphs and the plugin's out-of-fence rule, so the sweep does not separate those prompt additions' effect from the effort's; the 2026-09-24 Claude implementer runs lacked all three). The Claude tier 1 rows run at `low`: by default the `haiku` alias resolves to Haiku 5.5, which ran without an API error at `effort: low` in one spawn. Where an environment maps the alias to an older model, the skill treats that actor as the family it resolves to.

The reasoning and the measurements are in `docs/claude-effort-mechanism.md`. The duties were derived from Claude Code's built-in agent types rather than copied from them; `docs/builtin-agent-duty-capture.md` records how, and how to re-check after a Claude Code update.

## Documentation Sources

The `docs/` directory holds the findings the plugin's directives derive from, including the small experiments run to get them. Each file separates what was measured from what a vendor documents from what remains judgement, so a reader can see which directives rest on evidence and which rest on experience:

- `docs/codex-dispatch-experiments.md` records a private, instrumented 17-run experiment series (review and implementer runs across all three GPT-5.6 models against a known defect state, prompt-block ablations, resume-loop validation) and the accompanying real-usage record, plus a 2026-09-24 replication on a fresh fixture in which five per-model observations did not replicate, and a 2026-11-02 series on the same fixture covering the GPT-6 models (Sol, Terra, Luna) and the Claude implementer and adversarial-check cells. Most cells are single runs, so the results are directional rather than proven.
- `docs/gpt-5-6-model-family.md` — adversarially verified external research on the GPT-5.6 tier design intent, pricing, effort guidance, and Codex CLI configuration
- `docs/claude-effort-mechanism.md`: where reasoning effort is set, the 2026-11-02 checks showing the Agent tool's `effort` argument takes effect and overrides a definition, the 2026-11-02 Sonnet 5.5 effort sweep, and the per-effort measurements behind each routing row
- `docs/builtin-agent-duty-capture.md` — how the agent duties were derived from Claude Code's built-in types, what to exclude as harness-injected, which parts vary by model, and the procedure for re-checking after a Claude Code update
- `docs/subagent-delivery-mechanism.md` — the five-run experiment separating the dispatch shapes whose reports come back on their own from the one whose report does not, the sending tool's absence from a worker's default tools, the transcript recovery path, and the limits of a single-definition sample
- `docs/nested-subagent-delegation.md` — which definitions carry the Agent tool and why, the opt-in-per-dispatch rationale, and the invariants nested spawns preserve; mostly judgement, except the definition-named-spawn invariant, confirmed against Claude Code's internal type declarations
- `docs/subagent-report-shape.md` — the 25-run experiment behind the report-shape wording: tool availability ruled out as a cause, the sonnet verdict revised mid-message when placed first, and a preamble persisting in the one run with a shape rule phrased as what to avoid, against four runs with no preamble under a positively phrased rule

These source materials are preserved for reference and can be used to update or extend the plugin when a model tier revs or Claude Code changes. They are not loaded at runtime.

## Contents

```
work-orchestrator/
├── .claude-plugin/
│   └── plugin.json                      # Claude Code plugin manifest
├── CHANGELOG.md
├── CLAUDE.md                            # Development guidance
├── README.md
├── agents/                              # 12 duty definitions; model and effort set per spawn
│   ├── search.md
│   ├── extract.md
│   ├── gate-run.md
│   ├── lookup.md
│   ├── source-read.md
│   ├── adversarial-check.md
│   ├── escalated-check.md
│   ├── root-cause.md
│   ├── source-conflict.md
│   ├── design.md
│   ├── implement.md
│   └── review.md
├── docs/                                # Findings and experiments (not loaded at runtime)
│   ├── builtin-agent-duty-capture.md
│   ├── claude-effort-mechanism.md
│   ├── codex-dispatch-experiments.md
│   ├── gpt-5-6-model-family.md
│   ├── nested-subagent-delegation.md
│   ├── subagent-delivery-mechanism.md
│   └── subagent-report-shape.md
└── skills/
    └── orchestrating-subagent-work/
        ├── SKILL.md                     # Orchestration workflow with digraph
        └── references/
            ├── codex-dispatch.md        # Codex invocation and resume mechanics
            ├── model-routing.md         # Tier mapping table and checkpoint-to-actor routing table
            ├── revalidation-loop.md     # Re-validation digraph and codex-less rule
            └── worker-prompts.md        # Prompt blocks every worker receives
```

## License

MIT
