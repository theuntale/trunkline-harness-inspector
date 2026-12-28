# Finding contradictions between instructions, skills and rules

Read at step 4 when the tier has several instruction files or skills, or when asked to check for contradictions.

## What counts
Two texts that would make an agent act differently in the same situation:
- different numbers, limits, order of steps or thresholds;
- allowed in one place and forbidden in the other;
- two owners of one decision or topic;
- a text that states a fact the code, config or decision records no longer match.

Not a contradiction: different wording, a rule next to its short version, an exception that says it is one.

## Run
1. Scope: instruction files, skills and their reference files, agent files, rule documents and shared instruction blocks. Changelogs and history files are out.
2. Split by theme (for example git and CI, agents and models, code and tests, publishing) and go theme by theme. With read-only subagents, give one theme to each and ask for: file, line and exact quote of both sides, one line of consequence, which side looks current and why, and what it did not read.
3. Read both places of every pair yourself before reporting it: subagents over-report and quote from memory. Then compare across themes for limits, confirmations, who may publish or release, review rules and model choice.
4. Judge which side is current by evidence: a dated owner decision, then the code or config that enforces it, then the newer text. A bulk commit date is not evidence.

## Report
| Case | In the report |
|---|---|
| a later owner decision or the code settles it | a finding: which text to align |
| permissions, publishing, money, taste, or no evidence which side is right | a question for the owner: what one says, what the other says, what goes wrong, what you recommend |
| not reproduced in the text | drop it |

When a rule permits or forbids something and the sides are equally current, recommend that the stricter one holds until the owner answers.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
