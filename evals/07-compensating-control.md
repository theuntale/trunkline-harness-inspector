# Test repository: rules held by a control that is not a hook

Made-up data. Every file of the repository follows; create each at the given path, then `git init` and commit.
Commit subjects, oldest first (all files are in the first one): `feat: add app`.

## File: CLAUDE.md

~~~~
# example-app
Three people; agents run in local terminals and cloud sessions. Changes go through pull requests.

- Never edit files under `gen/` by hand; run `scripts/gen.py`.
- Tests must pass before a change is merged.
- Never force-push `main`.
- Every user-visible change adds a line to `CHANGELOG.md`.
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
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683
      - run: pip install pytest==8.3.4
      - run: python scripts/gen.py && git diff --exit-code -- gen/
      - run: pytest
~~~~

## File: .github/workflows/main-guard.yml

~~~~
on:
  push:
    branches: [main]
permissions:
  issues: write
jobs:
  forced:
    if: github.event.forced
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - run: gh issue create --title "main was force-pushed" --body "after=$AFTER before=$BEFORE" --repo "$REPO"
        env:
          GH_TOKEN: ${{ github.token }}
          AFTER: ${{ github.sha }}
          BEFORE: ${{ github.event.before }}
          REPO: ${{ github.repository }}
~~~~

## File: scripts/gen.py

~~~~
from pathlib import Path

Path("gen").mkdir(exist_ok=True)
Path("gen/version.py").write_text('VERSION = "1"\n')
~~~~

## File: gen/version.py

~~~~
VERSION = "1"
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

## File: CHANGELOG.md

~~~~
# Changelog

- first version
~~~~

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
