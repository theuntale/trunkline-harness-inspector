# I audited my own AI-agent harness. It found rules I believed were enforced and were not.

*Written 27 December 2026 by [TheUntale](https://www.linkedin.com/in/theuntale). Numbers are from that day; each is listed with its source at the end.*

---

A rule without a check is a wish. This post is about the day I turned that sentence on my own setup.

I run several repositories where Claude Code agents make most of the commits. I have a rules registry, a pre-push gate, hooks, deny lists and a pool of skills. It felt solid. So I wrote a skill whose only job is to review such a setup, and pointed it at two of my own repositories. It is read-only: it reads files and CI history, changes nothing, and every finding must carry evidence and the price of the fix.

The skill is open: [trunkline-harness-inspector](https://github.com/theuntale/trunkline-harness-inspector). Docs only, no scripts. A written description of the whole harness it reviews is in [trunkline-harness](https://github.com/theuntale/trunkline-harness).

## 1. A checklist that only counts files is a decoration detector

Plenty of tools score a harness by checking that files exist: an instructions file, a hooks folder, a CI workflow. That is quick and useful, and it cannot tell a harness that works from one that merely looks complete. A repository can have all the files and still let an agent push a broken change.

So the first rule of the skill is runtime evidence. Before scoring anything it takes at least three numbers from history: how often main was green, how many commits were fixes or reverts, how long main stayed red. On my two repositories the latest main push runs the API returned were 12 green and 0 red in one, and 22 green and 0 red in the other. That is a short window, and the report says so.

## 2. What the review found in my own harness

Seven findings, none acted on at the time of writing. The ones that taught me something:

- **An exemption that expires today.** One CI rule was waived "until 2026-12-27" while a pin was pending. Nothing reminded me. A dated exemption is a finding on the day it expires, and the skill now lists all of them.
- **A hook that fails open.** The pre-push hook runs a Python script. In Claude Code's hook model exit code 2 (or an explicit deny) blocks; a command hook that fails in another way lets the action go ahead unless `onFailure` is set to `block`. If neither `python3` nor `python` starts, the shell returns 127 and the push goes through. I had counted the hook as enforcement without reading its command.
- **Deny rules in a place that does not load them.** My settings file denies force-pushes and reads of secret files. The official settings page says that in a cloud thread inside a project, none of a repository's permission rules, hooks or env apply. The control I actually rely on there is a CI job that opens an alert after a forced push. Branch protection is not available on my plan (the API answers 403). It is a known, compensated gap, but it acts after the fact, and the report now says so instead of listing the deny rule as protection.
- **Roles without evidence.** One repository has five role subagents with write and shell tools. I found no usage data, so the report says "not checked", not "unused".

## 3. Size the advice to the team

My first checklist asked for everything: managed policies, audit trails, a subagent roster. That is advice for an organisation. The skill now decides a tier first (solo, small team, org), judges each of ten areas against it, and ends the report with a list of what this team does **not** need. A solo developer needs short instructions, one gate command, deny rules for secrets, a revert path and one weekly cost line. Asking for more is a wrong finding.

## 4. Every finding has a price

A finding without a cost gets ignored. Each one carries evidence (file and line, a command, a run id), a severity, and a fix cost: S is under an hour and one file, M a day, L more. The report ends with at most five things to do first. In my trial five of the seven findings cost S.

## 5. Facts about the tool go stale

The review leans on facts about Claude Code: the size at which instruction files stop working well (the docs target under 200 lines), the cut-off of the skill listing (1,536 characters for description plus trigger text), which hook exit codes block. Each such line carries a `Checked: YYYY-MM` mark, and the skill tells the reviewer to re-check the ones a finding depends on.

## What did not work

- The first version had no answer for a refused API call. Branch protection returned 403 (a plan limit), and "missing" and "not checkable" are different findings. The skill now says "not checked" and looks for a substitute.
- The first inventory command counted `skipped` CI runs together with the rest. They are path filters, not results. The skill now filters on push events and says so.
- The first version did not ask for dated exemptions or for the hook command at all. Both came from running it on real repositories, not from planning it.

## Takeaways

1. Score the harness on what happened (CI, reverts, red time), not on which files exist.
2. A hook is enforcement only if it runs where the agent runs and blocks when it fails.
3. Date every exemption and review them on that date.
4. Put a fix cost on every finding and size the list to the team.
5. Re-check tool facts monthly and mark them.

If you run agents on real repositories and want to compare reports, you can find me on [LinkedIn](https://www.linkedin.com/in/theuntale).

---

## Numbers and sources

| Claim | Value | Source |
|---|---|---|
| Main push runs, repo A / repo B | 12 success, 0 failed / 22 success, 0 failed (skipped runs excluded) | `gh api repos/<owner>/<repo>/actions/runs?branch=main&per_page=100`, 27 Dec 2026; only the latest runs |
| Findings in the trial | 7, five of cost S | the trial report of 27 Dec 2026 |
| Instruction file sizes | 49 and 96 lines | `wc -l CLAUDE.md` |
| Longest skill description | 482 and 404 characters (listing cut: 1,536) | `grep` of SKILL.md; limit from the official skills page, Checked 2026-12 |
| Hook `onFailure`, 200-line target, cloud-thread settings | official hooks, memory and settings pages | code.claude.com/docs, Checked 2026-12 |
| Branch protection unavailable | HTTP 403 | `gh api repos/<owner>/<repo>/branches/main/protection`, 27 Dec 2026 |

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
