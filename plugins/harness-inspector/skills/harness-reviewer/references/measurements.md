# CI history numbers

Read at step 2 when the repository has a remote. The limits of `checks.md`, "Read-only commands", apply. The commands assume the default branch is `main`: use the real name.

```
gh api 'repos/<o>/<r>/actions/runs?branch=main&event=push&per_page=100' | jq -s '
def bad: .conclusion | IN("failure", "timed_out", "startup_failure");
def checked:
  if length == 0 or (.[0] | type) != "object" or (.[0].workflow_runs | type) != "array"
  then error("CI history not read: no workflow_runs list (API error or empty reply). Report not checked, never 0.") else . end
  | INDEX(.[0].workflow_runs[]; .id | tostring) as $listed
  | if all(.[1:][]; type == "object" and ($listed[.id | tostring] as $l | $l != null and (.run_attempt | type) == "number" and .run_attempt >= 1 and .run_attempt <= $l.run_attempt))
    then . else error("CI history not read: an extra reply is not an attempt of a listed run (API error, wrong run or second page).") end
  | .[0].workflow_runs + .[1:] | unique_by([.id, .run_attempt]);
def state:
  if length == 0 then "unknown"
  elif any(.[]; bad) then "red"
  elif any(.[]; .conclusion == null) then "pending"
  elif all(.[]; .conclusion | IN("success", "neutral")) then "green"
  else "unknown" end;
INDEX(checked[]; "\(.id)/\(.run_attempt)") as $read
| .[0] as $page | $page.workflow_runs as $list
| (if ($page.total_count // 0) > ($list | length) then ([$list[] | select(.created_at == ([$list[].created_at] | min)) | .head_sha] | unique) else [] end) as $cut
| [$list[] | select((.head_sha | IN($cut[]) | not) and .conclusion != "skipped")] as $runs
| ($runs | group_by(.head_sha) | map(
    [.[] | $read["\(.id)/1"]] as $first
    | [$first[] | select(. != null and .conclusion != "skipped")] as $seen
    | {now: state, rerun: any(.[]; .run_attempt > 1),
       first: (if any($seen[]; bad) then "red" elif any($first[]; . == null) then "unread" else ($seen | state) end)})) as $c
| [$c[] | select(.now | IN("green", "red"))] as $done
| {from: ([$runs[].created_at] | min), to: ([$runs[].created_at] | max),
   workflows: ([$runs[].workflow_id] | unique | length), runs: ($runs | length), attempts: ([$runs[].run_attempt] | add // 0),
   commits: ($done | length), green: ([$done[] | select(.now == "green")] | length),
   first_attempt_green: ([$done[] | select(.first == "green")] | length),
   first_attempt_unread: ([$done[] | select(.first == "unread")] | length),
   rerun: ([$c[] | select(.rerun)] | length), pending: ([$c[] | select(.now == "pending")] | length),
   unknown: ([$c[] | select(.now == "unknown")] | length), left_out: ($cut | length)}'   # per commit, not per workflow run
gh api 'repos/<o>/<r>/actions/runs?branch=main&event=push&per_page=100' --jq '.workflow_runs[]|select(.run_attempt>1)|[.id,.head_sha[0:7],.run_attempt,.conclusion,.name]|@tsv'   # the list shows only the latest attempt of a rerun
gh api 'repos/<o>/<r>/actions/runs/<run id>/attempts/<n>'   # one call per earlier attempt n (1 to run_attempt-1) of each rerun run; feed them to both calculations
gh api 'repos/<o>/<r>/actions/runs?branch=main&event=push&per_page=100' | jq -s '
def bad: .conclusion | IN("failure", "timed_out", "startup_failure");
def checked:
  if length == 0 or (.[0] | type) != "object" or (.[0].workflow_runs | type) != "array"
  then error("CI history not read: no workflow_runs list (API error or empty reply). Report not checked, never 0.") else . end
  | INDEX(.[0].workflow_runs[]; .id | tostring) as $listed
  | if all(.[1:][]; type == "object" and ($listed[.id | tostring] as $l | $l != null and (.run_attempt | type) == "number" and .run_attempt >= 1 and .run_attempt <= $l.run_attempt))
    then . else error("CI history not read: an extra reply is not an attempt of a listed run (API error, wrong run or second page).") end
  | .[0].workflow_runs + .[1:] | unique_by([.id, .run_attempt]);
checked as $all
| .[0].workflow_runs as $list
| (([$list[].run_attempt] | add // 0) - ($all | length)) as $unread
| [$all[] | select(.conclusion | IN("success", "neutral", "failure", "timed_out", "startup_failure"))]
| reduce group_by(.updated_at)[] as $t ({last: {}, red: {}, since: null, incidents: []};
    $t[0].updated_at as $at
    | reduce ($t | sort_by(.run_number, .run_attempt))[] as $r (.;
        ($r.workflow_id | tostring) as $w
        | if (.last[$w] // 0) > $r.run_number then .
          else .last[$w] = $r.run_number | if ($r | bad) then .red[$w] = true else del(.red[$w]) end end)
    | if (.red | length) > 0 and .since == null then .since = $at
      elif (.red | length) == 0 and .since != null
      then .incidents += [{from: .since, to: $at, minutes: ((($at | fromdate) - (.since | fromdate)) / 60 | floor)}] | .since = null
      else . end)
| {incidents, open_since: .since, unread_attempts: $unread}'   # red main, from completion times
```

## Reading the results
- Count commits, not workflow runs: one commit can start several workflows. A commit is **red** with any finished `failure`, `timed_out` or `startup_failure`; **pending** with an unfinished run and no failure; **green** only when every counted run finished with `success` or `neutral`; else **unknown** (for example only cancelled runs, or success plus cancelled). `skipped` runs are left out. `commits` is red plus green; print pending and unknown beside the share, never inside it. The state of a commit comes from the latest attempt of each run, so a failure followed by a cancelled re-run makes it `unknown`. `runs` counts workflow runs, `attempts` counts every attempt of them (a re-run adds one). A run whose latest attempt was skipped is not counted.
- **Attempts:** the list shows only the latest attempt, so a successful rerun hides the first failure and its red time. For every run with `run_attempt` above 1 read attempts 1 to `run_attempt-1` and add them to both calculations: `{ gh api '<the list>'; gh api '…/attempts/1'; …; } | jq -s '<program>'`. With no rerun, pipe the list alone. First-attempt green = attempt 1 of every workflow of the commit was a success. If `first_attempt_unread` is above 0, report first-attempt green as "at least". If `unread_attempts` is above 0, or attempts were not read, the red-main result is not reliable in either direction: a missing green attempt can join two incidents into one longer one, a missing red one hides time. Report then: longest confirmed incident "not checked", the observed interval, and how many attempts are missing; never write "no red run in window".
- Red main: red from the completion (`updated_at`, close to it; a run's jobs give `completed_at`) of the first failed run until every red workflow has a newer green run. A late finish of an older run changes nothing. `open_since` is an incident still open: report it as open, not as a duration. An incident that was already red at the oldest run is a lower bound. Attempts that finish in the same second count together.
- Both calculations stop with `CI history not read` on an API error, an empty reply or an extra reply that is not an attempt of a listed run: report the numbers as `not checked` with that message, never as 0. For more than one page, run one page only.
- State the window (start, end, number of commits and workflows); under 20 commits, say the confidence is low and claim no trend. It is the 100 latest runs, often days, not weeks. When the API has more, every commit with a run at the oldest time on the page is left out (`left_out` counts them) because some of its runs may be missing (this assumes the runs of one push start in the same second; otherwise the boundary commit may still be partial). A commit is one head SHA: pushed twice, it counts once. One push gives runs for its head commit only, so call the number the green share of observed commits, not of all commits or of pushes. The usage numbers are written down with the command that gave them.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness-inspector</sub>
