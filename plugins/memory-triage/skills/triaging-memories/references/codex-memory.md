# Codex memory store

Codex memory is global per `$CODEX_HOME` (default `~/.codex`). A background pipeline generates its files and an LLM consolidation agent rewrites them. Change it only through ad-hoc notes; never edit a generated file.

## Locate the store

1. Select the version. An explicit `memories.version` in `$CODEX_HOME/config.toml` wins: `v1` uses the root `$CODEX_HOME/memories/`, `v2` uses `$CODEX_HOME/memories_v2/`. When it is unset, select v2 when `$CODEX_HOME/memories` does not exist, else v1.
2. With `memories.dual_write = true` and v1 selected, Codex maintains both roots: read v1 and write every note to both roots.

## Stop condition

The selected root is missing, or the root holds no unit in scope.

## Inventory

Exclude `.git/`, `.codex-baseline/`, `phase2_workspace_diff.md`, and `extensions/*/instructions.md` from the unit inventory. The memory root is a git repository that Codex re-baselines after each successful consolidation; reading it with `git -C <root>` is allowed.

Units, one granularity per version:

- **v1**: one `# Task Group` block of `MEMORY.md`, read with its header (`scope:`, `applies_to:`). Its claims are the bullets of its knowledge sections (`## User preferences`, `## Reusable knowledge`, `## Failures and how to do differently`, and any other section that is not a `## Task <n>` section). Its `## Task <n>` sections are evidence (cited rollout summaries, keywords), not claims. `memory_summary.md` lines and `skills/` folders are not units; consolidation derives them from `MEMORY.md`, so a note on the Task Group covers them.
- **v2**: one pointer line in `memory_summary.md` under `## What's in Memory` (including `### Older Memory Topics`), read together with the rollout summary it cites. Its claims are those of the pointer line; the rollout summary is evidence for scope and content, and consolidation never rewrites it. Older Memory Topics group entries under `#### <project scope>`, and an entry may cite only a thread id. Resolve a thread id to its rollout summary through the `thread_id:` header of the files in `rollout_summaries/`; when none matches (pruned), fall back to the scope heading text.

Rollout summaries and extension resources are evidence for a unit, never units.

Read every file in `<root>/extensions/ad_hoc/notes/` as a note, classified as pending or consumed (see Notes).

Record per unit: the Task Group title (v1) or the pointer line and its nearest group heading (v2), the rollout summaries and thread ids it cites, and its scope evidence.

## Recency

Recency comes from `#### YYYY-MM-DD` headings (v2), the `updated_at:` header of the cited rollout summaries, and the Task status lines (v1).

## Scope

Only units tied to the current project are in scope. The `cwd:` header of each rollout summary the unit cites and the `cwd` of an extension resource it cites (for example `extensions/external_agent_import/resources/<key>/scope.json`) decide. The model-written `applies_to:` or group-heading text (`### <project scope>` or `#### <project scope>`) decides only when the unit cites no such evidence.

A unit is in scope when at least one deciding item places it inside the project root. A unit with no evidence of any kind is out of scope. The out-of-scope global sections are the other sections of `memory_summary.md` (`## User Profile`, `## User preferences`, `## General Tips`, and its profile lines). A v1 Task Group's own `## User preferences` is project content, not a global section.

Judge only a unit's claims about this project. A unit that mixes projects gets only COMPRESS or KEEP, never DELETE; its note names the project root and the claims to drop or correct. Its claims about other projects are kept. Knowledge bullets carry no cwd: in a mixed Task Group, attribute a bullet to this project only when its text names the project (its path, repository name, or files that exist in it); an unattributable bullet is KEEP.

## Notes

A note file stays in the store after consolidation. Classify each: a note file tracked in the memory root's repository (`git -C <root> ls-files --error-unmatch extensions/ad_hoc/notes/<file>` succeeds) has been consumed by a consolidation; an untracked one is pending.

- Pending note whose change targets a unit: the unit gets KEEP with the marker `pending note <filename>` in the Verdict cell, and no second note is proposed.
- Consumed note whose target unit still shows the old content: report "consumed but not applied" and give the unit a normal verdict; when that verdict is DELETE or COMPRESS, its note says it repeats the earlier note by filename. The check reads only the file that holds the unit (`MEMORY.md` for v1, `memory_summary.md` for v2).

## Reading-host surfaces

The surfaces Codex loads, for the polluting contract: the instruction chain (`$CODEX_HOME` first, then each directory from the repository root to the working directory; in each directory Codex loads `AGENTS.override.md` when present, else `AGENTS.md`; read an `@path` line as literal text, never as an import), the Codex skills (the user root `~/.agents/skills/`, the repository's `.agents/skills/`, `$CODEX_HOME/skills/`, and installed plugin skills), and the committed repository.

When the running host is Claude Code, read them from disk. A surface that cannot be read leaves every claim that depends on it `unverifiable`.

## Cluster relation

Units that cite the same rollout summary, or sit under the same nearest group heading (the Task Group in v1, the nearest `###` or `####` heading in v2), are linked; a cluster is a connected component.

## Verdicts and report detail

- **KEEP**: no write.
- **COMPRESS**: one correction note naming the unit and carrying the per-claim disposition (kept, moved to a named surface, corrected, dropped as narrative) of its claims, with the corrected claim text.
- **DELETE**: one forget note naming the unit and the winning surface or ground-truth citation; it retires every claim of the unit about this project. It states each claim only as far as needed to identify it.
- **MERGE**: not offered. Consolidation merges generated entries; duplication between two Codex units is not a finding.

A note names the unit by project root, locator, and cited thread ids. The report detail of a COMPRESS or DELETE is the exact note text, and that text is what the user approves. The report states that Codex's consolidation, not the triage, writes the resulting memory text.

Report totals: units in scope, units out of scope, pending notes, consumed notes not applied, and notes proposed per verdict.

## Proposal locator

Source store `Codex v1` or `Codex v2`, root path the selected root, and per source the locator: the store root, the file (`MEMORY.md` or `memory_summary.md`), the Task Group title (v1) or the pointer line (v2), every cited thread id and rollout summary file name, and the claim text.

## Apply steps

Write one note per approved COMPRESS or DELETE:

- Path `<root>/extensions/ad_hoc/notes/YYYY-MM-DDTHH-MM-SS-<slug>.md`. The slug holds lowercase ASCII letters, digits, and hyphens, 1 to 80 bytes; the whole filename is at most 128 bytes.
- Never overwrite an existing file; choose a distinct slug when names collide.
- In a Codex session, use the `memories.add_ad_hoc_note` tool when it is available, passing the note's filename as `filename` and the approved text as `note`; otherwise write the file. With dual write, then write the file into any root that still lacks it.
- Never edit `MEMORY.md`, `memory_summary.md`, `raw_memories.md`, `rollout_summaries/`, `skills/`, or a note file. Never delete anything in the store.

## Post-apply checks

Every approved note exists at its path with the approved text, in every root it was written to. The report states that the change takes effect at Codex's next consolidation run (model-mediated, at a later session start), and that the next triage shows each note as pending or consumed.
