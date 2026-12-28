# Changelog

## 1.1.0 (2026-12-28)

- Scores: `not checked` and `not applicable` beside 0-3, each with a reason; missing access is never a 0.
- Each area lists what level 2 requires, what 3 adds and what is only extra; a missing required part caps the score at 1. A rules registry is coverage, not measurement.
- Repeat reviews: finding ids, statuses new / open / closed / accepted / not checked, accepted risks with a review date (new reference `repeat.md`).
- CI numbers: green share per commit and on the first attempt, window and confidence; red-main time from completion times, with open incidents.
- CI parity means every check that matters runs before or on main, not that local and CI are identical.
- Secrets: `.env` files, CI logs and git history are named. The settings query drops `env` and `headers` values at any depth (before, an `env` inside a hook entry was printed); the `.mcp.json` query prints the program name, not the command line. 1.0.1 said this query showed key names only: it prints server names, type, program name and key names.
- Solo evals: three cases on the most important skill. A high cost of failure moves a project one tier up.
- The command list and the gotchas moved to `references/checks.md`, so `SKILL.md` is shorter.
- The `.mcp.json` query also lists `literal_keys`: names whose value is written in the file instead of a `${VAR}` reference, so a committed secret is reported without being printed.
- The README links the conformance table of trunkline-harness.
- How this version was checked: [`docs/evaluation.md`](docs/evaluation.md).
- New reference: how to find contradictions between instruction files, skills and rules, and how to report them.
- Recovery area: check that an obstacle met twice is fixed at its cause, not worked around again.

## 1.0.1 (2026-12-28)

- Scoring: "enforced" and "measured" are defined, and the examples follow the definition.
- Read-only rule: banned flags for `gh api`, `find`, `xargs`, `awk`, `sort`, `uniq` and `git`; `cat`, `date`, `git rev-parse` and the Read tool are listed.
- Inventory: push runs are filtered by the API; rulesets and the meaning of each branch protection answer; shallow-clone check; hooks and permissions printed with headers removed; `.mcp.json` shows key names only; dated exemptions are searched in all tracked files; skill description length covers multi-line values and names the file.
- Report: a block for the history numbers.
- One wording for what cloud sessions load; `onFailure` needs Claude Code 2.1.295 or later.
- Article: corrected which fix handles skipped CI runs; quoted a `gh api` URL.
- The plugin folder carries `LICENSE` and `NOTICE.md`.

## 1.0.0 (2026-12-27)

- First release: the `harness-reviewer` skill and the article.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
