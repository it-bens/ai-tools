# Bash: definition patterns and tools

## Definition patterns

Run each command from the repository root over the scope paths. The patterns over-match on purpose: drop a match that is not a definition when its row is read in Step 5.

- Shell files command: `git ls-files -z -- <scope paths> <exclude pathspecs> | while IFS= read -r -d '' f; do [ -f "$f" ] && [ ! -L "$f" ] && printf '%s\0' "$f"; done | xargs -0 env LC_ALL=C awk 'BEGIN { for (i = 1; i < ARGC; i++) { n = split(ARGV[i], p, "/"); b = p[n]; if (b ~ /\.(sh|bash|bats)$/) emit(ARGV[i]); if (b ~ /\./) ARGV[i] = "" } } FNR == 1 { if ($0 ~ /^#![[:space:]]*(\/[^[:space:]]*\/)?(env[[:space:]]+(-[^[:space:]]+[[:space:]]+)*)?(ba)?sh([[:space:]]|$)/) emit(FILENAME); nextfile } function emit(s) { printf "%s%c", s, 0 }'`. Replace `<exclude pathspecs>` with `':(exclude,glob)**/<entry>/**'` for each `sweep.exclude` entry that names a directory and `':(exclude,glob)**/<entry>'` for each entry that names a file pattern. The output is the NUL-separated list of tracked shell files, called the listed files below.
- Functions: `<Shell files command> | xargs -0 grep -nHE '^[[:space:]]*(function[[:space:]]+[A-Za-z_][A-Za-z0-9_:.-]*|[A-Za-z_][A-Za-z0-9_:.-]*[[:space:]]*\(\))' --`
- Variables: `<Shell files command> | xargs -0 grep -nHE '^[[:space:]]*((declare|typeset|readonly|export|local)([[:space:]]+-[A-Za-z]+)*[[:space:]]+)?[A-Za-z_][A-Za-z0-9_]*=' --`
- Files: add a `file` row for each non-executable listed file except identified test files. Use the BATS reference for discovery and support-file evidence, not directory proximity. Keep function and variable rows on both sides, even where there is no file row. `source`, `.`, `load` and `bats_load_library` can reference the file without calling its functions.

## Tools

### ShellCheck

- **Run:** `shellcheck -i SC2034,SC2317,SC2329 -x -f json1 -- <files>`, where `<files>` are the listed files passed through `xargs -0`.
- **Never pass:** no flags listed.
- **Read findings:** SC2034, SC2317 and SC2329 are the dead-code findings.
