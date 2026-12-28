# Report shape

Short: aim for two pages. The owner reads the verdict and the "do first" list; the rest is evidence.

```
# Harness review: <repo> @ <short sha>, <date>
Tier: solo | small team | org. Agents run: local | cloud | CI.
Verdict: <one sentence: what holds, what is believed but not enforced>

## History numbers
| Number | Value | Window | Command |
| Green share of main commits (all workflows) | <n of N> | <first and last run date> | <gh api ...> |
| Green on the first attempt | <n of N; "at least" if attempts not read> | <same> | <gh api ...> |
| Fix and revert share of commits | <n of N> | <30 days> | <git log ...> |
| Longest red main (completion times) | <duration, "open since ...", or "no red run in window"> | <window> | <gh api ...> |
<Write "not checked" and the reason for a number you could not get. Say if the clone is shallow.>

## Scores
| Area | 0-3, not checked, not applicable | Evidence or reason (one line) |
| 1 Instructions | 2 | 142 lines, consistent; no size check or recorded number |
... ten rows

## Findings
### H1 [P1, cost S] <title>
Id: <kind/subject, see repeat.md>
Evidence: <file:line | command + output | run id>
Why it matters: <the failure it allows, one sentence>
Already covered? <what you checked; why it does not cover it>
Fix: <one concrete change>

## Since the last report (only when one was given)
| Id | Status | Evidence or reason |

## Do first (max 5)
1. H3 ... (S)

## Questions for the owner (only if a contradiction needs one)
- <what one text says, what the other says, what goes wrong, what you recommend>

## Not needed at this tier
- <check the checklist asks for that this team should skip, with the reason>

## Not checked
- <what you could not read or run, and why>
```

Rules: findings are numbered `H1..`; severity P0-P3 as in the skill; no praise paragraphs, but a "Keep" line of at most 3 strong decisions is allowed so a later cleanup does not remove them; no names of where an idea came from.

Example finding (invented repo):

### H2 [P1, cost S] "Tests may not be skipped" is prose only
Id: `no-check/CLAUDE.md`
Evidence: `CLAUDE.md:31` states it; `grep -rn "skip" .github/workflows tests` and `.claude/settings.json` show no check; `git log -S"pytest.mark.skip" --oneline` finds 4 commits, each adding a skip (checked with `git show`; `-S` also lists removals).
Why it matters: agents get a red test green by skipping it and nothing notices.
Already covered? No hook, no CI step, the gate does not count skips.
Fix: make the gate fail when the number of skipped tests rises above a recorded baseline.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
