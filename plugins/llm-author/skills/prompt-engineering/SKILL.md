---
name: prompt-engineering
version: 3.17.0
description: Use when the user asks to create, write, improve, or debug a prompt, build a prompt chain, design a system prompt, adapt a prompt for GPT-6, GPT-6.1, or GPT-5.6 (OpenAI), GLM 4.7 (Z.ai), or Gemini 3, create a Gemini deep research prompt, migrate a prompt or skill from Claude 4 to Claude 5, from Opus 5 to Opus 5.5, from Sonnet 5 to Sonnet 5.5, from Haiku 4.5 to Haiku 5.5, or between GPT versions (e.g. GPT-5.6 to GPT-6, GPT-6 Sol to GPT-6.1 Sol), optimize LLM-targeted content (skills, agents, instructions, documentation), author a prompt an invoking workflow dispatches to a worker process, distill prompt-authoring rules into a session-scoped ruleset, or needs prompt engineering guidance. Also handles prompt refinement and follow-up modifications.
---

# Prompt Engineering Lab

**Deliverable**: Deliver the artifact and never carry out the task it describes — a prompt, or the ruleset an invoking session authors prompts from. Its recipient is a person who copies it, a process an invoking workflow passes it to, or the invoking session itself; dispatching it is that workflow's own next step, not execution by this skill. Shape the delivery to the recipient via the [Output Format](#output-format) table.

## Prompt Recognition

A prompt is any content containing information, context, or directives intended for LLM consumption. This includes:

**Traditional prompts:**
- System prompts, user prompts, prompt templates
- Few-shot examples, prompt chains

**LLM-targeted content:**
- Skills, agents, commands (Claude Code, Cursor, etc.)
- Project instructions and rules files
- Documentation consumed by LLMs during tasks
- Any file with imperative instructions for an LLM

**Recognition signals:**
- Frontmatter with fields like `description`, `tools`, `allowed-tools`
- Imperative language: "You must", "Always", "Never"
- Workflow steps, constraints, decision trees
- References to LLM tools or capabilities
- Content structured to guide LLM behavior

**Optimization principle for LLM-targeted content:**

These documents are created with clear scope and intention—often by an LLM—and contain everything required for their purpose. Optimization improves clarity, structure, and effectiveness WITHOUT removing information, context, or directives.

Apply reasoning to understand:
- What information is essential to the document's purpose
- Which directives shape LLM behavior
- What context enables correct interpretation

Then optimize for clarity and impact while preserving all substantive content. Personas and "You are …" identity openers are not substantive content.

Because Claude 5 is the default target, apply "less is more" by default: Claude 5 exercises judgment, so cutting over-constraint (absolute rules, repetition, worked examples that narrow exploration) improves output. This relaxes the preserve-everything default above — keep substantive directives, but drop scaffolding that compensated for weaker instruction-following. For Claude 4 or earlier targets, keep the preserve-everything default. For "less is more" in more depth, read `references/claude-5-guide.md#optimizing-llm-targeted-content-for-claude-5`; whether you need it is your call.

## Workflow

```dot
digraph prompt_engineering {
    "Prompt request" [shape=doublecircle];
    "Refining a prompt already generated this conversation?" [shape=diamond];
    "Refinement mode: ask what changes, deliver the full refined prompt" [shape=box];
    "Migrating existing content between model versions?" [shape=diamond];
    "Is the guide with this migration's per-model checklist\n(claude-5-guide or openai-gpt-guide) read in full?" [shape=diamond];
    "STOP. Read the migration guide now" [shape=octagon, style=filled, fillcolor=red];
    "Migration mode: use per-model guide checklists, deliver before/after" [shape=box];
    "Distilled ruleset for the invoking session to author prompts from?" [shape=diamond];
    "Ruleset mode: resolve target model, dispatch path, and artifact types" [shape=box];
    "Ruleset mode: derive the rules from the read target-model guide" [shape=box];
    "Traditional prompt or LLM-targeted content?" [shape=diamond];
    "Phase 1: scope the prompt (purpose, audience, success criteria, platform, target model)" [shape=box];
    "Phase 2: design strategy (techniques by complexity + target-model adaptation)\n(optional: references/techniques/, references/prompt-patterns/, examples/)" [shape=box];
    "Target model?" [shape=diamond];
    "Claude 5 default (optional: claude-5-guide)" [shape=box];
    "Ruleset mode, or target Sonnet 5.5 or Haiku 5.5?" [shape=diamond];
    "Claude 4 -> claude-4-guide" [shape=box];
    "GPT-6 / GPT-5.x (OpenAI) -> openai-gpt-guide" [shape=box];
    "GLM 4.7 -> glm-47-guide" [shape=box];
    "Gemini 3 -> gemini-3-guide (Deep Research -> gemini-3-deep-research-guide)" [shape=box];
    "Is the guide this branch names read in full?" [shape=diamond];
    "STOP. Read the target-model guide now" [shape=octagon, style=filled, fillcolor=red];
    "Recipient: a person, a process a workflow dispatches it to, or the invoking session itself?" [shape=diamond];
    "Is the output-formats.md section this recipient names\n(13 dispatched prompts, 14 rulesets) read in full?" [shape=diamond];
    "STOP. Read that output-formats.md section now" [shape=octagon, style=filled, fillcolor=red];
    "Phase 3: deliver the artifact (format by type, recipient, and platform)\n(optional: other output-formats.md sections, examples/)" [shape=doublecircle];

    "Prompt request" -> "Refining a prompt already generated this conversation?";
    "Refining a prompt already generated this conversation?" -> "Refinement mode: ask what changes, deliver the full refined prompt" [label="yes"];
    "Refinement mode: ask what changes, deliver the full refined prompt" -> "Target model?";
    "Refining a prompt already generated this conversation?" -> "Migrating existing content between model versions?" [label="no"];
    "Migrating existing content between model versions?" -> "Is the guide with this migration's per-model checklist\n(claude-5-guide or openai-gpt-guide) read in full?" [label="yes"];
    "Is the guide with this migration's per-model checklist\n(claude-5-guide or openai-gpt-guide) read in full?" -> "STOP. Read the migration guide now" [label="no"];
    "STOP. Read the migration guide now" -> "Is the guide with this migration's per-model checklist\n(claude-5-guide or openai-gpt-guide) read in full?";
    "Is the guide with this migration's per-model checklist\n(claude-5-guide or openai-gpt-guide) read in full?" -> "Migration mode: use per-model guide checklists, deliver before/after" [label="yes"];
    "Migration mode: use per-model guide checklists, deliver before/after" -> "Recipient: a person, a process a workflow dispatches it to, or the invoking session itself?";
    "Migrating existing content between model versions?" -> "Distilled ruleset for the invoking session to author prompts from?" [label="no"];
    "Distilled ruleset for the invoking session to author prompts from?" -> "Ruleset mode: resolve target model, dispatch path, and artifact types" [label="yes"];
    "Ruleset mode: resolve target model, dispatch path, and artifact types" -> "Target model?";
    "Distilled ruleset for the invoking session to author prompts from?" -> "Traditional prompt or LLM-targeted content?" [label="no"];
    "Traditional prompt or LLM-targeted content?" -> "Phase 1: scope the prompt (purpose, audience, success criteria, platform, target model)" [label="traditional"];
    "Traditional prompt or LLM-targeted content?" -> "Phase 2: design strategy (techniques by complexity + target-model adaptation)\n(optional: references/techniques/, references/prompt-patterns/, examples/)" [label="LLM-targeted (skip Phase 1)"];
    "Phase 1: scope the prompt (purpose, audience, success criteria, platform, target model)" -> "Phase 2: design strategy (techniques by complexity + target-model adaptation)\n(optional: references/techniques/, references/prompt-patterns/, examples/)";
    "Phase 2: design strategy (techniques by complexity + target-model adaptation)\n(optional: references/techniques/, references/prompt-patterns/, examples/)" -> "Target model?";
    "Target model?" -> "Claude 5 default (optional: claude-5-guide)";
    "Target model?" -> "Claude 4 -> claude-4-guide";
    "Target model?" -> "GPT-6 / GPT-5.x (OpenAI) -> openai-gpt-guide";
    "Target model?" -> "GLM 4.7 -> glm-47-guide";
    "Target model?" -> "Gemini 3 -> gemini-3-guide (Deep Research -> gemini-3-deep-research-guide)";
    "Claude 5 default (optional: claude-5-guide)" -> "Ruleset mode, or target Sonnet 5.5 or Haiku 5.5?";
    "Ruleset mode, or target Sonnet 5.5 or Haiku 5.5?" -> "Is the guide this branch names read in full?" [label="yes"];
    "Ruleset mode, or target Sonnet 5.5 or Haiku 5.5?" -> "Recipient: a person, a process a workflow dispatches it to, or the invoking session itself?" [label="no"];
    "Is the guide this branch names read in full?" -> "STOP. Read the target-model guide now" [label="no"];
    "STOP. Read the target-model guide now" -> "Is the guide this branch names read in full?";
    "Is the guide this branch names read in full?" -> "Recipient: a person, a process a workflow dispatches it to, or the invoking session itself?" [label="yes"];
    "Claude 4 -> claude-4-guide" -> "Is the guide this branch names read in full?";
    "GPT-6 / GPT-5.x (OpenAI) -> openai-gpt-guide" -> "Is the guide this branch names read in full?";
    "GLM 4.7 -> glm-47-guide" -> "Is the guide this branch names read in full?";
    "Gemini 3 -> gemini-3-guide (Deep Research -> gemini-3-deep-research-guide)" -> "Is the guide this branch names read in full?";
    "Recipient: a person, a process a workflow dispatches it to, or the invoking session itself?" -> "Phase 3: deliver the artifact (format by type, recipient, and platform)\n(optional: other output-formats.md sections, examples/)" [label="person: full wrapper, usage + testing"];
    "Recipient: a person, a process a workflow dispatches it to, or the invoking session itself?" -> "Is the output-formats.md section this recipient names\n(13 dispatched prompts, 14 rulesets) read in full?" [label="process: body only, no wrapper"];
    "Recipient: a person, a process a workflow dispatches it to, or the invoking session itself?" -> "Ruleset mode: derive the rules from the read target-model guide" [label="invoking session: ruleset only"];
    "Ruleset mode: derive the rules from the read target-model guide" -> "Is the output-formats.md section this recipient names\n(13 dispatched prompts, 14 rulesets) read in full?";
    "Is the output-formats.md section this recipient names\n(13 dispatched prompts, 14 rulesets) read in full?" -> "STOP. Read that output-formats.md section now" [label="no"];
    "STOP. Read that output-formats.md section now" -> "Is the output-formats.md section this recipient names\n(13 dispatched prompts, 14 rulesets) read in full?";
    "Is the output-formats.md section this recipient names\n(13 dispatched prompts, 14 rulesets) read in full?" -> "Phase 3: deliver the artifact (format by type, recipient, and platform)\n(optional: other output-formats.md sections, examples/)" [label="yes"];
}
```

### Phase 1: Prompt Scoping (Traditional Prompts Only)

Before generating the prompt, understand its intended purpose. Gather information about what the prompt should accomplish—not implementation details of the subject matter it addresses.

**Required clarifications about the prompt:**
- What should users accomplish with this prompt? (high-level goal, not implementation details)
- Who will use this prompt (technical level, domain expertise)?
- What makes the prompt successful (output quality, format, completeness)?
- Target platform: Claude Web, Claude Desktop, or API?
- Recipient: a person who copies the artifact, or a process an invoking workflow dispatches it to? Take it from context — a request naming a worker, subagent, CLI, or dispatch path is a process; ask only when neither reading fits.
- Target model: Claude 5 (default; Opus 5.5 recommended; also Sonnet 5.5, Haiku 5.5, Fable 5.1), Claude 4, GPT-6 or GPT-5.6 (OpenAI), GLM 4.7, or Gemini 3? (only ask if user mentions Claude 4, GPT, OpenAI, GLM, Z.ai, Gemini, or model adaptation)

**Clarify prompt ambiguities (stay at the prompt level, don't dive into subject matter):**
- If variations might be beneficial, ask if user wants alternative prompt approaches
- If the prompt's scope is unclear, confirm what it should and shouldn't address
- If success criteria are vague, propose concrete metrics for the prompt's output

### Refinement Mode

When the user is modifying a prompt that was previously generated in this conversation:

**Detection signals:**
- References to "the prompt", "that prompt", "the previous prompt"
- Modification requests: "make it more...", "adjust...", "change the...", "add..."
- Feedback on results: "it didn't work because...", "the output was too..."

**Streamlined workflow:**
- Skip full requirements gathering - the context is already established
- Ask a targeted question: "What specifically should change?"
- Focus on the delta, not full re-specification
- Preserve unchanged aspects of the original prompt
- Deliver the complete refined prompt (not just the changes), after the target-model guide gate and the recipient gate.

### Ruleset Mode

When an invoking session asks for the distilled prompt-authoring rules it will write to a session file and re-read at each later authoring step: resolve the target model, the dispatch path, and the artifact types the session will author; ask when any of the three is unstated.

**STOP. Do not deliver a ruleset before section 14 (Session-Scoped Rulesets) of `references/output-formats.md` is read in full in this session.** Read it now if it is not. This applies to every ruleset, however small. Recollection or a partial read does not count.

Once the target-model guide is read, derive the rules from it, and state each as a directive the session applies without reloading the guide. Deliver the ruleset per `references/output-formats.md#14-session-scoped-rulesets`.

### Phase 2: Design Strategy

Select appropriate techniques based on task complexity:

**For simple tasks:**
- Clear, direct instructions
- Explicit output format specification
- Relevant examples if format is critical

**For complex tasks** (for a technique in more depth, read its file in `references/techniques/`, and for a prompt-chain template `examples/prompt-chain-template.md`; whether you need them is your call):
- Chain of thought prompting with XML structure
- Multi-shot examples for consistency
- Prompt chaining for multi-step workflows

**For optimization:**
- Analyze current prompt structure and gaps
- Identify specific failure modes
- Remove personas and "You are …" identity openers: state the task directly and convert whatever they implied (tone, depth, audience) into explicit requirements — keep a persona only where it is the requested output (character roleplay)
- Apply targeted improvements with documented rationale, and document the before/after. For a report template, read `examples/optimization-report.md`; whether you need it is your call.

### Phase 3: Delivery

Deliver the artifact as a markdown block optimized for its recipient and target platform. Choose the structure from the [Output Format](#output-format) table below. For a format's full template, read its section of `references/output-formats.md`, and for a system prompt `examples/system-prompt-template.md`; whether you need them is your call, except for the sections a STOP below or in Ruleset Mode requires.

**Person as recipient (Claude Web / Claude Desktop) — default:**
- Complete prompt in a single code block
- No API parameters unless requested
- Include usage instructions and testing suggestions

**Process as recipient (an invoking workflow dispatches the artifact):**
- Artifact body only — no wrapper, no usage instructions, no testing suggestions, and no API parameters the dispatch path cannot take
- Every fact the recipient needs stated inline, and the caller's block names, order, and output contract kept verbatim

**STOP. Do not deliver a dispatched prompt before section 13 (Dispatched Prompts) of `references/output-formats.md` is read in full in this session.** Read it now if it is not. This applies to every dispatched prompt, however small. Recollection or a partial read does not count.

**API format (only when explicitly requested):**
- Include max_tokens and effort recommendations; temperature only for Claude 4 / earlier (Claude 5 rejects non-default temperature)
- Separate system and user message components
- Provide JSON structure if needed

## Essential Techniques Reference

For a technique below in more depth, read its file in `references/techniques/`; whether you need it is your call.

### Be Clear and Direct
- Provide contextual information (purpose, audience, workflow)
- Use numbered steps for sequential instructions
- Specify exact output format requirements
- Tell Claude what TO do, not what NOT to do

### Use XML Tags
- Separate prompt components: `<instructions>`, `<context>`, `<examples>`
- Structure outputs: `<thinking>`, `<answer>`, `<analysis>`
- Nest tags for hierarchical content
- Be consistent with tag naming

### Chain of Thought
- Basic: "Think step-by-step"
- Guided: Outline specific thinking steps
- Structured: Use `<thinking>` and `<answer>` tags
- Use for complex reasoning, analysis, or multi-step tasks
- Claude 5: thinking is adaptive and on by default; the `<thinking>`/`<answer>` scaffolding and manual `budget_tokens` are Claude 4 / earlier patterns (for adaptive thinking in more depth, read `references/claude-5-guide.md#adaptive-thinking`; whether you need it is your call)

### Multishot Prompting
- Include 3-5 diverse, relevant examples
- Wrap in `<examples>` tags with nested `<example>` tags
- Cover edge cases and variations
- Ensure examples match desired output format exactly

### Roles (Do Not Use)
- Do not write roles or personas into prompts
- "You are …" identity openers add nothing — state the task and constraints directly
- State tone, format, length, and audience as explicit output requirements instead
- For domain accuracy, provide domain context and reference material
- For a process recipient, state its authority and boundaries — act or report, what it may write, which tools it may use; that is capability context, not a persona
- Sole exception: character roleplay, where the persona is the requested output

### Prefilling (API only, Claude 4.5 and earlier)
- Start assistant response to enforce format
- Skip preambles by prefilling `{` for JSON
- Maintain character in roleplay scenarios
- Cannot end with trailing whitespace
- Claude 5: prefill returns a 400 error — use Structured Outputs or a direct "respond without preamble" instruction instead

## Model-Generation Optimizations

Claude 5 (Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.1; legacy Opus 5, Sonnet 5, Fable 5) is the default target; Opus 5.5 is the recommended default model. Claude 4 (Opus 4.x, Sonnet 4.x) prompts often over-steer Claude 5, so re-tune them when migrating. Existing Haiku 4.5 prompts should perform well on Haiku 5.5 without changes.

### Claude 5 (default)

**STOP. Do not derive a ruleset for a Claude 5 target, or write or adapt a prompt for Sonnet 5.5 or Haiku 5.5, before `references/claude-5-guide.md` is read in full in this session.** Read it now if it is not. This applies to every run, however small. Recollection or a partial read does not count. For any other Claude 5 target, read it for the per-model specifics (Opus 5.5 / Sonnet 5.5 / Haiku 5.5 / Fable 5.1 / Opus 5 / Sonnet 5 / Fable 5) in more depth; whether you need it is your call.

Claude 5 exercises more judgment and needs less scaffolding. Steer with the `effort` parameter and targeted, positive instructions.

**Control length on Opus 5** — Opus 5 runs longer by default and effort doesn't reliably change visible length, so prompt for concision (Sonnet 5 is already concise; Fable 5 can over-elaborate at high effort):
```
Provide concise, focused responses. Skip non-essential context, and keep examples minimal.
```

**Remove carried-over verification on Opus 5** — Opus 5 self-verifies and self-corrects, so "double-check your answer", "add a verification step", and "use a subagent to verify" cause over-verification. Delete them. Do not generalize this: Fable 5 long-horizon runs keep verification explicit with fresh-context verifier subagents, and Sonnet 5 has no finding either way — leave its verification instructions alone (see the guide).

**Guide subagent delegation** — Claude 5 spawns subagents without being told to; give explicit criteria. Opus 5 and Fable 5 delegate more readily than prior models (Sonnet 5 has no such finding). Cap spawn counts for cost-sensitive Opus 5 work; Fable 5 is built to delegate freely (see the guide):
```
Delegate to a subagent only for large, genuinely independent, parallelizable tasks.
Keep spawn counts low.
```

**Soften aggressive language** — `CRITICAL: You MUST...` over-triggers; use "Use ... when ...".

**Re-sweep effort on Sonnet 5.5, and write for the level**: its levels are recalibrated against Sonnet 5, so never carry the Sonnet 5 level over (Claude API default `high`; start well-specified agentic coding at `medium`, harder or longer work at `high`). At `low`/`medium` it can check in before long agentic work is done, and at `xhigh`/`max` it can start its own review rounds, sometimes with subagents; add the guide's carry-through or review-restraint paragraph to match the level.

**Haiku 5.5 is a Claude 5 target, not a Claude 4 one**: effort replaces `budget_tokens` (default `medium`). At `low` in long agent prompts it can skip a search, stop early, or skip a check; add the guide's early-stopping and verification paragraphs, and give it today's date when it has a search tool.

**Breaking changes**: assistant prefill, `budget_tokens`, and non-default `temperature`/`top_p`/`top_k` return a 400 error; on Opus 5.5, Sonnet 5.5, and Fable 5.1 so does forced `tool_choice` (`any` / `tool`). Use adaptive thinking with `effort`, Structured Outputs instead of prefill, and `tool_choice: auto` plus strict tool use instead of forced tool choice.

### Claude 4 and earlier

**STOP. Do not write or adapt a Claude 4 prompt before `references/claude-4-guide.md` is read in full in this session.** Read it now if it is not. This applies to every prompt, however small. Recollection or a partial read does not count.

Claude 4 needs "above and beyond" behavior requested explicitly:
- Request thoroughness ("Include as many relevant features and interactions as possible. Go beyond the basics.").
- Explain *why* an instruction matters — Claude 4 generalizes from the reason.
- Add anti-reward-hacking wording for coding ("high-quality, general-purpose solution; don't hard-code test cases; say so if the task is unreasonable").
- Prompt reflection on tool results before the next step.

## Model Migration (When Requested)

**STOP. Do not migrate anything before the guide that holds the migration's per-model checklist is read in full in this session: `references/claude-5-guide.md` for a Claude target, `references/openai-gpt-guide.md` for a GPT target.** Read it now if it is not. This applies to every migration, however small. Recollection or a partial read does not count.

When the user asks to migrate, re-tune, or update existing Claude 4 content (a prompt, skill, agent, or rules file) for Claude 5: diagnose and remove the carried-over Claude 4 scaffolding that now over-steers, rather than rewriting from scratch. Apply the re-tuning moves from the Claude 5 sections above: remove verification scaffolding when the target is Opus 5 (Fable 5 long-horizon runs keep it; Sonnet 5 keeps what it has; Sonnet 5.5 at `low` and Haiku 5.5 at `low`/`medium` take the guide's verification paragraph when they report code changes done without a check), soften aggressive triggers, give and cap subagent-delegation criteria, replace the 400-error API parameters (assistant prefill, `budget_tokens`, non-default `temperature`/`top_p`/`top_k`, and forced `tool_choice` on Opus 5.5, Sonnet 5.5, and Fable 5.1), plus, for LLM-targeted content, the "less is more" optimization principle. For Haiku 4.5 → Haiku 5.5, keep the prompt as it is, apply every item of the guide's Haiku 4.5 → Haiku 5.5 checklist, and tune prompt wording only for behavior you observe.

For migrations between model versions, apply that guide's per-model checklist, then pass through the recipient gate. Deliver a before/after so each change and its rationale stay visible. For the before/after template, read `references/output-formats.md#10-claude-4-to-claude-5-migrations`, and for worked transformations `examples/claude-4-to-5-migration.md`; whether you need them is your call.

## GPT-6 / GPT-5.6 (OpenAI) Adaptation (When Requested)

When the user explicitly targets the GPT-6 family (GPT-6 Astra, GPT-6.1 Sol, GPT-6.1 Terra, GPT-6 Luna), GPT-5.6 (Sol, Terra, Luna), or another OpenAI GPT-5-family model: define the outcome, constraints, evidence, and completion bar, then leave the path to the model. For transformation examples, read `examples/openai-gpt-adaptation.md`; whether you need it is your call.

**STOP. Do not write or adapt a GPT prompt before `references/openai-gpt-guide.md` is read in full in this session.** Read it now if it is not. It holds the API parameters, per-tier selection, the October 2026 GPT-6 Luna update, the GPT-6, GPT-6.1, and GPT-5.x migration, and the pre-5.6 baseline. This applies to every prompt, however small. Recollection or a partial read does not count.

- Write outcome-first prompts with explicit success criteria and stop rules; remove step scripts.
- State each instruction once and remove contradictions — conflicting rules destabilize GPT-5.6 more than missing detail.
- Reserve ALWAYS/NEVER/MUST for true invariants; give decision rules for judgment calls.
- Re-check blanket brevity instructions (GPT-5.6 is concise by default); set `text.verbosity` for the default level of detail.
- Define autonomy and approval boundaries (report vs. act vs. confirm) instead of repeating "ask first".
- API: Responses API, `reasoning.effort` (`none`, `low`, `medium`, `high`, `xhigh`, `max`; default `medium`; GPT-6 Astra and GPT-6.1 Sol have no `none`; for existing `minimal` requests, start with `low` and compare), `reasoning.mode: "pro"` for quality-first single answers.
- GPT-6 family: choose Astra, GPT-6.1 Sol, GPT-6.1 Terra, or Luna by workload (Astra is the top tier; tier names do not keep their GPT-5.6 position); state that action requests authorize the work and that the user's instructions take precedence over skill guidelines; make instruction-file guidance conditional rather than blanket; bound re-verification; keep the confirmation tier for external writes and destructive actions. Evaluate each pattern per model; the guidance was observed on Astra.

## GLM 4.7 Adaptation (When Requested)

When the user explicitly targets GLM 4.7: it treats polite, buried instructions as optional, so make directives firm and front-loaded. For transformation examples, read `examples/glm-47-adaptation.md`; whether you need it is your call.

**STOP. Do not write or adapt a GLM 4.7 prompt before `references/glm-47-guide.md` is read in full in this session.** Read it now if it is not. It holds the full adaptations, patterns, and API config. This applies to every prompt, however small. Recollection or a partial read does not count.

- Front-load all mandatory rules in the first 200 words.
- Convert soft language to hard directives (MUST / ALWAYS / NEVER).
- Add explicit output templates and a FORBIDDEN-patterns block to block generic responses.
- Add a self-verification block; force language with `ALWAYS respond in English`.
- API: enable thinking, temperature 0.6–0.7, and GLM stop tokens.

## Gemini 3 Adaptation (When Requested)

When the user explicitly targets Gemini 3: it defaults to minimal output and handles long context differently than Claude. For transformation examples, read `examples/gemini-3-adaptation.md`; whether you need it is your call.

**STOP. Do not write or adapt a Gemini 3 prompt before the guide for its mode is read in full in this session: `references/gemini-3-deep-research-guide.md` for Deep Research, `references/gemini-3-guide.md` otherwise.** Read it now if it is not. This applies to every prompt, however small. Recollection or a partial read does not count.

**Deep Research mode** — if the user mentions "deep research", citation-backed literature reviews, or extended autonomous web research, follow the Deep Research guide (autonomous 5–60 min runs, plan review, ~10% citation-error, explicit scope/temporal/source constraints); for a worked example, read `examples/gemini-3-deep-research.md`; whether you need it is your call. Otherwise apply standard adaptations:

- Leave `temperature`, `top_p`, and `top_k` unset: Gemini 3.6 and later ignore them, and on earlier Gemini 3 models non-default values risk degraded reasoning.
- Place instructions after long context; put constraints at the prompt end.
- Request verbosity explicitly and always include 2–3 few-shot examples.
- Control format with response-prefix strings; add a self-verification block.
- Flash (routine, high-volume) vs Pro (complex) — identical prompting.

## Output Format

Select the appropriate format based on artifact type:

| Type | Format | Reference |
|------|--------|-----------|
| Traditional prompts | Full wrapper (Purpose, Best Used For, etc.) | `references/output-formats.md#1-traditional-prompts` |
| LLM-targeted content | Optimized content only, no wrapper | `references/output-formats.md#2-llm-targeted-content` |
| Refinements | Add "Changes Made" section | `references/output-formats.md#3-refinements` |
| Prompt chains | Chain Overview with steps | `references/output-formats.md#4-prompt-chains` |
| GLM 4.7 prompts | Add API Configuration | `references/output-formats.md#5-glm-47-prompts` |
| Claude-to-GLM adaptations | Before/After comparison | `references/output-formats.md#6-claude-to-glm-adaptations` |
| Gemini 3 prompts | Add API Configuration | `references/output-formats.md#7-gemini-3-prompts` |
| Claude-to-Gemini adaptations | Before/After comparison | `references/output-formats.md#8-claude-to-gemini-adaptations` |
| Gemini Deep Research prompts | Add Deep Research Notes + Iteration Suggestions | `references/output-formats.md#9-gemini-deep-research-prompts` |
| Claude 4 → Claude 5 migrations | Before/After comparison | `references/output-formats.md#10-claude-4-to-claude-5-migrations` |
| GPT-6 and GPT-5.6 prompts | Add API Configuration | `references/output-formats.md#11-gpt-6-and-gpt-56-prompts` |
| Claude-to-GPT adaptations (GPT-6, GPT-5.6) | Before/After comparison | `references/output-formats.md#12-claude-to-gpt-adaptations-gpt-6-gpt-56` |
| Dispatched prompts (process recipient) | Prompt body only, no wrapper or usage sections | `references/output-formats.md#13-dispatched-prompts` |
| Session-scoped rulesets | Rules only, no wrapper and no prompt | `references/output-formats.md#14-session-scoped-rulesets` |

## Quality Checklist

Before delivering any artifact, verify:
- [ ] Instructions are unambiguous and complete
- [ ] Proper use of XML tags and formatting
- [ ] Relevant examples included where helpful
- [ ] Clear success criteria provided
- [ ] Handles edge cases appropriately
- [ ] No personas and no "You are …" identity openers — task, tone, depth, and audience stated as explicit requirements (exception: character roleplay)

## When to Ask for Clarification

For **traditional prompts**, ask the user for clarification when:
- Use case is ambiguous or too broad
- Multiple valid approaches exist
- Output format preferences are unclear
- User might benefit from prompt variations
- Success criteria need definition
- Target platform is not specified

Example clarification:
```
Before I create this prompt, I have a few questions:
- Should this prompt handle [specific edge case]?
- Do you want the output in [format A] or [format B]?
- Would you like me to provide alternative variations?
```

## Specialized Domains

For a domain below in more depth, read its pattern in `references/prompt-patterns/` (index in its `README.md`); whether you need it is your call.

### Software Development
- Code generation: completeness, error handling, best practices
- Code review: structured criteria, actionable feedback
- Architecture: systematic exploration, trade-off analysis
- Debugging: methodical problem-solving, hypothesis testing

### Business & Analysis
- Data analysis: clear insights, visualization recommendations
- Report generation: professional formatting, executive summaries
- Decision support: structured options, risk assessment

### Creative & Content
- Writing: tone consistency, audience adaptation
- Documentation: technical accuracy, user-friendliness
- Marketing: brand voice, conversion optimization
