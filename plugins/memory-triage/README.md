# Memory Triage Plugin

Audit the project's memory in Claude Code or Codex and keep it worth its recall cost: retire stale claims, remove content other surfaces already deliver, and move project knowledge out of private memory into committed destinations.

## Overview

The plugin implements a two-run workflow:

1. Triage run (`triaging-memories`): read every memory unit of the target store and the surfaces knowledge may already live on, judge each unit against three contracts (stale, polluting, extraction candidate) and emit a full triage report with grounded verdicts. Nothing is changed before the user approves. The approved subset is verified before anything is written, then applied with the store's integrity checks. An approved extraction proposal becomes a follow-up task, and its source memories stay unchanged.

2. Landing run(s) (`landing-memory-extractions`), in the same session or a later one with the proposal pasted: execute each approved extraction proposal: check that its source memories still carry the claims it moves, re-validate its claims against source, write the destination (rule file, `AGENTS.md`, doc, skill, skill extension, or enforcement site), and add the routing pointers that make it reachable. Landing never writes to either memory store. Once the destination is committed, the next triage retires the source memories through its approval gate.

## Installation

### Claude Code

```bash
/plugin install memory-triage@itb-ai-tools
```

### Codex

Add the repository marketplace:

```bash
codex plugin marketplace add it-bens/ai-tools
```

Then start Codex, open `/plugins`, and install `memory-triage`.

## Memory stores

Both hosts run the same triage process (phases, contracts, verdicts, report, approval gate, apply after approval, landing) on either store.

| Store | Location | One unit |
|---|---|---|
| Claude Code | `~/.claude/projects/<project>/memory/`; taken from the Claude Code session when it names one, otherwise found by matching the project path, asking when the match is not unique | one memory file |
| Codex | `$CODEX_HOME/memories/` (v1) or `$CODEX_HOME/memories_v2/` (v2), chosen by the `memories.version` setting or by which root exists | v1: one Task Group of `MEMORY.md`; v2: one pointer line of the memory index |

The triage runs on the store the user names ("triage the Codex memory", "triage Claude's memory") and otherwise on the running host's own store. Codex memory is global, so only units tied to the current project are triaged: a unit is in scope when the working directory of a rollout summary or resource it cites places it inside the project root, or, when it cites none, its scope text does. The project root is the repository root, plus the main checkout root when the working directory is in a linked worktree.

### Codex verdict differences

- Codex memory files are generated and rewritten by Codex's consolidation. The triage never edits them: a COMPRESS becomes a correction note and a DELETE a forget note in the store's ad-hoc notes folder.
- The exact note text is what the user approves. Codex's consolidation writes the resulting memory text, at its next run.
- MERGE is not offered; consolidation merges generated entries.
- Notes already in the store are classified through the memory root's git repository: an untracked note is pending, a tracked one has been consumed by a consolidation. A unit a pending note already corrects gets KEEP with a pending-note marker and no second note. A unit that still shows old content after its note was consumed is reported as consumed but not applied, and the user decides on a new note.
- A v1 Task Group's bullets are the claims; its task sections are evidence. A COMPRESS carries a per-claim disposition. A DELETE retires every claim of the unit about this project, and a unit that mixes projects gets only COMPRESS or KEEP.

## Skills

### Triaging Memories

**Triggers:** "audit the project memory", "clean up my memories", "triage the Codex memory", "prune stale memories", "which memories should become skills or rules"

**Verdicts:** KEEP, COMPRESS (with the full replacement text or note and a per-claim disposition map), DELETE (with ground-truth citation), MERGE (Claude Code store only). A memory an extraction proposal consumes keeps its verdict and carries a proposal tag. Every verdict is grounded in checked evidence; a memory whose claims cannot be checked keeps its best-supported verdict with an unverifiable flag.

**Approval gate:** the full report, including every text a verdict would write, is emitted as message text before any approval prompt. Extraction proposals are approved separately from cleanup verdicts. Approving a proposal holds its source memories unchanged in that run; rejecting it lets their verdicts apply.

### Landing Memory Extractions

**Triggers:** "land the extraction proposal", "apply the extraction from the triage report", "move this memory into a rule/doc/skill"

**Guarantees:** every claim on the proposal's validation list is re-verified against source before writing. Every destination gets its routing pointers (or, for an enforcement site, a gate confirmed to fire on a deliberate violation). A landing that cannot be verified is reported as an open item. Memory is never written, on either store. Repo-surface changes are left uncommitted. Committing is the user's workflow, not the skill's.

## Scope Boundaries

- No committing. Both skills leave repo changes uncommitted and never commit memory.
- No orchestration mechanics. The skills state verification duties (what to confirm, against what evidence) and may fan out to read-only subagents; dispatch tooling, model routing, and consent flows stay with the consuming session's own rules and plugins.

## Requirements

- Claude Code: the auto-memory feature enabled for the project.
- Codex: Codex memory generated by Codex with memories enabled must exist under `$CODEX_HOME`. Changes to Codex memory are ad-hoc notes that take effect at Codex's next consolidation, at a later session start.
- A Codex session writing to `~/.claude` or to the Codex memory root may need the user's sandbox approval. A denied write is reported, never worked around.

If the target store is missing or holds nothing to triage, the triage skill reports that and stops.

## Contents

| Path | Purpose |
|------|---------|
| `skills/triaging-memories/SKILL.md` | Five-phase triage workflow with store selection, the three contracts, and the approval gate |
| `skills/triaging-memories/references/claude-code-memory.md` | Claude Code store: location, units, surfaces, apply steps, integrity checks |
| `skills/triaging-memories/references/codex-memory.md` | Codex store: location and version, project scope, pending and consumed notes, note writing, checks |
| `skills/triaging-memories/references/extraction-destination.md` | Decision chain for an extraction's destination class |
| `skills/triaging-memories/references/apply-phase.md` | Shared apply rules and verification |
| `skills/triaging-memories/references/report-template.md` | Required shape of the triage report |
| `skills/landing-memory-extractions/SKILL.md` | Landing workflow for approved extraction proposals |

## License

MIT
