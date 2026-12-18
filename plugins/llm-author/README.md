# LLM Author Plugin

Author LLM-targeted content (prompts, skills, agents, and rules files) for Claude 5 (including Opus 5.5, Sonnet 5.5, and Haiku 5.5) and Claude 4, GPT-6 (including GPT-6.1 Sol and Terra) and GPT-5.6 (OpenAI), GLM 4.7 (Z.ai), and Gemini 3 (including Deep Research).

## Overview

This plugin bundles the craft of authoring LLM-targeted content: designing high-performing prompts for Claude 5 (including Opus 5.5, Sonnet 5.5, and Haiku 5.5) and Claude 4, GPT-6 (including GPT-6.1 Sol and Terra) and GPT-5.6 (OpenAI), GLM 4.7 (Z.ai), and Gemini 3; editing skills and agents without bloat; writing auto-loaded rule files for AI coding assistants; and packaging session-to-session prompts (handoffs forward to a fresh session, feedback backward to the session that defined the work). It transforms requirements into production-ready artifacts through evidence-based techniques and systematic optimization. Also adapts existing Claude prompts for GPT-6, GPT-5.6, GLM 4.7, or Gemini 3 when requested, and supports specialized Gemini Deep Research prompts for autonomous multi-source research.

The shared skills support Claude Code, Codex, and pi. Claude Code uses `.claude-plugin/plugin.json`; Codex uses `.codex-plugin/plugin.json` and the repository marketplace at `.agents/plugins/marketplace.json`; pi installs the npm package `@it-bens-ai/llm-author`, whose manifest is `package.json`. Claude-specific frontmatter remains available to improve Claude Code behavior, while Codex and pi ignore fields they do not support.

## Installation

### Claude Code

```bash
/plugin install llm-author@itb-ai-tools
```

### Codex

From a clone of this repository, add the repository marketplace once:

```bash
codex plugin marketplace add <repo-root>
```

Then install `llm-author` from the Codex plugin browser and start a new session.

### pi

```bash
pi install npm:@it-bens-ai/llm-author
```

pi names the skills without a plugin prefix, for example `prompt-engineering`.

## Skills

### Prompt Engineering

**Triggers:** "create a prompt", "write a prompt", "optimize a prompt", "debug a prompt", "improve my prompt", "help with prompting", "build a prompt chain", "make a system prompt", "design a prompt", "optimize this skill", "improve this agent", "adapt prompt for GPT-6", "adapt prompt for GPT-5.6", "convert to GPT-6", "adapt prompt for GLM", "convert to GLM 4.7", "adapt prompt for Gemini", "convert to Gemini", "deep research prompt", "Gemini deep research", "migrate prompt to Claude 5", "re-tune this skill for Claude 5", "migrate to GPT-6", "migrate to GPT-6.1 Sol", "migrate to Opus 5.5", "migrate to Sonnet 5.5", "migrate to Haiku 5.5", "write a prompt to dispatch to a worker", "give me the prompt-authoring rules for this session"

**Capabilities:**
- Create new prompts from scratch for specific use cases
- Optimize existing prompts for better performance
- Optimize LLM-targeted content (skills, agents, instructions, documentation)
- Debug problematic prompts and identify root causes
- Build prompt chains for complex, multi-step workflows
- Provide ready-to-copy prompts for Claude Web and Desktop
- Adapt Claude prompts for the GPT-6 family (OpenAI GPT-6 Astra, GPT-6.1 Sol, GPT-6.1 Terra, GPT-6 Luna) or GPT-5.6 (Sol/Terra/Luna) and migrate prompts between GPT versions, including GPT-5.6 to GPT-6, GPT-6 Sol to GPT-6.1 Sol, and GPT-5.6 Terra to GPT-6.1 Terra
- Adapt Claude prompts for GLM 4.7 (Z.ai) with reasoning parity
- Adapt Claude prompts for Gemini 3 (Flash/Pro) with quality parity
- Create Gemini Deep Research prompts with scope, temporal, and source constraints
- Migrate existing Claude 4 prompts and LLM-targeted content to Claude 5 with a documented before/after, Opus 5 integrations to Opus 5.5, Sonnet 5 integrations to Sonnet 5.5, and Haiku 4.5 integrations to Haiku 5.5
- Serve a consuming skill as well as a person: deliver a prompt body alone when an invoking workflow dispatches it to a worker process, with no human-facing wrapper for the recipient to misread
- Distill prompt-authoring rules into a session-scoped ruleset that an invoking session writes to a session file and re-reads at each later authoring step

### Content Editing

**Triggers:** "is this too long", "content bloat", "should I add this", editing SKILL.md files, modifying agent markdown, expanding skill content

**Capabilities:**
- Evaluate proposed changes to LLM-targeted content
- Guide toward corrections over additions
- Enforce brevity and prevent content bloat

### Rule-File Writing

**Triggers:** "write a rule about X", "create a rules file", "optimize this rules file", "cut ballast from a rule file", edits or additions to auto-loaded rule files

**Capabilities:**
- Create new rule files from an interview or from mid-conversation context
- Optimize existing rules files via a two-pass content-then-structure loop
- Enforce the canonical family pattern (CRITICAL → Decision Test → body → Red Flags)
- Report honest token-reduction trajectory without manufacturing cuts

### Writing Handoff Prompts

**Invocation:** Invoked by the coding assistant when the user explicitly asks to write a handoff prompt for a fresh / new / separate session, or when an invoking workflow's step calls for a handoff body to dispatch — never proactively otherwise.

**Claude Code frontmatter:** `model: sonnet`, `user-invocable: false`, and `allowed-tools` improve model selection, menu visibility, and tool approval in Claude Code. Codex can ignore these fields, and pi ignores them; the skill body carries the portable workflow. The skill gathers no new scope and works from what the session already holds; reading a source to check a referent the prompt cites is verification, not gathering.

**What it does:**
- Deduces the contextual requirements from context rather than hardcoding them: the kind of work (implement a spec, apply review/report fixes, turn review findings into a change proposal, continue an analysis, hand off the next phase), the branch, the commit and verification policy, and the in/out scope
- Crafts a self-contained handoff prompt with the `prompt-engineering` (llm-author) skill (nested), so every needed fact is stated inline or reachable by an explicit file reference
- Includes (research-informed) a one-line mission, an explicit first action, a "settled vs. open" list, a "trust the code, not this prompt" directive, an escalation / stop-and-ask boundary, and evidence-based done criteria — omitting any section or clause an invoking wrapper declares its own blocks own
- Uses only values that are concrete (no placeholders) and real (not invented) — for anything unknown, it writes how the receiver obtains the value; a referent the session did not verify is marked for the receiver to confirm, and author-added connective claims no source states are labeled author premises
- Reads the referent-verification rule in `skills/writing-handoff-prompts/references/referent-verification.md` when it checks the draft's values, and applies it to every referent the prompt cites, on every host. Copy the rule to `~/.claude/rules/` to apply it to every artifact session-wide
- Presents the prompt, then asks whether to save it to a file or copy it to the clipboard (no default); when a workflow step invoked it for a body to dispatch, it hands the finished prompt back to that workflow instead of asking

### Writing Session Feedback

**Invocation:** Invoked by the coding assistant when the user explicitly asks to write feedback / a report / a note for another session, or when the dispatch message that defined this session's work directs a feedback note as part of its report contract — never proactively otherwise.

**Claude Code frontmatter:** `model: sonnet`, `user-invocable: false`, and `allowed-tools` improve model selection, menu visibility, and tool approval in Claude Code. Codex can ignore these fields, and pi ignores them; the skill body carries the portable workflow. The skill gathers no new context.

**What it does:**
- Crafts a calibration note addressed to the upstream session (spec author, reviewer, or planner) with the `prompt-engineering` (llm-author) skill (nested), anchored to the concrete change (branch, commit(s), verification state)
- Leads with a one-line verdict, then divergences from the upstream's framing and why, where reading the code changed the reasoning, and what was under-specified — a calibration, not a status summary
- Counters self-evaluation leniency (research-informed): a session over-praises its own work, so it defaults to scrutiny, tags each item with confidence/uncertainty, and shows before/after verification deltas
- Presents the note, then asks whether to save it to a file or copy it to the clipboard (no default); when a dispatch's report contract directed the note, it sends it to the directing session per that contract instead of asking

## Usage

Once installed, ask your coding assistant for help with prompts:

```
"Help me create a prompt for code review"
"Optimize this prompt: [your prompt]"
"Optimize this SKILL.md"
"Improve this agent definition"
"Debug why my prompt isn't working"
"Build a prompt chain for research-to-report workflow"
"Adapt this Claude prompt for GPT-6"
"Migrate this prompt from GPT-5.6 to GPT-6"
"Update this Opus 5 prompt for Opus 5.5"
"Adapt this Claude prompt for GLM 4.7"
"Create a prompt for GLM 4.7 that does [task]"
"Adapt this prompt for Gemini"
"Create a Gemini 3 prompt for [task]"
"Create a Gemini deep research prompt for [topic]"
"Migrate this Claude 4 prompt to Claude 5"
"Re-tune this skill for Claude 5"
"Write the prompt I'll dispatch to a codex worker for this fix"
"Give me the prompt-authoring rules to reuse for the rest of this session"
```

## Claude Web Project

This plugin includes data for a Claude Web project in the `project/` directory. Use these files for a Claude Web project to provide the same prompt engineering capabilities without requiring Claude Code.

**Project files:**
- `system-prompt.md` - System prompt embedding all skill knowledge
- `title.txt` - Project title
- `description.txt` - Project description

The project wrapper allows users to simply describe what they need, and Claude handles the technical craft of creating effective prompts.

## Documentation Sources

The `docs/` directory contains the raw documentation files that were used to create the prompt-engineering skill. These files include comprehensive prompting guides and best practices from official Claude documentation:

- Core prompting techniques (clarity, XML structure, system prompts, examples, prefilling, chain-of-thought)
- Advanced strategies (prompt chaining, long context handling, output consistency, hallucination reduction)
- Claude 5 model-specific optimization and best practices (Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.1, Opus 5, Sonnet 5, Fable 5), the current Claude lineup, the effort parameter, and Claude 4 → 5, Opus 5 → 5.5, Sonnet 5 → 5.5, and Haiku 4.5 → 5.5 migration
- Claude 4 model-specific optimization and best practices
- GPT-6 family (GPT-6 Astra, GPT-6 Sol, GPT-6.1 Sol, GPT-6.1 Terra, GPT-6 Luna, and the October 2026 GPT-6 Luna update) and GPT-5.6 (Sol, Terra, Luna) model-specific optimization, best practices, and GPT-6 / GPT-6.1 / GPT-5.x migration (OpenAI)
- GLM 4.7 adaptation techniques for achieving Claude parity
- Gemini 3 adaptation techniques for achieving Claude parity
- Gemini Deep Research prompting for autonomous multi-source research
- Claude Code integration patterns and workflows

These source materials are preserved for reference and can be used to update or extend the skill in the future.

## Contents

```
llm-author/
├── AGENTS.md                    # Shared development guidance
├── CLAUDE.md                    # Claude Code wrapper: @AGENTS.md
├── .claude-plugin/
│   └── plugin.json              # Claude Code plugin manifest
├── .codex-plugin/
│   └── plugin.json              # Codex plugin manifest
├── package.json                 # pi package manifest (npm)
├── docs/                        # Source documentation (47 files)
├── skills/
│   ├── content-editing/
│   │   └── SKILL.md             # Content editing skill
│   ├── rule-file-writing/
│   │   ├── SKILL.md             # Rule-file writing and optimization skill
│   │   ├── assets/templates/    # Canonical rules-file skeleton
│   │   └── references/          # On-demand depth for optimization passes
│   ├── writing-handoff-prompts/
│   │   ├── SKILL.md             # Handoff-prompt writing skill (model-invocable)
│   │   └── references/          # Referent-verification rule, copyable to ~/.claude/rules/
│   ├── writing-session-feedback/
│   │   └── SKILL.md             # Session-feedback writing skill (model-invocable)
│   └── prompt-engineering/
│       ├── SKILL.md             # Main skill definition
│       ├── references/          # Skill-specific references
│       └── examples/            # Ready-to-use templates
├── project/                     # Claude Web project
└── README.md
```

Codex marketplace metadata lives at `.agents/plugins/marketplace.json` in the repository root.

## License

MIT

The GPT-6 Luna October 2026 addendum is saved verbatim with chart descriptions added for its figures.
