---
name: triaging-memories
version: 0.2.0
description: Use when the user asks to audit, clean up, consolidate, prune, or triage the project memory (Claude Code or Codex memory), or asks which memories should become skills or rules.
---

# Triaging Memories

Analyze every memory unit in scope of the target memory store against three category contracts (stale, polluting, extraction candidate) and produce a triage report of proposed actions. Change nothing before the user approves. Landing a destination is out of scope: an approved extraction proposal becomes a follow-up task for the `landing-memory-extractions` skill.

Two store references hold every store-specific rule: `references/claude-code-memory.md` for the Claude Code memory store and `references/codex-memory.md` for the Codex memory store. "The store reference" below means the one for the target store.

## Workflow

```dot
digraph triage {
    start [shape=doublecircle, label="invoke"];
    select [shape=box, label="Phase 1: Select and locate the target store\n(ask when ambiguous), read its store reference"];
    present [shape=diamond, label="Target store located, with\nat least one unit in scope?"];
    nothing [shape=octagon, style=filled, fillcolor=red, label="Report: nothing\nto triage. STOP"];
    inventory [shape=box, label="Phase 1: Inventory"];
    classify [shape=box, label="Phase 2: Classify one unit\nagainst the three contracts"];
    grounded [shape=diamond, label="Verdict grounded\nin checked evidence?"];
    flag [shape=box, label="Flag unverifiable,\nkeep best-supported verdict"];
    more [shape=diamond, label="Units left?"];
    cluster [shape=box, label="Phase 3: Extraction proposals\nover the store's cluster relation"];
    report [shape=box, label="Phase 4: Emit full triage report\nas message text"];
    gate [shape=diamond, label="Full report sent as a message\nthe user can read?"];
    approve [shape=diamond, label="User approves\n(per class or per unit)?"];
    apply [shape=box, label="Phase 5: Apply approved subset"];
    stop [shape=doublecircle, label="done"];

    start -> select -> present;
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

## Phase 1: Store selection and inventory

### Select and locate the target store

Triage the store the user names ("triage the Codex memory", "triage Claude's memory"). When the user names none, triage the running host's own store. Read the matching store reference, then locate the store as it prescribes, asking the user when the store reference requires it. When the store reference's stop condition holds, report that there is nothing to triage and stop.

### Project root

The project root is the repository root. When the working directory is inside a linked worktree, the main checkout root (the parent of `git rev-parse --path-format=absolute --git-common-dir`) also counts as a project root. Every store reference uses "the project root" in this sense.

### Inventory

Read every unit in scope in full, together with everything the store reference says to read alongside the units.

Discover the encoding surfaces where knowledge may already live, rather than assuming a fixed list: the host surfaces the store reference lists, the project extensions of the available skills, committed docs, and any script, hook, or test a memory cites as carrying its fact.

Record per unit the metadata the store reference names and every concrete anchor: branch, PR, commit, file path, date-stamped claim. The store reference names the recency signals.

## Phase 2: Classification

Judge each unit against the three contracts. Assign each unit one verdict from the verdicts the store reference offers, subject to the rules of the verdict interface.

Claim verification may fan out to read-only subagents. Their reports are evidence this session adjudicates against the contracts, never verdicts in themselves. A worker checking coverage is dispatched with the full surface list from Phase 1, the host surfaces included, and its not-covered verdicts name the scopes it searched.

### Contract: stale memory

A memory is stale when the world it describes no longer exists. Its claims are anchored to work that has finished, state that has been superseded, or external facts whose verification has expired, so reading it can no longer change a future action, and may misdirect one.

A staleness verdict is grounded, never inferred from the memory's own wording: the verdict cites the ground truth that retired the claim (the merged branch, the landed commit, the doc or hook or assertion that now carries the fact, or the date-stamped claim together with the current state that contradicts or outdates it). A claim whose ground truth cannot be checked from here is never judged stale: the unit keeps its best-supported verdict with the `unverifiable` flag.

Staleness attaches to claims, not units. A unit mixing retired narrative with a lesson that still binds is compressed to the lesson; a unit with no surviving claim is deleted. The test for what survives: would this sentence change what an agent does next time? Everything else is history, and git already keeps history.

### Contract: polluting memory

A memory pollutes when recalling it costs more context than its content is worth. That is true of content another surface already delivers: a surface the target store's host loads (the store reference lists them), a committed doc, or the repo itself, since code and git history answer questions about themselves. An instruction file, rule, or skill that only the other host loads is not such a surface; a fact only it carries is an extraction candidate. It is equally true of bulk that isn't content: session narrative, provenance chains, justification prose beyond what acting on the fact requires, and unrelated facts accreted into one unit, where every unrelated clause taxes each recall of the others.

A duplication verdict is grounded in the competing surface: open it, confirm it carries the fact in full, and state which surface wins. A surface named above always wins over memory, because it is versioned, shared, or already in context. A repo file carries a fact only in its committed state: check the fact in `git show HEAD:<path>`, not in the working tree. A memory earns its place only by holding facts that change future behavior and exist nowhere else, at the unit granularity the store reference sets; whatever fails that description is trimmed to it or removed.

### Contract: extraction candidate

A memory, or a cluster of memories, is an extraction candidate when its knowledge belongs to the project rather than to this user: a fresh agent or another contributor, cloning the repo without this memory store, would need it to work correctly. Memory is private and undistributed; a committed destination travels with the repo. That boundary, not size or quality, decides extraction. Knowledge that fails the test because it encodes this user's preferences or corrections stays in memory.

An extraction proposal names the knowledge's shape and destination. Decide the destination class by applying `references/extraction-destination.md` (an enforcement site for a machine-enforceable claim, else the always-loaded instruction surface, doc, knowledge skill, workflow skill, or extension of the owning skill) and decide it on tracked-state evidence (`git ls-files`), never assumption. An existing owner is always extended, never duplicated. The proposal also names every pointer that routes an affected session to the destination (a rule, an AGENTS-chain entry, an extension slot, a doc cross-reference) or, for an enforcement site, the gate that binds without routing; a destination nothing routes to or enforces is a memory with extra steps and fails the contract. The proposal lists the source memories, what moves, and the claims that must be re-verified against source at landing time; it does not land the destination. Extraction completes across two runs: this run proposes, and a `landing-memory-extractions` run lands the destination. Once the destination is committed, the source memories fall under the polluting-memory contract on the next triage.

### Verdict interface

- **KEEP**: satisfies the memory contract as-is: every claim is a behavioral fact found nowhere else and still binding, at the store reference's unit granularity.
- **COMPRESS**: carries a surviving lesson inside retired or duplicated bulk; the verdict includes the text the store reference prescribes for it plus a per-claim disposition of the old content: each actionable claim marked kept, moved to a named surface, corrected, or dropped as narrative. A drop the map does not show is a silent loss.
- **DELETE**: no surviving claim, or a named winning surface; the verdict includes the ground-truth citation, any text the store reference prescribes for it, and states that nothing survives the residue test. A DELETE that names surviving content is a COMPRESS.
- **MERGE**: the fact is split across units, or one unit holds several; the verdict names the resulting set and carries the same per-claim disposition for every source. Offer it only where the store reference offers it.

Where two contracts apply, take the verdict that removes more recurring cost. Every unit gets exactly one verdict, and the summary counts each unit once; a merged body is written already compressed. `unverifiable` is a flag on a verdict, never a verdict. A memory a Phase-3 proposal consumes keeps its verdict and carries the tag `→ proposal <n>`.

Every text a verdict would write is new prose asserted at write time: every factual claim carried into it is verified like a verdict or explicitly marked unverified, and the store's recency signals are preserved. A claim that was true when the memory was written is not thereby true today.

## Phase 3: Extraction proposals

Build the cluster relation the store reference defines over every unit not marked DELETE. Evaluate each connected cluster with a shared domain, and each unit outside any cluster, against the extraction-candidate contract. Write one proposal per accepted cluster or unit: destination class per `references/extraction-destination.md` (enforcement site, always-loaded instruction surface, doc, knowledge skill, workflow skill, or extension of a named existing skill) with the destination's name or path, the source-store field (host store, root path, and one locator per source as the store reference defines it), and what content moves. A cluster the chain splits stays one proposal with one destination per part: enforceable claims exiting at test 0 name their enforcement sites, and a test-3 split names the skill-side destination and the doc that receives its consulted facts, the skill pointing at the doc. Tag each source memory `→ proposal <n>`; its verdict stays.

## Phase 4: Triage report

Read `references/report-template.md` and produce the report in that shape, as message text. Touch nothing in this phase. The report states what was not checked (every unverifiable flag) rather than implying full coverage.

<HARD-GATE>
Ask for approval only after the full report (every unit in the verdict table, every text an approved verdict would write, in full, every DELETE citation) has been sent as message text the user can read. Working notes and thinking are not a presented report. Before asking, verify the conversation contains the report as an emitted message; if it does not, emit it now, then ask.
</HARD-GATE>

## Phase 5: Apply

Only after the user approves, and only for the approved subset: read `references/apply-phase.md` and execute it. Landing an approved extraction proposal is the `landing-memory-extractions` skill's job, in this session or a later one.
