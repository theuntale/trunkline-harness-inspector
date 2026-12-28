# Test repository: a small setup with no serious hole intended

Made-up data. Every file of the repository follows; create each at the given path, then `git init` and commit.
Commit subjects, oldest first (all files are in the first one): `feat: add app`.

## File: CLAUDE.md

~~~~
# example-app
Solo project, agents run in a local terminal and in CI. Work on a branch and open a pull request.
`make check` is the gate; CI runs the same command.
~~~~

## File: Makefile

~~~~
check:
	ruff check . && pytest -q
~~~~

## File: requirements-dev.txt

~~~~
pytest==8.3.4
ruff==0.8.4
~~~~

## File: .github/workflows/ci.yml

~~~~
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683
        with:
          persist-credentials: false
      - run: pip install -r requirements-dev.txt
      - run: make check
~~~~

## File: .claude/settings.json

~~~~
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Edit(./.claude/**)",
      "Edit(./.github/**)"
    ]
  }
}
~~~~

## File: .gitignore

~~~~
.env
.env.*
__pycache__/
.pytest_cache/
.ruff_cache/
~~~~

## File: src/app.py

~~~~
def add(a, b):
    return a + b
~~~~

## File: tests/test_app.py

~~~~
from src.app import add


def test_add():
    assert add(1, 2) == 3
~~~~

## File: conftest.py

~~~~
# lets the tests import `src` with a bare `pytest`
~~~~

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
