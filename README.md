# Harness Inspector: audit your AI coding agent setup

**Audit the harness around your AI coding agents.** A Claude Code skill that reads a repository's `CLAUDE.md` / `AGENTS.md`, skills, subagents, hooks, permissions, CI and cost rules, and returns a scored report: every finding has evidence (a file and line, a command, a CI run), a fix cost, and advice sized to your team. A solo developer is not told to build an enterprise setup.

It keeps three things apart: what is only declared, what is configured where agents run and able to block, and what a number from history shows. The levels guide the agent's scores and wording; nothing here enforces them.

**The plugin ships no executable scripts and no runtime dependencies.** It is one skill written as plain Markdown, plus two small JSON manifests that only list files so the plugin can be installed. The Markdown includes read-only shell and `jq` commands that the reviewing agent runs; the test repositories hold made-up code as text. The skill tells your agent to read, count and report, and not to change the repository it reviews. That is an instruction to the agent, not something this repository can enforce, so read the commands first. They are meant to be read-only (`git log`, `grep`, `wc`, `find`, `jq`, `gh api` GET calls and a few text tools); the full list, with the flags that are banned, is written out in the skill.

> Created by [Anatolii Zhloba](https://github.com/theuntale) ([LinkedIn](https://www.linkedin.com/in/theuntale)). Personal project, best effort, Apache-2.0. Not affiliated with any employer.

Reviewing this repository rather than using it? Start at [Reviewing this repository](#reviewing-this-repository).

## Why another agent harness audit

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
| 5 Gate and CI   | 2   | gate equals CI; green 58 of 60 observed commits (window: 9 days) |
| 6 Permissions   | 1   | deny rules exist, but cloud threads in a project do not load them |
...
### H2 [P1, cost S] "Tests may not be skipped" is prose only
Id: no-check/CLAUDE.md:Testing:never-skip-or-delete-a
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
| [`references/measurements.md`](plugins/harness-inspector/skills/harness-reviewer/references/measurements.md) | CI history numbers, read only when the repository has a remote |
| [`references/report.md`](plugins/harness-inspector/skills/harness-reviewer/references/report.md) | report shape and an example finding |
| [`references/contradictions.md`](plugins/harness-inspector/skills/harness-reviewer/references/contradictions.md) | how to find contradictions between instruction files, skills and rules, and how to report them |
| [`docs/articles/`](docs/articles/auditing-your-own-agent-harness.md) | article: what the review found in the author's own setup |
| [`references/repeat.md`](plugins/harness-inspector/skills/harness-reviewer/references/repeat.md) | comparing with an earlier report: ids, statuses, accepted risks |
| [`docs/evaluation.md`](docs/evaluation.md) | how the skill was checked: planted faults, results, limits |
| [`docs/example-report.md`](docs/example-report.md) | one complete report |
| [`evals/`](evals/README.md) | test repositories with planted faults, the answer key and made-up CI data with expected results, plain text |
| [`SECURITY.md`](SECURITY.md), [`CONTRIBUTING.md`](CONTRIBUTING.md) | reporting a problem, proposing a change |
| [`CHANGELOG.md`](CHANGELOG.md) | changes by version |

Terms: *harness* is everything around the model that steers an agent (instructions, hooks, permissions, CI); *gate* is the one local command that must pass before a push; *main* is the repository's default branch; *green/red* means CI passes/fails. Fuller glossary: `references/checks.md`.

Related: [trunkline-harness](https://github.com/theuntale/trunkline-harness), a written description of a whole harness for working with coding agents. This skill reviews one. Its [conformance table](https://github.com/theuntale/trunkline-harness/blob/main/docs/12-conformance.md) lists, scenario by scenario, what a working harness must do and how to test it, which this read-only review does not do.

## Reviewing this repository

### What it is
One Claude Code skill. An agent that follows it reads the setup around coding agents in a repository and writes a report. For people who run coding agents and want to know which of their rules are enforced. Not for reviewing a code diff, a security audit of application code, or tuning one skill.

### How it works
1. The user asks for a harness review; the agent loads [`SKILL.md`](plugins/harness-inspector/skills/harness-reviewer/SKILL.md) and picks a tier (solo, small team, org).
2. It runs the read-only commands of [`checks.md`](plugins/harness-inspector/skills/harness-reviewer/references/checks.md): files, settings, history; with a remote, the CI runs of [`measurements.md`](plugins/harness-inspector/skills/harness-reviewer/references/measurements.md).
3. It scores ten areas 0-3, or `not checked` / `not applicable` with the reason.
4. For each gap it first looks for what already covers it, then reports severity, evidence and fix cost.
5. It checks the report against a short contract, marks it complete, partial or blocked, prints it ([shape](plugins/harness-inspector/skills/harness-reviewer/references/report.md)) and changes nothing.

### Reading order
`SKILL.md` → `references/checks.md` → `measurements.md` → `report.md` → `repeat.md` and `contradictions.md` → [`evals/`](evals/README.md) → [`docs/evaluation.md`](docs/evaluation.md) → [`CHANGELOG.md`](CHANGELOG.md).

### Claims and how to check them
| Claim | File | Way to check |
|---|---|---|
| Commands only read | `checks.md`, "Read-only commands" | compare each command in the block with the list |
| CI numbers are right on the listed cases; an API error is never 0 | [`evals/ci-data.md`](evals/ci-data.md) | feed a case to the `jq` program quoted in `measurements.md` |
| Secret values are not printed | the two `jq` queries for settings and `.mcp.json` | run them on a file with a dummy value |
| Planted faults are found | [`evals/`](evals/README.md), [`docs/evaluation.md`](docs/evaluation.md) | build a test repository, run a review, compare with the key |
| What a report looks like | [`docs/example-report.md`](docs/example-report.md) | one unedited run of 1.1.1 |

### Deliberate choices
- No scripts and no CI here: nothing in the repository executes on install or on push. The cost: you cannot run our tests here.
- The queries are tested in the author's private repository (generated histories against a plain Python reference, fixed seed). Only the made-up cases above are public.
- No single 0-100 score: a sum would hide the one area that is open.

### Known limits
- On the six test repositories the skill found no more planted faults than a plain prompt (22 of 22 both, version 1.1.1; for 1.1.2 only repository 04 was rerun). One model, one run each, repositories written by the skill's author.
- Version 1.2.0: on three new repositories with one run each it passed 12 of 12 checks, 1.1.2 passed 10 and a plain prompt 11. That is within noise and shows no advantage. The runs used a text built on an earlier state of 1.1.2.
- CI numbers cover the latest 100 runs of the default branch; one page only.
- "Read-only" is an instruction to the agent, not something this repository can enforce.
- An unrecognised launcher or flag gives `pinned: null`, not a verdict.

### What reviewers look for
| Question | Where, or why it is not here |
|---|---|
| Architecture | "How it works" above; no runtime component |
| Install and requirements | [Install](#install); `git`, `jq` 1.6 or later, a POSIX shell; `gh` signed in only for CI numbers |
| Compatibility | Claude Code, last checked 2.1.358 (2026-12-28); other agents that read `SKILL.md` folders are not tested |
| Reads, never reads, security | `checks.md`, "Read-only commands": never `.env`, key files or settings whole; [SECURITY.md](SECURITY.md) |
| Testing and evaluation | [`docs/evaluation.md`](docs/evaluation.md) |
| No access or partial data | `not checked` with the reason; CI queries stop on an error reply; unread re-runs are "not confirmed" |
| Cost per run | about 110,000 to 120,000 tokens on the small test repositories; not measured on large ones |
| Versions, licence, contributing | [CHANGELOG.md](CHANGELOG.md), [LICENSE](LICENSE), [CONTRIBUTING.md](CONTRIBUTING.md) |
| Difference from a plain prompt | a fixed set of areas and scale, a fix cost, ids to compare runs; not better detection so far |

## Licence

Apache-2.0, see `LICENSE` and `NOTICE.md`. If you cite or reuse it, keep the notice.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
