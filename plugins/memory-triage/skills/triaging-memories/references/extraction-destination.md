# Extraction destination line

Decide the destination class of an accepted extraction cluster by applying the tests in order. The first test that settles the destination ends the chain.

Destinations are tracked project surfaces for every contributor, whichever memory store the knowledge came from. Choose host-specific destination forms by the hosts the project uses, read from tracked state (`git ls-files`): Claude Code is in use when `CLAUDE.md` or `.claude/` is tracked; Codex when `AGENTS.md`, `AGENTS.override.md`, `.codex/` or `.agents/` is tracked. The target store's host is always in use. `.claude/rules/` and the Claude skill frontmatter fields (`user-invocable`, `paths`) exist only for Claude Code; in each directory Codex loads `AGENTS.override.md` when present, else `AGENTS.md`.

```dot
digraph extraction_destination {
    start [shape=doublecircle, label="extraction cluster"];
    enforce [shape=diamond, label="0. Enforceable\nby automation?"];
    automation [shape=doublecircle, label="enforcement site\n(lint, hook, schema, test)"];
    session [shape=diamond, label="1. Must load\nevery session?"];
    rules [shape=doublecircle, label="always-loaded\ninstruction surface"];
    class [shape=diamond, label="2. Nameable, recurring\ntask class?"];
    doc [shape=doublecircle, label="doc"];
    consumed [shape=diamond, label="3. Followed craft?"];
    split [shape=box, label="split the cluster:\nfollowed part and\nconsulted part"];
    owner [shape=diamond, label="4. Owning skill\nor extension?"];
    extend [shape=doublecircle, label="extend the owner"];
    home [shape=diamond, label="5. Working routed\ndoc home?"];
    gate [shape=diamond, label="6. Trigger +\nrecurrence?"];
    shape [shape=diamond, label="7. Dominant shape:\nordered run?"];
    workflow [shape=doublecircle, label="new workflow skill"];
    knowledge [shape=doublecircle, label="new knowledge skill"];

    start -> enforce;
    enforce -> automation [label="enforceable claims\nexit, per claim"];
    enforce -> session [label="remaining claims\n(or none enforceable)"];
    session -> rules [label="yes"];
    session -> class [label="no"];
    class -> doc [label="no"];
    class -> consumed [label="yes"];
    consumed -> doc [label="consulted:\nthe skill points\nat the doc"];
    consumed -> owner [label="followed"];
    consumed -> split [label="mixed"];
    split -> owner [label="followed part"];
    split -> doc [label="consulted part:\nthe skill points\nat the doc"];
    owner -> extend [label="yes"];
    owner -> home [label="no"];
    home -> doc [label="yes"];
    home -> gate [label="no"];
    gate -> doc [label="no"];
    gate -> shape [label="yes"];
    shape -> workflow [label="yes:\nordered run"];
    shape -> knowledge [label="no:\nheld body"];
}
```

## The four readable surfaces

The enforcement site (test 0) sits outside this table: it is machine-enforced, never read.

| Surface         | Read mode                 | Promise                                                                                                                            |
| --------------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Always-loaded instructions | auto-loaded every session, or every session touching matching paths when path-scoped | standing constraints the loading session obeys without an invocation           |
| Doc             | queried on demand         | consulted truths: each claim stands alone, one owner per fact, readable without loading anything else                              |
| Knowledge skill | invoked, then held        | the craft a performer follows for the whole task class: standing rules, traps with their mitigations, never discovered by failing. Background knowledge, not a meaningful slash action: invocation control set accordingly where the host supports it (`user-invocable: false` semantics) |
| Workflow skill  | invoked, then run         | a sequence: entry, steps, branches, terminal states. A meaningful direct ask: consider slash invocation                            |

Practical is a property of read mode, not of subject. Knowledge is practical when it is followed (obeyed from the start of a recurring task class, missing it fails the task rather than one decision), not when it contains verbs. The same sentence can be consulted knowledge in a doc and held craft in a skill.

## The tests

0. **Automation test.** This test runs per claim, not per cluster: each claim enforceable by a lint rule, hook, schema, or test leaves the chain for its enforcement site, with at most a one-line doc pointer; the cluster's remaining claims continue to test 1 together. Prose is for judgment calls, not for invariants a machine can hold.
1. **Session-load test.** Knowledge every session must obey regardless of task (it binds before any invocation could load it) goes to the tracked always-loaded instruction file that every host the project uses loads. When the hosts load different files (for example Codex loads `AGENTS.override.md` while Claude Code loads `CLAUDE.md` including `AGENTS.md`), the knowledge lands in one of them and the others get a routing pointer to it. A host-specific rules directory (`.claude/rules/`) is the terminal only when the project uses just that host or the knowledge concerns only that host. A single-host project takes that host's tracked surface. A rule in a Claude Code rules directory may be path-scoped (`paths` frontmatter); then the bar is every session touching matching files, not every session. Extraction candidates are project knowledge by contract, so the terminal is a tracked surface. A per-task fact never qualifies: auto-loaded context is the most expensive surface.
2. **Task-class test.** Name the task class the knowledge serves: _writing a database migration_, _reviewing API error handling_, _authoring an end-to-end test flow_. No nameable class → doc, whatever the practicality: there is no invocation to load it through.
3. **Consumption test.** Followed craft → skill side. Consulted facts → doc; a skill in the domain points at the doc rather than carrying the facts. A cluster mixing both splits: followed rules go to the skill side, consulted facts to the owning doc, the skill pointing at it. Bulk knowledge in a `SKILL.md` fails the extraction contract.
4. **Owner test.** An existing skill or project extension owns the task class → extend it. Never create a duplicate skill for an owned class.
5. **Home-today rule.** Practical knowledge whose existing home is a routed doc that works extends that doc. Converting a working doc procedure into a skill is a separate refactor, never an extraction side effect.
6. **Creation gate.** A new skill needs an invocation trigger the skill listing can carry (a recognizable user ask or a named step in an owning workflow) and a class that recurs often enough to amortize a body load per occurrence. "The user asks about X" is a doc read, not a trigger.
7. **Shape test.** Skill-side content that passes the creation gate is a workflow skill when its dominant shape is an ordered run (entry, steps, branches, a terminal) and a knowledge skill when it is a held body with no order among its parts. A checklist section does not make a knowledge skill a workflow.

Pointing direction is one-way: skills point at docs; docs never point at skills as a knowledge source. A doc must stay readable by a session that never invokes the skill.

Each destination class still requires the routing pointer the extraction contract demands. Enforcement site: the enforcement itself; the gate binds without any session loading anything, and the optional one-line doc pointer is for human discoverability, not routing. New skill: the invocation trigger from test 6. Always-loaded instruction surface: the auto-load itself for a host that loads the file; when the hosts load different files, a routing pointer in each file the other hosts load. Extend the owner: the owner's existing trigger or extension registration; confirm it still reaches the sessions the new content affects. Doc: a reference from a surface an affected session already loads (an AGENTS-chain entry, a parent doc's index line, or the pointer an owning skill carries); a doc reachable only by browsing has no pointer.
