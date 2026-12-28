# Made-up CI data with expected results

Each case is the list of documents the two CI commands of `references/checks.md` read with `jq -s` (the run list, then one object per earlier attempt) and what they print. To check: save one input array to a file, then `jq -c '.[]' input.json | jq -s '<program>'`. There is no runner or script here.

## Case: all green

Two commits, two workflows each, nothing re-run.

Input:

```json
[
  {"total_count": 4, "workflow_runs": [{"id": 4, "run_attempt": 1, "conclusion": "success", "created_at": "2026-01-05T10:10:00Z", "updated_at": "2026-01-05T10:12:00Z", "head_sha": "bbb", "workflow_id": 2, "run_number": 2}, {"id": 3, "run_attempt": 1, "conclusion": "success", "created_at": "2026-01-05T10:10:00Z", "updated_at": "2026-01-05T10:13:00Z", "head_sha": "bbb", "workflow_id": 1, "run_number": 2}, {"id": 2, "run_attempt": 1, "conclusion": "success", "created_at": "2026-01-05T10:00:00Z", "updated_at": "2026-01-05T10:02:00Z", "head_sha": "aaa", "workflow_id": 2, "run_number": 1}, {"id": 1, "run_attempt": 1, "conclusion": "success", "created_at": "2026-01-05T10:00:00Z", "updated_at": "2026-01-05T10:03:00Z", "head_sha": "aaa", "workflow_id": 1, "run_number": 1}]}
]
```

Expected:

```json
{
  "commits": {"from": "2026-01-05T10:00:00Z", "to": "2026-01-05T10:10:00Z", "workflows": 2, "runs": 4, "attempts": 4, "commits": 2, "green": 2, "first_attempt_green": 2, "first_attempt_unread": 0, "rerun": 0, "pending": 0, "unknown": 0, "left_out": 0},
  "red": {"incidents": [], "open_since": null, "unread_attempts": 0}
}
```

## Case: pending

One workflow of the newest commit has not finished: the commit is pending, not green.

Input:

```json
[
  {"total_count": 2, "workflow_runs": [{"id": 2, "run_attempt": 1, "conclusion": null, "created_at": "2026-01-05T10:00:00Z", "updated_at": "2026-01-05T10:04:00Z", "head_sha": "aaa", "workflow_id": 2, "run_number": 1}, {"id": 1, "run_attempt": 1, "conclusion": "success", "created_at": "2026-01-05T10:00:00Z", "updated_at": "2026-01-05T10:02:00Z", "head_sha": "aaa", "workflow_id": 1, "run_number": 1}]}
]
```

Expected:

```json
{
  "commits": {"from": "2026-01-05T10:00:00Z", "to": "2026-01-05T10:00:00Z", "workflows": 2, "runs": 2, "attempts": 2, "commits": 0, "green": 0, "first_attempt_green": 0, "first_attempt_unread": 0, "rerun": 0, "pending": 1, "unknown": 0, "left_out": 0},
  "red": {"incidents": [], "open_since": null, "unread_attempts": 0}
}
```

## Case: cancelled

Success plus cancelled is unknown, outside the share.

Input:

```json
[
  {"total_count": 2, "workflow_runs": [{"id": 2, "run_attempt": 1, "conclusion": "cancelled", "created_at": "2026-01-05T10:00:00Z", "updated_at": "2026-01-05T10:04:00Z", "head_sha": "aaa", "workflow_id": 2, "run_number": 1}, {"id": 1, "run_attempt": 1, "conclusion": "success", "created_at": "2026-01-05T10:00:00Z", "updated_at": "2026-01-05T10:02:00Z", "head_sha": "aaa", "workflow_id": 1, "run_number": 1}]}
]
```

Expected:

```json
{
  "commits": {"from": "2026-01-05T10:00:00Z", "to": "2026-01-05T10:00:00Z", "workflows": 2, "runs": 2, "attempts": 2, "commits": 0, "green": 0, "first_attempt_green": 0, "first_attempt_unread": 0, "rerun": 0, "pending": 0, "unknown": 1, "left_out": 0},
  "red": {"incidents": [], "open_since": null, "unread_attempts": 0}
}
```

## Case: re-run fixed

Failed, re-run, passed. With attempt 1 read: not green on the first attempt, red for 9 minutes.

Input:

```json
[
  {"total_count": 1, "workflow_runs": [{"id": 1, "run_attempt": 2, "conclusion": "success", "created_at": "2026-01-05T10:00:00Z", "updated_at": "2026-01-05T10:10:00Z", "head_sha": "aaa", "workflow_id": 1, "run_number": 1}]},
  {"id": 1, "run_attempt": 1, "conclusion": "failure", "created_at": "2026-01-05T10:00:00Z", "updated_at": "2026-01-05T10:01:00Z", "head_sha": "aaa", "workflow_id": 1, "run_number": 1}
]
```

Expected:

```json
{
  "commits": {"from": "2026-01-05T10:00:00Z", "to": "2026-01-05T10:00:00Z", "workflows": 1, "runs": 1, "attempts": 2, "commits": 1, "green": 1, "first_attempt_green": 0, "first_attempt_unread": 0, "rerun": 1, "pending": 0, "unknown": 0, "left_out": 0},
  "red": {"incidents": [{"from": "2026-01-05T10:01:00Z", "to": "2026-01-05T10:10:00Z", "minutes": 9}], "open_since": null, "unread_attempts": 0}
}
```

## Case: mixed workflows

One workflow failed once, another passed after a re-run: the commit is red and not green on the first attempt.

Input:

```json
[
  {"total_count": 2, "workflow_runs": [{"id": 2, "run_attempt": 2, "conclusion": "success", "created_at": "2026-01-05T10:00:00Z", "updated_at": "2026-01-05T10:09:00Z", "head_sha": "aaa", "workflow_id": 2, "run_number": 1}, {"id": 1, "run_attempt": 1, "conclusion": "failure", "created_at": "2026-01-05T10:00:00Z", "updated_at": "2026-01-05T10:01:00Z", "head_sha": "aaa", "workflow_id": 1, "run_number": 1}]},
  {"id": 2, "run_attempt": 1, "conclusion": "success", "created_at": "2026-01-05T10:00:00Z", "updated_at": "2026-01-05T10:02:00Z", "head_sha": "aaa", "workflow_id": 2, "run_number": 1}
]
```

Expected:

```json
{
  "commits": {"from": "2026-01-05T10:00:00Z", "to": "2026-01-05T10:00:00Z", "workflows": 2, "runs": 2, "attempts": 3, "commits": 1, "green": 0, "first_attempt_green": 0, "first_attempt_unread": 0, "rerun": 1, "pending": 0, "unknown": 0, "left_out": 0},
  "red": {"incidents": [], "open_since": "2026-01-05T10:01:00Z", "unread_attempts": 0}
}
```

## Case: late finish

An older run finishes green after a newer one failed: main stays red.

Input:

```json
[
  {"total_count": 2, "workflow_runs": [{"id": 2, "run_attempt": 1, "conclusion": "failure", "created_at": "2026-01-05T10:10:00Z", "updated_at": "2026-01-05T10:15:00Z", "head_sha": "bbb", "workflow_id": 1, "run_number": 2}, {"id": 1, "run_attempt": 1, "conclusion": "success", "created_at": "2026-01-05T10:00:00Z", "updated_at": "2026-01-05T10:20:00Z", "head_sha": "aaa", "workflow_id": 1, "run_number": 1}]}
]
```

Expected:

```json
{
  "commits": {"from": "2026-01-05T10:00:00Z", "to": "2026-01-05T10:10:00Z", "workflows": 1, "runs": 2, "attempts": 2, "commits": 2, "green": 1, "first_attempt_green": 1, "first_attempt_unread": 0, "rerun": 0, "pending": 0, "unknown": 0, "left_out": 0},
  "red": {"incidents": [], "open_since": "2026-01-05T10:15:00Z", "unread_attempts": 0}
}
```

## Case: all attempts read

Two incidents, the longer one 8 minutes.

Input:

```json
[
  {"total_count": 2, "workflow_runs": [{"id": 2, "run_attempt": 1, "conclusion": "success", "created_at": "2026-01-05T10:15:00Z", "updated_at": "2026-01-05T10:20:00Z", "head_sha": "bbb", "workflow_id": 1, "run_number": 2}, {"id": 1, "run_attempt": 3, "conclusion": "failure", "created_at": "2026-01-05T10:00:00Z", "updated_at": "2026-01-05T10:10:00Z", "head_sha": "aaa", "workflow_id": 1, "run_number": 1}]},
  {"id": 1, "run_attempt": 1, "conclusion": "failure", "created_at": "2026-01-05T10:00:00Z", "updated_at": "2026-01-05T10:01:00Z", "head_sha": "aaa", "workflow_id": 1, "run_number": 1},
  {"id": 1, "run_attempt": 2, "conclusion": "success", "created_at": "2026-01-05T10:00:00Z", "updated_at": "2026-01-05T10:02:00Z", "head_sha": "aaa", "workflow_id": 1, "run_number": 1}
]
```

Expected:

```json
{
  "commits": {"from": "2026-01-05T10:00:00Z", "to": "2026-01-05T10:15:00Z", "workflows": 1, "runs": 2, "attempts": 4, "commits": 2, "green": 1, "first_attempt_green": 1, "first_attempt_unread": 0, "rerun": 1, "pending": 0, "unknown": 0, "left_out": 0},
  "red": {"incidents": [{"from": "2026-01-05T10:01:00Z", "to": "2026-01-05T10:02:00Z", "minutes": 1}, {"from": "2026-01-05T10:10:00Z", "to": "2026-01-05T10:20:00Z", "minutes": 10}], "open_since": null, "unread_attempts": 0}
}
```

## Case: missing attempt

The same history with attempt 2 unread: one incident of 19 minutes. It is wrong, so unread_attempts is 1 and the report says the longest confirmed incident is not checked.

Input:

```json
[
  {"total_count": 2, "workflow_runs": [{"id": 2, "run_attempt": 1, "conclusion": "success", "created_at": "2026-01-05T10:15:00Z", "updated_at": "2026-01-05T10:20:00Z", "head_sha": "bbb", "workflow_id": 1, "run_number": 2}, {"id": 1, "run_attempt": 3, "conclusion": "failure", "created_at": "2026-01-05T10:00:00Z", "updated_at": "2026-01-05T10:10:00Z", "head_sha": "aaa", "workflow_id": 1, "run_number": 1}]},
  {"id": 1, "run_attempt": 1, "conclusion": "failure", "created_at": "2026-01-05T10:00:00Z", "updated_at": "2026-01-05T10:01:00Z", "head_sha": "aaa", "workflow_id": 1, "run_number": 1}
]
```

Expected:

```json
{
  "commits": {"from": "2026-01-05T10:00:00Z", "to": "2026-01-05T10:15:00Z", "workflows": 1, "runs": 2, "attempts": 4, "commits": 2, "green": 1, "first_attempt_green": 1, "first_attempt_unread": 0, "rerun": 1, "pending": 0, "unknown": 0, "left_out": 0},
  "red": {"incidents": [{"from": "2026-01-05T10:01:00Z", "to": "2026-01-05T10:20:00Z", "minutes": 19}], "open_since": null, "unread_attempts": 1}
}
```

## Case: page boundary

The list has more runs than the page: the oldest commit on it is left out of the commit numbers.

Input:

```json
[
  {"total_count": 3, "workflow_runs": [{"id": 3, "run_attempt": 1, "conclusion": "success", "created_at": "2026-01-05T10:20:00Z", "updated_at": "2026-01-05T10:22:00Z", "head_sha": "ccc", "workflow_id": 1, "run_number": 3}, {"id": 2, "run_attempt": 1, "conclusion": "success", "created_at": "2026-01-05T10:10:00Z", "updated_at": "2026-01-05T10:12:00Z", "head_sha": "bbb", "workflow_id": 1, "run_number": 2}]}
]
```

Expected:

```json
{
  "commits": {"from": "2026-01-05T10:20:00Z", "to": "2026-01-05T10:20:00Z", "workflows": 1, "runs": 1, "attempts": 1, "commits": 1, "green": 1, "first_attempt_green": 1, "first_attempt_unread": 0, "rerun": 0, "pending": 0, "unknown": 0, "left_out": 1},
  "red": {"incidents": [], "open_since": null, "unread_attempts": 0}
}
```

## Case: api error

An error object instead of the list.

Input:

```json
[
  {"message": "Not Found", "status": "404"}
]
```

Expected:

```json
{
  "error": "CI history not read"
}
```

## Case: wrong extra reply

The call for an earlier attempt failed: its reply is an error object.

Input:

```json
[
  {"total_count": 1, "workflow_runs": [{"id": 1, "run_attempt": 2, "conclusion": "success", "created_at": "2026-01-05T10:00:00Z", "updated_at": "2026-01-05T10:10:00Z", "head_sha": "aaa", "workflow_id": 1, "run_number": 1}]},
  {"message": "Not Found", "status": "404"}
]
```

Expected:

```json
{
  "error": "CI history not read"
}
```

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
