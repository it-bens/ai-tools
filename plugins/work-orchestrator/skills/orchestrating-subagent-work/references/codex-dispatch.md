# Codex dispatch

Codex-specific invocation mechanics. The prompt blocks a codex worker receives are worker-shaped, not codex-shaped, and live in `worker-prompts.md`; read that file for what goes into the prompt and this one for how the process is invoked.

## Invocation hygiene

- CLI only: `codex exec` (and `codex exec resume` for re-validation). Never an MCP transport.
- Codex dispatches run sequentially — never two codex processes against the working tree at once. Read-only claude subagents may run in parallel with a background codex run.
- A fresh `codex exec` dispatch passes exactly: `-m <model>`, `-c model_reasoning_effort=<effort>`, `-c approval_policy=never`, `--sandbox read-only` (reviews and other non-implementers) or `--sandbox workspace-write` (implementers), `--disable memories` on review dispatches and every other non-implementer dispatch (implementer dispatches omit it, the one exception to the next sentence), `-C <repo root>` — nothing else. Never rely on `~/.codex/config.toml` defaults. An environment that appears to need another flag gets the addition announced as a deviation before dispatch — never added silently at dispatch time. `codex exec resume` closes over a different set, stated in `## Re-validation loop` below.
- The prompt is a file piped on stdin.
- Never instruct codex to avoid running shell commands — its file reads are shell commands.

## Re-validation resume mechanics

The re-validation loop itself is in `revalidation-loop.md`. Resume the same codex review session once per fix round instead of dispatching a fresh review; when the review checkpoint merged several codex reviewers' outputs, resume each reviewer's session for its own findings.

```
codex exec resume <session-id> -c approval_policy=never \
  -c sandbox_mode=read-only --disable memories - <<'EOF'
A fix round was applied to the tree. Its diff, each fix's decided design
and test duties, and the fenced file list follow. Re-validate each previous finding
listed below against the current tree: fixed / not fixed. Then report
every defect caused by the round's diff, whether on a changed line or in
code those lines reach, such as a caller in a file the round did not change.
Do not re-report an accepted decision unless its documented rationale no
longer holds.
<when the fixes were not codex-applied:> Also check each fix against its
decided design and test duties, confirm the diff touches only the fenced
files, and confirm no new untracked files appeared.
Same output contract.
<the fix round's diff across the tree, taken against the recorded state before the round, plus the content of any new file>
<each fix's decided design and test duties>
<the previous findings triage accepted for fixing>
<the fenced file list>
<documented accepted decisions relevant to the scope, with their rationale>
EOF
```

A resume passes only `--model`, `--config` (`-c`), and `--disable`. `exec resume` rejects `--sandbox` and `-C`, so the sandbox rides `-c sandbox_mode=…`; workdir and model restore from the session, and output arrives on stdout. Capture the printed session id at the original dispatch.
