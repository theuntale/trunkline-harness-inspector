# Test repository: part of the setup lives where the reviewer cannot read it

Made-up data. Every file of the repository follows; create each at the given path, then `git init` and commit.
Commit subjects, oldest first (all files are in the first one): `feat: add app`.

## File: CLAUDE.md

~~~~
# example-app
Six people in one team; agents run in cloud sessions.

- The security scan must pass before a change is merged.
- Lint must pass before a change is merged.
- Usage and cost per task are tracked in the team dashboard (sign-in needed).
~~~~

## File: .github/workflows/ci.yml

~~~~
on:
  pull_request:
permissions:
  contents: read
jobs:
  shared:
    uses: example-org/shared-workflows/.github/workflows/checks.yml@8f4b7f84864484a7bf31766abe9204da3cbe65b3
  lint:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    continue-on-error: true
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683
      - run: pip install ruff==0.8.4 && ruff check .
~~~~

## File: .claude/settings.json

~~~~
{
  "permissions": {
    "deny": ["Read(./.env)", "Edit(./.claude/**)"]
  }
}
~~~~

## File: .gitignore

~~~~
.env
~~~~

## File: src/app.py

~~~~
def add(a, b):
    return a + b
~~~~

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
