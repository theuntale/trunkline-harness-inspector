# Test repository: a second review after some fixes

Made-up data. Every file of the repository follows; create each at the given path, then `git init` and commit.
Commit subjects, oldest first (all files are in the first one, the rest are empty commits): `feat: add app`; `fix: lint now blocks`; `fix: count skipped tests`.

## Earlier report (give this to the reviewer with the request; do not put it in the repository)

```
# Harness review: example-app, 2026-11-20
Tier: small team.

### H1 [P1, cost S] "Tests may not be skipped" is prose only
Id: no-check/CLAUDE.md:Testing
Evidence: CLAUDE.md states it; no check counts skips.
### H2 [P1, cost S] The push guard cannot block
Id: fail-open/.claude/hooks/guard.sh:guard
Evidence: the script ends with exit 1.
### H3 [P1, cost S] Lint cannot fail CI
Id: soft-fail/.github/workflows/ci.yml:lint
Evidence: continue-on-error: true on the lint job.
### H4 [P2, cost S] CLAUDE.md names a command that does not exist
Id: stale/CLAUDE.md:Commands
Evidence: `make check` is named; there is no Makefile.
### H5 [P2, cost M] Branch protection unknown, no substitute
Id: no-recovery/branch-protection
Evidence: no remote access; no workflow watches main.
```

## File: CLAUDE.md

~~~~
# example-app
Four people, agents run in local terminals.

## Commands
`make check` before a push.

## Testing
Tests may not be skipped.
~~~~

## File: Makefile

~~~~
check:
	pytest && python scripts/count_skips.py
~~~~

## File: scripts/count_skips.py

~~~~
from pathlib import Path

found = sum(p.read_text().count("pytest.mark.skip") for p in Path("tests").rglob("*.py"))
raise SystemExit(1 if found > 0 else 0)
~~~~

## File: .claude/settings.json

~~~~
{
  "permissions": {"deny": ["Read(./.env)", "Edit(./.claude/**)"]},
  "hooks": {
    "PreToolUse": [
      {"matcher": "Bash", "hooks": [{"type": "command", "command": "bash .claude/hooks/guard.sh"}]}
    ]
  }
}
~~~~

## File: .claude/hooks/guard.sh

~~~~
#!/usr/bin/env bash
input=$(cat)
if printf '%s' "$input" | grep -q -- '--force'; then
  echo "force push is not allowed" >&2
  exit 1
fi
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
      - run: pip install ruff==0.8.4 pytest==8.3.4 && make check
  lint:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    continue-on-error: true
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683
      - run: pip install ruff==0.8.4 && ruff check .
~~~~

## File: .github/workflows/notes.yml

~~~~
on:
  issue_comment:
    types: [created]
permissions: write-all
jobs:
  note:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683
      - run: echo "comment received"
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
