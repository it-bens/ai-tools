# Triage report shape

Produce the report in chat, in this order.

## 1. Summary

The target store (host store and root path), one line per verdict class with counts, plus the totals the store reference names.

## 2. Verdict table

One row per unit in scope, every unit present:

| Memory | Verdict | Contract(s) violated | Proposed action (one line) |
|---|---|---|---|

Mark unverifiable flags (`⚠ unverifiable: <claim>`), proposal tags (`→ proposal <n>`), and any marker the store reference defines inline in the Verdict cell.

## 3. Per-verdict detail

Only for verdicts that need more than the table row:

- **COMPRESS**: the full text the store reference prescribes for the verdict, plus the per-claim disposition map of the old content (kept, moved to a named surface, corrected, dropped as narrative).
- **MERGE**: the same disposition map for every source, the resulting set in full as the store reference prescribes, and which source content lands where.
- **DELETE**: the ground-truth citation per unit (surface opened, or git evidence), plus any text the store reference prescribes for the verdict.

KEEP rows need no detail. Add every statement the store reference requires the report to make.

## 4. Extraction proposals

One section per proposal:

- Destination class (workflow skill / knowledge skill / extension of `<existing skill>` / always-loaded instruction surface / doc / enforcement site) and the destination's name or path, with the tracked-state evidence behind the class
- For a split cluster: one destination line per part, and which source content lands in each
- The routing pointer that makes the destination reachable for an affected session, or, for an enforcement site, the gate that binds without routing
- Source store: host store (the store name the store reference gives), root path, and one locator per source memory consumed, as the store reference defines it
- What content moves, in one paragraph
- Claims to validate against source at landing time
- What stays behind in memory, if anything

## 5. Not checked

Every claim flagged unverifiable, with why it could not be checked from here.

## 6. Approval prompt

Ask the user which verdict classes or individual units to apply. Offer at minimum: apply all, apply by class, pick units, apply nothing. A MERGE is approved for all its sources or not at all. Extraction proposals are approved separately from cleanup verdicts. An approved proposal holds its source memories unchanged this run and becomes a follow-up task; a rejected proposal releases their verdicts.
