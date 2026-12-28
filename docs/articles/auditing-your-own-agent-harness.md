# I audited my own AI-agent setup. It found rules I thought were enforced and were not.

*Written 27 December 2026 by [TheUntale](https://www.linkedin.com/in/theuntale). Numbers are from that day; each is listed with its source at the end.*

---

I run several code repositories where Claude Code agents make most of the commits. Around them I have a rules list, a check that must pass before any push, hooks (small automatic steps), lists of forbidden actions and a pool of skills (instruction files an agent loads when a task matches). It felt solid. So I wrote a skill that reviews such a setup, and pointed it at two of my own repositories. It is written to be read-only: it reads files and CI history (the record of automatic test runs), is instructed to change nothing, and every finding must carry evidence and the price of the fix.

The skill is open: [trunkline-harness-inspector](https://github.com/theuntale/trunkline-harness-inspector). Docs only, no scripts. A written description of the whole setup it reviews is in [trunkline-harness](https://github.com/theuntale/trunkline-harness).

## 1. Counting files cannot tell a working setup from a decorated one

Plenty of tools score a setup by checking that files exist: an instructions file, a hooks folder, a CI workflow. That is quick and useful. But a repository can have all the files and still let an agent push a broken change.

So the first rule of the skill is: look at what actually happened. Before scoring anything, it takes at least three numbers from history: how often the main branch was green (tests passed), how many commits were fixes or reverts (undoing a bad change), and how long main stayed red (tests failing). On my two repositories, the latest runs the API returned for the main branch were 12 green and 0 red in one, and 22 green and 0 red in the other. That is a short window, and the report says so.

## 2. What the review found in my own setup

Seven findings, none acted on at the time of writing. Four of them taught me something:

- **An exemption that expires today.** One CI rule was waived "until 2026-12-27" while a pin (a fixed version number for a dependency) was pending. Nothing reminded me. A dated exemption becomes a finding on the day it expires, and the skill now lists every date that follows "until" or "expires".
- **A hook that fails open.** The pre-push hook runs a Python script. In Claude Code, exit code 2 (or an explicit deny) blocks the action. A command hook that fails in any other way lets the action go ahead, unless `onFailure` is set to `block`. If neither `python3` nor `python` starts, the shell returns 127 and the push goes through. I had counted the hook as protection without reading its command.
- **Deny rules in a place that does not load them.** My settings file forbids force-pushes (overwriting shared history) and reading secret files. The official settings page says that in a cloud thread of a project, none of a repository's permission rules, hooks or environment settings apply. The protection I actually rely on there is a CI job that opens an alert after a forced push. Branch protection (a GitHub setting that blocks risky pushes) is not available on my plan; the API answers 403. This is a known gap with a substitute, but the substitute acts after the fact. The report now says that instead of listing the deny rule as protection.
- **Roles without evidence.** One repository has five role subagents (helper agents with set jobs) with write and shell tools. I found no usage data, so the report says "not checked", not "unused".

## 3. Size the advice to the team

My first checklist asked for managed policies, audit trails and a subagent roster. That is advice for a large organisation. The skill now decides a tier first (solo, small team, org), judges each of ten areas against it, and ends the report with a list of what this team does **not** need. A solo developer needs short instructions, one check command, deny rules for secrets, a way to revert, one weekly cost line and three test cases for the most important skill. Asking for more is a wrong finding.

## 4. Every finding has a price

Each finding carries evidence (file and line, a command, a run id), a severity, and a fix cost. S means under an hour and one file, M a day, L more, so you can choose. The report ends with at most five things to do first. In my trial, five of the seven findings cost S.

## 5. Facts about the tool go stale

The review leans on facts about Claude Code: the size at which instruction files stop working well (the docs target under 200 lines), the cut-off of the skill listing (1,536 characters for description plus trigger text), and which hook exit codes block. Each such line carries a `Checked: YYYY-MM` mark, and the skill tells the reviewer to re-check the ones a finding depends on.

## What did not work

- The first version had no answer for a refused API call. Branch protection returned 403 (a plan limit), and "missing" and "not checkable" are different findings. The skill now says "not checked" and looks for a substitute.
- The first inventory command counted `skipped` CI runs together with the rest. Those are runs skipped by path filters, not results. The skill now leaves them out of the green share, and says so.
- The first version did not ask for dated exemptions or for the hook command at all. Both came from running it on real repositories, not from planning it.

If you run agents on real repositories and want to compare reports, you can find me on [LinkedIn](https://www.linkedin.com/in/theuntale).

---

## Numbers and sources

| Claim | Value | Source |
|---|---|---|
| Runs on main, repo A / repo B | 12 success, 0 failed / 22 success, 0 failed (skipped runs excluded) | `gh api 'repos/<owner>/<repo>/actions/runs?branch=main&per_page=100'`, 27 Dec 2026; only the latest runs |
| Findings in the trial | 7, five of cost S | the trial report of 27 Dec 2026 |
| Instruction file sizes | 49 and 96 lines | `wc -l CLAUDE.md` |
| Longest skill description | 482 and 404 characters (listing cut: 1,536) | `grep` of SKILL.md; limit from the official skills page, Checked 2026-12 |
| Hook `onFailure`, 200-line target, cloud-thread settings | official hooks, memory and settings pages | code.claude.com/docs, Checked 2026-12 |
| Branch protection unavailable | HTTP 403 | `gh api repos/<owner>/<repo>/branches/main/protection`, 27 Dec 2026 |

Limit of the first row: the command that produced these counts filtered the branch only, not `event=push`, and counted workflow runs, not commits. The numbers were not recounted; the skill now counts per commit and filters push events.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
