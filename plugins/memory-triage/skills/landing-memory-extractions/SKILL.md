---
name: landing-memory-extractions
description: Use when the user asks to land, execute, or apply an approved extraction proposal from a memory triage report, or to move a triaged memory into its proposed rule file, doc, skill, extension, or enforcement site.
---

# Landing Memory Extractions

Land approved extraction proposals from a memory triage into their committed destinations. The input is each proposal from the `triaging-memories` report: destination class and path, routing pointer, source memories, what content moves, and the claims to validate at landing time. Land the proposals the user names; when the user names none, land every approved proposal in context. A proposal split into parts lands each part with its own destination and pointer. This session performs every write itself; dispatched workers verify, never write.

```dot
digraph landing {
    "Landing requested" [shape=doublecircle];
    "Approved proposal in context?" [shape=diamond];
    "Ask the user for the proposal" [shape=octagon style=filled fillcolor=red];
    "Validate the claims" [shape=box];
    "Land the destination" [shape=box];
    "Enforcement site?" [shape=diamond];
    "Add the routing pointer; confirm reachability" [shape=box];
    "Confirm the gate fires on a deliberate violation" [shape=box];
    "More destination parts?" [shape=diamond];
    "Clean up the memory side" [shape=box];
    "Verify" [shape=box];
    "All checks pass?" [shape=diamond];
    "Fix, then re-check" [shape=box];
    "More approved proposals?" [shape=diamond];
    "Report" [shape=doublecircle];

    "Landing requested" -> "Approved proposal in context?";
    "Approved proposal in context?" -> "Ask the user for the proposal" [label="no"];
    "Approved proposal in context?" -> "Validate the claims" [label="yes"];
    "Validate the claims" -> "Land the destination";
    "Land the destination" -> "Enforcement site?";
    "Enforcement site?" -> "Confirm the gate fires on a deliberate violation" [label="yes"];
    "Enforcement site?" -> "Add the routing pointer; confirm reachability" [label="no"];
    "Confirm the gate fires on a deliberate violation" -> "More destination parts?";
    "Add the routing pointer; confirm reachability" -> "More destination parts?";
    "More destination parts?" -> "Validate the claims" [label="yes"];
    "More destination parts?" -> "Verify" [label="no"];
    "Verify" -> "All checks pass?";
    "All checks pass?" -> "Fix, then re-check" [label="no"];
    "Fix, then re-check" -> "All checks pass?";
    "All checks pass?" -> "Clean up the memory side" [label="yes"];
    "Clean up the memory side" -> "More approved proposals?";
    "More approved proposals?" -> "Validate the claims" [label="yes"];
    "More approved proposals?" -> "Report" [label="no"];
}
```

## Approved proposal in context?

Do not reconstruct a proposal from the memories or the report's verdict table. Without an approved proposal in context, ask the user for it and stop.

## Validate the claims

Re-verify each entry on the proposal's claims-to-validate list against its source — installed package source, the cited skill or extension file, git history, the live config — before writing anything. Claims sourced outside the repo (vendor docs, platform policies, tool releases) are re-verified against their current primary sources at landing time; repo checks cannot validate them and they stale within days. A claim that fails validation changes the content now, not after landing. A claim that cannot be checked is not landed: it stays in memory as residue and is reported as unverified. Nothing from the source memory is transcribed unverified into a committed surface.

## Land the destination

Write the destination content through the project's owning authoring skill when one exists; otherwise follow the destination surface's existing conventions.

## Routing pointer or gate

For a routed destination, add the routing pointer named in the proposal and confirm the destination is reachable from what an affected session actually loads. For an enforcement site the landed gate is the pointer: confirm it fires on a deliberate violation. A landing without its pointer or gate is incomplete.

## Verify

Confirm the landed content against its sources, and each pointer or gate per its class. For a new skill, confirm the trigger fires on a representative ask in a fresh context — an authored trigger is a claim, not a fact. Verification may fan out to read-only subagents; their reports are evidence this session adjudicates. This session makes every fix, then re-checks until all checks pass. Memory files are unversioned, so the source memories stay untouched until the landing passes.

## Clean up the memory side

Re-judge the residue against the memory contracts (stale, polluting, extraction candidate — defined in the `triaging-memories` skill) before writing it — a residue with a committed home goes there now, not back into memory. Delete or rewrite the source memories, repair inbound `[[links]]`, update `MEMORY.md`, and confirm index integrity: every `MEMORY.md` line resolves to an existing file, every memory file has an index line, and no `[[link]]` targets a deleted file.

## Report

State the landed files, the routing pointers and gates, the memory-side changes, and any claim that failed validation or could not be checked. Leave the repo-surface changes uncommitted — committing is outside this skill. Memory files are never committed.
