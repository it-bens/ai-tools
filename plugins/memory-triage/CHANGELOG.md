# Changelog

## [0.2.0] - 2026-12-16

### Added

- Codex support: a Codex plugin manifest and a Codex marketplace entry. Both skills run in Claude Code and in Codex.
- Codex memory store for `triaging-memories`: v1 and v2 layouts selected from `config.toml` (with `memories.version` unset, Codex uses `memories_v2/` when `memories/` does not exist and `memories.dual_write` is not `false`; only the selected root is read and written), v1 units being whole Task Groups with per-claim dispositions, triage limited to the units tied to the current project, existing ad-hoc notes classified as pending or consumed through the memory root's git repository, and COMPRESS and DELETE applied as correction and forget notes that Codex's next consolidation applies. MERGE is not offered on this store. The skill triages a Codex store when its root exists and holds a unit tied to the project; it checks no feature flag.
- Store selection: the triage runs on the store the user names, otherwise on the running host's own store.
- The Claude Code memory store can be located from a Codex session, by matching the project path against `~/.claude/projects/` and asking when the match is not unique.
- Extraction proposals carry a source-store field (host store, root path, one locator per source). Landing locates sources through it and accepts a reworded source that still carries the claims it moves, re-locating a Codex source by thread id and then claim content.

### Changed

- Every store-specific rule of `triaging-memories` moved into one reference per store (`claude-code-memory.md`, `codex-memory.md`). The workflow, `apply-phase.md`, and `report-template.md` are store-neutral.
- The polluting contract reads the list of loaded surfaces from the store reference of the target store's host; an instruction file, rule, or skill only the other host loads never makes a memory redundant.
- Extraction destination test 1 ends at the tracked always-loaded instruction file that every host the project uses loads; when the hosts load different files, the knowledge lands in one and the others get a routing pointer to it; a host-specific rules directory is the terminal only for a single-host project or host-specific knowledge. Claude-only destination forms apply only when the project uses Claude Code. Host use is read from tracked files: `CLAUDE.md` or `.claude/` for Claude Code, `AGENTS.md`, `AGENTS.override.md`, `.codex/` or `.agents/` for Codex; the host of the triaged store always counts.
- Landing never writes to either memory store.
- Extraction proposals from 0.1.0 lack the source-store field and cannot be landed; run a new triage to re-propose them.
- A memory unit may hold several facts where the store's unit granularity allows it (a Codex v1 Task Group); KEEP requires every claim to be a behavioral fact found nowhere else and still binding.
- The plugin `CLAUDE.md` now loads a new `AGENTS.md` that both hosts read.

## [0.1.0] - 2026-12-16

### Added

- `triaging-memories` skill: five-phase audit of the project's auto-memory directory against three contracts (stale, polluting, extraction candidate), with grounded verdicts (KEEP / COMPRESS / DELETE / MERGE), an approval-gated report, and an apply phase with index and link integrity checks plus independent verification.
- `landing-memory-extractions` skill: executes each approved extraction proposal (claim revalidation against source, destination write, routing-pointer confirmation, verification). It never edits memory files.

Only the triage skill deletes memory files, behind its approval gate: the source memories of an extraction are retired by the next triage, once the destination is committed. The triage skill verifies before it writes or deletes memory files, because memory files are unversioned. Neither skill commits: repo changes stay uncommitted and memory files are never committed. The skills state verification duties and prescribe no orchestration plugin, subagent model, or consent flow.
