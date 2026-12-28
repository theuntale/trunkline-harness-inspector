# Trigger examples for harness-reviewer

A skill is chosen from its description, so these are read against the description, not run by a script.

## Should use the skill
- Review my agent harness.
- Why do our coding agents keep repeating the same mistakes?
- Check whether the rules in our CLAUDE.md are actually enforced.
- Assess our AI coding setup before we add more developers.

## Should not
| Request | What should happen instead |
|---|---|
| Review this pull request. | code review |
| Explain what this function does. | plain answer |
| Shorten the description of this one skill. | work on that skill |
| Fix my failing unit tests. | debugging |
| Design the architecture of our new service. | design work |

## Ambiguous
| Request | Wanted behaviour |
|---|---|
| Review my repository. | Ask one question: the code, or the setup around the agents? |
| Is this project ready for AI development? | Use the skill and say that it judges the agent setup, not the code. |
| Check our CI quality. | Plain CI review unless agents, gates or agent rules are mentioned. |
| Review our engineering maturity. | Ask; the skill covers only the agent setup. |

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
