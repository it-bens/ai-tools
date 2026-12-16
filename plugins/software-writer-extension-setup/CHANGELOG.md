# Changelog

## [2.4.1] - 2026-12-16

### Fixed

- On Claude Code, the `software-writer` dependency now requires version 3.1.0 or later. Claude Code keeps this plugin disabled while an older `software-writer` is installed, so setup no longer writes extension files that the installed version ignores.

## [2.4.0] - 2026-12-01

### Changed

- Setup and re-sync now discover and confirm deliberate routine-authoring subject policies.
- The plugin requires `software-writer` 3.1.0 or later, because 3.1.0 reads `tests.skip_subjects`.

## [2.3.0] - 2026-11-05

### Changed

- Step 2's code probe and Step 5's comment-convention confirmation ask for markers or patterns of comments that must be preserved, and no longer ask for exempt markers. This matches `software-writer`'s retirement of `comments.exemption_markers`; `comments.preserve_patterns` takes the preserved markers or patterns.
- The plugin requires `software-writer` 3.0.0 or later, because 3.0.0 reads `comments.preserve_patterns` differently from 2.4.0.
- The dead-code tool list in the codebase exploration no longer names ruff, which `software-writer`'s `sweeping-dead-code` no longer runs.

## [2.2.0] - 2026-11-03

### Added

- The setup covers `software-writer`'s fourth skill, `sweeping-dead-code`. Step 2 probes the dead-code tools the project already has, the paths a sweep must never enumerate, and the project's entry-point conventions. Step 5 confirms `sweep.exclude`, `sweep.tools`, and `sweep.entry_points` with the user. Step 6 writes `.claude/extensions/software-writer/sweeping-dead-code.md` with the same `project.stacks` assignment as the other extension files. Step 7 adds its `<project_extension>` block to the Codex `AGENTS.override.md`. Re-sync mode audits the file like the other three.

### Fixed

- The plugin now declares `software-writer` as a Claude Code plugin dependency, so installing it also installs `software-writer`. The setup skill invokes an extended `software-writer` skill to confirm Claude Code delivery.
- The README's re-sync description separates the fresh exploration findings from the kinds of stale entries the audit reports.
- On a Claude Code delivery failure, report the skill that showed no `<project_extension>` block and the extension file path it was expected from, without naming a cause. The old report named an installed version older than 2.0.0 or a session restart.
- The README, the skill overview, and Step 7 state `software-writer` 2.4.0 or later for Claude Code delivery instead of 2.0.0, because delivery of the `sweeping-dead-code` extension file arrived in 2.4.0.

## [2.1.0] - 2026-08-03

### Added

- Step 2's code probe checklist covers the comment conventions `writing-code` 2.1.0 exposes as named values: markers that must be preserved or left untouched, the `TODO`/`FIXME` format the codebase uses, and domain vocabulary a comment rewrite must not paraphrase. Step 5 confirms them with the code family.

### Changed

- `docs.surfaces` is now a shared named value: `writing-code` reads it alongside `writing-docs`. Step 3 re-syncs it across both extension files, Step 6 writes the same assignment into each, and Step 5 settles it with the docs family before mirroring it into the `writing-code` file.

## [2.0.1] - 2026-07-20

### Fixed

- Codex provisioning: the canonical `AGENTS.override.md` section used `@path` references, but Codex resolves no includes inside AGENTS files and reads them as literal strings, so neither the extension files nor a root `AGENTS.md` were ever loaded. The envelope now holds the bare path in `<extension_path>` plus handling instructions that say when to read the file and list the named values it assigns; root `AGENTS.md` guidance is retained through an explicit read instruction. Step 7 rewrites earlier `@path`-form sections to this form, and Step 8 verifies the override contains no `@path` references.

## [2.0.0] - 2026-07-20

### Changed

- Extension files are written to `.claude/extensions/software-writer/<skill>.md` (was `.claude/hook-contexts/<skill>.md`); vocabulary unified on "extension content" / "extension file".
- Claude Code delivery provisioning removed: `software-writer` 2.x ships its own hooks, so the skill writes no settings entries. Step 7 now covers Codex `AGENTS.override.md` provisioning and v1 migration only.
- The canonical `AGENTS.override.md` section wraps each file reference in the `<project_extension>` envelope and always retains a root `AGENTS.md` through `@AGENTS.md`, stated with the reason: Codex replaces, not stacks, AGENTS files.
- Drafting supports reference-like entries: findings whose content lives in (or belongs in) a project documentation surface become an imperative citation plus a `docs.surfaces` registration instead of inlined content.
- Verification now confirms delivery by invoking an extended skill and checking for the `<project_extension>` envelope.

### Added

- v1 migration in re-sync mode: detects `.claude/hook-contexts/writing-*.md` files and the six v1 jq hook entries in project settings, rewrites the content at the new path, deletes the legacy files, and removes the legacy entries (with explicit user approval for the settings edit).

## [1.0.0] - 2026-07-20

### Added

- `setting-up-software-writer-extension` skill: codebase exploration with per-family probe checklists (stacks, tests, code, docs), evidence-backed overlay drafting mapped onto the parent skills' formal extension mechanisms only, a prescriptive guard that reports observed bad practices as improvement candidates instead of encoding them, conversational per-family refinement, overlay-file writing under `.claude/hook-contexts/`, idempotent delivery-entry merges for Claude Code settings and the Codex `AGENTS.override.md`, and a verify-and-report step.
- Re-sync mode: diffs existing overlay claims against fresh exploration findings and turns stale rows into update proposals; keeps shared named values (`project.stacks`) consistent across overlays.
- Claude Code and Codex manifests and marketplace registration.
