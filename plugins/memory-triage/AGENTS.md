# memory-triage: agent notes

Read `README.md` in this directory for the plugin's workflow, guarantees, and requirements.

## Before editing

- Both skills leave repo changes uncommitted and never commit memory; do not add commit steps.
- Skill bodies state verification duties only; never name dispatch plugins, model choices, or consent flows.
- Extraction is a two-run lifecycle: triage proposes, a landing run executes; keep the runs in separate skills so each has its own trigger. Only triage changes memory, on either store.
- Every verdict cites checked evidence; unverifiable is a flag on a verdict, never a verdict.
- The full triage report is emitted as message text before any approval prompt.
- `triaging-memories/SKILL.md` and its shared references stay store-neutral. Every store-specific rule (location, stop condition, unit, scope, recency signals, cluster relation, verdicts and how they are applied, report counts, post-apply checks, reading-host surfaces) lives in exactly one store reference.
- The landing skill locates sources only through the proposal's source-store field and cites no file of the triage skill.

## Navigation

- skills/triaging-memories/SKILL.md: five-phase triage workflow, store selection, three contracts, verdict interface
- skills/triaging-memories/references/claude-code-memory.md: Claude Code store (location, units, surfaces, apply steps, checks)
- skills/triaging-memories/references/codex-memory.md: Codex store (location and version, scope, notes (pending or consumed), note writing, checks)
- skills/triaging-memories/references/extraction-destination.md: destination-class decision chain
- skills/triaging-memories/references/apply-phase.md: shared apply rules, verification duties
- skills/triaging-memories/references/report-template.md: report shape and approval prompt
- skills/landing-memory-extractions/SKILL.md: landing workflow for approved extraction proposals
