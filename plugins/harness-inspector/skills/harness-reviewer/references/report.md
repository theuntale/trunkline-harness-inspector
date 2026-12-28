# Report shape

Short: aim for two pages. The owner reads the verdict and the "do first" list; the rest is evidence.

```
# Harness review: <repo> @ <short sha>, <date>
Review: complete | partial - <reason> | blocked - <reason>
Tier: <solo | small team | org> (<who shares the harness>; high harm: <what, or none>). Agents run: local | cloud | CI.
Verdict: <one sentence: what holds, what is believed but not enforced>

## History numbers
| Number | Value | Window | Command |
| Green share of observed commits (all workflows) | <n of N commits; runs and attempts; pending, unknown, left out> | <first and last run date> | <gh api ...> |
| Green on the first attempt | <n of N; "at least" if any attempt is unread> | <same> | <gh api ...> |
| Fix and revert share of commits | <n of N> | <30 days> | <git log ...> |
| Longest red main (completion times) | <duration or "open since ..."; with any attempt unread: "longest confirmed incident not checked; observed <interval>; <n> attempts missing"; "no red run in window" only with every attempt read and at least one commit> | <window> | <gh api ...> |
<Write "not checked" and the reason for a number you could not get. Say if the clone is shallow.>

## Scores
| Area | 0-3, not checked, not applicable | Evidence or reason (one line) |
| 1 Instructions | 2 | configured: 142 lines, consistent; no size check or recorded number |
| 5 Gate and CI | 2 | partial: branch protection not checked (API 403) |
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
Coverage: <only for a large repository, see checks.md>
- <what you could not read or run, and why>
```

Review status: `complete` = every area is scored or `not applicable`; `partial` = something that exists or may exist was not read, or the work stopped early; `blocked` = no area could be scored. The reason names what is missing.

## Before sending
- Ten areas, each once, each with a score or a state and its reason.
- Every finding has evidence (or is marked `Suspected`), severity, cost and an id no other finding has.
- Every number has its window and the command or log it came from; an unavailable one is "not checked", never 0.
- Every id of an earlier report has a status; `closed` rests on a check of the fix, not on a commit subject, a note or silence.
- "Do first" names only findings in this report.
- The status line matches the "Not checked" list; no fix was applied; no book, article or author is cited for an idea (links to tool documentation are fine).

Rules: findings are numbered `H1..`; severity P0-P3 as in the skill; no praise paragraphs, but a "Keep" line of at most 3 strong decisions is allowed so a later cleanup does not remove them; no names of where an idea came from.

Example finding (invented repo; its commands are shortened, so add the exclude pathspecs of the Inventory before running a content search):

### H2 [P1, cost S] "Tests may not be skipped" is prose only
Id: `no-check/CLAUDE.md:Testing:never-skip-or-delete-a`
Evidence: `CLAUDE.md:31` "Never skip or delete a test"; `git grep -n "skip" -- .github/workflows tests` and the settings query show no check; `git log -S"pytest.mark.skip" --oneline` finds 4 commits, each adding a skip (checked with `git show <sha> -- tests`; `-S` also lists removals).
Why it matters: agents get a red test green by skipping it and nothing notices.
Already covered? No hook, no CI step, the gate does not count skips.
Fix: make the gate fail when the number of skipped tests rises above a recorded baseline.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
