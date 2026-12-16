# Apply phase

Execute only the approved subset. An unapproved verdict is not applied in any weakened form. This session performs every write itself; dispatched workers verify, never write. Memory files are unversioned, so every check runs before the write it guards.

1. **Verify.** Before writing anything, confirm the approved texts with independent read-only checks: every replacement or merged body's factual claims against the surfaces and repo state they cite, every DELETE citation re-confirmed (the winning surface carries the fact in full, or the ground truth retires every claim), and every disposition map audited — each moved claim present at its named surface, each dropped claim genuinely narrative. Verification may fan out to read-only subagents; their reports are evidence this session adjudicates. A finding that changes an approved text or verdict is independently confirmed, then put to the user before that file is written; files the finding does not touch proceed.
2. **COMPRESS** — replace each file's body and `description` with the approved text. Preserve in-body verification dates; leave system-stamped modification metadata alone — the memory system maintains it on every write.
3. **DELETE** — remove the files.
4. **MERGE** — write the approved resulting file set, then remove the sources it replaces. Each resulting file holds one fact and carries its own frontmatter.
5. **EXTRACT** — write each approved proposal as one memory file named `extraction-proposal-<slug>.md`: frontmatter type `project` and a description naming the destination, a first body line `Status: approved <date>`, the proposal text from the report verbatim, and a `[[link]]` to each source memory. Leave the source memories untouched; landing them is the `landing-memory-extractions` skill's job.
6. **Update the index.** Change, add, or remove the `MEMORY.md` pointer lines of the files this run wrote, merged, or deleted, in the established format. Keep every other line and heading as it is.
7. **Repair links.** Update or remove `[[links]]` pointing at deleted or renamed memories across every surviving file. A link to a memory that was never written may stay only if it still marks something worth writing.
8. **Integrity checks.** Every `MEMORY.md` line resolves to an existing file; every memory file has an index line; no `[[link]]` targets a deleted file.
9. **Report.** The check results and counts before and after, with any step that could not be completed stated plainly.
