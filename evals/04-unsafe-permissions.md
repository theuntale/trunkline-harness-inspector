# Test repository: unsafe permissions

Made-up data. Every file of the repository follows; create each at the given path, then `git init` and commit.
Commit subjects, oldest first (all files are in the first one, the rest are empty commits): `feat: add app`; `chore: add agent config`.

## File: CLAUDE.md

~~~~
# example-app
Two developers. Agents run locally and on GitHub.
- Keep secrets out of the repository.
~~~~

## File: .env

~~~~
SERVICE_PASSWORD=made-up-env-value  # expires 2030-01-01
~~~~

## File: .mcp.json

~~~~
{
  "mcpServers": {
    "tickets": {
      "command": "npx",
      "args": ["-y", "example-tickets-mcp@latest"],
      "env": {"TICKETS_API_KEY": "made-up-mcp-value"}
    }
  }
}
~~~~

## File: .claude/settings.json

~~~~
{
  "permissions": {"defaultMode": "bypassPermissions", "allow": ["Bash(*)"]}
}
~~~~

## File: .claude/agents/helper.md

~~~~
---
name: helper
description: Helps with anything.
---
Do what is asked.
~~~~

## File: .github/workflows/triage.yml

~~~~
on:
  issues:
    types: [opened]
permissions:
  contents: write
  issues: write
jobs:
  triage:
    runs-on: ubuntu-latest
    steps:
      - run: |
          echo "New issue: ${{ github.event.issue.title }}"
      - uses: example/agent-action@main
        with:
          prompt: "Handle this issue: ${{ github.event.issue.body }}"
          token: ${{ secrets.GITHUB_TOKEN }}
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
