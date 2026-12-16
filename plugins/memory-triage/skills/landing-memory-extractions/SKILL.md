---
name: landing-memory-extractions
version: 0.2.0
description: Use when the user asks to land, execute, or apply an approved extraction proposal from a memory triage report, or to move a triaged memory into its proposed rule file, doc, skill, extension, or enforcement site.
---

# Landing Memory Extractions

Land approved extraction proposals from a memory triage into their committed destinations. An approved proposal is one the user approved from a triage report in this conversation, or one the user pastes from such a report. It names the destination class and path, the routing pointer, the source store with one locator per source memory, what content moves, the claims to validate at landing time, and what stays behind in memory. Land the proposals the user names; when the user names none, land every approved proposal. A proposal split into parts lands each part with its own destination and pointer. This session performs every write itself; dispatched workers verify, never write. Never write to a memory store, Claude Code or Codex: the next triage retires the source memories once the destination is committed.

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
    "Record the open item" [shape=box];
    "More approved proposals?" [shape=diamond];
    "Report" [shape=doublecircle];

    "Landing requested" -> "Approved proposal available?";
    "Approved proposal available?" -> "Ask the user for the proposal" [label="no"];
    "Approved proposal available?" -> "Source memories match the proposal?" [label="yes"];
    "Source memories match the proposal?" -> "Record the open item" [label="no"];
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
    "Any part landed?" -> "Record the open item" [label="no"];
    "Verify" -> "All checks pass?";
    "All checks pass?" -> "More approved proposals?" [label="yes"];
    "All checks pass?" -> "Fixable in this session?" [label="no"];
    "Fixable in this session?" -> "Fix, then re-check" [label="yes"];
    "Fix, then re-check" -> "All checks pass?";
    "Fixable in this session?" -> "Record the open item" [label="no"];
    "Record the open item" -> "More approved proposals?";
    "More approved proposals?" -> "Source memories match the proposal?" [label="yes"];
    "More approved proposals?" -> "Report" [label="no"];
}
```

## Approved proposal available?

Do not reconstruct a proposal from the memories or from a verdict table. Without an approved proposal, ask the user for it and stop.

## Source memories match the proposal?

Locate every source memory through the proposal's source store (host store and root path) and its locator, and open it. When the locator's title or pointer text no longer matches in the named file, search that file for the cited thread ids, then for the claim text; a match that still carries the claims passes. Each must exist and still carry the claims the proposal moves; a source reworded since the triage passes as long as it carries them. A missing source, or one that no longer carries those claims, makes the proposal stale: record it as an open item for a new triage.

## Validate the claims

Re-verify every entry on the proposal's claims-to-validate list, across all parts, against its source (installed package source, the cited skill or extension file, git history, the live config) before writing any part. Claims sourced outside the repo (vendor docs, platform policies, tool releases) are re-verified against their current primary sources at landing time; repo checks cannot validate them and they stale within days. A claim that fails validation changes the content now, not after landing, and the report states the change. A claim that cannot be checked is not landed and is reported as unverified. A part left with no verified content is not landed. Nothing from the source memory is transcribed unverified into a committed surface.

## Land the destination

Write the destination content through the project's owning authoring skill when one exists; otherwise follow the destination surface's existing conventions.

## Add the routing pointer

Add the routing pointer named in the proposal, so that the destination is reachable from what an affected session actually loads. A landing without its pointer is incomplete.

## Add the gate

For an enforcement site the landed gate is the pointer. Add the optional one-line doc pointer when the proposal names one.

## Verify

Confirm the landed content against its sources. For a routed destination, confirm it is reachable from what an affected session loads. For an enforcement site, confirm the gate fires on a deliberate violation, then remove the violation whether or not the gate fired. For a new skill, confirm the trigger fires on a representative ask in a fresh context: an authored trigger is a claim, not a fact. Verification may fan out to read-only subagents; their reports are evidence this session adjudicates. This session makes every fix, within the files this landing wrote, then re-checks. A check this session cannot run or cannot make pass is an open item.

## Record the open item

Name the proposal, the part, and the reason: stale source, no verified content, or the failing check. Remove a landed gate that does not fire, together with its doc pointer.

## Report

State the landed files, the routing pointers and gates, every content change a failed claim caused, every open item, and every claim that failed validation or could not be checked. State that the source memories are unchanged and that the next triage retires them through its polluting-memory contract once the destination is committed; for a Codex source, that retirement is a forget note. Leave the repo-surface changes uncommitted: committing is outside this skill. Memory is never committed.
