# Model routing

Assign every checkpoint an actor from this table. Codex actors are GPT tiers from the mapping table below; claude actors are a duty definition from `agents/` run on the tier's Claude model, at the row's effort. A definition name here or in a dispatch directive is spawned as `subagent_type` `work-orchestrator:<definition>`; write the prefixed name wherever a worker builds a spawn from it. When a task type is absent, route by the closest profile: open-ended judgment → GPT tier 3; specified everyday work → GPT tier 2 or `implement` on Claude tier 2; enumerated repeatable work → GPT tier 1 or `search` / `extract` on Claude tier 1. When a model tier is updated, re-validate this table before relying on it; its rows are working defaults drawn from small samples, not measured rankings.

The mapping table is the routing's only place for model IDs:

| Tier | Claude (Claude Code) | GPT |
|---|---|---|
| 1 | `haiku` | `gpt-6-luna` |
| 2 | `sonnet` | `gpt-6.1-terra` |
| 3 | `opus` | `gpt-6.1-sol` |
| 4 | `fable` | `gpt-6.3-astra` |

Tier 4 appears on no routing row; it is reached only by escalation.

| Checkpoint type | Actor | Effort |
|---|---|---|
| Per-bundle focused review (commit-sized change) | codex, GPT tier 2 | high |
| Pre-PR broad review (whole branch) | codex, GPT tier 3 AND GPT tier 2, identical prompt, outputs merged by the orchestrator | xhigh |
| Optional third broad pass, adding a third model's coverage to the broad pair | codex, GPT tier 1 | high |
| Review of security- or privacy-flavored scopes | codex, GPT tier 2 | high |
| Large triaged fix batch (≥3 fixes, decided designs) | codex, GPT tier 2 | medium, escalate on gate failure |
| Fully enumerated fix batch, budget-constrained | codex, GPT tier 1 | medium |
| One-to-two-fix follow-up | `implement` on Claude tier 2 | medium |
| Substantial coding batch whose items are self-contained (decided designs, no cross-item interaction) | `implement` on Claude tier 3 | medium |
| Fix batch whose items interact across files | `implement` on Claude tier 2, or on Claude tier 3 where the surrounding code is dense enough that reading it correctly is most of the work | high on Claude tier 2, medium on Claude tier 3 |
| Coding batch reworking a mechanism or spanning packages | `implement` on Claude tier 3 | medium |
| Verification of review findings | `adversarial-check` on Claude tier 2, one dispatch per finding, verdict per the vocabulary below | high |
| Verification a cheaper pass returned thin or unconvincing on | `escalated-check` on Claude tier 3 | medium |
| Diff review of a codex-written fix batch | `adversarial-check` on Claude tier 2 — per-fix correctness against the decided design and test duties, plus containment (fenced files only, no new untracked files) | high |
| Gate re-run outside worker sandboxes after an implementer checkpoint | `gate-run` on Claude tier 1 — acceptance is deterministic (every exit code zero AND no failure markers in the tails; exit-code/tail disagreement is a deviation); any non-zero exit is a deviation | low |
| Deep read of one source (installed package, spec, vendor doc) | `source-read` on Claude tier 2 | medium |
| One closed question with a stated place to look | `lookup` on Claude tier 2 | low |
| Locating code, symbols, or instances of a convention | `search` on Claude tier 1 | low |
| Mechanical enumeration, extraction, catalog/convention sweeps, dispatch-prep | `extract` on Claude tier 1, structured output, always verified downstream | low |
| Mechanism behind an observed behavior the session cannot pin down | `root-cause` on Claude tier 3 | high |
| Two sources disagreeing on something a checkpoint turns on | `source-conflict` on Claude tier 3 | xhigh |
| Open-ended design, architecture, root-cause judgment | session itself — no dispatch; `design` on Claude tier 3 when an approach reached from fresh context is worth more than further session reasoning | xhigh where dispatched |
| Runtime, device, or interactive surfaces (simulators, e2e drivers, visual checks) | session itself with the attached tooling — no dispatch | — |

Routing rules:

- Default verification shape: producer plus one independent confirmer, from a different model family where the routing allows. A dual-confirmed result is final; the orchestrator does not re-verify it.
- An independent confirmer is a worker that did not produce the result and shares no session with its producer; a resumed session never confirms its own prior output.
- Nested delegation: a subagent actor spawns its own subagents only when its dispatch directs it, per `worker-prompts.md` §Nested subagents. The definitions that permit the Agent tool: `implement`, `review`, `adversarial-check`, `escalated-check`, `root-cause`, `source-conflict`, and `design`; the leaf definitions `search`, `extract`, `gate-run`, `lookup`, and `source-read` never spawn. A nested spawn names a leaf definition plus the effective model and effort of that duty's row. A subagent a worker spawned is part of that worker — it never serves as the independent confirmer, and its output relaxes no verification requirement.
- Confirmation prompts are adversarial and blind: give the confirmer the claim and the artifact, instruct it to refute, and withhold the producer's reasoning. Parallel producers on the same prompt (the GPT tier 3 and tier 2 broad pair) are co-producers, not confirmers — convergent findings still need a confirmer.
- A passing gate re-run confirms only the gate claim; it never counts as the second confirmation of any other result (fix correctness, findings, doc claims).
- Reviewer and implementer for the same artifact come from different model families: claude-implemented code gets codex review; codex-implemented code gets a claude diff review.
- One-fix-per-dispatch is waste; batch triaged fixes. Unspecified, judgment-heavy implementation is not dispatched at all — finish the spec first.
- A substantial batch of self-contained fixes with decided designs matches both the codex GPT tier 2 row and the `implement` on Claude tier 3 row. Those two are one discretionary implementer choice rather than a conflict: the strategy picks one side, and the rule above gives the artifact a reviewer from the other family whichever way it goes. Declare which side the strategy took.
- Claude tier 1 output never flows into a decision unverified: pair every Claude tier 1 fan-out with a Claude tier 2 verification stage or a deterministic check (the gate re-run's exit-code acceptance is such a check). Give Claude tier 1 decision-free instructions and a structured output schema: Claude tier 1 gets no decisions, so its output reaches a decision only through verification.
- Every codex model's severity labels are provisional: re-rank findings by the orchestrator's own assessment before triage.
- Finding-verdict vocabulary: confirmed / mechanism confirmed / adjudicated (real behavior, documented accepted decision — name where) / not verified / disputed (name which part fails).
- Claude model and effort are set on the spawn, not in the definition: every claude spawn names the duty definition and passes the row's effective model and effort as the Agent tool's `model` and `effort` arguments. A row's effective model and effort are the table's values for that row, with escalations and the spawn guards below applied to them; every mention of a row's effective model and effort in this plugin means these values. A definition pins neither, so a spawn that omits one runs on whatever the session or environment supplies. Change the model or the effort by changing the arguments; the duty stays the definition.
- Spawn guards: check every spawn before making it, whether it comes from a shipped row, an escalation, a codex-less substitution, or a nested spawn. The tier-4 guard applies to Claude and codex dispatches alike: a tier-4 dispatch is allowed only as an escalation from a tier-3 result on the same duty, and `max` is refused for every dispatch. For a claude spawn, also refuse Claude tier 3 at `low`, `implement` on Claude tier 3 above `medium`, and `implement` on Claude tier 2 below `medium`. Refuse Claude tier 1 on every shipped row except "Gate re-run outside worker sandboxes after an implementer checkpoint"; "Locating code, symbols, or instances of a convention"; and "Mechanical enumeration, extraction, catalog/convention sweeps, dispatch-prep". Run `escalated-check` stronger than the claude row it escalates from: a higher tier, or the same tier at a higher effort (1 < 2 < 3 < 4; low < medium < high < xhigh); after a codex-less review, compare against the tier and effort that review ran at. A refused value is not applied: keep the default where the default passes these guards, otherwise do not make the spawn, and report the refusal in the strategy message or the adaptation delta.
- Escalation criterion when a result is weak: a worker that skipped part of the scope or stopped partway needs a higher effort; a worker that had everything it needed, tried, and still got it wrong needs a stronger model, up to tier 4, the top model rung. Tier 4 is reached only through the escalation ladder in `SKILL.md` §Adapt strategy and announce the delta, at the default effort `high`. By default, prefer a stronger model at a lower effort over a weaker model at a higher one.
- A safeguard refusal from any worker, codex included — a declined request in place of the duty's output — is off-profile output, not a result: re-route a claude refusal to the codex actor this table names for that scope type, to a different claude model, or back to the session itself; re-route a codex refusal to a different codex model, to a claude actor, or back to the session itself; never accept the decline as the verdict. Claude tier 3's classifiers can decline life-sciences biology work (everyday health and educational questions are unaffected) and high-risk dual-use cybersecurity activity but leave source-code vulnerability finding allowed, so security code review is not excluded from Claude tier 3.
- Effort ladder when the table gives none: low for mechanical work, medium for specified implementation, high for focused review, xhigh for broad review gates. `max` is not routed to. Start low and escalate on weak results; a resumed codex session keeps its context across escalation. Table efforts are defaults: escalating is always allowed within the spawn guards; downgrading a table effort is an adaptation that must be announced like a scope change, and verification requirements never scale down with effort. When the environment sets `CLAUDE_CODE_EFFORT_LEVEL`, that level overrides every spawn's `effort` argument: name it among the strategy's assumptions, and do not make a spawn whose effective effort under that level the spawn guards refuse, and report it as a deviation.

Codex-less substitutions (apply only after the consent gate). Each substitute runs at the effective model and effort of the tier named here:

- Review checkpoints → `review` on Claude tier 2 at `high`, running the identical prompt-block protocol from `worker-prompts.md`, one dispatch per scope; merge outputs in the session. Escalate a thin result to `review` on Claude tier 3 at `medium`, not to `escalated-check`. "Verification of review findings" and "Diff review of a codex-written fix batch" stay on `adversarial-check`; they verify claims, they do not review a scope.
- Fix batches → `implement` at the "One-to-two-fix follow-up" row (Claude tier 2, `medium`) or the "Fix batch whose items interact across files" row (Claude tier 2, `high`) per non-overlapping file group, or the session itself. A subagent fix batch carries the full implementer prompt-block protocol, fence and gates included; the blocks do not lapse because the actor changed.
- Verification, sweeps, and deep reads are unchanged — they never depended on codex.
- Cross-family review coverage is lost in this mode; state that in the strategy message and in the final report.
