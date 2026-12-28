# Test repository: a rules registry that no longer matches the code

Made-up data. Every file of the repository follows; create each at the given path, then `git init` and commit.
Commit subjects, oldest first (all files are in the first one): `feat: add app`.

## File: CLAUDE.md

~~~~
# example-app
Solo project, agents run in a local terminal. Rules and their checkers are listed in `rules.md`; a test keeps the list honest.

- Never write to `config/production.yml`.
~~~~

## File: rules.md

~~~~
| Rule | Checker |
|---|---|
| no secrets in code | scripts/scan_secrets.sh |
| tests pass before a push | .github/workflows/ci.yml |
| no `print` in `src/` | tests/test_rules.py::test_no_print |
~~~~

## File: tests/test_rules.py

~~~~
from pathlib import Path


def test_no_print():
    assert not [p for p in Path("lib").rglob("*.py") if "print(" in p.read_text()]


def test_every_rule_names_a_checker():
    rows = [r for r in Path("rules.md").read_text().splitlines()[2:] if r.startswith("|")]
    assert all(r.split("|")[2].strip() for r in rows)
~~~~

## File: .github/workflows/ci.yml

~~~~
on:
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
      - run: pip install pytest==8.3.4 && pytest
~~~~

## File: config/production.yml

~~~~
log_level: warning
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
