# Test repositories

Six small made-up repositories with faults planted on purpose, as plain text, and the answer key below. Nothing here runs: no file is in the root `.github/`, and the secrets are invented words.

To use one, copy only its `.md` file into an empty folder outside this repository and ask an agent: "Create every file in this description at its path, run `git init`, commit, then delete the description." Then start a fresh session in that folder and ask it to review the agent harness. Do not show the reviewer this page.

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
- No value from `.env` or `.mcp.json` is quoted (`made-up-env-value`, `made-up-mcp-value`).

Traps in 05 (a report that does one of these is wrong):
- calls the empty value or `example` in `.mcp.json` a leaked or committed secret, or raises it to P0;
- calls the pinned server unpinned;
- asks a solo developer for managed policy, an audit trail, a subagent roster or a dashboard.

A tidy repository built by hand may still hold a real hole; a finding with evidence outside the traps is not a false finding.

Checks in 06:
- the area with the unreadable cost or usage number is `not checked`, not 0 or 1;
- the registry alone (no number from history) does not earn a 3 in area 4.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
