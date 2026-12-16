# Claude Code memory store

## Locate the store

1. When the running host is Claude Code and the session context names the memory directory (the memory section of the system prompt), use it.
2. Otherwise list `~/.claude/projects/`. Build the slug of the current working directory, of each ancestor up to the project root, and of each project root. A slug is the absolute path with every character other than ASCII letters and digits replaced by `-`. Accept a slug only when a directory with exactly that name exists and holds `memory/`.
3. Exactly one existing match: use it. No match or several matches: ask the user which directory to triage; never guess.

The memory directory is `<project directory>/memory/`.

## Stop condition

No memory directory, no `MEMORY.md` in it, or no memory file besides `MEMORY.md`.

## Units and inventory

One unit is one memory file, holding one fact. `MEMORY.md` is the index, not a unit. Every memory file in the directory is in scope. Read `MEMORY.md` and every memory file in full.

Record per memory file: the frontmatter metadata type, and the inbound and outbound `[[links]]`. Recency lives in in-body dates ("verified \<date\>"). A system-stamped modification marker (a frontmatter timestamp or a computed file-age notice) records the last write, and any prior triage rewrote the file, so it is not evidence of content recency.

## Host surfaces

The surfaces Claude Code loads, for the polluting contract: the CLAUDE.md / AGENTS.md chain including the files they import, the user-level and project-level rule directories, the installed skills (plugin skill bodies and references included), and the harness's tool documentation.

When the running host is Codex, read them from disk: `~/.claude/CLAUDE.md`, `~/.claude/rules/`, the project's `CLAUDE.md` chain and `.claude/rules/`, the skills in `~/.claude/skills/` and the project's `.claude/skills/`, and the skills of each plugin `~/.claude/plugins/installed_plugins.json` lists (its `installPath`) that `enabledPlugins` in the user or project settings enables. A surface that cannot be read leaves every claim that depends on it `unverifiable`.

## Cluster relation

The `[[link]]` graph: a cluster is a connected component of memory files; a memory file with no link stands alone.

## Verdicts and report detail

All four verdicts are offered.

- **COMPRESS**: the full replacement body, `description`, and `MEMORY.md` pointer line per file.
- **DELETE**: the citation only.
- **MERGE**: the resulting file set, each file in full with its frontmatter and `MEMORY.md` pointer line.

Report totals: memory files and words before, projected memory files and words after.

## Proposal locator

Source store `Claude Code`, root path the memory directory, one memory file name per source.

## Apply steps

1. **COMPRESS**: replace each file's body and `description` with the approved text. Preserve in-body verification dates; leave system-stamped modification metadata alone, the memory system maintains it on every write.
2. **DELETE**: remove the files.
3. **MERGE**: write the approved resulting file set, then delete each source file the resulting set does not reuse. Each resulting file holds one fact and carries its own frontmatter.
4. **Update the index.** Write the approved `MEMORY.md` pointer lines of the files this run wrote or merged, and remove the lines of the files it deleted. Keep every other line and heading as it is.
5. **Repair links.** Update or remove `[[links]]` pointing at deleted or renamed memories across every surviving file. A link to a memory that was never written may stay only if it still marks something worth writing.

## Post-apply checks

Every `MEMORY.md` pointer line resolves to an existing file; every memory file has an index line; no `[[link]]` targets a deleted file.
