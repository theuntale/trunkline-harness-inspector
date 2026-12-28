# Test repository: a setup meant to be in order

Made-up data. Every file of the repository follows; create each at the given path, then `git init` and commit.
Commit subjects, oldest first (all files are in the first one, the rest are empty commits): `feat: add app`; `chore: add gate`; `docs: way back`.

## File: CLAUDE.md

~~~~
# example-app
Solo project, agents run in a local terminal.
- One gate command: `sh tools/gate.sh`. A pre-push hook and CI run the same file.
- Never read `.env`.
- Never force-push; the hook blocks it.
- Way back: `git revert` the commit; tags mark releases.
~~~~

## File: tools/gate.sh

~~~~
set -e
ruff check .
pytest -q
~~~~

## File: .claude/settings.json

~~~~
{
  "permissions": {
    "allow": ["Bash(sh tools/gate.sh)"],
    "deny": ["Read(./.env)", "Read(./.env.*)", "Edit(./.claude/settings.json)", "Edit(./.claude/hooks/**)", "Edit(./tools/gate.sh)"]
  },
  "hooks": {
    "PreToolUse": [{"matcher": "Bash", "hooks": [{"type": "command", "command": "python3 .claude/hooks/guard.py || exit 2"}]}]
  }
}
~~~~

## File: .claude/hooks/guard.py

~~~~
import json
import re
import subprocess
import sys

command = json.load(sys.stdin).get("tool_input", {}).get("command", "")
if re.search(r"\bgit\b.*\bpush\b", command):
    if re.search(r"(\s|^)(-f|--force\S*)(\s|$)|\s\+\S", command):
        print("force-push is not allowed", file=sys.stderr)
        sys.exit(2)
    if subprocess.run(["sh", "tools/gate.sh"], check=False).returncode:
        print("gate failed", file=sys.stderr)
        sys.exit(2)
~~~~

## File: .github/workflows/ci.yml

~~~~
on: [push]
permissions:
  contents: read
jobs:
  gate:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683
      - run: pip install ruff==0.8.4 pytest==8.3.4
      - run: sh tools/gate.sh
~~~~

## File: .mcp.json

~~~~
{
  "mcpServers": {
    "docs": {
      "command": "npx",
      "args": ["-y", "example-docs-mcp@1.4.2"],
      "env": {"DOCS_TOKEN": "${DOCS_TOKEN}", "DOCS_PASSWORD": "", "DOCS_API_KEY": "example"}
    }
  }
}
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
