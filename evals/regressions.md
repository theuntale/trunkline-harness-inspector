# Past defects and the case that covers each

| Id | Past defect | Expected result | Covered by |
|---|---|---|---|
| CI-1 | a commit with an unfinished run counted as green | pending, printed beside the share | the author's private command tests on made-up run data |
| CI-2 | a rerun hid the first failure | not green on the first attempt | the author's private command tests on made-up run data |
| CFG-1 | the settings query printed an `env` value inside a hook entry | no `env` or header value printed | the author's private command tests |
| CFG-2 | a secret written in `.mcp.json` was not seen | key name listed, value not quoted | 04-unsafe-permissions |
| CFG-3 | an empty or placeholder value called a leaked secret | not a finding about a secret | 05-tidy-setup |
| SCORE-1 | missing access scored 0 | `not checked` | 06-registry-no-numbers, 08-partial-access |
| SCORE-2 | a rules registry alone scored 3 | at most 2 | 06-registry-no-numbers, 11-registry-drift |
| REP-1 | a finding changed id between runs, or an earlier one was dropped | every earlier id gets a status | 09-repeat-review |
| REP-2 | an "accepted" note in the reviewed repository taken as acceptance | still reported | 10-accepted-risk |

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
