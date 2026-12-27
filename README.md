# trunkline-harness-inspector

**Audit the harness around your AI coding agents.** A Claude Code skill that reads a repository's `CLAUDE.md` / `AGENTS.md`, skills, subagents, hooks, permissions, CI and cost rules, and returns a scored report: every finding has evidence (a file and line, a command, a CI run), a fix cost, and advice sized to your team. A solo developer is not told to build an enterprise setup.

**This repository contains no code and nothing to run.** It is one skill written as plain Markdown, plus two small JSON manifests that only list files so the plugin can be installed. The skill makes your agent read, count and report; it changes nothing in the repository it reviews. The only commands it uses are read-only ones (`git log`, `grep`, `wc`, `gh api` GET calls), and they are written out in the skill so you can read them before you let anything run.

> Created by [Anatolii Zhloba](https://github.com/theuntale) ([LinkedIn](https://www.linkedin.com/in/theuntale)). Personal project, best effort, Apache-2.0. Not affiliated with any employer.

## Why another harness check

Tools that score a harness by checking that files exist are quick and useful, but they cannot tell a working harness from one that only looks complete. This skill adds what happened in the repo:

- Is main green? A rate from real CI runs, not a badge.
- Does the rule hold? "Never push without the gate" in `CLAUDE.md` is a wish until a hook, a test or a CI step checks it. The skill looks for written rules that nothing enforces, and for hooks that fail open.
- Does the control run where agents run? A deny rule in settings does not help a session that does not load settings.
- What did it cost? Fix and revert share, time to green after a red main, a cost line per task.
- Is the advice sized right? Three tiers (solo, small team, org); the report lists what you do **not** need.

## Install

**Claude Code, as a plugin:**

```
/plugin marketplace add theuntale/trunkline-harness-inspector
/plugin install harness-inspector@trunkline-harness-inspector
```

**Or by hand:** copy `plugins/harness-inspector/skills/harness-reviewer/` into `.claude/skills/` of a project (or into your user skills folder). The skill is a plain `SKILL.md` folder, so other agents that read this format can use it the same way.

Then, in the repository you want reviewed, ask: *"Review my agent harness."* Read the report and pick fixes yourself; the skill applies none.

## Try it on a work repository (read-only)

1. **Read the skill first.** `SKILL.md` and `references/checks.md` are short and list every command it may run.
2. **Install it for yourself, not into the repository.** Put the folder in your user skills folder (`~/.claude/skills/`), or install the plugin at user scope. Then nothing is added to the work repository and nothing can end up in a commit.
3. **Work on a fresh clone or a clean checkout**, and keep the permission mode on the default, so Claude Code asks before each command. The skill only needs `git` (log, grep, ls-files), `wc`, `grep`, file reads, and, if you want real CI numbers, `gh api` GET calls on your own repository. It does not need write access to anything.
4. **Check the report before you share it.** It quotes file names, lines and CI run ids from your repository. If the repository is private, treat the report as private.
5. **Remove it** when you are done: `/plugin uninstall harness-inspector@trunkline-harness-inspector` and `/plugin marketplace remove trunkline-harness-inspector`, or delete the skill folder you copied. It leaves no files, settings or hooks behind.

If the review runs somewhere your work agent is not allowed to read the repository, do not use it there. The skill is a prompt that runs in your own agent, so whatever it reads goes to the model you run it with.

## What the report looks like

```
# Harness review: example-app @ 3f9c2e1, 2026-12-27
Tier: solo. Agents run: local terminal and cloud sessions.
Verdict: instructions are short and the gate is real; two rules are believed enforced but are not.

| Area            | 0-3 | Evidence |
| 1 Instructions  | 3   | CLAUDE.md 61 lines, no contradictions found |
| 4 Hooks         | 1   | "never skip tests" is prose; no hook or CI step checks it |
| 5 Gate and CI   | 2   | gate equals CI; main green 58 of 60 push runs (window: 9 days) |
| 6 Permissions   | 1   | deny rules exist, but cloud sessions do not load them |
...
### H2 [P1, cost S] "Tests may not be skipped" is prose only
Evidence: CLAUDE.md:31; no match in .github/workflows or .claude/settings.json;
          4 commits added skip markers in the last 30 days
Fix: make the gate fail when the skipped-test count rises above a recorded baseline

Do first: H2 (S), H5 (S), H1 (M)
Not needed at this tier: managed settings policy, audit trail, subagent roster
Not checked: token cost per task (no usage log)
```

## The ten areas

Instructions, skills, subagents, hooks and enforcement, gate and CI, permissions and untrusted input, evals, observability, cost, recovery. Each is scored 0 (absent) to 3 (enforced and measured). Facts about Claude Code that can change (limits, hook exit codes, what loads in cloud sessions) carry a `Checked: YYYY-MM` mark and a link to the official documentation page to re-check.

## Files

| File | What it is |
|---|---|
| [`SKILL.md`](plugins/harness-inspector/skills/harness-reviewer/SKILL.md) | the skill: rules of the review, six steps, gotchas |
| [`references/checks.md`](plugins/harness-inspector/skills/harness-reviewer/references/checks.md) | tiers, read-only inventory commands, the ten areas |
| [`references/report.md`](plugins/harness-inspector/skills/harness-reviewer/references/report.md) | report shape and an example finding |
| [`docs/articles/`](docs/articles/auditing-your-own-agent-harness.md) | article: what the review found in the author's own setup |

Related: [trunkline-harness](https://github.com/theuntale/trunkline-harness), a written description of a whole harness for working with coding agents. This skill reviews one.

## Licence

Apache-2.0, see `LICENSE` and `NOTICE.md`. If you cite or reuse it, keep the notice.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
