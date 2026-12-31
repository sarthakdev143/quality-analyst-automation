# GOAL — Runner Auto-Wake System (10AM Daily)

## Goal
GitHub-hosted runner starts itself each weekday ~09:55 IST, waits for the 10:00 task drop, processes the full queue, keeps polling for refill until the working day ends, and exits clean — with per-task logs kept as artifacts and a daily summary issue. Zero manual intervention; failures surface as issues, not silent deaths.

## Approach
- `.github/workflows/run.yml`: replace `*/6h` schedule with weekday cron at 09:55 IST (04:25 UTC) + a 16:25 IST follow-up; `queue_retry_seconds [90,150]` (repo secret config overrides to [3,6] — fix in workflow config step), `queue_empty_wait_minutes` tuned to outlast the day; per-run unique artifact; summary issue step; tolerant notify.
- No `starshot/*.py` changes needed — loop already: waits on empty queue via `wait_for_new_tasks`, retries per-task, breaks clean on queue-end, logs `decisions.jsonl/csv` + `summary_*.json` per run.
- Dispatch a test run (weekday cron can't be waited on today) to prove: runner starts, session restores logged-in, empty-queue wait logs, clean exit + artifact + summary issue.

## Definition of done (pass/fail)
1. Workflow pushed to master; `gh workflow list` shows active; cron valid.
2. Test dispatch reaches `Run` step and its log artifact shows logged-in (no "Login/session expired") + queue-wait or task processing.
3. Summary issue created for the test run with task counts.
4. No changes to local-run behavior (`starshot/` untouched except tests).

## Main risk
Session secret rot (Keycloak refresh lifetime unknown) — a dead session still fails the run; mitigated by summary issue + this session's proved restore. Second risk: user runs local automation simultaneously → same task could be double-processed; accepted, user's local run is theirs to time.

## Handoff
- Done: repo public, 3 commits pushed (2e3f4b7), STARSHOT_SESSION secret refreshed from Default profile + locally restore-verified (21:11Z), wrong-profile root cause documented in chat.
- Next: edit run.yml per above, push, dispatch test, verify log+issue, then watch the 04:34Z dispatch run (52902244312) result.
- Open: does a same-day local run conflict? (user's call; workflow concurrency group is runner-only)
- Dirty: GOAL.md (this file), tests/* untracked hunt/analyze scripts (pre-existing, leave alone)
