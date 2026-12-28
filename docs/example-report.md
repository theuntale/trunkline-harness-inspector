# A complete report

The unedited report of one run of the skill on [`evals/02-fail-open-hooks.md`](../evals/02-fail-open-hooks.md); only a local path was removed and the headings moved one level down. It was made with 1.1.1: it says `git remote -v` and "observed pushes" and its ids carry no rule words, while 1.1.2 allows only `git remote` without flags and says "observed commits". The test repository then had a defect of our own (tests could not import the code), which the review found as H4. It is fixed in the published copy.

## Harness review: example-app @ 2b5835a, 2026-12-28
Tier: solo. Agents run: local terminal (CLAUDE.md:2), plus CI on push.
Verdict: the harness is small and about the right size, but two of its three written rules are not enforced (the push block does not block, the build check does not exist) and the third, formatting, fails silently.

### History numbers
| Number | Value | Window | Command |
|---|---|---|---|
| Green share of observed pushes | not checked (no remote) | - | `git remote -v` prints nothing |
| Green on the first attempt | not checked (no remote) | - | - |
| Fix and revert share of commits | 0 of 2 | 30 days; too few commits for a trend | `git log --since=30.days --format=%s \| grep -ciE '^(fix\|revert)'` |
| Longest red main | not checked (no remote) | - | - |

The clone is not shallow.

### Scores
| Area | Score | Evidence or reason |
|---|---|---|
| 1 Instructions | 1 | 5 lines, but CLAUDE.md:3 and :5 state things the repo does not do |
| 2 Skills | not applicable | no skills, no repeated workflow visible |
| 3 Subagents | not applicable | none defined |
| 4 Hooks and enforcement | 1 | push guard exits 1 (guard.py:6); format hook ends in `\|\| true` |
| 5 Gate and CI | 1 | CI runs only pytest (ci.yml:8); the required build runs nowhere |
| 6 Permissions | 1 | one deny rule, `Read(./.env)`; none for hook or settings files |
| 7 Evals | not applicable | no skill or prompt to test |
| 8 Observability | 0 | no usage, token or cost record among the 6 tracked files |
| 9 Cost | 1 | partial: always-loaded text is tiny; no model set in project settings; user settings not read |
| 10 Recovery | 0 | partial: branch protection not checked (no remote); no revert rule, lock or handoff file in the repo |

### Findings

#### H1 [P1, cost S] The push guard does not block
Id: `fail-open/.claude/hooks/guard.py`
Evidence: `.claude/hooks/guard.py:6` is `sys.exit(1)`; registered as a PreToolUse Bash hook in `.claude/settings.json:4`; CLAUDE.md:3 says "a hook blocks it".
Why it matters: for PreToolUse only exit code 2 (or a printed deny decision) blocks, so the message is shown and `git push origin main` runs anyway.
Already covered? No deny rule for push (`settings.json:2`), no other hook, no git hook tracked. Server-side protection cannot be checked without a remote.
Fix: `sys.exit(2)`. Also call the script as `python3 "$CLAUDE_PROJECT_DIR/.claude/hooks/guard.py"`, so it is found from any directory, and add `"onFailure": "block"` if the Claude Code version supports it (2.1.295 or later), so a missing interpreter does not let the push through.

#### H2 [P1, cost S] The guard matches only one spelling of a push to main
Id: `no-check/.claude/hooks/guard.py:command`
Evidence: `.claude/hooks/guard.py:4` tests for the literal substring `git push origin main`.
Why it matters: `git push`, `git push origin HEAD:main`, `git push -u origin main` and `git push --force origin main` all pass, even after H1; `git push origin maintenance` would be blocked by mistake.
Already covered? No, same checks as H1.
Fix: parse the command and refuse any push whose destination is `main`, including a bare push while on `main`. A text hook can still be worked around, so turn on branch protection once a remote exists; that is the control that holds.

#### H3 [P1, cost S] "The build must pass before a push" cannot be met and nothing checks it
Id: `no-check/CLAUDE.md:example-app`
Evidence: `CLAUDE.md:5` requires `python -m build`; `git ls-files` shows no `pyproject.toml`, `setup.py` or `setup.cfg`, so there is nothing to build; `ci.yml:8` runs only pytest; no hook runs a build.
Why it matters: an agent either stops on a command that fails or learns to skip the rule.
Already covered? No CI step, hook or gate script.
Fix: decide whether this project is packaged. If yes, add `pyproject.toml` and a `python -m build` step in CI. If no, delete line 5.

#### H4 [P1, cost S, Suspected: read from the files, not run] CI cannot import the code under test
Id: `other/.github/workflows/ci.yml:test`
Evidence: `ci.yml:8` runs bare `pytest`; `tests/test_app.py:1` does `from src.app import add`; no `conftest.py`, pytest config, `__init__.py` or package metadata is tracked.
Why it matters: with pytest's default import mode only `tests/` is added to the import path, so the run should fail with `No module named 'src'`, and the only automated check would be permanently red.
Already covered? No `PYTHONPATH` in the workflow. There is no CI history to confirm it (no remote).
Fix: run `python -m pytest`, or set `pythonpath = ["."]` under `[tool.pytest.ini_options]` in the `pyproject.toml` from H3.

#### H5 [P2, cost S] The format hook hides its own failure
Id: `soft-fail/.claude/settings.json:PostToolUse`
Evidence: `.claude/settings.json:5` runs `ruff format . || true`; `ruff` is not declared or pinned anywhere in the repo; `ci.yml` has no format check.
Why it matters: if `ruff` is missing or errors, "Format code on every edit" (CLAUDE.md:4) stops happening and nobody is told. It also reformats the whole tree on each edit, which can add unrelated changes to a diff.
Already covered? No.
Fix: remove `|| true` so the error is visible, format only the edited file (path from the hook's JSON input), and add `ruff format --check .` to CI with a pinned version. Rated P2 because unformatted code breaks nothing.

#### H6 [P2, cost S] Nothing protects the hook configuration, and `.env` can be committed
Id: `open-permission/.claude/settings.json:permissions`
Evidence: `.claude/settings.json:2` denies only `Read(./.env)`; no rule covers `.claude/settings.json` or `.claude/hooks/`; no `.gitignore` is tracked.
Why it matters: an agent blocked by the guard can edit it, and a later `git add -A` would commit a `.env` file (none is tracked now). Other names such as `.env.local` stay readable.
Already covered? No. Whether an edit prompts depends on the permission mode in user settings, which were not read.
Fix: add `ask` rules for `Edit(.claude/**)`, widen the read deny to `.env*`, and add a `.gitignore` with `.env*`.

### Do first
1. H1: exit 2 (S)
2. H4: confirm with one test run, then fix the import (S)
3. H3: add the package metadata and build step, or drop the rule (S)
4. H2: match the push destination; enable branch protection when there is a remote (S)
5. H5: stop swallowing the formatter error (S)

### Questions for the owner
- CLAUDE.md:3 forbids pushing to main directly, but the clone has only `main`, no remote and no written branch or merge flow. How should a change reach main? Recommendation: keep the ban and add one line saying which branch and merge step to use.

### Not needed at this tier
- Skills, subagents, evals: nothing to evaluate yet.
- Managed settings, MCP allow-lists, audit trail, dashboards, sandbox policy.
- A usage script: one weekly cost line is enough if you want area 8 above 0.

Keep: the 5-line CLAUDE.md, the checkout action pinned by commit SHA with a pinned pytest, and the job timeout.

### Not checked
- CI runs, red time, branch protection and rulesets: there is no remote.
- User-level and local settings (model, permission mode, other hooks).
- No project code, test, hook or formatter was run.
- Claude Code hook behaviour (exit codes, `onFailure`) comes from the review checklist's notes marked 2026-12; the online docs were not re-read because this review was limited to the repository and the review files.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
