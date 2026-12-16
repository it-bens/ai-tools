---
name: landing-memory-extractions
version: 0.1.0
description: Use when the user asks to land, execute, or apply an approved extraction proposal from a memory triage report, or to move a triaged memory into its proposed rule file, doc, skill, extension, or enforcement site.
---

# Landing Memory Extractions

Land approved extraction proposals from a memory triage into their committed destinations. An approved proposal is an `extraction-proposal-*` file in the memory directory whose body starts with `Status: approved`, or a proposal the user approved from a triage report in this conversation. It names the destination class and path, the routing pointer, the source memories, what content moves, the claims to validate at landing time, and what stays behind in memory. Land the proposals the user names; when the user names none, land every approved proposal. A proposal split into parts lands each part with its own destination and pointer. This session performs every write itself; dispatched workers verify, never write.

```dot
digraph landing {
    "Landing requested" [shape=doublecircle];
    "Approved proposal available?" [shape=diamond];
    "Ask the user for the proposal" [shape=octagon style=filled fillcolor=red];
    "Source memories match the proposal?" [shape=diamond];
    "Validate the claims" [shape=box];
    "Next part has verified content?" [shape=diamond];
    "Any part landed?" [shape=diamond];
    "Land the destination" [shape=box];
    "Enforcement site?" [shape=diamond];
    "Add the routing pointer" [shape=box];
    "Add the gate" [shape=box];
    "More destination parts?" [shape=diamond];
    "Verify" [shape=box];
    "All checks pass?" [shape=diamond];
    "Fixable in this session?" [shape=diamond];
    "Fix, then re-check" [shape=box];
    "Record the open item; leave the source memories untouched" [shape=box];
    "Clean up the memory side" [shape=box];
    "More approved proposals?" [shape=diamond];
    "Report" [shape=doublecircle];

    "Landing requested" -> "Approved proposal available?";
    "Approved proposal available?" -> "Ask the user for the proposal" [label="no"];
    "Approved proposal available?" -> "Source memories match the proposal?" [label="yes"];
    "Source memories match the proposal?" -> "Record the open item; leave the source memories untouched" [label="no"];
    "Source memories match the proposal?" -> "Validate the claims" [label="yes"];
    "Validate the claims" -> "Next part has verified content?";
    "Next part has verified content?" -> "Land the destination" [label="yes"];
    "Next part has verified content?" -> "More destination parts?" [label="no"];
    "Land the destination" -> "Enforcement site?";
    "Enforcement site?" -> "Add the gate" [label="yes"];
    "Enforcement site?" -> "Add the routing pointer" [label="no"];
    "Add the gate" -> "More destination parts?";
    "Add the routing pointer" -> "More destination parts?";
    "More destination parts?" -> "Next part has verified content?" [label="yes"];
    "More destination parts?" -> "Any part landed?" [label="no"];
    "Any part landed?" -> "Verify" [label="yes"];
    "Any part landed?" -> "Record the open item; leave the source memories untouched" [label="no"];
    "Verify" -> "All checks pass?";
    "All checks pass?" -> "Clean up the memory side" [label="yes"];
    "All checks pass?" -> "Fixable in this session?" [label="no"];
    "Fixable in this session?" -> "Fix, then re-check" [label="yes"];
    "Fix, then re-check" -> "All checks pass?";
    "Fixable in this session?" -> "Record the open item; leave the source memories untouched" [label="no"];
    "Record the open item; leave the source memories untouched" -> "More approved proposals?";
    "Clean up the memory side" -> "More approved proposals?";
    "More approved proposals?" -> "Source memories match the proposal?" [label="yes"];
    "More approved proposals?" -> "Report" [label="no"];
}
```

## Approved proposal available?

Do not reconstruct a proposal from the memories or from a verdict table. Without an approved proposal, ask the user for it and stop.

## Source memories match the proposal?

Open every source memory the proposal names. Each must exist and still carry the content the proposal moves. A missing or changed source makes the proposal stale: record it as an open item for a new triage.

## Validate the claims

Re-verify every entry on the proposal's claims-to-validate list, across all parts, against its source — installed package source, the cited skill or extension file, git history, the live config — before writing any part. Claims sourced outside the repo (vendor docs, platform policies, tool releases) are re-verified against their current primary sources at landing time; repo checks cannot validate them and they stale within days. A claim that fails validation changes the content now, not after landing. A claim that cannot be checked is not landed: it stays in memory and is reported as unverified. A part left with no verified content is not landed. Nothing from the source memory is transcribed unverified into a committed surface.

## Land the destination

Write the destination content through the project's owning authoring skill when one exists; otherwise follow the destination surface's existing conventions.

## Add the routing pointer

Add the routing pointer named in the proposal, so that the destination is reachable from what an affected session actually loads. A landing without its pointer is incomplete.

## Add the gate

For an enforcement site the landed gate is the pointer. Add the optional one-line doc pointer when the proposal names one.

## Verify

Confirm the landed content against its sources. For a routed destination, confirm it is reachable from what an affected session loads. For an enforcement site, confirm the gate fires on a deliberate violation, then remove the violation. For a new skill, confirm the trigger fires on a representative ask in a fresh context — an authored trigger is a claim, not a fact. Verification may fan out to read-only subagents; their reports are evidence this session adjudicates. This session makes every fix, then re-checks. A check this session cannot run or cannot make pass is an open item.

## Record the open item; leave the source memories untouched

Name the proposal, the part, and the reason: stale source, no verified content, or the failing check. Leave the source memories and the proposal file as they are.

## Clean up the memory side

The residue is the source memory content the landing did not move. Keep in memory only residue that holds one fact which changes future behavior and exists nowhere else; residue that belongs on a committed surface stays in memory and is reported as a candidate for the next triage. Rewrite or delete each source memory accordingly, delete the proposal file if one exists, repair inbound `[[links]]`, and change, add, or remove the affected `MEMORY.md` pointer lines. Confirm index integrity: every `MEMORY.md` line resolves to an existing file, every memory file has an index line, and no `[[link]]` targets a deleted file.

## Report

State the landed files, the routing pointers and gates, the memory-side changes, every open item, and every claim that failed validation or could not be checked. Leave the repo-surface changes uncommitted — committing is outside this skill. Memory files are never committed.
