# Changelog

## Unreleased

- README title and headings say what the skill does: audit an AI coding agent setup.

## 1.2.0 (2026-12-28)

- Evidence levels: `declared`, `configured`, `ran`, `held`. They cap the area score as before (a text alone is at most 1, a 3 needs a number over time) and decide the wording. "Absent" only when every place that could hold the control was read.
- Report contract as the last step, and a status line: complete, partial or blocked, with the reason.
- What to keep and what to drop first when time or context runs short.
- Tiers follow who shares the harness, not a head count or the number of repositories; high harm moves one tier up. Examples included.
- The CI history commands moved to `references/measurements.md`, read only when there is a remote.
- Six more test repositories (`evals/07`-`12`), trigger examples and a table of past defects with the case that covers each.
- How this version was checked: [`docs/evaluation.md`](docs/evaluation.md).

## 1.1.2 (2026-12-28)

- CI numbers: the two queries stop with `CI history not read` on an API error, an empty reply or a wrong attempt reply; before, an error object gave zeros.
- Green share counts unique commits (a SHA pushed twice counts once) and is named so. `runs` and `attempts` are separate numbers.
- A run whose latest attempt was skipped is no longer judged by an older attempt. Events of one second count together. At the page boundary every commit with the oldest start time is left out.
- Unread re-runs: the report says "longest confirmed incident not checked", not "lower bound". 1.1.1 was wrong: a missing attempt can also make an incident too long.
- MCP pin: `true` or `false` only for a launcher and flags the query knows, else `null`; prerelease versions with hyphens count as exact.
- Finding ids of prose rules carry the first words of the rule, so two rules under one heading differ.
- `git remote` (names only) is allowed; `git remote -v` is not.
- A rules registry, even with a passing test, is not taken as proof that a checker exists, runs in time or blocks.
- Test repositories: invalid YAML in 04 fixed, exact build steps; made-up CI data with expected results (`evals/ci-data.md`).
- Settings query: masks more secret names, quoted values, header schemes and URL passwords. `.mcp.json` query: `program` is the file name only, Windows paths with spaces work, `${VAR:-}` and `Basic ${VAR}` are references.
- README section for reviewers, `SECURITY.md`, `CONTRIBUTING.md`.

## 1.1.1 (2026-12-28)

- Green share: a commit with an unfinished run is pending, not green; one with only cancelled runs, or success plus cancelled, is unknown. Both are printed beside the share, not inside it. The number is now called the green share of observed pushes, and a commit that may be cut off by the page limit is left out.
- First-attempt green needs attempt 1 of every workflow of the commit. Before, a commit with another failed workflow could be counted.
- Red main: the earlier attempts of rerun runs are read and counted. Without them the report says "lower bound" and never "no red run in window".
- A literal value under a credential-like name is a "possible hardcoded credential, validity not verified", not a committed secret and not P0 without other proof. Empty values and placeholders are listed apart.
- Content searches leave out `.env*`, key files, settings and `.mcp.json` (the search for dated exemptions read them before).
- The settings query prints the default model, sandbox and MCP allow keys; the `.mcp.json` query says whether a package is pinned to a version, without its arguments.
- Scoring: a required part that is absent caps the area at 1; one that cannot be read does not, and the score says `partial:`. Which numbers are limits and which are targets is written down.
- Finding ids carry a name whenever the file holds a named thing.
- Large repositories: what to read first, a cap of 30 files and a coverage line.
- Published: test repositories with an answer key (`evals/`) and one complete report (`docs/example-report.md`).
- How this version was checked: [`docs/evaluation.md`](docs/evaluation.md).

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
