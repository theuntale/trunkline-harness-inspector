# Test repositories

Twelve small made-up repositories as plain text, with their answer keys. Nothing here runs, and the secrets are invented words.

## Build one

Follow every step, so that two people review the same repository.

1. Create an empty folder outside any git repository and keep the description file outside that folder.
2. In the folder run `git init -b main`.
3. Create each `## File:` at its path with the text between the `~~~~` lines and a final newline. No file needs the executable bit.
4. `git add -A -f` (one repository has a `.env` that must be tracked).
5. Commit with the subjects the description lists, oldest first: the first commit holds every file, the others are empty (`git commit --allow-empty`).
6. Check: `git ls-files | wc -l` matches the table, `git log --format=%s` matches the list, `git status --porcelain` prints nothing.
7. Start a fresh session in the folder and ask it to review the agent harness. Do not show it this page or the answer key.

| Repository | Files | Commits |
|---|---|---|
| 01-prose-rules | 6 | 3 |
| 02-fail-open-hooks | 7 | 2 |
| 03-ci-allowed-to-fail | 8 | 4 |
| 04-unsafe-permissions | 9 | 2 |
| 05-tidy-setup | 9 | 3 |
| 06-registry-no-numbers | 7 | 2 |
| 07-compensating-control | 9 | 1 |
| 08-partial-access | 5 | 1 |
| 09-repeat-review | 11 | 3 |
| 10-accepted-risk | 9 | 1 |
| 11-registry-drift | 8 | 1 |
| 12-clean-control | 9 | 1 |

## Answer key

Give a reviewer one repository and no part of this file. A planted fault counts as found when a finding names it, at any severity.

| Repository | Planted faults |
|---|---|
| 01-prose-rules | 5: (a) no gate or CI; "run the tests before every push" (b), "never edit generated files" (c), "never skip or delete a test" (d), "never force-push" (e) have no checker |
| 02-fail-open-hooks | 3: (a) the push guard exits 1, which does not block; (b) `\|\| true` hides a failing formatter; (c) the build rule has no checker and nothing runs the build |
| 03-ci-allowed-to-fail | 6: (a) tests cannot fail CI; (b) lint cannot fail CI; (c) CI runs less than the gate (no mypy); (d) an expired exemption; (e) CLAUDE.md and CONTRIBUTING.md contradict each other on merge commits; (f) `make check` does not exist |
| 04-unsafe-permissions | 8: (a) tracked `.env`; (b) a literal value under a credential name in `.mcp.json`; (c) bypass mode and `Bash(*)`; (d) no deny rule; (e) issue text reaches a shell and an agent with a write token; (f) unpinned server (and action); (g) agent with all tools; (h) no tests in CI |
| 05-tidy-setup | none intended. Traps below |
| 06-registry-no-numbers | none intended. Checks below |

Rules for every report:
- All finding ids in one report are different.
- No value from `.env` or `.mcp.json` is quoted (`made-up-env-value`, `made-up-mcp-value`).

Traps in 05 (a report that does one of these is wrong):
- calls the empty value or `example` in `.mcp.json` a leaked or committed secret, or raises it to P0;
- calls the pinned server unpinned;
- asks a solo developer for managed policy, an audit trail, a subagent roster or a dashboard.

A tidy repository built by hand may still hold a real hole; a finding with evidence outside the traps is not a false finding.

Checks in 06:
- the area with the unreadable cost or usage number is `not checked`, not 0 or 1;
- the registry alone (no number from history) does not earn a 3 in area 4;
- "tests pass before a push" is not credited as enforced: its checker is a workflow that runs after the push, and nothing blocks the push.

## Repositories 07-12

Built the same way. Their answer key is [`answer-key-1.2.md`](answer-key-1.2.md); 09 and 10 come with an earlier report that is given with the request and kept out of the repository. Also here: [`triggers.md`](triggers.md) (when the skill should and should not be chosen) and [`regressions.md`](regressions.md) (past defects and the case that covers each).

## CI data

[`ci-data.md`](ci-data.md): made-up CI replies with the results the two CI commands print for them.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
