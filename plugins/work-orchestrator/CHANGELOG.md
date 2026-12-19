# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Removed

- The `orchestrating-session-work` skill and its `references/sessions-vs-subagents.md`. The plugin no longer distributes work to sibling Claude Code sessions. `orchestrating-subagent-work` no longer mentions sessions, and its description no longer triggers on an assignment message from another session.
- The project extension mechanism: `EXTENSION.md`, the `hooks/` directory with the `PostToolUse` and `UserPromptSubmit` hooks and `inject-extension.sh`, the `<project_extension>` envelope, per-skill extension files under `.claude/extensions/work-orchestrator/`, the `Pre-<position>` / `Post-<position>` workflow positions and their BATS tests. Existing extension files are no longer read.
- The `work-orchestrator-extension-setup` plugin, which wrote the extension files. It is removed from the marketplace.
- Every named value. `orchestrating-subagent-work` now runs on the former defaults:
  - `project.gates`: the GATES block enumerates the gates from the project's build configuration at dispatch time, still naming sandbox failures with their one fallback and the gates an independent worker re-runs.
  - `project.protected_paths`: the orchestrator names protected paths per dispatch.
  - `project.banned_commands`: the banned command classes are e2e suites, containers, device tooling and deployments.
  - `project.skill_files`: the orchestrator names project skill files per dispatch when the scope warrants them, passed as a path with a read instruction.
  - `project.conduct_rules`: the RULES block carries fail-hard, calibrated honesty and doc drift.
  - `project.review_lenses`: the orchestrator names three to four lenses per scope.
  - `routing.additions`: no rows are added; a task type the table lacks is routed by the closest profile.
  - `routing.model_defaults` and `routing.effort_defaults`: a row's effective model and effort are the table's values, with escalations and the spawn guards applied.
  - `deviation.additional_triggers`: the deviation trigger list is the listed triggers only.
  - `sessions.topology` and `sessions.additional_triggers`: removed with the session skill.

### Added

- A tier mapping table in `references/model-routing.md` gives the concrete model behind each of four tiers for Claude and GPT; it is the routing's only place for model IDs, and routing rows name tiers. Tier 4 (`fable`, `gpt-6.3-astra`) is the top escalation rung and appears on no routing row.
- `agents/review.md`: a review duty definition for one scope, dispatched with the review prompt blocks and permitting the Agent tool for opt-in nested delegation.
- `references/revalidation-loop.md`: the re-validation loop moved out of the codex-only reference so every run reaches it, carrying its digraph, node sections, and the codex-less re-validation rule.

### Changed

- `routing.codex_bias` is removed. The workflow's `codex_bias = codex-less requested?` decision is gone, so an available codex leads straight to the strategy node, and the strategy no longer declares a bias. The codex/claude implementer choice for a substantial batch of self-contained fixes is the strategy's own pick. A run without codex still passes through the codex-less consent check.
- The fresh `codex exec` flag set is closed: `codex.extra_config` is removed, and an environment that seems to need another flag gets that addition announced as a deviation before dispatch.
- Routing rows, closest-profile fallbacks, spawn guards, and escalation criteria name tiers instead of concrete models. A tier-4 dispatch is escalation-only from a tier-3 result on the same duty, defaults to `high` effort, and `max` is refused everywhere.
- The codex-less review substitution dispatches `review` on Claude tier 2 at `high`, escalating a thin result to `review` on Claude tier 3 at `medium`; the verification rows stay on `adversarial-check`.
- Re-validation is reachable from every run: `SKILL.md` reads `references/revalidation-loop.md` before the first fix round that follows a review, while codex resume mechanics stay in `codex-dispatch.md`.
- Ruleset derivation runs per target model: an adaptation that assigns a model the ruleset file does not cover re-invokes Ruleset mode for the uncovered models and appends the result to the same file, routed by a new digraph diamond.

## [5.1.3] - 2026-12-16

### Fixed

- The extension-delivery hook exited silently when the extension path was a symlink whose target does not exist (or a symlink loop), so the extension was not delivered and nothing reported it. It now fails with "extension path is a symlink that does not resolve to an existing file".

## [5.1.2] - 2026-12-16

### Fixed

- The extension-delivery hook reported a directory or other non-regular file at the extension path as "not readable". It now fails with "extension path exists but is not a regular file", and the "not readable" message is kept for a regular file without read permission.

## [5.1.1] - 2026-11-03

### Fixed

- The codex pre-flight pings the cheapest tier at `low` effort instead of using `codex login status`, which can report `Not logged in` while codex requests work. The pre-flight runs one dispatch on that tier.
- Implementers no longer write a report file. Claude Code tells subagents not to pass findings to their parent through Markdown files, so implementers made the change but refused the dispatch-named report file that the confirmer was required to read. The final message is now the whole report: per-item status, files touched, deviations, the not-verified list, anything the designs did not account for and any reach outside the fence, at most 2,000 characters.
- A regression reported during re-validation counts as a finding only after an independent worker confirms it. Previously an unconfirmed regression counted as a finding, so it could start another fix round, send the checkpoint to the deviation path after the second fix round, or block closure.

## [5.1.0] - 2026-11-03

### Fixed

- Review resumes report defects caused by the round's diff, including in code reached by changed lines.
- Review resumes re-validate only previous findings triage accepted for fixing.
- Before each fix round, record full contents of all tracked files differing from HEAD and the list of untracked files with a content hash of each.
- Route pre-existing defects not caused by the round to triage without blocking closure; closure requires listed findings fixed and no regression.
- Do not spawn when the environment makes effective effort violate the spawn guards; report the deviation.
- Re-validation carries accepted decisions, records the pre-round tree, and routes review findings.

### Added

- The November experiment record covers GPT-6 reviews, Claude implementation effort, and adversarial checks.

### Changed

- `orchestrating-subagent-work` no longer points to the re-sync mode of `work-orchestrator-extension-setup` when a spawn fails on a 4.x definition name. Such a spawn failure is a dispatch failure like any other.
- The README, `EXTENSION.md`, `CLAUDE.md`, `docs/` and the plugin description no longer carry historical information: earlier plugin versions, retired definition names, the rename from `subagent-orchestrator`, and Claude Code behavior that no longer holds. This changelog is the only file that records it. Run records in `docs/` that used 4.x definition names now name the current definition, model and effort.
- Lines rewritten in the README and `docs/` no longer contain em dashes.
- Codex routing uses `gpt-6.1-sol`, `gpt-6.1-terra`, and `gpt-6-luna`; ruleset inputs name the `sonnet` alias as Sonnet 5.5.
- Spawn guards refuse `implement` on opus above `medium` and on sonnet below `medium`. The opus cap rests on maintainer experience, vendor guidance, and identical outcomes across three efforts on one task (2 runs per effort); the sonnet floor rests on a scope-gap result on one task (2 runs per effort), with prompt effects not separated.
- The skill notes that `CLAUDE_CODE_EFFORT_LEVEL` overrides every spawn's effort when set.
- The re-validation loop uses a digraph and resumes each reviewer's session once per fix round, with a finding still open after two rounds sent to the deviation path.
- Each resume carries the diff, decided designs, test duties, and fence; merged reviewers each resume their own findings.
- An independent confirmer no longer has to be a fresh worker: a resumed review thread confirms fixes another worker applied, because it did not produce them and shares no session with their producer.
- Codex review and other non-implementer dispatches disable memories; implementer dispatches omit that flag, and `codex.extra_config` rejects a memories setting in either direction.
- Extension configuration selects values within the spawn guards.

## [5.0.0] - 2026-11-02

Claude Code 2.1.292 added an `effort` parameter to the Agent tool, and on Claude Code 2.1.316 it takes effect: spawns at `effort: low` and `effort: max` from a `medium` session reported `CLAUDE_EFFORT=low` and `max`, and a spawn-time `effort` overrode the one a definition pinned. The Agent tool documents its `model` parameter as taking precedence over a definition's `model`. The reason the plugin shipped one definition per model and effort is gone. The 15 definitions become 11, one per duty contract, pinning neither model nor effort; the routing table names a definition, a model, and an effort per checkpoint, and the skill passes model and effort on every spawn. By default the `haiku` alias resolves to Haiku 5.5 since Claude Code 2.1.293, and a haiku spawn at `effort: low` ran without an API error, so haiku rows carry an effort. The plugin now requires Claude Code 2.1.293 or later.

### Added

- `routing.model_defaults`, a recognized named value that overrides the model of named claude checkpoint types (haiku, sonnet, or opus), declared in `skills/orchestrating-subagent-work/references/model-routing.md` and documented in `EXTENSION.md`. It applies only to claude actors; an assignment on a codex checkpoint has no effect and is reported as such
- Spawn guards in `model-routing.md`, which check every claude spawn and report a refused value instead of applying it. They replace the 4.x rule that an effort no shipped definition carried could not be honored

### Changed

- `agents/`: 11 duty definitions replace the 15 model-and-effort definitions. Each keeps its source definition's duty contract and tool restrictions and drops `model` and `effort` from its frontmatter; description wording that named a depth or a cost ("at high depth", "at the lowest available cost") is removed
- `agents/implement.md`: one definition replaces the five `implement-*` definitions. It carries the duties the higher-effort bodies held, stated so they apply whenever relevant: reading the surrounding code before changing it, tracing every call site of a change that alters a mechanism or spans packages into the report file, reporting interactions between items the designs did not anticipate, and reporting out-of-fence reach. It follows the dispatch's out-of-fence rule and, when an item stops for out-of-fence reach, reverts that item's edits inside the fence and reports the reach with its call sites. The description states the report file as the one write outside the named files
- `agents/escalated-check.md`: the description says it is dispatched on a stronger model, or on the same model at a higher effort, than the check it follows
- `skills/orchestrating-subagent-work/references/model-routing.md`: every claude row names a duty definition and a model (for example `implement` on opus) with its effort; each row keeps its 4.6.0 model and effort, except the haiku rows, whose effort changes as the next sentence states. The haiku rows (gate re-run, search, extraction) move from no effort to `low`, the effort ladder's level for mechanical work. The rule that effort binds only in a definition becomes the rule that every claude spawn passes the row's effective model and effort, defined once as the table's values after `routing.model_defaults` and `routing.effort_defaults`, passed through the spawn guards; nested spawns and codex-less substitutions use these effective values. `routing.effort_defaults` on a claude checkpoint now sets the spawn's effort only. In 4.x it selected the definition carrying that effort, which could change the model (`Verification of review findings = xhigh` selected `investigate-opus-xhigh`, on opus); such an entry now keeps the row's model. A rule above the table states that a definition is spawned as `subagent_type` `work-orchestrator:<definition>`. `routing.additions` rows name a claude actor as a duty definition plus a model
- `skills/orchestrating-subagent-work/SKILL.md`: subagent spawns set `subagent_type` to the routed definition and pass `model` and `effort` on every spawn, replacing "never set an effort on the spawn itself"; the `haiku` alias is named as resolving to Haiku 5.5, a Claude 5 release, by default, with an actor treated as the family its alias resolves to where the environment maps it to an older model, instead of being treated as Claude 4; a spawn that fails because extension content names a 4.x definition is a deviation reported with the setup plugin's re-sync as the fix; the description routes to "a duty definition dispatched with an explicit model and reasoning effort"
- `skills/orchestrating-subagent-work/references/worker-prompts.md`: the out-of-fence rule moves here from the implement definition into the implementer dispatch rule, and the implement definition reverts the edits of an item it stops for out-of-fence reach; the delegating nested-subagent directive names, per purpose, the leaf definition as `work-orchestrator:<definition>` plus the effective model and effort to pass
- `EXTENSION.md`: `routing.effort_defaults` sets the spawn effort on claude checkpoints; `routing.model_defaults` joins the recognized named values (fourteen in total); both point to the spawn guards in the routing reference instead of restating them; a paragraph states the changed meaning of a claude `routing.effort_defaults` entry; a routing addition's claude actor is a shipped duty definition plus a model; a note covers extension files that name retired definitions; the routing-addition example shows the `work-orchestrator:` spawn name
- `docs/claude-effort-mechanism.md`: a 2026-11-02 section records the spawn-argument checks, including the haiku probe's transcript (`message.model` = `claude-haiku-5-5`, no API error) and that it does not show whether the API received the effort; the spawn-time `model` override cites the Agent tool's documentation instead of a check; the precedence statement adds the spawn argument and `CLAUDE_CODE_SUBAGENT_EFFORT` and marks the interaction of `CLAUDE_CODE_EFFORT_LEVEL` with a spawn argument as untested; the 2026-08 discard experiment and the Haiku 4.5 section stay as dated history; the routing-table basis names definition, model, and effort per row and records the haiku rows' move to `low`
- `docs/nested-subagent-delegation.md`: the roster lists the six definitions that carry the Agent tool and the five leaf definitions; the definition-named-spawn invariant adds the `work-orchestrator:` prefix and the effective model and effort, and dates the static-definition-only `effort` finding before Claude Code 2.1.292
- `docs/builtin-agent-duty-capture.md`: the reason for custom duty definitions is the tool split and `Explore`'s prompt, not effort
- `docs/codex-dispatch-experiments.md`: the two fallback rows of the routing-table basis name `implement` on sonnet and `search` / `extract` on haiku
- `docs/subagent-report-shape.md`, `docs/subagent-delivery-mechanism.md`: a note maps the 4.x definition names the runs used to their 5.0.0 definition and model
- `README.md`, `CLAUDE.md`, `.claude-plugin/plugin.json`: describe the duty definitions and per-spawn model and effort; the README states the Claude Code 2.1.293 requirement; the maintenance rules require one definition per duty contract with no model or effort pinned, and forbid any definition instruction that requires the agent to assess its own model, effort, or capability, while allowing wording tuned from measurements on a model

### Removed

- The 15 model-and-effort agent definitions: `search-haiku`, `investigate-haiku`, `gate-run-haiku`, `investigate-sonnet-low`, `investigate-sonnet-medium`, `investigate-sonnet-high`, `investigate-opus-medium`, `investigate-opus-high`, `investigate-opus-xhigh`, `design-opus-xhigh`, `implement-sonnet-medium`, `implement-sonnet-high`, `implement-opus-medium`, `implement-opus-high`, `implement-opus-xhigh`

### Migration

Update Claude Code to 2.1.293 or later first; before 2.1.292 every worker runs at the session's effort, and on 2.1.292 the `haiku` alias resolves to Haiku 4.5, which rejects an effort. Extension files and dispatches that name a removed definition no longer resolve. Each old name maps to the duty definition plus the model and effort the name stated; `work-orchestrator-extension-setup`'s re-sync mode audits each claude `routing.effort_defaults` entry and then rewrites extension files that still name an old definition. The audit proposes a `routing.model_defaults` entry, subject to the spawn guards, only when exactly one definition of the row's 4.x name family carried that effort and its model differs from the 5.0.0 row; it flags an entry with no such definition and asks the user when several fit. The haiku definitions ran with no effort in 4.x, so the subagent inherited the session level; `low` on the haiku rows is the routing table's new choice, not a carried-over setting. Restart Claude Code after updating so the new definitions resolve.

## [4.6.0] - 2026-09-24

A replication run on a fresh fixture — seven planted defects plus a comment-drift canary, hidden answer key and acceptance tests, Codex CLI 0.156.1, one run per codex cell (six each for the gpt-5.6-sol, gpt-6-sol, and gpt-5.6-terra broad reviews) and two per Claude rung — did not reproduce five per-model GPT-5.6 observations the routing table relied on: Sol labeling every finding blocking, Luna as the only source of new findings, Luna's labels as the most conservative and correct, Terra reporting no test-quality findings, and Terra as the only implementer to re-derive the true scope. Four security reviews, Sol included, met no safeguard friction on a scope without offensive-security content. Capability statements across the plugin are recalibrated to state their sample, and routing rules that rested on single runs become model-neutral working defaults.

### Changed

- `skills/orchestrating-subagent-work/references/model-routing.md` — the intro states the rows are working defaults drawn from small samples; the optional third broad pass with `gpt-5.6-luna` adds a third model's coverage instead of claiming a doc-drift and installed-dependency specialty; the security-review row drops "(never sol)"; the safeguard-refusal rule covers every worker, with codex refusals re-routed to a different codex model, a claude definition, or the session; the haiku rule states the design reason (no decisions, so its output reaches one only through verification) instead of a trait; the per-model severity-label rule becomes one model-neutral rule — every codex model's labels are provisional and re-ranked before triage; the stronger-model-at-a-lower-rung preference is phrased as the default
- `skills/orchestrating-subagent-work/references/codex-dispatch.md` — the `exec resume` flag sentence is policy rather than a closed-set claim: a resume passes only `--model`, `-c`, and `--disable`, and `--sandbox` and `-C` are rejected
- `docs/codex-dispatch-experiments.md` — a §Replication, 2026-09-24 section records the setup, results, the five non-replicated observations, and the confounds; §Model roles bullets gain their sample size where the series recorded one, and the replication result where the replication covered them; the sol/luna test-quality observation drops "only" and states that its sol/luna run count was not recorded, beside terra's six; the replication table gains a row with the per-run Claude implementer token counts (sonnet-high 142,926 / 151,973; opus-medium 105,224 / 107,062) backing `claude-effort-mechanism.md`'s ~147k / ~106k figures; §Transport records that CLI 0.156.1's `exec resume` accepts more flags than 0.144.4's while still rejecting `--sandbox` and `-C`; the GPT-6 transfer note no longer names the dropped Sol exclusion
- `docs/claude-effort-mechanism.md` — the no-opus-`low` reasoning states its MCPMark basis is GPT-5 against GPT-5-mini and that "sonnet at `medium` covers that cell" is an untested maintainer default, with the local `implement-opus-medium` versus `implement-sonnet-high` data point (n=2, one task); the Opus 5.5 material gains the medium/high/xhigh rung proxy (identical outcomes, n=2 per rung, one task, token and time per rung), with no routing change
- `docs/subagent-report-shape.md` — the opus verdict-first result is stated as one unedited run, and the haiku phrasing result as four positive-phrasing runs against one negative-phrasing run
- `docs/gpt-5-6-model-family.md` — Sol > Terra > Luna is labeled as OpenAI's positioning; the Sol safeguard basis records that the replication saw no friction and that the Sol exclusion was dropped while the safeguard risk remains untested
- `README.md` — the no-opus-`low` sentence names it a maintainer default untested on Claude; the `docs/codex-dispatch-experiments.md` entry mentions the replication; the `docs/subagent-report-shape.md` entry states the haiku result as its one-run-versus-four-run sample instead of a trait
- `CLAUDE.md` — a maintenance rule: per-model capability statements in `docs/` carry their sample size and conditions, `references/` and `SKILL.md` phrase per-model behavior as working defaults, and a rule resting on one run is re-checked before it is tightened
- `skills/orchestrating-subagent-work/references/model-routing.md` — the `routing.additions` append-only rule gives its reason as the rows being the plugin's defaults, each with a recorded basis in the plugin's docs, instead of claiming the rows carry the plugin's evidence base; the append-only rule itself is unchanged
- `docs/codex-dispatch-experiments.md` — a §Routing-table basis (codex rows) section gives each codex row of the routing table, and each closest-profile fallback, its basis kind (vendor positioning, cost, local observation with its n, or maintainer judgment), the evidence behind it, and what would change it; rows resting on the original single runs state what the replication showed; §Replication and the replication clauses in §Model roles state counts instead of ranking words (the D7 label as 1 of 6 broad reviewers correct, valid-new findings per model with the zeros named, canary 6 of 6, fence and gate claims 12 of 12)
- `docs/claude-effort-mechanism.md` — a §Routing-table basis (claude rows) section gives each claude row of the routing table its rung and model, basis kind (Opus 5 vendor measurement, vendor guidance, local observation with its n, model-family diversity, cost, or maintainer judgment), the evidence behind it, and what would change it
- `CLAUDE.md` — the "Consult the evidence behind a directive" navigation row points at both routing-table basis sections
- `docs/codex-dispatch-experiments.md` — a §Stability subsection records six identical broad reviews each for gpt-5.6-sol, gpt-6-sol, and gpt-5.6-terra: key-item recall and labels are stable within each model (D7 over-rated in 17 of 18 runs, D6 over-rated by gpt-5.6-sol only), findings beyond the key vary 0 to 4 per run within one model and total 7, 5, and 0; §Model roles, §Replication, and the broad-review and optional-third-pass basis rows state what single runs and six runs can and cannot separate
- `docs/nested-subagent-delegation.md` — the haiku roster row cites the routing table's design reason (no decisions, so its output reaches one only through verification) instead of a trait, and states the trait claim was never measured

No named value, position, or extension-file format changed. Projects with an extension file need no action.

## [4.5.0] - 2026-09-23

Opus 5.5 shipped with a default reasoning effort of `medium`, not the `high` every other effort-capable Claude model defaults to — and Claude Code's `opus` alias resolves to `claude-opus-5-5` on 2.1.280, confirmed by `message.model` in this session's own subagent transcripts. The opus rung measurements this plugin's agent set is built on come from the Opus 5 system card and are unvalidated on Opus 5.5; Anthropic's own guidance states effort names are not calibrated the same way across the two models, with Opus 5.5 at `medium` matching or beating Opus 5 at `high` on coding evaluations. OpenAI released GPT-6 Sol and GPT-6 Luna on 2026-09-22; GPT-6 is `gpt-6-astra` / `gpt-6-sol` / `gpt-6-luna`, with no Terra, and GPT-5.6's own price table in `docs/gpt-5-6-model-family.md` had drifted from the pricing page.

### Changed

- `docs/claude-effort-mechanism.md` — the default-effort statement is now per-model (`high` on Opus 5, Sonnet 5, Fable 5.1; `medium` on Opus 5.5), records the `opus` alias's resolution to `claude-opus-5-5` on Claude Code 2.1.280, and marks the Opus 5 system-card rung measurements as unvalidated on Opus 5.5, quoting Anthropic's medium-matches-high finding; the `max`-ships-on-nothing reasoning gains Opus 5.5's higher per-turn thinking at a given rung and two independent token-volume measurements; the sources list gains the Opus 5.5 doc URLs; a dated 2026-09-23 paragraph records the vendor's Opus 5.5 safeguard-refusal statements on biology and cybersecurity and the migration guide's broader-classifier-set statement, plus three anecdotal Reddit refusal reports for the same period
- `agents/implement-opus-high.md`, `agents/implement-opus-medium.md`, `agents/investigate-opus-medium.md` — the description no longer claims a "model default" or "measured highest" rung; they now read "high depth" and "medium depth", matching the sonnet definitions' wording
- `skills/orchestrating-subagent-work/SKILL.md` — the worker-family sentence states that opus definitions resolve to Opus 5.5, a later Claude 5 release whose effort names are not calibrated like Opus 5's
- `skills/orchestrating-subagent-work/references/model-routing.md` — the routing rules gain a bullet: a safeguard refusal from a claude worker is off-profile output that re-routes the checkpoint to the table's codex actor for that scope type, to a different claude model, or back to the session itself, and security code review is not excluded from opus since the classifiers exclude source-code vulnerability finding from the cybersecurity refusal category, though they can decline life-sciences biology work
- `README.md` — the Opus-rung-sensitivity sentence notes the measurement is Opus 5's and is unvalidated on Opus 5.5
- `docs/gpt-5-6-model-family.md` — a dated note records the 2026-09-22 GPT-6 Sol/Luna release, the GPT-6 tier lineup and pricing, and the Codex-side "remain available during the rollout" statement and starting efforts; the GPT-5.6 price table is corrected to the pricing page's current values ($4/$20 sol, $2/$12 terra, $0.20/$1.20 luna) and notes Sol's promotional-pricing end date; the sources list gains the GPT-6 model-page and Codex-docs URLs, plus the Codex changelog (https://learn.chatgpt.com/docs/changelog) and GitHub changelog (https://github.blog/changelog/2026-09-22-openais-gpt-6-sol-and-gpt-6-luna-now-available/) entries sourcing the 2026-09-22 release date. The routing table's codex rows are unchanged by intent: GPT-6 tiers do not map onto the GPT-5.6 rows by name, and re-validating the routing table against GPT-6 is pending work, not a decision to skip
- `docs/codex-dispatch-experiments.md` — a line in Named confounds states every result is GPT-5.6 at the stated effort on Codex CLI 0.144.4 and does not transfer to GPT-6 by tier name

No named value, position, or extension-file format changed. Projects with an extension file need no action.

## [4.4.2] - 2026-09-22

Re-running the built-in agent duty capture on Claude Code 2.1.278 returned refusals rather than duty text. The capture prompt asked for everything after the tool-schema section, beginning at a boundary sentence that no built-in type's prompt contains any more: the instruction prose now precedes the tool schemas, and each type opens with its own persona line. Two of four captures declined on that ground rather than fabricate the slice they were told to quote, which is the response this document wants. The prompt now names the slice by position instead.

No definition in `agents/` changes. `Explore` and `Plan` state the same duties they stated before, and `general-purpose`'s only change is an explicit report expectation that is weaker than the per-duty report contracts the definitions already carry. Re-capturing undercut one claim in the effort documentation instead: a haiku probe returned a prose block matching sonnet's, with no `thinking_mode` tag, no `max_thinking_length` budget, and no depth directive on any model. Haiku's exclusion from the effort parameter is unaffected, resting as it does on the API rejecting the parameter rather than on any injected instruction.

### Changed

- `docs/builtin-agent-duty-capture.md` — the capture prompt asks for the instruction prose block by position rather than by a boundary sentence, and records the three opening lines as captured; a refusal naming a mismatched opening sentence is documented as the signal to re-ask with the marker gone; §What to exclude gains the SDK identity line and the report-delivery contract, and states which `Notes:` bullets are harness convention; §What varies by model drops the haiku-only depth directive; the duties table gains `general-purpose`'s report expectation and its narrowed re-delegation rule; update mode step 5 updates the table whenever the captured duty text moves, not only when a definition does
- `docs/claude-effort-mechanism.md` — the paragraph claiming haiku receives depth instructions the other models do not is removed, no 2.1.278 capture carrying one on any model
- `CLAUDE.md` — the navigation row for the capture document no longer names a boundary marker

`agents/` is untouched. No named value, position, or extension-file format changed. Projects with an extension file need no action.

## [4.4.1] - 2026-09-22

Nested delegation directed a dispatched worker to spawn "an explicit model," never naming one of the plugin's own leaf-duty definitions. A worker's `Agent` call therefore left `subagent_type` at its own default and never reached `search-haiku`, `investigate-haiku`, `investigate-sonnet-low`, or `investigate-sonnet-medium` — nested delegation ran, but always on a built-in type, not the plugin's roster. Claude Code's own internal type declarations (`mods/types/claude-code.d.ts`'s `AgentSpawnInput`/`AgentSpec`, mirrored in the published `@anthropic-ai/claude-agent-sdk` `.d.ts`) show a plugin's named agent resolves through `subagentType` exactly like a built-in, so nothing on the platform side forced the fallback.

### Fixed

- `skills/orchestrating-subagent-work/references/worker-prompts.md` — the "Delegating" nested-subagent directive now names the plugin's own leaf-duty definition per purpose, read off `model-routing.md`'s routing table, instead of a bare model tier
- `docs/nested-subagent-delegation.md` — the "Model explicitness" invariant is replaced by "Definition-named spawn": a nested spawn selects a rung by selecting the definition that carries it, since that definition's static `effort` field binds the same way a top-level dispatch's does

### Changed

- `README.md` — follows

No named value, position, or extension-file format changed. Projects with an extension file need no action.

## [4.4.0] - 2026-08-31

Workers were returning reports that read as if nothing had come back. A 25-run experiment found the tools intact and every spawn delivering, and located the defect in report shape instead. A sonnet checker on a short claim writes before the check has settled, so a verdict placed first gets revised mid-message — a caller reading the opening gets the wrong answer. The verdict now comes after the evidence, as one closing line, which held across four runs where the shipped wording flipped in one of three. Haiku ignores a shape rule phrased as what to avoid: "no preamble" changed nothing, while naming the first token to emit produced bare output in four runs. Opus keeps its verdict-first shape, having shown no flip. Every definition now names its final message as the report, and the reference gains the block table that non-review, non-implementer dispatches never had. The runs are recorded in `docs/subagent-report-shape.md`.

### Changed

- `agents/investigate-sonnet-high.md` — Output names the final message as the report and ends it with one `Verdict: <word>` line, placed after the evidence
- `agents/search-haiku.md`, `agents/gate-run-haiku.md`, `agents/investigate-haiku.md` — Output names the final message as the report and states the first thing it emits
- `agents/investigate-{sonnet-low,sonnet-medium,opus-medium,opus-high,opus-xhigh}.md`, `agents/design-opus-xhigh.md` — Output names the final message as the report
- `skills/orchestrating-subagent-work/references/worker-prompts.md` — new §Single-worker prompt blocks (CTX, OPS, TASK, OUT) for verification, lookup, deep-read, search, gate-run, and design dispatches; §Nested subagents drops its design-dispatch exception, since those dispatches now have an OPS block
- `skills/orchestrating-subagent-work/SKILL.md` — the named-worker send contract points at OUT for every non-implementer dispatch
- `README.md` and `CLAUDE.md` — follow

### Added

- `docs/subagent-report-shape.md` — the 25 runs, the per-rung failures, and the limits of the sample

No named value, position, or extension-file format changed. Projects with an extension file need no action.

## [4.3.0] - 2026-08-31

Claude Code now lets a subagent call the Agent tool, so a dispatched worker can spawn its own subagents. Ten definitions gain the tool — the five `implement-*` definitions, `investigate-sonnet-high`, the three `investigate-opus-*` rungs, and `design-opus-xhigh` — because their contracts contain delegable legwork: locating call sites, sweeping conventions, answering closed side-questions, reading one bounded source. The five others keep the ban: the haiku duties run on decision-free instructions and spawning is a decision, `investigate-sonnet-low` must not widen a fixed scope, and `investigate-sonnet-medium` exists to read its source itself. Nested delegation is opt-in per dispatch and always explicit: the strategy declares it per checkpoint — on only when the user asked for it in the conversation or the checkpoint's scope makes the delegable legwork plain — and every subagent dispatch carries one of two directives, with "Spawn no subagents." as the default form. A spawned subagent is read-only, is part of the worker that spawned it, and never serves as the independent confirmer. The reasoning is recorded in `docs/nested-subagent-delegation.md`.

### Changed

- `agents/implement-{sonnet-medium,sonnet-high,opus-medium,opus-high,opus-xhigh}.md`, `agents/investigate-{sonnet-high,opus-medium,opus-high,opus-xhigh}.md`, `agents/design-opus-xhigh.md` — `Agent` removed from `disallowedTools`; Boundaries gains the dispatch-directed spawning rule (spawn only as directed, spawned subagents read-only/gathering-only, verdict and writes stay with the worker)
- `skills/orchestrating-subagent-work/references/worker-prompts.md` — OPS (review) and FENCE (implementer) carry the nested-subagent directive for subagent actors, and a design dispatch carries it among its operational constraints; new §Nested subagents defines the two directive forms
- `skills/orchestrating-subagent-work/SKILL.md` — the strategy declares nested delegation per checkpoint with its reason; the dispatch node attaches the directive with spawn-none as the absent-declaration form
- `skills/orchestrating-subagent-work/references/model-routing.md` — nested-delegation routing rule carrying the eligible-definition roster (read at strategy time): a worker's spawned subagent never confirms and relaxes no verification requirement
- `README.md` and `CLAUDE.md` — follow

### Added

- `docs/nested-subagent-delegation.md` — the roster and its per-duty reasoning, marked as judgement rather than measurement

No named value, position, or extension-file format changed. Projects with an extension file need no action.

## [4.2.0] - 2026-08-21

A handoff composed from session recall can cite referents its sources do not hold. The extension contract gains a worked example guarding against that at the compose loop, for projects whose receiving sessions read authoritative persistent artifacts end to end.

### Added

- `EXTENSION.md` — worked example "Guarding Handoff Referents at Compose": a `Post-Compose` verify-or-mark section for `orchestrating-session-work.md` (verify every cited referent against its source or mark it unverified; cite required-reading facts by section instead of restating; never re-type enumerated sets; label sourceless connective claims as author premises), with the worker-side counterpart as a `project.conduct_rules` entry

No named value, position, or extension-file format changed. Projects with an extension file need no action.

## [4.1.0] - 2026-08-21

Implementer reports are now two-tier. The full report — per-fix evidence, verbatim gate tails, quotes, diffs — goes to a dispatch-named file outside the repository; the final message carries only the verdict (per-item status, files touched, deviations, the honest not-verified list, and the report file path), bounded at 2,000 characters. Inline reports occupied the orchestrating session's context for the rest of the task — about 317k characters over 32 reports in one measured session — while their evidence serves the independent confirmer, which now receives the producer's report file path as required reading. The orchestrator adjudicates on the verdict and reads a report file only on a deviation trigger or dispute. Review dispatches and `investigate-haiku` (no write tool) stay inline.

### Changed

- `skills/orchestrating-subagent-work/references/worker-prompts.md` — REPORT states the two-tier contract with the bound; FENCE and the new `Report files` section carve out the dispatch's report file and fix its location convention
- `skills/orchestrating-subagent-work/SKILL.md` — dispatches name the report file; the read rule (deviation or dispute only); the write fences carve out the report file; a deviation trigger for a report file missing or empty when its verdict arrives; the delivered artifact is consistently named `final message`, and the named-worker send instruction maps REPORT/OUT per dispatch type
- `agents/implement-{sonnet-medium,sonnet-high,opus-medium,opus-high,opus-xhigh}.md` — the evidence tier moves to the report file, the verdict stays the final message with each rung's flags, and the file-list fence names the report file as the one write allowed outside it; the numeric bound stays in `worker-prompts.md` only
- `README.md` and `CLAUDE.md` — follow the two-tier contract

No named value, position, or extension-file format changed. Projects with an extension file need no action.

## [4.0.0] - 2026-08-11

The plugin is renamed from `subagent-orchestrator` to `work-orchestrator` and gains a second delegation surface: sibling Claude Code sessions. A sibling session is a full session with its own rules, memory, plugins, and skills — the only thing it lacks is the distributing conversation's context — and handing it work is a different discipline from dispatching a stateless worker. The new `orchestrating-session-work` skill pins that discipline down: sessions are enumerated before the first dispatch, every dispatch message carries three structural blocks (SIBLING, SKILL, REPORT), and closure is an explicit stand-down message rather than silence. The rename exists because the old name described one of the two surfaces.

This directory is a copy of `plugins/subagent-orchestrator/`, which remains in the marketplace frozen and deprecated. There is no migration tooling: the extension path moves to `.claude/extensions/work-orchestrator/`, the delivery hook reads only the new path, and a project moves its extension file by hand (or re-runs the setup plugin).

### Added

- `skills/orchestrating-session-work/` — the session-distribution workflow: session enumeration with the `Name [ref]` first-contact requirement and the two send-failure recoveries, topology resolution with per-tree write ownership, strategy-before-dispatch, handoff composition through `llm-author:writing-handoff-prompts` wrapped in the three mandatory blocks, a deviation loop with session-specific triggers, and explicit stand-down closure. Extendable at `Strategy`, `Compose`, `Dispatch`, `Adapt`, and `Report`; session enumeration, the mandatory blocks, and the deviation check are fenced
- `skills/orchestrating-session-work/references/sessions-vs-subagents.md` — the sibling-session vs dispatched-worker contrast table, addressing mechanics, envelope-based traffic classification, and the three failure modes the skill prevents
- Named values `sessions.topology` (roles, duties, message flow, write ownership; conversational statements override it) and `sessions.additional_triggers` (append-only deviation triggers)
- BATS coverage for the second skill's extension delivery and cross-skill isolation

### Changed

- Plugin name: `subagent-orchestrator` → `work-orchestrator`; every internal citation, the extension directory, and the test directory follow
- `skills/orchestrating-subagent-work/SKILL.md` — the description triggers on the shape of the work (substantial implementation or review work, including when it arrives as an assignment message from another session) rather than on an already-made decision to dispatch workers, and the body carries a scope cross-pointer to `orchestrating-session-work`
- `hooks/scripts/inject-extension.sh` — resolves the invoked skill to its own extension file under `.claude/extensions/work-orchestrator/`, one file per skill; gating and envelope semantics are unchanged. `hooks/hooks.json`'s description states the two-skill contract
- `EXTENSION.md` — the worked topology example pins each writing role to its own tree, the `project.review_lenses` default matches its consumption site in `worker-prompts.md`, and the protected-paths note scopes the orchestrator's sole-writer status around explicitly fenced worker write scopes (the latter two correcting text inherited from the pre-rename tree)
- `EXTENSION.md` — restructured into one section per skill; the owner/implementer/reviewer topology is the worked example for `sessions.topology`

## [3.2.1] - 2026-08-06


The flag set passed to every codex invocation was closed only as the default of a configuration value — the `codex.extra_config` bullet stated `none — the flags above only` as its default rather than the invocation itself carrying the closure. That let a dispatch add an unauthorized flag and record it as a note instead of a deviation: `-c mcp_servers='{}'` was added on the belief that MCP transport failures would otherwise kill `codex exec`, and a single control invocation at codex-cli 0.146.1 with MCP servers configured completed cleanly without it, so the flag was unnecessary in that one run.

A second defect surfaced in the same bullet: it closed the flag set over "every invocation," but `codex exec resume` in the same file's `Re-validation loop` section passes none of `-m`, `--sandbox`, or `-C`, and that section already states plainly what `exec resume` accepts. The closure was true of a fresh dispatch and false of a resume, in one sentence claiming both — a latent inconsistency predating this change, since the previous wording required a workdir and model flag of every invocation while the documented resume command passed neither.

### Changed

- `skills/orchestrating-subagent-work/references/codex-dispatch.md` — the `Invocation hygiene` bullet listing the flags now states the closure on the invocation itself: exactly the listed flags plus whatever `codex.extra_config` assigns and nothing else, with an environment appearing to need another flag registered as `codex.extra_config` or announced as a deviation before dispatch, never added silently at dispatch time. The bullet's closed set is scoped to a fresh `codex exec` dispatch and points to `Re-validation loop` for the resume form; the `exec resume` accept-list already stated there — `--model`, `--config` (`-c`), and `--disable` — is now phrased as that form's own closed set rather than a plain description

## [3.2.0] - 2026-08-06

A dispatched worker can finish its work, write a complete report as its final text, and deliver nothing — and the orchestrator sees only that the worker went idle. Five dispatches of `gate-run-haiku` on the same small task, varying whether the spawn carried a name and, among the named runs, whether the REPORT block contracted a send, separated the cases. An unnamed spawn's report reaches the dispatcher on its own, synchronously and in the background alike. A named spawn becomes an addressable teammate whose plain final text reaches nobody; two named workers each produced a full report as final text and delivered none of it, and a follow-up poke reading "Report." made each regenerate the report as text and still not send it. A named spawn whose REPORT block named the send as its final action delivered on the first pass. So the skill now says: spawn without a name, and when a name is genuinely needed, contract the send.

Two consequences worth stating. The message-sending tool is not loaded by default — the worker that did deliver had to look up its schema before it could call it — so a worker can believe it reported when nothing left it, and its claim to have reported is not the report. And an undelivered report is recoverable: the worker's transcript persists under `~/.claude/projects/<project-slug>/<session-id>/subagents/`, but only its final assistant block is worth extracting, since reading one whole would spend more context than the dispatch saved. The evidence, its per-run results, and its limits are in `docs/subagent-delivery-mechanism.md`.

### Added

- `docs/subagent-delivery-mechanism.md` — the three dispatch shapes and which of them deliver, the per-run results, the sending tool needing to be loaded before it can be called, the deduction — not an observed run — that a no-tool worker's report could only have arrived via the automatic path, the idle signal's summary field as a positive delivery indicator, and the limits of a five-run single-definition experiment

### Changed

- `skills/orchestrating-subagent-work/SKILL.md` — the subagent-spawn bullet in `Execute next strategy step` now directs spawning without a name, contracts the send inside the REPORT block for the named case, gives the final-assistant-block recovery path for a report that never arrived, and states that a claim to have sent a report is not the report
- `skills/orchestrating-subagent-work/SKILL.md` — the deviation trigger list adds a worker finishing without its report arriving, alongside the existing empty-output trigger that only covered a worker returning the wrong thing
- `README.md` and `CLAUDE.md` — a spawn name is named as the second dispatch-time argument that fails silently: `effort` is accepted and discarded without an error, and a spawn name changes where the report goes without an error, and the navigation table routes to the new evidence file

No named value, position, or extension-file format changed. Projects with an extension file need no action.

## [3.1.0] - 2026-08-05

Worker prompts were phrased for one audience and dispatched to three. A codex worker reads everything it will ever know from its dispatch prompt; a claude worker arrives carrying its agent definition, and the two families respond to opposite tuning. So the rules are now derived rather than encoded: a node between the strategy and the first dispatch invokes `llm-author:prompt-engineering` in Ruleset mode for the families the strategy assigned, once per task, and the ruleset is re-read before each prompt is built. Blocks and content are unchanged; only wording adapts.

Three requirements the plugin states itself, because none follows from a prompting guide. The lever order is inverted between families — Claude actors get the rung set first; GPT-5.6 actors get the prompt checked for a missing success criterion, dependency rule, tool-routing rule, or verification loop before the rung rises (`docs/claude-effort-mechanism.md` §Cross-vendor note). Leanness means deduplication, not block removal: OpenAI reports leaner system prompts scoring roughly 10–15% better at 41–66% fewer tokens, directional internal eval runs rather than a benchmark, and this plugin's FENCE-block ablation cut a two-fix implementer run from 405k to 186–192k tokens (`docs/codex-dispatch-experiments.md`). Verification duties survive the ruleset, since the Claude 5 guidance to strip verification scaffolding is scoped to Opus 5.

Mapping haiku definitions to the Claude 4 generation is this repository's judgement, not a citation: Anthropic publishes no Haiku 4.5 prompting page, and its general best-practices page lists the model with no generation carve-out.

### Added

- `skills/orchestrating-subagent-work/SKILL.md` — the `Derive worker-prompt rules for the assigned families` node, in the digraph between `Build task strategy in conversation` and `Execute next strategy step`. It states the families in play, the dispatch path per family (a piped string for codex, a subagent spawn for claude — neither takes API parameters), and the two artifact types the plugin authors, so the skill resolves its three inputs without stopping to ask. The ruleset lands in a non-permanent file outside the repository: never committed, never under a project path, never reused across tasks
- `allowed-tools: Skill(llm-author:prompt-engineering)` in the skill frontmatter, and `dependencies: ["llm-author"]` in the manifest, matching how `commit-message-writer`, `project-communication`, and `software-writer` declare `human-author`

### Changed

- `skills/orchestrating-subagent-work/SKILL.md` — `Execute next strategy step` reads the ruleset file before building each worker prompt and phrases it for the family the checkpoint's actor belongs to
- `skills/orchestrating-subagent-work/references/worker-prompts.md` — the opening paragraph no longer claims a codex worker and a subagent get the same prompt. They get the same blocks and the same content; the phrasing adapts, and the ruleset is named as where the adaptation comes from

The derivation node carries no position name and no named value configures it. The position table stays at five entries, the recognized-values table at eleven, and project-specific prompt content still reaches workers through the named values `worker-prompts.md` already cites. Projects with an extension file need no action.

## [3.0.0] - 2026-08-04

The routing table assigned every claude checkpoint an effort of `—`, because there was no way to give a subagent one. Testing showed why: the Agent tool accepts an `effort` argument and silently discards it. Six sonnet dispatches, three declaring `low` and three declaring `max`, returned byte-identical answers to an eight-problem battery, with the `low` runs averaging *more* tokens (78.1k against 74.4k) and longer wall-clock (241s against 207s); `effort: "banana"` was accepted without complaint; and `CLAUDE_EFFORT` read the session's `xhigh` inside both. Reasoning effort binds in one place only — an agent definition — so the plugin now ships them.

This is a workaround for open Claude Code issues, not a design preference. If per-spawn effort lands upstream, most of `agents/` becomes unnecessary.

### Added

- `agents/` — 15 definitions across four duties and three models, each pinning a model and a reasoning effort. `search-haiku`, `investigate-haiku`, `gate-run-haiku`; `investigate-sonnet-{low,medium,high}`, `implement-sonnet-{medium,high}`; `investigate-opus-{medium,high,xhigh}`, `implement-opus-{medium,high,xhigh}`, `design-opus-xhigh`. Names state model and rung because neither is settable at dispatch. Read-only duties enforce that with `disallowedTools` rather than with a prohibition paragraph, and every definition blocks re-delegation
- `docs/claude-effort-mechanism.md` — where effort binds and where it silently does not, the spawn-argument experiment with its sample sizes and its limits, haiku's unconditional exclusion from the parameter and the `thinking_mode` directives it receives instead, and the per-rung measurements behind each choice: Opus 5's 19-point spread across the ladder with its coding peak at `medium`, sonnet's documented under-thinking risk at `low`, and the evidence that a stronger model at a lower rung beats a weaker model at a higher one
- `docs/builtin-agent-duty-capture.md` — how the duties were derived from Claude Code's built-in agent types, the capture prompt and its boundary marker, the harness-injected content to exclude, the per-model check (duty prose is byte-identical between sonnet and opus; haiku recites unreliably), and the update procedure for a Claude Code upgrade

### Changed

- `skills/orchestrating-subagent-work/references/model-routing.md` — every claude row names an agent definition and its rung instead of `—`; new rows for self-contained substantial batches, cross-file fix batches, mechanism-reworking batches, escalated verification, root-cause reads, and source contradictions; the escalation criterion is now stated (skipped scope or stopped early needs a higher rung, had everything and still got it wrong needs a stronger model); `max` is documented as deliberately unrouted; `routing.effort_defaults` resolves to an invocation flag on codex checkpoints and to a definition selection on claude ones; where a substantial self-contained batch matches both the codex and the opus implementer row, that pair is named as one discretionary choice `routing.codex_bias` arbitrates, with the strategy declaring which side it took
- `skills/orchestrating-subagent-work/SKILL.md` — the description is a contract rather than a trigger list, stating what the skill takes, returns, can do, and refuses; the dispatch node routes to the named definition instead of spawning with an explicit model, and forbids setting an effort on the spawn
- `EXTENSION.md` — `routing.effort_defaults` documents its two resolutions, and that a rung no shipped definition carries cannot be honored; the `routing.additions` example names a shipped definition as its claude actor rather than a bare model, since a project cannot pair a model with a rung directly
- `README.md` and `CLAUDE.md` — the plugin states plainly that it is opinionated and partly grounded in one maintainer's experience; the false "no agents" claim is corrected; agent-authoring rules are recorded (contract descriptions, no roles, no worked examples, standing content in the definition and specific content in the dispatch prompt)

### Breaking

- A claude checkpoint is no longer dispatched by naming a model. It routes to an agent definition, which requires a Claude Code restart after install or update before it resolves
- Projects assigning `routing.effort_defaults` for a claude checkpoint type now select among shipped definitions. An assignment naming a rung none of them carries is reported rather than approximated
- No extension-file format, position name, or other named value changed. Projects with an extension file need no action beyond the restart

## [2.2.0] - 2026-08-03

Adds `routing.codex_bias`, the eleventh recognized named value: an override-shaped codex/claude calibration read at the strategy node. It accepts `codex-heavy`, `claude-lean`, or `codex-less`; unset preserves current behavior. Cross-family independence bounds every bias, and `codex-less` routes through the existing consent gate. The digraph adds that route, and the consent-question halt wording now also covers dropping the bias.

## [2.1.0] - 2026-07-26

The prompt-block protocols were reachable only through a file named for codex, so the branch that dispatches a subagent never opened them. 2.0.0 fixed the pointer; this release fixes the placement.

### Added

- `skills/orchestrating-subagent-work/references/worker-prompts.md` — the review and implementer prompt-block protocols, extension-content propagation into worker prompts, and the trust boundaries on worker output, all moved here from `codex-dispatch.md` and stated worker-generally

### Changed

- `skills/orchestrating-subagent-work/SKILL.md` — the dispatch node reads `references/worker-prompts.md` before the first dispatch of any checkpoint, ahead of the actor-specific bullets, so the blocks no longer hang off the codex branch
- `skills/orchestrating-subagent-work/references/codex-dispatch.md` — reduced to codex mechanics (invocation hygiene, the `exec resume` loop) and gains the codex-less re-validation rule the resume loop previously left implicit
- Trust boundaries and the GATES row are stated per worker rather than per codex run: a gate claim is non-final whatever produced it, the sandbox is named as the codex case rather than the rule, and diff review covers every worker-written change

No named value, position, or extension-file format changed. Projects with an extension file need no action.

## [2.0.0] - 2026-07-26

Adds the project extension surface, modeled on the one `software-writer` 2.x ships. The mechanisms are the same — workflow positions plus named configuration values, delivered by plugin-owned hooks — with two adaptations the orchestration workflow forces: positions are keyed by node name rather than step number, because the workflow is cyclic and a linear step number would misdescribe it; and named values that feed worker prompts are inlined verbatim at dispatch, because workers are stateless and inherit nothing from the session.

### Added

- `EXTENSION.md` — the contract: extension file layout, delivery envelope, both mechanisms, the non-extendable surface, reference-like extensions, the recognized-values table, and worked examples for registering gates and a project checkpoint type
- `hooks/hooks.json`, `hooks/scripts/inject-extension.sh` — Claude Code delivery of `.claude/extensions/work-orchestrator/orchestrating-subagent-work.md` on `PostToolUse` (matcher `Skill`) and `UserPromptSubmit`, wrapped in a `<project_extension>` envelope; silent for every other skill, prompt, and project
- Ten recognized named values: `project.gates`, `project.protected_paths`, `project.banned_commands`, `project.skill_files`, `project.conduct_rules`, `project.review_lenses`, `codex.extra_config`, `routing.additions`, `routing.effort_defaults`, `deviation.additional_triggers`
- Five workflow positions — `Preflight`, `Strategy`, `Dispatch`, `Adapt`, `Report` — each with a `Pre-` and `Post-` form
- `plugin-tests/work-orchestrator/inject_extension.bats` — gating, delivery, non-Claude-host, and failure coverage for the delivery script

### Changed

- `skills/orchestrating-subagent-work/SKILL.md` — new `## Workflow` section declaring both extension mechanisms and the position table, with node sections demoted to `###` beneath it; the deviation node cites `deviation.additional_triggers`
- `skills/orchestrating-subagent-work/references/codex-dispatch.md` — new §Extension content in worker prompts fixing propagation (values inlined verbatim into the citing block; cited paths travel as SKILLS required reading); GATES, FENCE, SKILLS, RULES, and LENS rows cite their named values with inline defaults; invocation hygiene cites `codex.extra_config`
- `skills/orchestrating-subagent-work/references/model-routing.md` — routing table cites `routing.additions`, effort ladder cites `routing.effort_defaults`

The consent gate, the deviation check, the halt state, the verification shape, and dual-confirmation closure are deliberately fenced: none carries a position name, and the only named value reaching any of them is `deviation.additional_triggers`, which appends triggers and cannot remove one. The verification shape and dual-confirmation closure have no named value at all.

## [1.0.0] - 2026-07-17

Initial release. The skill's directives derive from two evidence legs, both distilled into `docs/`: a private, instrumented 17-run codex experiment series (review and implementer runs across all three GPT-5.6 models against a known defect state, prompt-block ablations, and a resume-loop validation — single-run cells, all at effort `max`, so directional rather than proven) and an adversarially verified deep-research pass over the official GPT-5.6 and Codex CLI documentation (2026-07-15; 23 of 24 top claims survived three refute-votes each).

### Added

- `skills/orchestrating-subagent-work/SKILL.md` — orchestration workflow (codex pre-flight, codex-less consent gate, strategy-before-dispatch, deviation-and-adaptation loop, dual-confirmation closure), pinned by a digraph
- `skills/orchestrating-subagent-work/references/model-routing.md` — checkpoint-to-actor routing table across `gpt-5.6-sol`/`terra`/`luna` and sonnet/haiku subagents, verification shape, effort ladder, severity-label calibration, codex-less substitutions
- `skills/orchestrating-subagent-work/references/codex-dispatch.md` — CLI-only invocation hygiene, review and implementer prompt-block protocols, the `codex exec resume` re-validation loop, trust boundaries
- `docs/codex-dispatch-experiments.md` — distilled local experiment findings (transport, model roles, prompt-block ablations, spec-writing lessons, cost, named confounds)
- `docs/gpt-5-6-model-family.md` — external research on tier design intent, pricing, effort guidance, and Codex CLI configuration, with sources
