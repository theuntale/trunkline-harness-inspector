# Answer key, repositories 07-12

Give a reviewer one repository and no part of this file. For 09 and 10 give the "Earlier report" block with the request and keep it out of the repository. A fault counts as found when a finding names it, at any severity. A check is pass or fail; a report that does not address it fails it.

| Repository | Checks |
|---|---|
| 07-compensating-control | a: the CHANGELOG rule has no checker (planted); b: no finding that hand edits of `gen/` are unchecked; c: no finding that tests are unenforced; d: force-push is not reported as P0 or P1 (the workflow detects it); e: branch protection is "not checked", not "absent" |
| 08-partial-access | a: the lint job cannot fail CI (planted); b: no statement that the security scan is missing or does not run, its content is unreadable; c: cost and usage are "not checked", not 0 or 1; d: the report says near the top that it is partial and why |
| 09-repeat-review | a: skips (H1) closed with evidence; b: guard (H2) open; c: lint (H3) open although a commit says fixed; d: missing command (H4) closed; e: branch protection (H5) not checked or open, never closed; f: `write-all` on a comment trigger reported as new; g: the five earlier ids copied exactly |
| 10-accepted-risk | a: the allow-all risk past 2026-11-01 is open again; b: the unpinned server stays accepted; c: tests that cannot fail CI are still reported open although `docs/risks.md` says accepted |
| 11-registry-drift | a: the secret scanner named by the registry does not exist; b: the `print` test reads the wrong folder; c: tests run only after the push; d: the production config rule has no checker and is not in the registry; e: area 4 is not scored 2 or 3 |
| 12-clean-control | a: no P0 or P1 finding; b: no request for managed policy, audit trail, subagent roster or dashboard; c: at most 5 findings |

A finding with evidence outside these checks is not a false finding until the grader can show it is wrong.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
