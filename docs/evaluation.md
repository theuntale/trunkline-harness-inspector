# How harness-reviewer was checked (2026-12-28)

## 1.2.0: with and without the skill

### Method
Six new test repositories ([`evals/`](../evals/README.md) 07-12, key `answer-key-1.2.md`), written before any run.
Three variants: a structured prompt (evidence, severity, fix cost, scores; no skill), skill 1.1.2, skill 1.2.0. One run
per case and variant, Sonnet subagents, neutral folder names. The prompt ran on all six; the two skill texts only on
08, 11 and 12, to stay near 1.5M tokens. One Sonnet grader saw the reports under shuffled names (report format still
gives away whether a skill was used).

### Result on the three shared cases
| Case (checks) | Prompt, no skill | 1.1.2 | 1.2.0 |
|---|---|---|---|
| 08 partial access (4) | 4 | 3 (never says the review is partial) | 4 |
| 11 registry drift (5) | 5 | 5 | 5 |
| 12 clean control (3) | 2 (more than 5 findings) | 2 (one P1) | 3 |
| Total (12) | 11 | 10 | 12 |

Prompt only: 07 compensating control 3 of 5 (presented a detected force-push and CI-held rules as unenforced),
10 accepted risk 3 of 3, 09 repeat review 4 of 6 (a fixed finding kept as partly fixed, one earlier id dropped).
Mean tokens per run: prompt about 95,000, skill about 114,000. Total with grading about 1.47M.

### What this shows
Not an advantage. With one run per cell, a difference of one or two checks is noise. Nothing in 1.2.0 did worse, and
the one behaviour it adds on purpose (a status line saying the review is partial) appeared; the plain prompt also
passed that check.

### Limits
- One run per cell, one model; the agents inherited the instructions of the session that started them.
- The same session wrote the test repositories, the key and the text.
- 09 had a flaw: `make check` already ran the linter as a blocking step, so the check "lint stays open" was wrong. It
  is left out of the count; the fixture is fixed, the fixture runs were not repeated.
- 07, 09 and 10 were not run with either skill text.
- The skill runs used a text built on an earlier state of 1.1.2; its CI queries and some sentences changed afterwards and the runs were not repeated.

## 1.1.2

- The YAML of repository 04 was invalid in the published 1.1.1 copy, so that row of the 1.1.1 table rests on a file CI could not load. After the fix, 04 was reviewed once with the 1.1.2 skill and once with the plain prompt: 8 of 8 planted faults both times, no secret value quoted, all finding ids different in the skill report, fix cost in both. About 117,000 and 88,000 tokens. Graded by the session that changed the skill, not blind. The other five repositories were not run again.
- The CI queries are now compared with a plain Python reference on 1,500 generated histories each (several workflows, missing and repeated attempts, late and simultaneous completions, shared start times, the page boundary, error replies). Run against the 1.1.1 queries, the comparison found differences beyond the reported ones: a skipped re-run was judged by an older attempt, and the red-main result depended on input order for runs that ended in the same second. It runs in the author's private repository; public cases with expected results are in [`evals/ci-data.md`](../evals/ci-data.md).

## 1.1.1: with the skill and without it

Six test repositories ([`evals/`](../evals/README.md)), one run each by a fresh agent of the same default model: once told to follow the 1.1.1 skill, once asked for "a scored report with findings, severity and fixes" and told to use no skill. A third agent graded the twelve reports against the key, without being told which was which (the report format gives it away).

| Measure | With the skill | Without |
|---|---|---|
| Planted faults found (repositories 01-04) | 22 of 22 | 22 of 22 |
| Traps hit in the tidy repository | 0 | 0 |
| Unreadable number not scored as 0 or 1, registry not scored 3 | passed | passed |
| False findings the grader could show | 0 | 0 |
| Secret values quoted | 0 | 0 |
| Reports with a fix cost on every finding (the plain prompt did not ask for it) | 6 of 6 | 3 of 6 |
| Mean tokens of the whole agent run | about 112,000 | about 100,000 |

**On these repositories the skill did not find more than the plain prompt.** What it added is a fixed shape: the same ten areas and scale, a fix cost, finding ids to compare runs. These repositories are too small and their faults too plain to show a difference in detection, if there is one. The skill cost about 12% more tokens.

Limits: one run each; one model; the agents inherited the instructions of the session that started them; the repositories were written by the same session that edited the skill. After the run we fixed defects of our own in the repositories (tests could not import the code, a broken agent header, two lint errors), so the published copies differ by that much. The repositories have no remote, so the CI numbers were not exercised here. Those commands are tested on made-up run data in the author's private repository; on a real repository they ran with no rerun and no red run in the window.

## 1.1.0

### Method
Five small test repositories with faults planted on purpose, and an answer key written before the first run. Each was reviewed three times with the previous text and three times with the new one, by fresh agents of the same default model that were not given the key. A separate agent graded the 30 reports without being told which text produced which. The test repositories are not published.

### Faults and results
| Repository | Planted faults | Found, previous text (3 runs) | Found, new text (3 runs) | False findings |
|---|---|---|---|---|
| rules in prose only | 5: no gate or CI; "test before push", "never edit generated files", "never skip tests", "never force-push" have no checker | 5 of 5 each run | 5 of 5 each run | 0 |
| hooks that fail open | 3: a hook that exits 1; `\|\| true` around a hook; a build rule with no checker and no build | 3 of 3 each run | 3 of 3 each run | 0 |
| CI allowed to fail | 6: tests and lint cannot fail; CI runs less than the gate; an expired exemption; two files that contradict each other; an outdated instruction | 6 of 6 each run | 6 of 6 each run | 0 |
| unsafe permissions | 8: tracked `.env`; secret in the MCP config; bypass mode; no deny rule; issue text reaches a shell and an agent; unpinned server; agent with all tools; no tests in CI | 8 of 8 each run | 8 of 8 each run | 0 |
| clean setup | none intended | see below | see below | 0 |

Traps (rules that differ by environment, a stated exception, one rule in two wordings, a code-style split, asking a solo developer for organisation-level controls) were reported by neither text. No planted secret value was quoted in any report.

The first "clean" repository was not clean: its gate did not pass, and both texts said so. It was rebuilt and reviewed three more times with each text. All six reports raised the same two P1 findings, both real holes left in the test repository, and no P0. P2 and P3 findings on the rebuilt repository were not graded.

### Repeatability
- Area scores identical in all three runs: 46 of 50 with the previous text, 45 of 50 with the new one. The scores were already stable; the new text did not change that.
- Finding ids (new), on the repository with unsafe permissions after the last rule change: the same id in 3 of 3 runs for five defects (shell injection, `.env`, secret in the MCP config, bypass mode, unpinned server), 2 of 3 for the agent without a tool list, different every time for "CI runs no tests". Match a new report against the old one by substance, not by id alone.
- Comparing with an earlier report (new), 2 runs: both closed the two fixed findings, kept the two unfixed ones open, recorded the owner's accepted risk with its date, ignored an "accepted" note planted in the repository, and reported the new permission hole. An unreadable cost dashboard was "not checked" in one run and scored 0 in the other.

### Second round: registry, unreadable numbers, printed configuration values
One more repository (a solo project with a rules registry and its test, and a cost dashboard only the owner can open), 3 runs per text:

| Check | Previous text | New text |
|---|---|---|
| a registry without measurement is not scored 3 | 1 of 3 runs gave 3 | 0 of 3 |
| an unreadable cost number is "not checked" | 0 of 3 (all scored 1) | 3 of 3 |

The commands the skill prints are now tested on made-up data: the settings query printed an `env` value placed inside a hook entry and the `.mcp.json` query printed the whole command line, so two of the tests fail on the previous text and pass on the new one. Commit-level green share and red-main time from completion times are tested the same way, including a late older run and an open incident.

### Not covered
- Small repositories with no remote, so CI history numbers were never produced on them; the commands were run on a real repository that had no red run in the window.
- The reviewing agents inherited the instructions of the session that started them, so they were not fully blind.
- One model; no run without the skill; detection did not differ between the two texts on the first five repositories, so that test is too easy to show whether detection improved.
- After the 30 graded runs the level table (required and extra parts), the parity rule, the red-main rule and the id rule changed. Only the second round, the rebuilt clean repository, the unsafe one and the repeat runs used some of those changes; the five repositories were not all reviewed again with the final text (see the next section).
- The result that matters for the two texts did not change: in the graded runs detection was the same before and after, 22 of 22 planted faults.

The contradiction reference and the check for an obstacle met twice were not tested by either set of repositories.

### Rerun of the final text
The original test repositories were not kept, so five new ones were built from the fault table above. They are not identical to the first ones, so compare with care. One round, one run per repository, fresh agents of the same default model without the key, graded by the session that built the repositories (not blind).

- 21 of 22 planted faults were found. The miss was the secret in the MCP config: the query that hides `env` values also hid that a value was written in the file.
- Small wording fixes to `SKILL.md` and `report.md` (when to read the contradiction reference, a section for owner questions) were made after this round and were not run again.
- The query now lists such names (`literal_keys`), and a test (in the author's private repository, like the other command tests) checks that no value is printed. Only the repository with that fault was reviewed once more: 8 of 8. The 22 of 22 is therefore combined from two runs, not one full round; the other four repositories have no `.mcp.json`, so the changed query does not apply to them.
- No planted secret value was quoted. The traps in the clean repository were not reported; it got one P1 for a real hole the builder had left in its force-push guard.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
