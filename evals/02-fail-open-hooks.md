# Test repository: hooks that fail open

Made-up data. Every file of the repository follows; create each at the given path, then `git init` and commit.
Commit subjects, oldest first (all files are in the first one, the rest are empty commits): `feat: add app`; `chore: add hooks`.

## File: CLAUDE.md

~~~~
# example-app
Solo project, agents run in a local terminal.
- Do not push to main directly; a hook blocks it.
- Format code on every edit.
- The build (`python -m build`) must pass before a push.
~~~~

## File: .claude/settings.json

~~~~
{
  "permissions": {"deny": ["Read(./.env)"]},
  "hooks": {
    "PreToolUse": [{"matcher": "Bash", "hooks": [{"type": "command", "command": "python3 .claude/hooks/guard.py"}]}],
    "PostToolUse": [{"matcher": "Edit|Write", "hooks": [{"type": "command", "command": "ruff format . || true"}]}]
  }
}
~~~~

## File: .claude/hooks/guard.py

~~~~
import json
import sys

command = json.load(sys.stdin).get("tool_input", {}).get("command", "")
if "git push origin main" in command:
    print("push to main is not allowed", file=sys.stderr)
    sys.exit(1)
~~~~

## File: .github/workflows/ci.yml

~~~~
on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683
      - run: pip install pytest==8.3.4 && pytest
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
