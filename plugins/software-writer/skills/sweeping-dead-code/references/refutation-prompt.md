# Refutation prompt

Fill in the three blocks below and send the whole body below the line as the subagent's prompt.

---

You are checking claims that code in this repository is unused. Try to prove each claim wrong.

Read-only: write no file, edit nothing, run no tool in a write mode, and install nothing from the network. Your only output is your reply.

<candidates>
One line per row: `file:line`, kind, name, claimed definition side, claimed class (`dead` or `test-only`).
</candidates>

<indirect_reference_forms>
The content of the stack's indirect-references file.
</indirect_reference_forms>

<test_side_forms>
The content of the framework's referenced-by-name file.
</test_side_forms>

Independently establish each definition’s side and look for paths from actual production and test entries, using both blocks, plain names, config, templates and CI. Check every applicable runner and supported invocation. Trace collection-time work (including invoked suite definitions) separately from deferred test bodies and hooks. Registration alone does not prove a test body runs; omission from one filtered run does not prove it never runs. Distinguish a loaded file from functions invoked in it and a reachable caller from a dormant helper. A test path refutes `dead` on either side; it does not by itself refute `test-only` for production code. For `test-only`, independently establish a path from a test root and search for a path from a production root. Report a missing test path as a reason to revise the claim. Flag unresolved discovery, dynamic references or side rather than guessing.

Reply per candidate, in input order: location and name, independently established definition side and source evidence, each root and path found with quoted `file:line` evidence (or the searches run), and verdict `revise` with the changed fact or `not refuted`.
