# memory-triage: agent notes

## Before editing

- Both skills leave repo changes uncommitted and never commit memory files; do not add commit steps. (README §Scope Boundaries)
- Skill bodies state verification duties only — never dispatch plugins, model choices, or consent flows. (README §Scope Boundaries)
- Extraction is a two-run lifecycle: triage proposes, a landing run executes; keep the runs in separate skills so each has its own trigger. Only triage edits memory files. (README §Overview)
- Every verdict cites checked evidence; unverifiable is a flag on a verdict, never a verdict. (README §Triaging Memories)
- The full triage report is emitted as message text before any approval prompt. (README §Triaging Memories)

## Navigation

- skills/triaging-memories/SKILL.md: five-phase triage workflow, three contracts, verdict interface
- skills/triaging-memories/references/extraction-destination.md: destination-class decision chain
- skills/triaging-memories/references/apply-phase.md: apply order, integrity checks, verification duties
- skills/triaging-memories/references/report-template.md: report shape and approval prompt
- skills/landing-memory-extractions/SKILL.md: landing workflow for approved extraction proposals
