@README.md

## Compatibility Contract

This plugin must remain compatible with Claude Code and pi.

- Claude Code uses `.claude-plugin/plugin.json` and dispatches the agent as `human-author:ai-slop-writing-fixer`.
- pi uses `package.json`, published to npm as `@it-bens-ai/human-author`. The pi-subagents extension loads the agent from the `pi.subagents.agents` entry and dispatches it as `ai-slop-writing-fixer`. The `files` list decides what the package ships: `agents/`, `README.md`, `CHANGELOG.md`, and `LICENSE`.
- Keep `"extensions": []` in the `pi` key. pi loads a local-path package that declares no `extensions`, `skills`, `prompts`, or `themes` as an extension, and startup fails.
- The agent's frontmatter `name` must not contain `:`. pi-subagents skips such a file.
- The agent sets no `model`. Its description tells the dispatching session to set a mid-tier model, so a new model release needs no change to the agent file. pi-subagents resolves an alias such as `sonnet` to the shortest available model ID that contains it, which can be an older model such as `claude-sonnet-5`.
- Keep `color`.

## Directory & File Structure

```
plugins/human-author/
├── README.md
├── CHANGELOG.md
├── AGENTS.md
├── CLAUDE.md
├── LICENSE
├── package.json
├── .claude-plugin/
│   └── plugin.json
└── agents/
    └── ai-slop-writing-fixer.md
```

## File Navigation

| When you need to... | Consult |
|---------------------|---------|
| Understand plugin purpose and usage | `README.md` |
| Modify the agent's rules, inputs, output contract, or scope guardrails | `agents/ai-slop-writing-fixer.md` |
| Update Claude Code plugin metadata | `.claude-plugin/plugin.json` |
| Update pi package metadata or the files the npm package ships | `package.json` |
| Update the license shipped in the npm package | `LICENSE` |
| Log a new release | `CHANGELOG.md` |

## Authoring Rules

1. **Agent ruleset is project-agnostic.** Examples in the agent body must not reference vendor-specific symbols, classes, or product names. Use generic identifiers (`Context`, `quantityStart`, "user profile", "payment") so the agent applies cleanly in any repository.
2. **No frequency budgets in the agent.** Counting and rate-limiting belong to the caller. The agent fixes violations; it does not police how many of each pattern the input had.
3. **Rule additions must come with a `Bad:` / `Better:` pair.** Rules without an example are interpreted unevenly across runs. If a rule cannot be illustrated with a short before/after, the rule is probably too abstract to keep.
4. **The self-check is load-bearing.** Every rule addition must pass the "second pass returns `no_changes: true`" test. If a corrected output can trigger the new rule, the rule and its replacement guidance need to be revised together.
