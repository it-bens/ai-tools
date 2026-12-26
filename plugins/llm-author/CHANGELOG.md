# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/).

## [3.17.0] - 2026-12-19

### Changed

- Every reference read and every load of another skill in the five skills is either required or optional. A required read has a bold STOP paragraph at its step and a matching stop gate in the skill's digraph: `writing-handoff-prompts` and `writing-session-feedback` load `prompt-engineering (llm-author)` in full before drafting, and `writing-handoff-prompts` reads `references/referent-verification.md` in full before the value check; `rule-file-writing` reads the rules-file skeleton before drafting, `essential-vs-ballast.md` before Pass 1, and `techniques.md` and `three-angle-pattern.md` before Pass 2; `prompt-engineering` reads the target-model guide on the Claude 4, GPT, GLM 4.7 and Gemini 3 paths, `claude-5-guide.md` for a Claude 5 ruleset or a Sonnet 5.5 or Haiku 5.5 target, the per-model checklist guide before a migration, and section 13 or 14 of `output-formats.md` before delivering a dispatched prompt or a ruleset. Every other pointer, including `claude-5-guide.md` for other Claude 5 targets, the technique and pattern deep dives, and the examples, is marked optional

## [3.16.0] - 2026-12-18

### Added

- pi support: `package.json` makes the plugin the npm package `@it-bens-ai/llm-author`, which ships the five skills. Install it with `pi install npm:@it-bens-ai/llm-author`. pi names the skills without the plugin prefix and ignores the `model`, `user-invocable`, and `allowed-tools` frontmatter

### Changed

- `writing-handoff-prompts` and `writing-session-feedback` name the skill they craft with as `prompt-engineering (llm-author)` instead of `llm-author:prompt-engineering`, so the name also matches the skill on pi. Their `allowed-tools` entry keeps the Claude Code name

## [3.15.0] - 2026-12-18

### Changed

- `writing-handoff-prompts` reads the referent-verification rule from its own `references/referent-verification.md` when it checks the draft's values, so the rule applies on Claude Code, Codex and pi alike. The rule moved there from `rules/referent-verification.md`; copy it from the new path to `~/.claude/rules/` for session-wide use. The value check also sends back a draft that re-types a set a named source holds, as the rule requires

### Removed

- The `hooks/` that delivered the rule on Claude Code (`PostToolUse` on the skill, `UserPromptSubmit` on prompts that mention a handoff) and their BATS tests under `plugin-tests/llm-author/`. A handoff written without invoking `writing-handoff-prompts` no longer receives the rule from the plugin on Claude Code

## [3.14.2] - 2026-11-03

### Fixed

- The Gemini 3 output template, guide, and adaptation example name Gemini 3 model IDs (`gemini-3.8-flash`, `gemini-3.1-pro-preview`) instead of Gemini 2.0 IDs.
- The Python samples in the Gemini 3 guide and adaptation example use the `google-genai` SDK (`genai.Client` and `client.models.generate_content` with `types.GenerateContentConfig`) in place of the deprecated `google-generativeai` package.
- The Gemini 3 guidance and samples leave `temperature`, `top_p`, and `top_k` unset instead of fixing temperature at 1.0, and the guide drops its per-task parameter table. Google's docs state that Gemini 3.6 and later models ignore these values and that earlier Gemini 3 models should keep the defaults.
- `docs/gemini-prompting-strategies.md` is a fresh verbatim copy of Google's prompting-strategies page (fetched 2026-11-03), with a source line. The old copy told readers to keep temperature at 1.0 for Gemini 3; the current page says Gemini 3.6 and later models ignore `temperature`, `top_p`, and `top_k`.

## [3.14.1] - 2026-11-03

### Fixed

- Correct the supported Claude prefill boundary to 4.5 and earlier.

## [3.14.0] - 2026-11-02

Anthropic released Claude Sonnet 5.5 and Claude Haiku 5.5, which join Opus 5.5 and Fable 5.1 as current models while Opus 5, Sonnet 5, and Fable 5 become legacy. OpenAI added GPT-6.1 Sol and GPT-6.1 Terra to the GPT-6 family and updated GPT-6 Luna on October 29 without a new model ID in the family listing. The `prompt-engineering` guides listed Opus 5, Sonnet 5, and Fable 5.1 as the Claude lineup with no Sonnet 5.5 or Haiku 5.5 guidance, and stated that GPT-6 has no Terra tier. Sonnet 5.5 recalibrates its effort levels against Sonnet 5 and rejects forced `tool_choice`; Haiku 5.5 is the first Haiku model with effort levels and defaults to `medium`; GPT-6.1 Sol drops the `none` effort that GPT-6 Sol supports, and GPT-6.1 Terra is positioned for visual reasoning, computer use, and writing rather than as the balanced tier.

Sources: [Prompting Claude Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5.md), [What's new in Claude Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/whats-new-sonnet-5-5.md), [Prompting Claude Haiku 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5), [What's new in Claude Haiku 5.5](https://platform.claude.com/docs/en/models/haiku-5-5/whats-new-haiku-5-5), [Claude Haiku 5.5 overview](https://platform.claude.com/docs/en/models/haiku-5-5/overview), [Effort](https://platform.claude.com/docs/en/build-with-claude/effort.md), [Models overview](https://platform.claude.com/docs/en/models/overview.md), [Using GPT-6](https://developers.openai.com/api/docs/guides/latest-model.md), the [GPT-6.1 Sol](https://developers.openai.com/api/docs/models/gpt-6.1-sol.md) and [GPT-6.1 Terra](https://developers.openai.com/api/docs/models/gpt-6.1-terra.md) model pages, the [GPT-6 Luna October 29 system-card addendum](https://deploymentsafety.openai.com/gpt-6-luna-october-28-2026-addendum/gpt-6-luna-october-28-2026-addendum.pdf), and the Codex OpenAI Docs skill's [GPT-6 upgrade reference](https://github.com/openai/codex/blob/rust-v0.166.0/codex-rs/skills/src/assets/samples/openai-docs/references/upgrading-to-gpt-6-astra.md). Where the Codex upgrade reference and the living Using GPT-6 page disagree (the reference lists no GPT-6.1 Terra and an older Fast mode data-residency note), the skill follows the living page.

### Added

- `references/claude-5-guide.md`: a "Sonnet 5.5" per-model section (recalibrated effort levels and starting levels, behavior that shifts with effort, carry-through, review-restraint, ideas-first, verification, and search prompts, `between_tools` in place of disabled thinking, mid-turn user messages) with a Sonnet 5 → Sonnet 5.5 checklist, and a "Haiku 5.5" per-model section (effort levels in place of `budget_tokens`, today's date and a search nudge, early-stopping and verification prompts, refusal handling) with a Haiku 4.5 → Haiku 5.5 checklist
- `references/openai-gpt-guide.md`: GPT-6.1 Sol and GPT-6.1 Terra rows in the GPT-6 table with their reasoning efforts and defaults, the October 29 GPT-6 Luna update, and a "GPT-6 Sol → GPT-6.1 Sol, GPT-5.6 Terra → GPT-6.1 Terra" migration section
- `docs/`: ten vendor pages saved: the Sonnet 5.5 prompting and what's-new pages, the Haiku 5.5 prompting, what's-new, and overview pages, the effort page, the GPT-6.1 Sol and GPT-6.1 Terra model pages, the GPT-6 Luna October 29 addendum, and the Codex GPT-6 upgrade reference. The pages are verbatim; the addendum has chart descriptions added for its figures.

### Changed

- Removed the Codex subagent starting-effort figures because no current source supports them.
- `references/claude-5-guide.md`: the lineup names Opus 5.5, Sonnet 5.5, Haiku 5.5, and Fable 5.1 as current and Opus 5, Sonnet 5, and Fable 5 as legacy; the effort defaults, the breaking-changes table, the token-count note, the `max_tokens` ceiling, the verification note, and Model Selection cover Sonnet 5.5 and Haiku 5.5
- `references/openai-gpt-guide.md`: the "no Terra" statement is replaced by the GPT-6 family (GPT-6 Astra, GPT-6.1 Sol, GPT-6.1 Terra, GPT-6 Luna); the `none` effort and Chat Completions tool-calling limits, the GPT-5.6 → GPT-6 steps, and the adaptation table name GPT-6.1 Sol and Terra
- `SKILL.md` (prompt-engineering): description triggers cover GPT-6.1, Sonnet 5 → Sonnet 5.5, Haiku 4.5 → Haiku 5.5, and GPT-6 Sol → GPT-6.1 Sol migration; the target-model list, Claude 5 lineup, effort guidance for Sonnet 5.5 and Haiku 5.5, breaking-changes line, Claude 4 → Claude 5 migration section, and OpenAI adaptation section name the current models
- `references/output-formats.md`, `examples/system-prompt-template.md`, `examples/prompt-chain-template.md`, `examples/claude-4-to-5-migration.md`, and `examples/openai-gpt-adaptation.md`: model lists, effort defaults, and checklist lines name Sonnet 5.5, Haiku 5.5, GPT-6.1 Sol, and GPT-6.1 Terra
- `docs/claude-models-overview.md` refetched for the current lineup; `docs/using-gpt-6.md` refetched for current GPT-6 guidance
- All five skills' frontmatter `version` is 3.14.0
- Both manifests carry 3.14.0; the Claude Code manifest description, `AGENTS.md`, `README.md`, and `project/` name Sonnet 5.5, Haiku 5.5, GPT-6.1 Sol, and GPT-6.1 Terra; the `README.md` docs count is 47

## [3.13.0] - 2026-09-23

Anthropic released Claude Opus 5.5 and made it the recommended starting model; OpenAI released the GPT-6 family (Astra, Sol, Luna). The `prompt-engineering` guides described Opus 5, Sonnet 5, and Fable 5 as the current Claude lineup with `high` as the universal effort default, and GPT-5.6 as the current OpenAI generation. Opus 5.5 defaults to `medium`, rejects forced `tool_choice`, and adds the `reasoning_extraction` refusal; GPT-6 drops the Terra tier, puts Astra above Sol, and ships prompting guidance observed on Astra that OpenAI applies to the whole family as a starting point to evaluate per model.

Sources: [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5), [What's new in Claude Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/whats-new-opus-5-5), [Migrating to Claude Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide), [Models overview](https://platform.claude.com/docs/en/models/overview), [Using GPT-6](https://developers.openai.com/api/docs/guides/latest-model), the [GPT-6 Sol](https://developers.openai.com/api/docs/models/gpt-6-sol), [Luna](https://developers.openai.com/api/docs/models/gpt-6-luna), and [Astra](https://developers.openai.com/api/docs/models/gpt-6-astra) model pages, [Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra), and the Codex [subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) and [models](https://learn.chatgpt.com/docs/models) pages. Independent coverage read alongside them: [Artificial Analysis on Claude Opus 5.5](https://artificialanalysis.ai/articles/claude-opus-5-5), [Simon Willison on Opus 5.5, Sol, and Luna](https://simonwillison.net/2026/Sep/22/opus-and-sol-and-luna/), [Artificial Analysis on GPT-6 Sol and Luna](https://artificialanalysis.ai/articles/gpt-6-sol-and-luna-push-the-cost-efficiency-frontier). Every statement in the skill rests on the vendor pages.

### Added

- `references/claude-5-guide.md` — "Opus 5.5 — recommended default" per-model section: Opus 5 prompts carry over, `medium` default with thinking always on, more thinking per turn (`max_tokens` up to 128,000 at `xhigh`/`max`), text-only `end_turn` treated as a progress report in unattended loops, the `pasted_content` pattern for pasted text (tags can be imitated), and no instructions to write out internal reasoning; closes with an Opus 5 → Opus 5.5 checklist
- `references/openai-gpt-guide.md` — GPT-6 model table (Astra, Sol, Luna; no Terra), Codex subagent starting efforts, a "GPT-6 Behavior and How to Prompt It" section labeled as observed on Astra, and a "GPT-5.6 → GPT-6" migration path
- `examples/openai-gpt-adaptation.md` — Example 4: a blanket GPT-5.6-era `AGENTS.md` block rewritten as conditional doc pointers, bounded re-verification, and standing permission for a safe local test workflow
- `docs/` — nine vendor pages saved verbatim: the three Opus 5.5 pages, the models overview, Using GPT-6, the three GPT-6 model pages, and the GPT-6 Astra skills article

### Changed

- `references/gpt-56-guide.md` → `references/openai-gpt-guide.md` and `examples/gpt-56-adaptation.md` → `examples/openai-gpt-adaptation.md`; GPT-5.6 content is kept and labeled, including `text.verbosity`, pro mode, PTC, and multi-agent guidance as verified for GPT-5.6. The autonomy-boundary section and its confirmation template now apply to GPT-6 agentic prompts too. "Migrating from Earlier GPT-5.x" became "Migrating to GPT-6", with the GPT-5.x → GPT-5.6 steps and hazards kept beneath it
- `references/claude-5-guide.md` — lineup names Opus 5.5 and Fable 5.1 as current; the effort default is stated per model, and the re-sweep line says level names do not carry across models; the breaking-changes table extends the `thinking: {type: "disabled"}` row to Fable 5.1 and Opus 5.5 and adds forced `tool_choice`; Model Selection adds Opus 5.5 as the starting point and Fable 5.1 as the escalation tier; the Fable reasoning-echo bullet names the `reasoning_extraction` refusal on Fable 5 and Opus 5.5
- `SKILL.md` (prompt-engineering) — description triggers cover GPT-6 and Opus 5 → Opus 5.5 migration; the digraph's OpenAI node points at the renamed guide; the target-model list, Claude 5 lineup and breaking-changes line, and the OpenAI adaptation section cover Opus 5.5 and GPT-6
- `references/output-formats.md` — sections 11 and 12 cover GPT-6 and GPT-5.6 (anchors renamed); model lists there and in the system-prompt and prompt-chain templates add Opus 5.5, Fable 5.1, and GPT-6 or GPT-5.6
- `references/techniques/chain-of-thought.md`, `references/techniques/prefilling.md`, and `examples/claude-4-to-5-migration.md` — Opus 5.5 refusal risk and prefill 400, per-model effort default, and an Opus 5.5 checklist line
- All five skills' frontmatter `version` is 3.13.0, fixing the earlier skew (four at 3.11.0, one at 3.12.0)
- Manifests, `AGENTS.md`, `README.md`, and `project/` name GPT-6 and Opus 5.5 and point at the renamed files

## [3.12.0] - 2026-08-21

A handoff author working from context alone fabricates referents: a recalled path or re-typed list reads exactly like a verified one, and the skill's own checks validated provenance ("from this session") rather than agreement with a source. Observed in the field as an invented template path and a re-typed migration list that drifted from the spec they restated. The skill is a writing skill, so it no longer mandates or validates recall-only work — it marks what it did not verify — and the verification discipline ships alongside it as a rule the plugin's new hooks deliver whenever a handoff is being written.

### Changed

- `skills/writing-handoff-prompts/SKILL.md` — "do not open new files" narrows to "do not gather new scope", so a verification read is no longer forbidden; the validation diamond and "Write concrete, real values" check concreteness plus marking (a referent the session did not verify is marked for the receiver, never presented as fact) instead of provenance-from-session; build-order units pin to contract citations instead of "pin the contract precisely"; the trust section also labels author-added connective claims no source states as author premises

### Added

- `rules/referent-verification.md` — the verification discipline as a rule file: verify a cited referent against its source or mark it unverified, never re-type an enumerated set a named source holds. Shipped in the plugin; copy it to `~/.claude/rules/` to apply it session-wide
- `hooks/` — a self-gating hook script delivering that rule when `writing-handoff-prompts` is invoked, and reminding on handoff-shaped prompts to invoke the skill. Claude Code delivery; Codex sessions do not receive it
- BATS coverage for the hook script under `plugin-tests/llm-author/`

## [3.11.0] - 2026-08-11

Both session-to-session skills carried a trigger clause narrower than their real use: field usage shows handoff bodies being composed inside an orchestration workflow's dispatch step, and feedback notes being directed by the dispatch message that defined the work — both previously outside "only on an explicit user request". The descriptions now license those two paths, and the handoff skill's delivery step gains the recipient branch the new trigger requires: a workflow that invoked the skill for a body to dispatch receives the finished prompt back instead of being interrupted by the save-or-clipboard question — the same person-vs-process distinction `prompt-engineering` already carries at its delivery step.

### Changed

- `skills/writing-handoff-prompts/SKILL.md` — the description also triggers when an invoking workflow's step calls for a handoff body to dispatch (the `work-orchestrator:orchestrating-session-work` Compose node is such a step); still never proactive otherwise. The workflow branches at delivery: invoked by a workflow step, the finished prompt is handed back to the invoking workflow, which owns delivery; on a direct user request the save-or-clipboard question is unchanged
- `skills/writing-session-feedback/SKILL.md` — the description also triggers when the dispatch message that defined this session's work directs a feedback note as part of its report contract; still never proactive otherwise. Delivery branches the same way: a directed note is sent to the directing session at the reply address the dispatch names; the save-or-clipboard question remains for direct user requests
- `writing-handoff-prompts`' content specification defers to an invoking wrapper: a section — or clause of one — whose content the caller's wrapper blocks own (receiver framing, escalation boundary, report contract) is omitted from the body. Both skills' digraph entry nodes depict the workflow/dispatch trigger alongside the user trigger, and both intros state recipient-dependent delivery rather than an unconditional offer

## [3.10.1] - 2026-08-04

Corrected two over-broad behavioral claims and removed one unsourced claim in the Claude 5 guidance. All three were written as properties of the Claude 5 generation; the sources scope them per model, and in one case two models point in opposite directions.

The self-verification claim was the consequential one. Anthropic scopes over-verification to Opus 5 ([prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5), *Task scope and over-verification*), and the cross-model page names Opus 5 as the exception to its own "ask Claude to self-check" advice ([prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)). Fable 5's guide asks for the reverse on long runs — *"Make self-verification explicit in long-run prompts. Separate, fresh-context verifier subagents tend to outperform self-critique"* ([prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5), *Recommended scaffolding changes*). Sonnet 5's guide makes no over-verification claim in either direction. Applied to a long-horizon Fable 5 prompt, the generation-wide instruction deleted exactly the verification that model's own guidance asks for, under an authority that gave the reader no signal to stop.

The guidance is now keyed by model, because that is where the evidence lives. Sonnet 5's silence is stated as silence rather than upgraded into support for adding self-checks.

### Changed

- `references/claude-5-guide.md` — the self-verification section is scoped to Opus 5 and states the other two positions at the decision point: Fable 5 runs the other way on long-horizon work, and Sonnet 5 has no finding either way, so its verification instructions stay as they are
- `references/claude-5-guide.md` — the Fable 5 per-model section owns the actionable directive (interval self-verification, fresh-context verifier subagents), and distinguishes it from the section's existing long-lived-subagent advice: a subagent that carried the work's context is the wrong one to audit it
- `references/claude-5-guide.md` — the subagent-delegation claim separates what holds generation-wide (Claude 5 spawns subagents unprompted) from what is model-specific (Opus 5 and Fable 5 delegate more readily than prior models; Sonnet 5's guide never discusses delegation tendency)
- `references/claude-5-guide.md` — three Quick Reference Template headings name the models they apply to, since the concision, delegation-cap, and constrain-scope snippets are Opus-5-derived and the concision heading contradicted the body's "the generation trends concise; Opus 5 is the exception"
- `skills/prompt-engineering/SKILL.md` — both mirrored statements (the Claude 5 section and the Claude 4 → Claude 5 migration section) carry the narrowed scope
- `examples/claude-4-to-5-migration.md` — the two migration-rationale rows, Example 3's target label, and the migration checklist item no longer tell a reader to strip verification regardless of target model

### Removed

- `references/claude-5-guide.md` — the Opus 5 bullet "`effort` matters more here than on any prior Opus". No local or live source states it; the live Opus 5 page instead says to re-run an effort sweep against your own evals, which the guide's effort section already covers

## [3.10.0] - 2026-08-04

Made `prompt-engineering` usable by a skill that consumes it, rather than only by a person asking for a prompt. Two paths were missing. A consumer whose output goes to a worker process was pulled toward a human-facing wrapper and toward usage and testing sections that a stateless recipient reads as instructions addressed to it, and the "never execute what the prompt describes" clause read as forbidding the consumer's own next step — dispatching the artifact. A consumer that wants the derived prompt-authoring rules for its session, rather than a prompt, had no path at all: every output format produced a prompt, and the workflow digraph had no terminal for a non-prompt artifact.

The deliverable is now defined by recipient — a person who copies the artifact, or a process an invoking workflow passes it to — and the artifact may be a prompt or the ruleset a session authors prompts from. The person-as-recipient path is unchanged and remains the default.

### Added

- `references/output-formats.md` section 13 "Dispatched Prompts" — prompt body alone; the wrapper, usage, and testing sections omitted because the recipient reads them as its own instructions; API Configuration only when the dispatch path accepts API parameters; the caller's block names, order, and output contract kept verbatim; every fact inline; the recipient's authority and boundaries stated
- `references/output-formats.md` section 14 "Session-Scoped Rulesets" — a rules template (Always / Never / Per artifact type / Before delivering) for the distilled prompt-authoring rules an invoking session writes to a session file and re-reads at each later authoring step
- Ruleset mode in the workflow digraph — a "Distilled ruleset for the invoking session to author prompts from?" branch routing through the target-model guides to delivery — and a matching `### Ruleset Mode` section
- Phase 3 gained a "Process as recipient" delivery shape beside the existing person-as-recipient default, and the digraph gained a matching recipient diamond ahead of delivery — a recipient choice reachable only from Phase 3 prose is one a digraph-following consumer skips. The diamond has three exits, since the skill serves three recipients: a person, a dispatching workflow's process, and the invoking session itself
- Phase 1 gained a recipient clarification, so the recipient diamond has a gathered input rather than defaulting to the person branch; it resolves from context (a request naming a worker, subagent, CLI, or dispatch path is a process) and asks only when neither reading fits
- Output-format table rows for both new sections

### Changed

- `skills/prompt-engineering/SKILL.md` — the `**Deliverable**` clause no longer asserts the output is always a prompt that "users copy and use elsewhere"; it names both artifact classes and both recipient kinds, and states that an invoking workflow dispatching the artifact is that workflow's own step rather than execution by the skill
- `skills/prompt-engineering/SKILL.md` — the Phase 3 delivery block formerly labeled "Default (Claude Web / Claude Desktop)" is now labeled by recipient, since "Default" pulled process-recipient work toward usage instructions and testing suggestions; the Phase 3 digraph node and lead sentence say "artifact" rather than "ready-to-copy prompt artifact"
- `skills/prompt-engineering/SKILL.md` — the "Roles (Do Not Use)" section distinguishes a persona from capability context: a process recipient is told its authority and boundaries (act or report, what it may write, which tools), which names authority rather than identity and so survives the no-personas rule
- `skills/prompt-engineering/SKILL.md` — frontmatter description gained dispatched-prompt and session-scoped-ruleset triggers
- `skills/prompt-engineering/SKILL.md` — "prompt" carried through to "artifact" where the generalization now applies: the Phase 3 heading, the Output Format table's lead-in, and the Quality Checklist preamble. A ruleset is not a prompt type
- `references/output-formats.md` — §13's unresolved-specification bullet also covers a refinement's change report and a migration before/after, which belong outside the artifact for the same reason the wrapper does
- `README.md` (plugin), repository `README.md` — Prompt Engineering triggers and capabilities cover both new paths
- `project/system-prompt.md` — the Claude Web project recognizes both artifact types and formats delivery by recipient
- `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json` — version `3.10.0`

## [3.9.0] - 2026-08-04

Added OpenAI model support to the `prompt-engineering` skill, with explicit guidance for the GPT-5.6 family (Sol, Terra, Luna) and the GPT-5 family baseline (GPT-5 through GPT-5.5). GPT-5.6 prompting is outcome-first: define the outcome, constraints, evidence, and completion bar, then leave the path to the model — leaner prompts outperform, contradictions destabilize more than gaps, and proactivity is steered through autonomy/approval boundaries rather than repeated "ask first" rules. Sourced from OpenAI's official GPT-5.6 prompting guidance, the "Using GPT-5.6" developer guide, the GPT-5.6 Sol migration guide, the launch announcement, and the original GPT-5 prompting guide from the OpenAI Cookbook; verbatim copies are archived under `docs/`.

### Added

- `skills/prompt-engineering/references/gpt-56-guide.md` — GPT-5.6 optimizations: model family and selection (Sol/Terra/Luna), core prompting posture, API parameters (`reasoning.effort` incl. the new `max`, `reasoning.mode: "pro"`, `reasoning.context`, `text.verbosity`, prompt-caching changes), behavioral guidance (conciseness, autonomy boundaries, retrieval budgets), tool use incl. Programmatic Tool Calling and multi-agent beta, a Claude-to-GPT-5.6 adaptation table, GPT-5.x migration steps and hazards, a pre-5.6 GPT-5 family baseline, and quick-reference templates
- `skills/prompt-engineering/examples/gpt-56-adaptation.md` — before/after transformations (step-prescriptive → outcome-first, approval-heavy → autonomy policy, vague thoroughness → retrieval budget) plus an adaptation checklist
- `references/output-formats.md` sections 11 "GPT-5.6 Prompts" (API Configuration) and 12 "Claude-to-GPT-5.6 Adaptations" (Before/After comparison), with matching rows in the SKILL.md output-format table
- `docs/gpt-5-6-prompting-guidance.md`, `docs/using-gpt-5-6.md`, `docs/upgrading-to-gpt-5-6-sol.md`, `docs/introducing-gpt-5-6.md`, `docs/gpt-5-prompting-guide.md` — verbatim raw source pages

### Changed

- `skills/prompt-engineering/SKILL.md` — frontmatter description gained GPT-5.6 (OpenAI) adaptation and GPT-5.x migration triggers; workflow digraph gained a "GPT-5.6 (OpenAI) -> gpt-56-guide" target-model branch; Phase 1 target-model question lists GPT-5.6; new "GPT-5.6 (OpenAI) Adaptation (When Requested)" section with compact triggers plus pointers
- `README.md` (plugin) — GPT-5.6 in the tagline, overview, Prompt Engineering triggers, capabilities, usage examples, and documentation sources
- `AGENTS.md` (plugin) — file-navigation row for the GPT-5.6 guide
- Repository `README.md` — llm-author plugin description includes GPT-5.6 (OpenAI)
- `project/system-prompt.md`, `project/description.txt` — Claude Web project recognizes GPT-5.6 as a requested target
- `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json` — version `3.9.0`; added the `gpt-5.6` and `openai` keywords; Claude Code manifest description includes GPT-5.6

## [3.8.0] - 2026-08-03

Removed self-description and self-justification prose across every skill. A reference or example file becomes inlined content the moment its skill loads it, so a heading or subtitle that describes the file — a `## Purpose` block, a "what this guide covers" subtitle, a "Loaded before Pass N" note — is ballast that adds nothing the loaded content does not already show, and it pushes the executable instructions further from the model's attention. This release cuts that prose and keeps the imperative instructions, the substantive reference content, and the deliverable templates.

### Changed

- `skills/prompt-engineering/SKILL.md` — frontmatter description reduced to trigger-only (dropped the capability-summary preamble that overrides the workflow digraph); removed the "Expert prompt engineering service…" mission blurb, the `## Core Mission` capabilities list, the post-digraph workflow-summary paragraph, and the `## Success Metrics` section, leaving the `**Deliverable**` constraint and the imperative phases
- `skills/content-editing/SKILL.md` — cut the "adding more instructions increases complexity" design-justification and the "Balance is key" platitude; trimmed the post-digraph narration to "Walk the checks in order."
- `skills/rule-file-writing/SKILL.md` — removed the post-digraph workflow-summary line; its three references (`essential-vs-ballast.md`, `techniques.md`, `three-angle-pattern.md`) dropped their "Loaded before Pass N" timing narration for a direct opening statement
- `skills/writing-handoff-prompts/SKILL.md` — removed the "a fresh session with a complete handoff outperforms a stale one" design-justification
- `skills/prompt-engineering/references/` — removed the descriptor subtitle under the H1 of `claude-4-guide.md`, `gemini-3-guide.md`, `glm-47-guide.md`, `output-formats.md`, and `prompt-patterns/README.md`; rewrote the `claude-5-guide.md` and `gemini-3-deep-research-guide.md` openers to keep their routing/definition and drop the self-description framing; removed the "For X" one-line descriptor from the ten prompt-pattern template files
- `skills/prompt-engineering/examples/` — removed the `## Purpose` and `## Best Used For` framing blocks from all seven example files, and restated the mid-file Example 5 intro in `glm-47-adaptation.md` as the scenario itself
- `project/system-prompt.md` — same cleanup for the Claude Web project prompt: removed the "these files contain everything you need" file-list summary, the "transform requirements into high-performing…" mission blurb, the "authoritative reference — consult them before responding" restatement, and the "adding more instructions increases complexity" design-justification

## [3.7.0] - 2026-08-03

Added a first-class Claude 4 → Claude 5 migration path to `prompt-engineering`, mirroring the GLM and Gemini adaptation treatment: a named workflow branch, a before/after output format, and a worked example. Existing Claude 4 content that targets Claude 5 was previously reachable only through the generic "optimize LLM-targeted content" path; migration is now its own mode that diagnoses and removes carried-over Claude 4 scaffolding and delivers a reviewable before/after.

### Added

- `skills/prompt-engineering/examples/claude-4-to-5-migration.md` — before/after transformations for a system prompt, an LLM-targeted comment-writing skill, and a subagent-orchestration prompt, plus a migration checklist
- Migration mode in the `prompt-engineering` workflow digraph — a "Migrating existing Claude 4 content to Claude 5?" branch that routes to a before/after delivery — and a matching "Claude 4 → Claude 5 Migration (When Requested)" section
- `references/output-formats.md` section 10, "Claude 4 to Claude 5 Migrations" (Before/After comparison), with a matching row in the SKILL.md output-format table

### Changed

- `skills/prompt-engineering/SKILL.md` — frontmatter description gained a Claude 4 → 5 migration trigger
- `README.md` (plugin) — Prompt Engineering triggers, capabilities, and usage examples now include Claude 4 → 5 migration
- `project/system-prompt.md` — the Claude Web project recognizes the migration prompt type

## [3.6.0] - 2026-08-03

Plugin hygiene plus a progressive-disclosure refactor of `prompt-engineering`: added workflow digraphs to the three skills that lacked one; aligned the `allowed-tools` frontmatter with what the field actually does (verified against the official skills docs at `code.claude.com/docs/en/skills`) and corrected the docs that mislabeled it; and reorganized the skill so each reference loads at its point of use, slimming SKILL.md from 517 to 349 lines and splitting the two largest reference files into per-section files.

### Added

- Workflow digraphs (Graphviz `dot`) to the three skills that lacked one: `prompt-engineering` (recognition / refinement / phase / target-model routing), `rule-file-writing` (Create-vs-Optimize routing and the two-pass loop pinned by a "no third pass" terminal), and `content-editing` (the correct-over-add decision gate). `writing-handoff-prompts` and `writing-session-feedback` already had one.
- Per-section reference files for on-demand loading: `references/techniques/` (nine technique files plus an index, from the former `techniques-detailed.md`) and `references/prompt-patterns/` (fifteen pattern files plus an index, from the former `prompt-patterns.md`). Citations point to the specific file so only the needed section loads.

### Changed

- `allowed-tools` now reflects that it pre-approves rather than restricts tools: removed it from `prompt-engineering` and `rule-file-writing`, and narrowed `writing-handoff-prompts` / `writing-session-feedback` to `Skill(llm-author:prompt-engineering)` alone. Every tool stays callable; unlisted tools are simply prompted for.
- Repository `README.md` and `AGENTS.md` — corrected the claim that `allowed-tools` "restricts tool access"; it pre-approves the listed tools for the invoking turn and does not restrict which tools are available (`disallowed-tools` is the removal field).
- `prompt-engineering` SKILL.md slimmed from 517 to 349 lines: the GLM 4.7, Gemini 3, and Claude 4 adaptation sections reduced to compact triggers plus pointers (full detail already lives in their guides); references named at their point of use, with `examples/system-prompt-template.md`, `examples/prompt-chain-template.md`, and `examples/optimization-report.md` wired into the phases that use them; and the redundant bottom "Additional Resources" list removed.
- Repointed technique and pattern citations from section anchors in the old monolith files to the new per-section files.

### Removed

- `references/techniques-detailed.md` and `references/prompt-patterns.md` — replaced by the per-section directories above.

## [3.5.0] - 2026-08-03

Added Claude 5 (Opus 5, Sonnet 5, Fable 5) support to the `prompt-engineering` skill and made Claude 5 the default target generation, with Claude 4 retained as a selectable path. Claude 5 shifts prompting from constraint toward judgment: the `effort` parameter and adaptive thinking replace manual thinking budgets and sampling parameters; assistant prefill, `budget_tokens`, and non-default `temperature`/`top_p`/`top_k` now return a 400 error; and the models self-verify, self-correct, and delegate to subagents more readily, so carried-over verification and aggressive tool-triggering prompts are removed rather than rewritten. Sourced from Anthropic's official prompting docs for Opus 5, Sonnet 5, and Fable 5, the prompting best-practices page, the model migration guide (`/docs/en/about-claude/models/migration-guide`), and the "new rules of context engineering for Claude 5 generation models" post on claude.com; verbatim copies are archived under `docs/`.

### Added

- `skills/prompt-engineering/references/claude-5-guide.md` — Claude 5 optimizations: an `effort`-parameter and adaptive-thinking primer, a breaking-changes table, per-model guidance (Opus 5, Sonnet 5, Fable 5), a Claude 5 model-selection table, and a "less is more" section for optimizing LLM-targeted content that targets Claude 5
- `docs/prompting-claude-opus-5.md`, `docs/prompting-claude-sonnet-5.md`, `docs/prompting-claude-fable-5.md`, `docs/claude-5-best-practices.md`, `docs/claude-5-migration-guide.md`, `docs/context-engineering-claude-5-generation.md` — verbatim raw source pages

### Changed

- `skills/prompt-engineering/SKILL.md` — Claude 5 set as the default target (frontmatter description, intro, core mission, Phase 1 model selection); "Claude 4 Specific Optimizations" reworked into a generation-aware "Model-Generation Optimizations" section with Claude 5 primary and Claude 4 retained; prefilling and chain-of-thought entries flagged Claude 4 / earlier with Claude 5 replacements; the LLM-targeted-content optimization principle gained a Claude 5 "less is more" note; GLM/Gemini comparison columns relabeled generation-neutral, with the Gemini temperature and prefill cells corrected for Claude 5
- `skills/prompt-engineering/references/techniques-detailed.md` — §6 Prefilling marked Claude 4 / earlier, noting the Claude 5 400 error and its replacements
- `project/system-prompt.md`, `project/description.txt` — Claude Web project updated to Claude 5 default with Claude 4 selectable
- `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json` — version `3.5.0`; added the `claude-5` keyword; Claude Code manifest description now includes Claude 5
- `README.md` (plugin) and repository `README.md`, and the plugin's `AGENTS.md` — document Claude 5 support and add a file-navigation entry for the new guide

## [3.4.0] - 2026-07-12

Generalized the plugin's runtime instructions for use by multiple AI coding assistants while preserving Claude-specific frontmatter and Claude Web assets.

### Added

- Codex plugin manifest and repository marketplace registration

### Changed

- Generalized rule-file authoring around the shared rule-file concept and the active assistant's discovery conventions
- Replaced named tool calls in skill bodies with host-neutral actions while retaining the helpful Claude Code frontmatter
- Moved shared development guidance to `AGENTS.md`, with `CLAUDE.md` loading it through `@AGENTS.md`

### Removed

- `writing-subagent-descriptions`, which will be superseded by a tool-neutral description-writing skill

## [3.3.0] - 2026-06-26

Added two skills that author session-to-session prompts, derived from recurring request patterns in the shopware/shopware sessions: `writing-handoff-prompts` (forward — package a unit of work for a fresh, zero-context session) and `writing-session-feedback` (backward — a calibration note to the upstream session that defined the work, so it can confirm correctness and sharpen future specs/reviews). Both stay abstract over the kind of work and deduce branch, commit/verification policy, scope, and recipient from context. They are `model: sonnet` and `user-invocable: false` (invoked only on an explicit user request, never proactively), craft their output via the nested `llm-author:prompt-engineering` skill, and ask whether to save it to a file or copy it to the clipboard. The section templates and gates were sharpened against external research on session handoffs.

### Added

- `skills/writing-handoff-prompts/SKILL.md` — contextual-requirements deduction table, a handoff section template (mission, first action, required reading, settled-vs-open, trust-the-code, scope, escalation boundary, evidence-based done), zero-context-completeness and concrete-real-values gates, and an ask-then-deliver step, pinned by a decision digraph
- `skills/writing-session-feedback/SKILL.md` — recipient/anchor deduction table, a feedback section template (verdict, divergences-with-reasons, under-specified, judgment calls with confidence tags, before/after verification), a self-evaluation-leniency counter, and an ask-then-deliver step, with a matching digraph

## [3.2.0] - 2026-06-12

Banned persona/role prompting and "You are …" identity openers in the prompt-engineering skill. Zheng et al. 2024 (arXiv:2311.10054) showed personas in system prompts do not improve factual correctness (162 personas, 4 model families, 2,410 factual questions; per-question effects unpredictable); identity openers restate the task without adding constraints. The skill now teaches explicit task and output requirements instead, actively removes personas and identity openers when optimizing existing prompts, and keeps a single exception: character roleplay, where the persona is the requested output. Citations stay out of skill content; provenance lives in this changelog and `docs/`. This deliberately diverges from Anthropic's legacy role-prompting guidance.

### Changed

- `skills/prompt-engineering/SKILL.md` — "Role Prompting" essential technique replaced by "Roles (Do Not Use)"; fixed broken deep-dive anchor (`#5-give-claude-a-role` → `#5-system-prompts-and-role-prompting`)
- `skills/prompt-engineering/SKILL.md` — optimization now actively removes personas and identity openers from existing prompts and LLM-targeted content: Phase 2 optimization step converts what they implied (tone/depth/audience) into explicit requirements, the LLM-targeted-content preservation principle excludes them from "substantive content", and the quality checklist gates delivery on their absence (character roleplay excepted)
- `references/techniques-detailed.md` §5 — removed "Enhanced accuracy" claims, role-specificity ladder, and the General Counsel example; replaced with a do-not-use directive, persona-vs-explicit-requirements example, domain-performance alternatives, and the character-roleplay exception
- `references/techniques-detailed.md` — technique-selection table routes "Domain expertise" to context/domain material/grounding instead of role prompting
- `examples/system-prompt-template.md` — Role section replaced by a Task section (no identity opener); customer-support example updated accordingly
- `references/glm-47-guide.md` / `examples/glm-47-adaptation.md` — "Role + Constraint Opener" reduced to "Constraint Opener"; identity openers stripped from all adapted example prompts (before-examples keep them as input being corrected)
- `examples/gemini-3-adaptation.md` / `references/gemini-3-guide.md` — identity openers stripped from adapted example prompts and the system-instruction API example
- `references/claude-4-guide.md` — safety template opens with directives instead of "You are a helpful, harmless, and honest AI assistant"
- `project/system-prompt.md` — Claude Web project prompt opens with the task statement instead of "You are an expert prompt engineer …"
- `docs/system-prompts.md` — editorial note marking the source doc's accuracy claims as superseded, to prevent regression in future skill updates

## [3.1.0] - 2026-05-28

Added Writing Subagent Descriptions skill for authoring the `description` field on Claude Code agent definitions. A single `[invocation-style]` argument (`broad` | `narrow` | `specialist`) controls trigger phrasing and routing breadth. The skill treats descriptions as LLM-routing artifacts, not human prose: no anti-slop validation runs, and router-recognized tokens such as `PROACTIVELY` and `MUST BE USED` are explicitly preserved.

### Added

- `skills/writing-subagent-descriptions/SKILL.md` — digraph workflow, broad / narrow / specialist drafting templates, router-vs-expert separation audit that preserves routing-critical tokens

## [3.0.0] - 2026-04-14

Renamed plugin from `prompt-engineering` to `llm-author`. The previous name collided with the inner `prompt-engineering` skill during invocation — phrases like "use the prompt-engineering plugin" frequently routed to the wrong skill. The new name reflects the plugin's actual scope: authoring LLM-targeted content (prompts, skills, agents, rules files) rather than prompt engineering alone. Skill names are unchanged.

### Changed

- Plugin directory: `plugins/prompt-engineering/` → `plugins/llm-author/`
- `plugin.json` name, description, and keywords updated to `llm-author`
- Marketplace entry and main README table updated to the new name
- Skill versions bumped to 3.0.0 to track the plugin major version
- Cross-plugin references (`behavior-diagnostics`) updated to `llm-author:prompt-engineering`

## [2.4.0] - 2026-04-14

Added Rule-File Writing skill for authoring and optimizing auto-loaded Claude Code rules files in `~/.claude/rules/` and project `.claude/rules/`.

### Added

- `skills/rule-file-writing/SKILL.md` - Create/optimize branching, interview flow, two-pass optimization loop
- `skills/rule-file-writing/assets/templates/rules-file-skeleton.md` - Canonical CRITICAL → Decision Test → body → Red Flags shell
- `skills/rule-file-writing/references/` - Pass 1 essential-vs-ballast, Pass 2 techniques and three-angle pattern

## [2.3.0] - 2026-02-04

Added Content Editing skill for LLM-targeted content optimization.

### Added

- `skills/content-editing/SKILL.md` - Decision framework for evaluating additions vs corrections
- Auto-invokes when editing SKILL.md, agent markdown, or command markdown files
- Enforces "prefer corrections over additions" principle

## [2.2.0] - 2026-02-04

Added Gemini 3 (Flash/Pro) as target model with specialized Deep Research prompting. Gemini 3 defaults to minimal output and processes long context differently than Claude; this update provides adaptation techniques for both standard prompts and the autonomous Deep Research feature.

### Added

- `references/gemini-3-guide.md` - Adaptation techniques, API config, multimodal/agentic patterns
- `references/gemini-3-deep-research-guide.md` - Deep Research prompting (scope definition, temporal constraints, source preferences, handling unknowns)
- `examples/gemini-3-adaptation.md` - Before/after transformation examples
- `examples/gemini-3-deep-research.md` - Deep Research prompt templates (academic, technical, market, exploratory)
- Target model clarification in Phase 1 (when user mentions Gemini)
- Gemini 3 output format with API configuration and adaptation rationale
- Deep Research output format with execution notes and iteration suggestions
- Deep Research Mode subsection under Gemini 3 Adaptation with detection signals

### Changed

- Skill description and triggers updated for Gemini 3 and Deep Research
- Claude Web project files support all three models

## [2.1.0] - 2026-01-23

Expanded scope to recognize and optimize LLM-targeted content (skills, agents, instructions) alongside traditional prompts. Added explicit workflow branching to prevent mixing contrary instructions.

### Added

- Prompt Recognition section defining traditional prompts vs LLM-targeted content
- Recognition signals for identifying LLM-targeted content (frontmatter, imperative language, etc.)
- Workflow selection with explicit branching based on prompt type
- `references/output-formats.md` with TOC linking to 6 format templates

### Changed

- Phase 1 now marked "(Traditional Prompts Only)" with skip instruction for LLM-targeted content
- Output Format section replaced with summary table referencing `output-formats.md`
- "When to Ask for Clarification" qualified for traditional prompts only
- Skill description updated to include LLM-targeted content optimization

## [2.0.4] - 2026-01-16

Embedded contextual references throughout workflow phases for progressive disclosure instead of consolidating all references at the end.

### Changed

- Phase 2: Design Strategy now links to specific technique sections
- Essential Techniques Reference sections include deep dive references
- Claude 4 Specific Optimizations links to full guide
- Specialized Domains links to relevant prompt patterns
- Simplified Additional Resources section (removed sub-lists)

## [2.0.3] - 2026-01-16

Added table of contents to all reference files and section-specific links in SKILL.md for easier navigation.

### Added

- Table of contents in techniques-detailed.md, claude-4-guide.md, prompt-patterns.md, glm-47-guide.md
- Section-specific references in SKILL.md Additional Resources section

## [2.0.2] - 2026-01-16

Research revealed GLM-4.7's architecture separates hidden reasoning from visible output. Added patterns to force justification surfacing in decision prompts.

### Added

- Reasoning architecture explanation in Decision-Making section intro
- Pattern 11: Decision + Because + Evidence Template
- Pattern 12: Labeled Input for Citation
- Pattern 13: Rule Priority Levels
- Troubleshooting entry "Missing Justifications / Generic Reasoning"

## [2.0.1] - 2026-01-15

Testing revealed standard GLM 4.7 techniques caused over-blocking in decision-making prompts (allow/block evaluations). Added patterns specifically for prompts requiring binary decisions.

### Added

- "Decision-Making Prompts" section with 5 new patterns (Patterns 6-10):
  - Critical Rule Isolation, Explicit Comparison Algorithms, Positive/Negative Rule Pairing, Decision Chain Examples, Critical Rule Repetition
- Troubleshooting entry "Over-Blocking / Misapplied Rules"
- Example 5: TDD Guard decision prompt with failed v1 and successful v2 comparison

## [2.0.0] - 2026-01-15

Added GLM 4.7 (Z.ai) as target model. Claude-optimized prompts produce generic responses on GLM 4.7 due to instruction processing differences; this update provides adaptation techniques.

### Added

- `references/glm-47-guide.md` - Adaptation techniques, API config, troubleshooting
- `examples/glm-47-adaptation.md` - Before/after transformation examples
- Target model clarification in Phase 1 (when user mentions GLM/Z.ai)
- GLM 4.7 output format with API configuration and adaptation rationale

### Changed

- Skill description and triggers updated for GLM 4.7
- Claude Web project files support both models

## [1.2.0] - 2025-12-21

Testing in Claude Web revealed the skill wasn't auto-activating. Root causes: skill description used meta-language instead of action-first pattern, and project system prompt's comprehensive inline content made Claude treat it as self-sufficient guidance, bypassing skill file reading entirely.

### Changed

- Rewrote skill description following Anthropic's official pattern to fix auto-activation
- Reduced project system prompt from 248 to 18 lines, delegating all content to SKILL.md

## [1.1.0] - 2025-12-21

Testing revealed the skill would start executing the described task (e.g., gathering Reddit tooling requirements) instead of generating a reusable prompt artifact. Root cause: Phase 1 used generic software engineering terminology that primed Claude to analyze subject matter rather than scope the prompt.

### Changed

- Renamed "Phase 1: Requirements Analysis" to "Phase 1: Prompt Scoping" to avoid software engineering terminology confusion
- Reframed all clarification questions to explicitly anchor to "the prompt" being created
- Added boundary guidance: "stay at the prompt level, don't dive into subject matter"

### Added

- Explicit meta-level statement in Core Mission: deliverable is always a prompt artifact, never task execution

### Fixed

- Resolved issue where skill would gather requirements for subject matter instead of for the prompt itself

## [1.0.0] - 2024-12-21

### Added

- Core `prompt-engineering` skill with 3-phase workflow (Requirements, Design, Delivery)
- Reference docs: prompting techniques, Claude 4 guide, prompt patterns
- Example templates: system prompts, prompt chains, optimization reports
- Claude Web project files for cross-platform compatibility
- Refinement mode for iterative prompt modifications
