# Triage report shape

Produce the report in chat, in this order.

## 1. Summary

One line per verdict class with counts, plus totals: files and words before, projected files and words after.

## 2. Verdict table

One row per memory, every memory present:

| Memory | Verdict | Contract(s) violated | Proposed action (one line) |
|---|---|---|---|

Mark unverifiable flags (`⚠ unverifiable: <claim>`) and proposal tags (`→ proposal <n>`) inline in the Verdict cell.

## 3. Per-verdict detail

Only for verdicts that need more than the table row:

- **COMPRESS** — the full proposed replacement text, `description`, and `MEMORY.md` pointer line per file, plus the per-claim disposition map of the old body (kept / moved to `<surface>` / dropped as narrative).
- **MERGE** — the same disposition map for every source body, and the resulting file set: each file in full, frontmatter and `MEMORY.md` pointer line included, and which source content lands where.
- **DELETE** — the ground-truth citation per file (surface opened, or git evidence).

KEEP rows need no detail.

## 4. Extraction proposals

One section per proposal:

- Destination class (workflow skill / knowledge skill / extension of `<existing skill>` / tracked rules directory / doc / enforcement site) and the destination's name or path, with the tracked-state evidence behind the class
- For a split cluster: one destination line per part, and which source content lands in each
- The routing pointer that makes the destination reachable for an affected session — or, for an enforcement site, the gate that binds without routing
- Source memories consumed
- What content moves, in one paragraph
- Claims to validate against source at landing time
- What stays behind in memory, if anything

## 5. Not checked

Every claim flagged unverifiable, with why it could not be checked from here.

## 6. Approval prompt

Ask the user which verdict classes or individual files to apply. Offer at minimum: apply all, apply by class, pick files, apply nothing. A MERGE is approved for all its sources or not at all. Extraction proposals are approved separately from cleanup verdicts. An approved proposal holds its source memories unchanged this run and becomes a follow-up task; a rejected proposal releases their verdicts.
