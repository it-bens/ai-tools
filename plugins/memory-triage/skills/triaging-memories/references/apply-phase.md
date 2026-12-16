# Apply phase

Execute only the approved subset. An unapproved verdict is not applied in any weakened form. This session performs every write itself; dispatched workers verify, never write.

1. **COMPRESS** — replace each file's body with the approved replacement text. Keep the frontmatter; update `description` to match the compressed content. Preserve in-body verification dates; leave system-stamped modification metadata alone — the memory system maintains it on every write.
2. **DELETE** — remove the files.
3. **MERGE** — write the approved resulting file set, then remove the sources it replaces. Each resulting file holds one fact and carries its own frontmatter.
4. **EXTRACT** — no memory edits this run. Restate each approved proposal as a follow-up task; landing it and cleaning up the source memories is the `landing-memory-extractions` skill's job.
5. **Rebuild the index.** Rewrite `MEMORY.md` from scratch from the surviving files — one pointer line per memory in the established format — never by patching the old index.
6. **Repair links.** Update or remove `[[links]]` pointing at deleted or renamed memories across every surviving file. A link to a memory that was never written may stay only if it still marks something worth writing.
7. **Integrity checks.** Every `MEMORY.md` line resolves to an existing file; every memory file has an index line; no `[[link]]` targets a deleted file.
8. **Verify.** Confirm the applied changes with independent read-only checks: every rewritten or merged body's factual claims against the surfaces and repo state they cite, every deletion's winning surface re-confirmed to carry the fact in full, and every disposition map audited — each moved claim present at its named surface, each dropped claim genuinely narrative. Verification may fan out to read-only subagents; their reports are evidence this session adjudicates. Findings never auto-apply: a finding that would reverse an applied verdict is independently confirmed before acting on it; this session makes all fixes, then re-checks.
9. **Report.** The check results and counts before and after, with any step that could not be completed stated plainly.
