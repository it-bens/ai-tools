---
name: rule-file-writing
version: 3.16.0
description: Use when creating or optimizing a rule file for per-token behavioral steering. Rule files are instruction files that an AI coding assistant automatically loads for a matching user, project, or directory scope; they are NOT skills, agents, or commands. Trigger on "write a rule about X", "create a rules file", "optimize this rules file", "cut ballast from this rule file", or any request to author or refine an auto-loaded file whose purpose is persistent behavioral steering.
---

# Rule-File Writing and Optimization

## Core Principle

A **rule file** is an instruction file that an AI coding assistant automatically loads for a matching user, project, or directory scope. It supplies persistent behavioral steering rather than a task-specific workflow.

Rule files are context tax paid whenever their scope matches. Optimize for behavioral steering per token: keep what changes generation, cut what justifies the rule to a human reader.

This skill covers **rule files only**. For skills, agents, or commands, use the corresponding authoring workflow. For SKILL.md or agent content, defer to `content-editing`.

## Workflow

```dot
digraph rule_file_writing {
    "Rule-file request" [shape=doublecircle];
    "Create or Optimize?" [shape=diamond];
    "Conversation already supplies rule, failure mode, trigger, rationalizations, and path?" [shape=diamond];
    "Interview the user (one question at a time)" [shape=box];
    "assets/templates/rules-file-skeleton.md read in full?" [shape=diamond];
    "STOP. Read the rules-file skeleton now" [shape=octagon style=filled fillcolor=red];
    "Draft from the rules-file skeleton" [shape=box];
    "Present the draft for a sanity check" [shape=box];
    "references/essential-vs-ballast.md read in full?" [shape=diamond];
    "STOP. Read essential-vs-ballast.md now" [shape=octagon style=filled fillcolor=red];
    "Pass 1: content cuts (essential vs ballast, honesty gate)" [shape=box];
    "references/techniques.md and references/three-angle-pattern.md read in full?" [shape=diamond];
    "STOP. Read both files now" [shape=octagon style=filled fillcolor=red];
    "Pass 2: structural alignment (family pattern, front-loaded gate, three-angle)" [shape=box];
    "Report trajectory: original -> Pass 1 -> Pass 2" [shape=doublecircle];
    "Stop — no third pass" [shape=octagon style=filled fillcolor=red];

    "Rule-file request" -> "Create or Optimize?";
    "Create or Optimize?" -> "Conversation already supplies rule, failure mode, trigger, rationalizations, and path?" [label="create"];
    "Create or Optimize?" -> "references/essential-vs-ballast.md read in full?" [label="optimize"];
    "Conversation already supplies rule, failure mode, trigger, rationalizations, and path?" -> "assets/templates/rules-file-skeleton.md read in full?" [label="yes"];
    "Conversation already supplies rule, failure mode, trigger, rationalizations, and path?" -> "Interview the user (one question at a time)" [label="no"];
    "Interview the user (one question at a time)" -> "assets/templates/rules-file-skeleton.md read in full?";
    "assets/templates/rules-file-skeleton.md read in full?" -> "STOP. Read the rules-file skeleton now" [label="no"];
    "STOP. Read the rules-file skeleton now" -> "assets/templates/rules-file-skeleton.md read in full?";
    "assets/templates/rules-file-skeleton.md read in full?" -> "Draft from the rules-file skeleton" [label="yes"];
    "Draft from the rules-file skeleton" -> "Present the draft for a sanity check";
    "Present the draft for a sanity check" -> "references/essential-vs-ballast.md read in full?";
    "references/essential-vs-ballast.md read in full?" -> "STOP. Read essential-vs-ballast.md now" [label="no"];
    "STOP. Read essential-vs-ballast.md now" -> "references/essential-vs-ballast.md read in full?";
    "references/essential-vs-ballast.md read in full?" -> "Pass 1: content cuts (essential vs ballast, honesty gate)" [label="yes"];
    "Pass 1: content cuts (essential vs ballast, honesty gate)" -> "references/techniques.md and references/three-angle-pattern.md read in full?";
    "references/techniques.md and references/three-angle-pattern.md read in full?" -> "STOP. Read both files now" [label="no"];
    "STOP. Read both files now" -> "references/techniques.md and references/three-angle-pattern.md read in full?";
    "references/techniques.md and references/three-angle-pattern.md read in full?" -> "Pass 2: structural alignment (family pattern, front-loaded gate, three-angle)" [label="yes"];
    "Pass 2: structural alignment (family pattern, front-loaded gate, three-angle)" -> "Report trajectory: original -> Pass 1 -> Pass 2";
    "Report trajectory: original -> Pass 1 -> Pass 2" -> "Stop — no third pass";
}
```

## Mode Detection

- **Create** — triggers: "write a rule about X", "create a rules file", "add a rule for Y", or any request that names a rule without pointing at an existing file. Interview the user (or skip if the conversation already supplies the content), then draft from the template using the active assistant's rule-file convention.
- **Optimize** — triggers: "optimize this rules file", "cut ballast from this rule file", "clean up this rule", or any invocation that supplies a path to an existing rule file. Run the two-pass loop.

## Create Workflow

### Step 1: Interview

Skip this step if the conversation already contains (a) the rule, (b) the failure mode it prevents, (c) the triggering action, (d) plausible bypass rationalizations, and (e) the target path.

Otherwise ask the user one question at a time, with multiple-choice options where possible:

1. Rule in one sentence → `CRITICAL` opener.
2. Triggering action → `Decision Test` heading.
3. 2–4 WRONG/CORRECT pairs → body code block. Skip if the rule has no syntactic form.
4. 2–4 bypass rationalizations → Red Flags table.
5. Allowed exceptions → gated escape hatch section. Omit if none.
6. Target path and scope. Use the active assistant's documented rule-file convention; do not invent a location.

### Step 2: Draft From Template

**STOP. Do not draft anything before `assets/templates/rules-file-skeleton.md` is read in full in this session.** Read it now if it is not. This applies to every rule file, however small. Recollection or a partial read does not count.

1. Fill slots from interview answers or conversation context.
2. Remove `## Banned Patterns` if the rule has no syntactic form.
3. Remove `{{OPTIONAL_ALLOWED_EXCEPTIONS_SECTION}}` if there are no exceptions — no empty heading.
4. Default `{{BODY_SECTION_TITLE}}` to `## Core Rules` unless a more specific frame applies.
5. Save to the target path.

Minimum viable output: CRITICAL opener + Decision Test + body + Red Flags.

### Step 3: Present

Show the draft to the user for a sanity check before entering the optimize workflow.

## Optimize Workflow

Two fixed passes. No third pass — if the user wants more, they re-invoke.

### Pass 1: Content Cuts

**STOP. Do not classify or cut anything before `references/essential-vs-ballast.md` is read in full in this session.** Read it now if it is not. It holds the classification tables, the per-paragraph decision test, and the calibrated-honesty gate. This applies to every rule file, however small. Recollection or a partial read does not count.

1. Read the target file end-to-end.
2. Classify each paragraph/bullet as essential or ballast. Apply the calibrated-honesty gate from the reference to every proposed cut.
3. Apply cuts. Report the word-count delta.

### Pass 2: Structural Alignment

**STOP. Do not scan or edit anything before `references/techniques.md` and `references/three-angle-pattern.md` are both read in full in this session.** Read them now if they are not. This applies to every rule file, however small. Recollection or a partial read does not count.

1. Run the Pass 2 scan checklist from `techniques.md` (family-pattern order, front-loaded decision gate, code-block framing, WHY clauses, explicit gate conditions).
2. Apply the three-angle check. Add missing angles only to bypass-prone rules, never to non-rationalizable ones.
3. Apply edits. Report the trajectory: `original → Pass 1 → Pass 2`.

## Honest Reporting

If two passes produce minimal cuts, report 0% and stop. Manufactured cuts are banned — the calibrated-honesty gate in `essential-vs-ballast.md` enforces this. Expected reduction ranges:

| File state | Expected Pass 1 + Pass 2 reduction |
|---|---|
| Heavy ballast (essay-style, citations, "why" sections) | 40–55% |
| Moderately tight | 10–25% |
| Already tight (authored with these principles) | 1.5–10% |
| Already optimal | 0% — report honestly |

## Error Handling

- Target is not an auto-loaded rule file for the active assistant → wrong skill; use the corresponding content-authoring workflow
- Target rules file does not exist and no content is provided → run Step 1 (Interview)
- Target path is not recognized by the active assistant's rule discovery conventions → confirm the path before writing
