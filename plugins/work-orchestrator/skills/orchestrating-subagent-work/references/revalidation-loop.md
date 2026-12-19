# Re-validation loop

Every review checkpoint whose fixes were applied runs this loop, whether the review was a codex dispatch or a codex-less `review` dispatch. Codex resume mechanics live in `codex-dispatch.md`.

```dot
digraph revalidation_loop {
    "fix round applied" [shape=doublecircle];
    "gate re-run" [shape=box];
    "cross-family review of the round's diff" [shape=box];
    "verify each reported regression" [shape=box];
    "any finding?" [shape=diamond];
    "fix rounds < 2?" [shape=diamond];
    "next fix round" [shape=box];
    "deviation path" [shape=doublecircle];
    "checkpoint closes" [shape=doublecircle];

    "fix round applied" -> "gate re-run";
    "gate re-run" -> "cross-family review of the round's diff" [label="passes"];
    "gate re-run" -> "deviation path" [label="fails"];
    "cross-family review of the round's diff" -> "verify each reported regression";
    "verify each reported regression" -> "any finding?";
    "any finding?" -> "checkpoint closes" [label="no"];
    "any finding?" -> "fix rounds < 2?" [label="yes"];
    "fix rounds < 2?" -> "next fix round" [label="yes"];
    "fix rounds < 2?" -> "deviation path" [label="no"];
    "next fix round" -> "fix round applied";
}
```

### Fix round applied

Before each fix round, record the full content of every tracked file that differs from HEAD (the fenced files included), and the list of untracked files with a content hash of each. Apply fixes from a review by a worker checkpoint by default (a codex fix batch or a Claude tier 2 follow-up), never by the session unless no worker route fits. Take the round's diff and check containment against this record.

### Gate re-run

Re-run the round's gate commands at the "Gate re-run outside worker sandboxes after an implementer checkpoint" row; a failure is a deviation, as that row states.

### Cross-family review of the round's diff

When codex applied the fixes, dispatch the "Diff review of a codex-written fix batch" row in addition to the resume. A session-applied fix also needs a Claude tier 2 diff review of the session's changes.

When the checkpoint was a codex dispatch, resume each reviewer's session per `codex-dispatch.md` once per fix round instead of dispatching a fresh review; when the review checkpoint merged several codex reviewers' outputs, resume each reviewer's session for its own findings. A codex-less review checkpoint has no resume equivalent: re-validation is a fresh independent `review` worker at the codex-less substitution's tier against the same scope, and the trust boundaries in `worker-prompts.md` apply unchanged.

Feed findings from this review and the resume to the next decision.

### Verify each reported regression

Dispatch the "Verification of review findings" row once for each regression this round's reviews reported.

### Any finding?

A finding is a defect caused by the round's diff that an independent worker confirmed (a regression), or a listed previous finding reported not fixed. Answer this decision once the verification of every reported regression has returned. Send a reported defect that existed before the round and was not caused by its diff to triage; it is not a finding here and does not block closure.

### Fix rounds < 2?

Count the fix rounds this checkpoint has run.

### Next fix round

Every open finding goes into the next fix round.

### Deviation path

A finding still open after two fix rounds goes to the deviation path.

### Checkpoint closes

The checkpoint closes when "Any finding?" is answered no.
