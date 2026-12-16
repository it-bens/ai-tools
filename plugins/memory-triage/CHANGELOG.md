# Changelog

## [0.1.0] - 2026-12-16

### Added

- `triaging-memories` skill: five-phase audit of the project's auto-memory directory against three contracts (stale, polluting, extraction candidate), with grounded verdicts (KEEP / COMPRESS / DELETE / MERGE), an approval-gated report, and an apply phase with index and link integrity checks plus independent verification.
- `landing-memory-extractions` skill: executes each approved extraction proposal (claim revalidation against source, destination write, routing-pointer confirmation, verification). It never edits memory files.

Only the triage skill deletes memory files, behind its approval gate: the source memories of an extraction are retired by the next triage, once the destination is committed. The triage skill verifies before it writes or deletes memory files, because memory files are unversioned. Neither skill commits: repo changes stay uncommitted and memory files are never committed. The skills state verification duties and prescribe no orchestration plugin, subagent model, or consent flow.
