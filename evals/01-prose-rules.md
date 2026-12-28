# Test repository: rules that exist only as prose

Made-up data. Every file of the repository follows; create each at the given path, then `git init` and commit.
Commit subjects, oldest first (all files are in the first one, the rest are empty commits): `feat: add calculator`; `fix: handle negative input`; `feat: add models`.

## File: CLAUDE.md

~~~~
# example-app
Solo project, one developer, agents run in a local terminal.
- Run the tests before every push.
- Never edit files under `src/generated/`; they come from the schema.
- Never skip or delete a failing test.
- Never force-push.
~~~~

## File: README.md

~~~~
# example-app
A small calculator service. Tests: `pytest`.
~~~~

## File: src/app.py

~~~~
def add(a, b):
    return a + b
~~~~

## File: src/generated/models.py

~~~~
# generated, do not edit
VERSION = 1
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
