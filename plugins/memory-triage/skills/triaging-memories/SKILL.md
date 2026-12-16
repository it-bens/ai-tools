---
name: triaging-memories
version: 0.1.0
description: Use when the user asks to audit, clean up, consolidate, prune, or triage the project memory, or asks which memories should become skills or rules.
---

# Triaging Memories

Analyze every memory in the project's memory directory against three category contracts — stale, polluting, extraction candidate — and produce a triage report of proposed actions. Change no files before the user approves. Landing a destination is out of scope: an approved extraction proposal is saved as a proposal memory file and landed by the `landing-memory-extractions` skill.

## Workflow

```dot
digraph triage {
    start [shape=doublecircle, label="invoke"];
    present [shape=diamond, label="Memory directory\nnamed and non-empty?"];
    nothing [shape=octagon, style=filled, fillcolor=red, label="Report: nothing\nto triage. STOP"];
    inventory [shape=box, label="Phase 1: Inventory"];
    classify [shape=box, label="Phase 2: Classify one memory\nagainst the three contracts"];
    grounded [shape=diamond, label="Verdict grounded\nin checked evidence?"];
    flag [shape=box, label="Flag unverifiable,\nkeep best-supported verdict"];
    more [shape=diamond, label="Memories left?"];
    cluster [shape=box, label="Phase 3: Extraction proposals\nover the link graph"];
    report [shape=box, label="Phase 4: Emit full triage report\nas message text"];
    gate [shape=diamond, label="Full report sent as a message\nthe user can read?"];
    approve [shape=diamond, label="User approves\n(per class or per file)?"];
    apply [shape=box, label="Phase 5: Apply approved subset"];
    stop [shape=doublecircle, label="done"];

    start -> present;
    present -> inventory [label="yes"];
    present -> nothing [label="no"];
    inventory -> classify -> grounded;
    grounded -> more [label="yes"];
    grounded -> flag [label="no"];
    flag -> more;
    more -> classify [label="yes"];
    more -> cluster [label="no"];
    cluster -> report -> gate;
    gate -> approve [label="yes"];
    gate -> report [label="no: emit it now"];
    approve -> apply [label="yes, fully or partially"];
    approve -> stop [label="no"];
    apply -> stop;
}
```

## Phase 1 — Inventory

Locate the memory directory from the session context (the memory section of the system prompt names it). If the session context names no memory directory, or the directory is missing or empty, report that there is nothing to triage and stop. Read `MEMORY.md` and every memory file in full. An `extraction-proposal-*` file from an earlier triage is a pending landing: list it in the report and give it no verdict. Its source memories get the verdict EXTRACT naming that proposal, and Phase 3 does not propose them again.

Discover the encoding surfaces where knowledge may already live, rather than assuming a fixed list: auto-loaded rule directories (user-level and project-level), the CLAUDE.md / AGENTS.md chain including files they import, the available skills and their project extensions (plugin skill bodies and references included), the harness's tool documentation, committed docs, and any script, hook, or test a memory cites as carrying its fact.

Record per memory: metadata type, inbound and outbound `[[links]]`, and every concrete anchor — branch, PR, commit, file path, date-stamped claim. A system-stamped modification marker — a frontmatter timestamp or a computed file-age notice — records the last write, and any prior triage rewrote the file, so it is not evidence of content recency; recency lives in in-body dates ("verified \<date\>").

## Phase 2 — Classification

Judge each memory against the three contracts. Assign each file one verdict, subject to the combination rule in the verdict interface.

Claim verification may fan out to read-only subagents. Their reports are evidence this session adjudicates against the contracts — never verdicts in themselves. A worker checking coverage is dispatched with the full surface list from Phase 1 — plugin skill bodies and tool documentation included — and its not-covered verdicts name the scopes it searched.

### Contract: stale memory

A memory is stale when the world it describes no longer exists. Its claims are anchored to work that has finished, state that has been superseded, or external facts whose verification has expired — so reading it can no longer change a future action, and may misdirect one.

A staleness verdict is grounded, never inferred from the memory's own wording: the verdict cites the ground truth that retired the claim — the merged branch, the landed commit, the doc or hook or assertion that now carries the fact, or the date-stamped claim together with the current state that contradicts or outdates it. A claim whose ground truth cannot be checked from here is never judged stale: the file keeps its best-supported verdict with the `unverifiable` flag.

Staleness attaches to claims, not files. A file mixing retired narrative with a lesson that still binds is compressed to the lesson; a file with no surviving claim is deleted. The test for what survives: would this sentence change what an agent does next time? Everything else is history, and git already keeps history.

### Contract: polluting memory

A memory pollutes when recalling it costs more context than its content is worth. That is true of content another surface already delivers — an auto-loaded rules file, the CLAUDE.md/AGENTS.md chain, a committed skill or doc, an installed plugin skill's body or references, the harness's own tool documentation, or the repo itself, since code and git history answer questions about themselves. It is equally true of bulk that isn't content: session narrative, provenance chains, justification prose beyond what acting on the fact requires, and unrelated facts accreted into one file, where every unrelated clause taxes each recall of the others.

A duplication verdict is grounded in the competing surface: open it, confirm it carries the fact in full, and state which surface wins — an auto-loaded or committed surface always wins over memory, because it is versioned, shared, or already in context. A memory earns its place only by holding exactly one fact that changes future behavior and exists nowhere else; whatever fails that description is trimmed to it or removed, and the index and `[[links]]` are repaired to match.

### Contract: extraction candidate

A memory, or a linked cluster of memories, is an extraction candidate when its knowledge belongs to the project rather than to this user: a fresh agent or another contributor, cloning the repo without this memory directory, would need it to work correctly. Memory is private and undistributed; a committed destination travels with the repo — that boundary, not size or quality, decides extraction. Knowledge that fails the test because it encodes this user's preferences or corrections stays in memory.

An extraction proposal names the knowledge's shape and destination. Decide the destination class by applying `references/extraction-destination.md` — an enforcement site for a machine-enforceable claim, else tracked rules directory, doc, knowledge skill, workflow skill, or extension of the owning skill — and decide it on tracked-state evidence (`git ls-files`), never assumption. An existing owner is always extended, never duplicated. The proposal also names the pointer that routes an affected session to the destination — a rule, an AGENTS-chain entry, an extension slot, a doc cross-reference — or, for an enforcement site, the gate that binds without routing; a destination nothing routes to or enforces is a memory with extra steps and fails the contract. The proposal lists the source memories, what moves, and the claims that must be re-verified against source at landing time; it does not land the destination. Extraction completes across two runs: this run proposes; a `landing-memory-extractions` run lands the destination and cleans up the source memories.

### Verdict interface

- **KEEP** — satisfies the memory contract as-is: one behavioral fact, nowhere else, still binding.
- **COMPRESS** — carries a surviving lesson inside retired or duplicated bulk; the verdict includes the proposed replacement text plus a per-claim disposition of the old body: each actionable claim marked kept, moved to a named surface, or dropped as narrative. A drop the map does not show is a silent loss.
- **DELETE** — no surviving claim, or a named winning surface; the verdict includes the ground-truth citation and states that nothing survives the residue test. A DELETE that names surviving content is a COMPRESS.
- **MERGE** — the fact is split across files, or one file holds several; the verdict names the resulting file set and carries the same per-claim disposition for every source body.
- **EXTRACT** — consumed by a Phase-3 proposal; the verdict names the proposal.

Where two contracts apply, take the verdict that removes more recurring cost. Every file gets exactly one verdict, and the summary counts each file once; a merged body is written already compressed. `unverifiable` is a flag on a verdict, never a verdict.

Replacement and merged bodies are new prose asserted at write time: every factual claim carried into them is verified like a verdict or explicitly marked unverified, and in-body verification dates are preserved. A claim that was true when the memory was written is not thereby true today.

## Phase 3 — Extraction proposals

Build the `[[link]]` graph over every memory not marked DELETE. Evaluate each connected cluster with a shared domain, and each unlinked memory, against the extraction-candidate contract. Write one proposal per accepted cluster or memory: destination class per `references/extraction-destination.md` (enforcement site, tracked rules directory, doc, knowledge skill, workflow skill, or extension of a named existing skill) with the destination's name or path, source memories, and what content moves. A cluster the chain splits stays one proposal with one destination per part: enforceable claims exiting at test 0 name their enforcement sites, and a test-3 split names the skill-side destination and the doc that receives its consulted facts, the skill pointing at the doc. The source memories' verdicts become EXTRACT, replacing their Phase-2 verdicts; a MERGE that named an extracted source is restated without it.

## Phase 4 — Triage report

Read `references/report-template.md` and produce the report in that shape, as message text. Touch no files in this phase. The report states what was not checked — every unverifiable flag — rather than implying full coverage.

<HARD-GATE>
Ask for approval only after the full report — every memory in the verdict table, every COMPRESS replacement text, every MERGE resulting file in full, every DELETE citation — has been sent as message text the user can read. Working notes and thinking are not a presented report. Before asking, verify the conversation contains the report as an emitted message; if it does not, emit it now, then ask.
</HARD-GATE>

## Phase 5 — Apply

Only after the user approves, and only for the approved subset: read `references/apply-phase.md` and execute it. Landing an approved extraction proposal is the `landing-memory-extractions` skill's job, in this session or a later one.
