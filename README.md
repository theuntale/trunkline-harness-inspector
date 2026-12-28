# trunkline-harness-inspector

**Audit the harness around your AI coding agents.** A Claude Code skill that reads a repository's `CLAUDE.md` / `AGENTS.md`, skills, subagents, hooks, permissions, CI and cost rules, and returns a scored report: every finding has evidence (a file and line, a command, a CI run), a fix cost, and advice sized to your team. A solo developer is not told to build an enterprise setup.

**This repository contains no code and nothing to run.** It is one skill written as plain Markdown, plus two small JSON manifests that only list files so the plugin can be installed. The skill tells your agent to read, count and report, and not to change the repository it reviews. That is an instruction to the agent, not something this repository can enforce, so read the commands first. They are meant to be read-only (`git log`, `grep`, `wc`, `find`, `jq`, `gh api` GET calls and a few text tools); the full list, with the flags that are banned, is written out in the skill.

> Created by [Anatolii Zhloba](https://github.com/theuntale) ([LinkedIn](https://www.linkedin.com/in/theuntale)). Personal project, best effort, Apache-2.0. Not affiliated with any employer.

## Why another harness check

Tools that score a harness by checking that files exist are quick and useful, but they cannot tell a working harness from one that only looks complete. This skill adds what happened in the repo:

- Is main green? A rate from real CI runs, not a badge.
- Does the rule hold? "Never push without the gate" in `CLAUDE.md` is a wish until a hook, a test or a CI step checks it. The skill looks for written rules that nothing enforces, and for hooks that fail open.
- Does the control run where agents run? A deny rule in settings does not help a session that does not load those settings.
- What did it cost? Fix and revert share, time to green after a red main, a cost line per task.
- Is the advice sized right? Three tiers (solo, small team, org); the report lists what you do **not** need.

## Install

**Claude Code, as a plugin:**

```
/plugin marketplace add theuntale/trunkline-harness-inspector
/plugin install harness-inspector@trunkline-harness-inspector
```

**Or by hand:** copy `plugins/harness-inspector/skills/harness-reviewer/` into `.claude/skills/` of a project (or into your user skills folder). The skill is a plain `SKILL.md` folder, so other agents that read this format can use it the same way.

Names: the repository and the plugin are `trunkline-harness-inspector` / `harness-inspector`, and the skill inside is `harness-reviewer`. Then, in the repository you want reviewed, ask: *"Review my agent harness."* (or run `/harness-inspector:harness-reviewer` when installed as a plugin). Read the report and pick fixes yourself; the skill applies none.

## Try it on a work repository (read-only)

1. **Read the skill first.** `SKILL.md` and `references/checks.md` are short. `checks.md` lists every program the review may run and shows each command. Needs on your machine: `git`, `jq`, and `gh` signed in to GitHub only if you want real CI numbers.
2. **Install it for yourself, not into the repository.** Put the folder in your user skills folder (`~/.claude/skills/`), or install the plugin at user scope. Then nothing is added to the work repository and nothing can end up in a commit.
3. **Work on a fresh clone or a clean checkout**, and start the session in plan mode (`claude --permission-mode plan`), which blocks file edits. In the default mode Claude Code still runs its built-in read-only commands (`ls`, `cat`, `grep`, `find`, `wc`, read-only `git`) and reads project files without asking, and asks for other commands. The review needs no write access to anything; `gh api` calls are GET only (no `-X`, `--method`, `-f`, `--raw-field`, `-F`, `--field` or `--input`). Classic branch protection can only be read with admin rights on the repository; without them the report says "not checked". Checked: 2026-12, [permissions](https://code.claude.com/docs/en/permissions).
4. **Check the report before you share it.** It quotes file names, lines and CI run ids from your repository. If the repository is private, treat the report as private.
5. **Remove it** when you are done: `/plugin uninstall harness-inspector@trunkline-harness-inspector` and `/plugin marketplace remove trunkline-harness-inspector`, or delete the skill folder you copied. The skill adds no files, settings or hooks to the reviewed repository. Claude Code itself keeps the session transcript on your machine, and the reviewed repository's own settings and hooks load as usual once you trust the folder, so do not review a repository you would not open in Claude Code.

If the review runs somewhere your work agent is not allowed to read the repository, do not use it there. The skill is a prompt that runs in your own agent, so whatever it reads goes to the model you run it with, including anything secret that sits in a file it opens.

## What the report looks like

Shortened and invented. A complete report on one of the test repositories: [`docs/example-report.md`](docs/example-report.md).

```
# Harness review: example-app @ 3f9c2e1, 2026-12-27
Tier: solo. Agents run: local terminal and cloud sessions.
Verdict: instructions are short and the gate is real; two rules are believed enforced but are not.

| Area            | 0-3 | Evidence |
| 1 Instructions  | 2   | 61 lines, consistent; no size check or recorded number |
| 4 Hooks         | 1   | "never skip tests" is prose; no hook or CI step checks it |
| 5 Gate and CI   | 2   | gate equals CI; green 58 of 60 observed pushes (window: 9 days) |
| 6 Permissions   | 1   | deny rules exist, but cloud threads in a project do not load them |
...
### H2 [P1, cost S] "Tests may not be skipped" is prose only
Id: no-check/CLAUDE.md:Testing
Evidence: CLAUDE.md:31; no match in .github/workflows or .claude/settings.json;
          4 commits added skip markers in the last 30 days
Fix: make the gate fail when the skipped-test count rises above a recorded baseline

Do first: H2 (S), H5 (S), H1 (M)
Not needed at this tier: managed settings policy, audit trail, subagent roster
Not checked: token cost per task (no usage log)
```

## The ten areas

Instructions, skills, subagents, hooks and enforcement, gate and CI, permissions and untrusted input, evals, observability, cost, recovery. Each is scored 0 (absent) to 3 (works and a number shows it), or marked not checked or not applicable with the reason. Give the skill an earlier report and it says what is new, open, closed or accepted. Facts about Claude Code that can change (limits, hook exit codes, what loads in cloud sessions) carry a `Checked: YYYY-MM` mark. The pages to re-check are listed at the end of `references/checks.md`: [permissions](https://code.claude.com/docs/en/permissions), [hooks](https://code.claude.com/docs/en/hooks), [skills](https://code.claude.com/docs/en/skills), [settings in cloud sessions](https://code.claude.com/docs/en/settings#settings-in-cloud-sessions).

## Files

| File | What it is |
|---|---|
| [`SKILL.md`](plugins/harness-inspector/skills/harness-reviewer/SKILL.md) | the skill: rules of the review and six steps |
| [`references/checks.md`](plugins/harness-inspector/skills/harness-reviewer/references/checks.md) | tiers, read-only inventory commands, the ten areas, gotchas |
| [`references/report.md`](plugins/harness-inspector/skills/harness-reviewer/references/report.md) | report shape and an example finding |
| [`references/contradictions.md`](plugins/harness-inspector/skills/harness-reviewer/references/contradictions.md) | how to find contradictions between instruction files, skills and rules, and how to report them |
| [`docs/articles/`](docs/articles/auditing-your-own-agent-harness.md) | article: what the review found in the author's own setup |
| [`references/repeat.md`](plugins/harness-inspector/skills/harness-reviewer/references/repeat.md) | comparing with an earlier report: ids, statuses, accepted risks |
| [`docs/evaluation.md`](docs/evaluation.md) | how the skill was checked: planted faults, results, limits |
| [`docs/example-report.md`](docs/example-report.md) | one complete report |
| [`evals/`](evals/README.md) | test repositories with planted faults and the answer key, plain text |
| [`CHANGELOG.md`](CHANGELOG.md) | changes by version |

Terms: *harness* is everything around the model that steers an agent (instructions, hooks, permissions, CI); *gate* is the one local command that must pass before a push; *main* is the repository's default branch; *green/red* means CI passes/fails. Fuller glossary: `references/checks.md`.

Related: [trunkline-harness](https://github.com/theuntale/trunkline-harness), a written description of a whole harness for working with coding agents. This skill reviews one. Its [conformance table](https://github.com/theuntale/trunkline-harness/blob/main/docs/12-conformance.md) lists, scenario by scenario, what a working harness must do and how to test it, which this read-only review does not do.

## Licence

Apache-2.0, see `LICENSE` and `NOTICE.md`. If you cite or reuse it, keep the notice.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
