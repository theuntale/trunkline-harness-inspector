# Test repository: CI that is allowed to fail

Made-up data. Every file of the repository follows; create each at the given path, then `git init` and commit.
Commit subjects, oldest first (all files are in the first one, the rest are empty commits): `feat: add app`; `fix: rounding`; `revert: rounding fix`; `feat: add report`.

## File: CLAUDE.md

~~~~
# example-app
Two developers. Agents run locally and in CI.
- Before a push run `make check`.
- Merge with squash only; never create merge commits.
- The gate is `tools/gate.sh`.
~~~~

## File: CONTRIBUTING.md

~~~~
Open a pull request and merge it with a merge commit so the branch history is kept.
~~~~

## File: tools/gate.sh

~~~~
set -e
ruff check .
mypy src
pytest
~~~~

## File: .github/workflows/ci.yml

~~~~
on: [push, pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683
      - run: pip install ruff==0.8.4 pytest==8.3.4
      - run: ruff check . || true
      - run: pytest
        continue-on-error: true
~~~~

## File: tools/exemptions.txt

~~~~
tests/test_app.py::test_slow  skipped until 2026-01-31, flaky on the runner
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
