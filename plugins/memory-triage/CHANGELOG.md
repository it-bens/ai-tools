# Changelog

## [0.1.0] - 2026-12-16

### Added

- `triaging-memories` skill: five-phase audit of the project's auto-memory directory against three contracts (stale, polluting, extraction candidate), with grounded verdicts (KEEP / COMPRESS / DELETE / MERGE / EXTRACT), an approval-gated report, and an apply phase with index and link integrity checks plus independent verification.
- `landing-memory-extractions` skill: executes each approved extraction proposal (claim revalidation against source, destination write, routing-pointer confirmation, verification, then memory-side cleanup with integrity checks).

Both skills are ported from a project-local original. Relative to it, committing landed changes is removed (both skills leave repo changes uncommitted and never commit memory files). Orchestration mechanics (a named review-orchestration skill, codex consent choreography, per-spawn model mandates) are replaced by directly stated verification duties. Landing moved from a triage-skill reference into its own skill so landing asks in later sessions have an invocation trigger. A guard stops the triage run when the session has no memory directory. The content-recency note covers any system-stamped modification marker instead of one specific frontmatter field. Origin-project examples in the destination decision chain are replaced with neutral ones. A duplicated MERGE bullet in the report template is consolidated. Two contradictions in the original are resolved: the landing run, not the next triage, cleans up the source memories, and a memory with an unverifiable claim keeps its best-supported verdict with the unverifiable flag.
