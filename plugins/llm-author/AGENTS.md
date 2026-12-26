@README.md

# Development Guide

## Compatibility Contract

This plugin must remain compatible with Claude Code, Codex, and pi.

- Claude Code uses `.claude-plugin/plugin.json`.
- Codex uses `.codex-plugin/plugin.json` and the repository marketplace at `.agents/plugins/marketplace.json`.
- pi uses `package.json`, published to npm as `@it-bens-ai/llm-author`. Its `files` list decides what the package ships: `skills/`, `README.md`, `CHANGELOG.md`, and `LICENSE`, without `.claude-web` markers.
- Skill bodies and loaded references use host-neutral actions and rule-file concepts.
- A skill that names another skill of this plugin writes `<skill> (llm-author)`, for example `prompt-engineering (llm-author)`. pi names skills without the plugin prefix. `allowed-tools` keeps the Claude Code name `Skill(llm-author:<skill>)`.
- Preserve helpful Claude-specific frontmatter such as `model`, `user-invocable`, and `allowed-tools`. Codex may ignore unsupported fields, and pi ignores all three.
- Keep `.claude-web` markers and `project/` as intentional Claude Web compatibility assets.

## File Navigation

| When you need to... | Consult |
|---------------------|---------|
| Understand plugin purpose and usage | `README.md` |
| Update Claude Code plugin metadata | `.claude-plugin/plugin.json` |
| Update Codex plugin metadata | `.codex-plugin/plugin.json` |
| Update Codex marketplace registration | `.agents/plugins/marketplace.json` at the repository root |
| Update pi package metadata or the files the npm package ships | `package.json` |
| Modify skill behavior or triggers | `skills/prompt-engineering/SKILL.md` |
| Modify content editing behavior | `skills/content-editing/SKILL.md` |
| Modify rule-file writing behavior or triggers | `skills/rule-file-writing/SKILL.md` |
| Update Pass 1 essential vs ballast reference | `skills/rule-file-writing/references/essential-vs-ballast.md` |
| Update Pass 2 techniques or three-angle pattern | `skills/rule-file-writing/references/techniques.md`, `skills/rule-file-writing/references/three-angle-pattern.md` |
| Update the rules-file skeleton template | `skills/rule-file-writing/assets/templates/rules-file-skeleton.md` |
| Modify handoff-prompt writing behavior or triggers | `skills/writing-handoff-prompts/SKILL.md` |
| Update the referent-verification rule | `skills/writing-handoff-prompts/references/referent-verification.md` |
| Modify session-feedback writing behavior or triggers | `skills/writing-session-feedback/SKILL.md` |
| Update a prompting technique | `skills/prompt-engineering/references/techniques/<technique>.md` (index in `techniques/README.md`) |
| Update a reusable prompt pattern | `skills/prompt-engineering/references/prompt-patterns/<pattern>.md` (index in `prompt-patterns/README.md`) |
| Update output format templates | `skills/prompt-engineering/references/output-formats.md` |
| Update Claude 5 guide (Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.1; legacy Opus 5, Sonnet 5, Fable 5) and Claude 4 → 5, Opus 5 → 5.5, Sonnet 5 → 5.5, and Haiku 4.5 → 5.5 migration | `skills/prompt-engineering/references/claude-5-guide.md` |
| Update OpenAI guide (GPT-6 Astra, GPT-6.1 Sol, GPT-6.1 Terra, GPT-6 Luna; GPT-5.6 Sol, Terra, Luna) and GPT-6 / GPT-6.1 / GPT-5.x migration | `skills/prompt-engineering/references/openai-gpt-guide.md` |
| Update GLM 4.7 adaptation guide | `skills/prompt-engineering/references/glm-47-guide.md` |
| Update Gemini 3 adaptation guide | `skills/prompt-engineering/references/gemini-3-guide.md` |
| Update Gemini Deep Research guide | `skills/prompt-engineering/references/gemini-3-deep-research-guide.md` |
| Add or modify example templates | `skills/prompt-engineering/examples/` |
| Research prompting best practices | `docs/` |
| Update Claude Web project | `project/system-prompt.md` |

## Directory Relationships

### `docs/` vs `skills/.../references/`

These serve different purposes:

- **`docs/`** - Raw source documentation from official Claude guides. Used as research material when creating or updating the skill. Not loaded automatically at runtime.

- **`skills/.../references/`** - Curated, skill-specific reference material. Loaded by the active coding assistant when the skill activates and deeper context is needed.

When updating the skill, consult `docs/` for authoritative information, then distill relevant content into `references/` or `SKILL.md`.

### `skills/.../examples/` Purpose

Examples are ready-to-use templates that the active coding assistant can reference or adapt when helping users. They demonstrate concrete output formats, not teaching material.

## Read Instructions in Skills

Every instruction in a skill to read a reference file or load another skill takes exactly one of two forms at its point of use.

- **Required**, when the step produces a wrong result without the file's content. The prose at the step is a bold stop paragraph: `**STOP. Do not <next action> before <file or skill> is read in full in this session.** Read it now if it is not. This applies to every run, however small. Recollection or a partial read does not count.` The digraph gets a diamond `<file> read in full?` whose `no` edge leads to a red octagon (`shape=octagon, style=filled, fillcolor=red`) `STOP. Read <file> now` that loops back to the diamond, and whose `yes` edge leads to the step. A read required on one branch only sits on that branch, so the gate needs no condition of its own.
- **Optional**, everything else. The prose is one line: `For <topic> in more depth, read <file>; whether you need it is your call.` The digraph gets no gate; the step node's label names the file, for example `(optional: references/techniques/)`.

Agents often skip a required read that lacks the gate, however the instruction is worded or placed. Do not soften a required read into a plain "read" or "see" line, and do not add conditions or decision tables to the two forms.

## Extending the Skill

### Adding New Techniques

1. Research the technique in `docs/` or official Claude documentation
2. Add core concepts to `SKILL.md` if essential to the workflow
3. Add detailed guidance to a new or existing file in `references/`
4. Update trigger phrases in `SKILL.md` frontmatter if needed

### Adding New Examples

1. Create a new `.md` file in `skills/prompt-engineering/examples/`
2. Follow the structure of existing examples
3. Reference the new example in `SKILL.md` under "Additional Resources"

## Claude Web Project Sync

The `project/` directory provides Claude Web compatibility. When making significant changes to the skill:

1. Update `project/system-prompt.md` to reflect major changes
2. The system prompt is a standalone version - it embeds core knowledge rather than referencing files
3. Keep the project description in `description.txt` aligned with current capabilities

## Testing Changes

After modifying the skill:

1. Validate both plugin manifests, `package.json`, and all changed skills
2. Install or update the plugin in Claude Code and Codex, and load it in pi for one run with `pi -e <path to plugins/llm-author>`
3. Start a new session in each coding assistant
4. Use trigger phrases to activate the skill
5. Verify the skill loads and behaves as expected
6. Test edge cases mentioned in your changes
