# Memory Triage Plugin

Audit the project's auto-memory directory and keep it worth its recall cost: retire stale claims, remove content other surfaces already deliver, and move project knowledge out of private memory into committed destinations.

## Overview

The plugin implements a two-run workflow:

1. Triage run (`triaging-memories`): read every memory and the surfaces knowledge may already live on, judge each memory against three contracts (stale, polluting, extraction candidate) and emit a full triage report with grounded verdicts. Nothing is changed before the user approves. The approved subset is verified before any memory file is written, then applied with index and link integrity checks. An approved extraction proposal is saved as an `extraction-proposal-*` memory file.

2. Landing run(s) (`landing-memory-extractions`), in the same session or a later one: execute each approved extraction proposal: check that its source memories are unchanged, re-validate its claims against source, write the destination (rule file, doc, skill, skill extension, or enforcement site), add the routing pointer that makes it reachable, and, once the landing is verified, clean up the source memories and the proposal file.

## Skills

### Triaging Memories

**Triggers:** "audit the project memory", "clean up my memories", "consolidate memory", "prune stale memories", "which memories should become skills or rules"

**Verdicts:** KEEP, COMPRESS (with full replacement text and a per-claim disposition map), DELETE (with ground-truth citation), MERGE, EXTRACT (consumed by an extraction proposal). Every verdict is grounded in checked evidence; a memory whose claims cannot be checked keeps its best-supported verdict with an unverifiable flag.

**Approval gate:** the full report, including every replacement and merged file in full, is emitted as message text before any approval prompt. Extraction proposals are approved separately from cleanup verdicts and are saved as proposal memory files, not landed in the same run.

### Landing Memory Extractions

**Triggers:** "land the extraction proposal", "apply the extraction from the triage report", "move this memory into a rule/doc/skill"

**Guarantees:** every claim on the proposal's validation list is re-verified against source before writing. Every destination gets its routing pointer (or, for an enforcement site, a gate confirmed to fire on a deliberate violation). The source memories stay untouched until the landing is verified; a landing that cannot be verified is reported as an open item. The memory side is then cleaned up with index integrity checks. Repo-surface changes are left uncommitted. Committing is the user's workflow, not the skill's.

## Scope Boundaries

- No committing. Both skills leave repo changes uncommitted and never commit memory files.
- No orchestration mechanics. The skills state verification duties (what to confirm, against what evidence) and may fan out to read-only subagents; dispatch tooling, model routing, and consent flows stay with the consuming session's own rules and plugins.

## Requirements

Claude Code with the auto-memory feature enabled for the project. If the session has no memory directory, the triage skill reports that and stops.

## Contents

| Path | Purpose |
|------|---------|
| `skills/triaging-memories/SKILL.md` | Five-phase triage workflow with the three contracts and the approval gate |
| `skills/triaging-memories/references/extraction-destination.md` | Decision chain for an extraction's destination class |
| `skills/triaging-memories/references/apply-phase.md` | Apply procedure for approved verdicts, integrity checks, verification |
| `skills/triaging-memories/references/report-template.md` | Required shape of the triage report |
| `skills/landing-memory-extractions/SKILL.md` | Landing workflow for approved extraction proposals |

## License

MIT
