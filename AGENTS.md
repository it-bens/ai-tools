@README.md

# Development Guide

## Required: Use Assistant Authoring Tools

For all plugin and skill development, consult the active assistant's matching authoring workflow before manually creating plugin structures.

### Claude Code

| Task | Tool |
|---|---|
| Create new plugin | `/create-plugin` command |
| Plugin structure guidance | `plugin-dev:plugin-structure` skill |
| Create/edit skills | `plugin-dev:skill-development` skill |
| Create agents | `plugin-dev:agent-development` skill |
| Create commands | `plugin-dev:command-development` skill |
| Create hooks | `plugin-dev:hook-development` skill |
| MCP integration | `plugin-dev:mcp-integration` skill |
| Validate plugin | `plugin-dev:plugin-validator` agent |
| Review skill quality | `plugin-dev:skill-reviewer` agent |

### Codex

| Task | Skill |
|---|---|
| Create or update a plugin and its marketplace entry | `plugin-creator` |
| Create or update a skill | `skill-creator` |
| Verify current Codex conventions | `openai-docs` |

For agents, commands, hooks, and MCP integrations, use a matching installed authoring workflow when one is available. Otherwise, verify the active host's current conventions and inspect the nearest compatible plugin before editing.

## Compatibility Contract

Plugins may support Claude Code, Codex, pi, or any combination. Claim support only when the plugin has the manifest, marketplace or registry entry, required runtime wiring, and documentation for that host.

| Host | Plugin manifest | Marketplace registry |
|---|---|---|
| Claude Code | `.claude-plugin/plugin.json` | `.claude-plugin/marketplace.json` |
| Codex | `.codex-plugin/plugin.json` | `.agents/plugins/marketplace.json` |
| pi | `package.json` | npm, as `@it-bens-ai/<plugin-name>` |

- Keep shared skills, scripts, hooks, and guidance host-neutral where behavior is shared.
- Keep host-specific manifests, wrappers, and setup instructions additive.
- Do not infer Codex compatibility from a plugin name or shared skill body. Use `✅` only when both the Codex manifest and marketplace entry exist, add a parenthesized note for Codex-specific prerequisites or behavior differences, and use `❌` otherwise.
- Use pi `✅` only when `plugins/<plugin-name>/package.json` exists, and `❌` otherwise.
- Publish to npm from this repository only plugins without maintained runtime code (skills and agents only). Never bundle one plugin's package into another's, because a bundled copy next to a standalone install loads every skill twice. A consumer tells its users to install the other package.

## Adding a New Plugin

1. Choose the hosts the plugin will support.
2. Create the plugin in `plugins/<plugin-name>/` with the active assistant's authoring workflow.
3. Add the manifest and marketplace entry for each supported host, following a current neighboring entry for that host's schema.
4. Keep shared implementation host-neutral and isolate unavoidable host-specific behavior.
5. Update the `README.md` plugin table, keep it alphabetized by plugin name, and set Codex and pi compatibility from the checked-in Codex manifest and marketplace entry and the checked-in `package.json`.

## Publishing to npm

`.github/workflows/npm-publish.yml` stages one plugin's package per tag. To release a plugin that has a `package.json`:

1. Bump the version in `package.json`, in each host manifest the plugin has, and in every skill's frontmatter `version`, and add the CHANGELOG entry.
2. Merge the release change to `main`.
3. Push the tag `<plugin-name>-v<version>` on a commit that is on `main`.

The workflow refuses a tagged commit that is not on `main`, then stages the `package.json` version on npm. It goes live after a maintainer approves it with 2FA (`npm stage approve <stage-id>` or the Staged Packages tab on npmjs.com).

Trusted publishing is configured in an existing package's settings on npmjs.com, so the first version of a new package is published by hand from `plugins/<plugin-name>/`. A version published by hand is skipped when its tag runs the workflow. Add the trusted publisher for `it-bens/ai-tools` with the workflow file `npm-publish.yml` shortly before pushing the next release tag: npm expires a trusted publisher configuration whose first publish does not succeed within 2 days.

## Claude Web Compatibility

Skills use `allowed-tools` in frontmatter to pre-approve tools in Claude Code — it auto-approves the listed tools for the invoking turn so Claude is not prompted, and does **not** restrict which tools are available (`disallowed-tools` is the field that removes tools). This field does not work in Claude Web.

To create Claude Web-compatible ZIPs that strip `allowed-tools`:

```bash
./build-skill-for-web.sh ./plugins/<plugin>/skills/<skill>
```

## Directory Purposes

| Path | Purpose |
|---|---|
| `AGENTS.md` | Shared project guidance for Codex and Claude Code |
| `AGENTS.override.md` | Codex project override that instructs reading `AGENTS.md` before project-specific additions |
| `CLAUDE.md` | Claude Code wrapper that inlines `AGENTS.md` |
| `plugins/` | Plugin implementations (skills, agents, commands, hooks, and MCP servers) |
| `plugin-tests/` | BATS tests for hook scripts |
| `.agents/plugins/marketplace.json` | Codex marketplace registry |
| `.claude-plugin/marketplace.json` | Claude Code marketplace registry |
| `.github/scripts/setup-bats.sh` | BATS test framework setup |
| `.github/workflows/npm-publish.yml` | Stages a plugin's npm package when its `<plugin-name>-v<version>` tag is pushed |
| `build-skill-for-web.sh` | Creates Claude Web ZIPs |
