# Use-case 2 — When an endpoint misbehaves

**Who it's for:** teams whose automations touch flaky third-party APIs and who
are tired of "status: failed" with a stack trace as their only debug surface.

## What happens

- A workflow calls an endpoint that fails. The engine retries per the node's
  retry policy (durable: retry decisions live in Postgres, so a worker dying
  mid-lease doesn't lose or double-run work — crash drills v2–v5 in the test
  report show 6/6 victim jobs re-claimed by survivors, 0 lost node-runs).
- When it still fails, the UI tells a human what happened *and what to do*:
  run status reads e.g. "stopped on an error", the failed step shows
  `HTTP 500 from http://…/crm/always500` and a hint like "the endpoint returned
  a server error (5xx) — is the service up / is the path right?".
- A missing credential is equally actionable: `credential 'name' not found` +
  "Create it under Credentials". Nothing fails silently: partial results are
  preserved and visible per node.

![Readable failure](media/06_failed_endpoint_readable.png)

## What's real vs demo

- **Real:** the failure above is the shipped engine talking to the fixture
  service's deliberately always-500 endpoint (`/crm/always500`); the retry
  ledger, per-node error capture and UI copy are production code. Durable
  retry + crash-recovery behavior is covered by 9 dedicated crash-recovery
  tests and the 1,001/1,001 scale run (53.4 jobs/s, 0 failures) in
  `TEST_REPORT.md`.
- **Demo:** the failing endpoint itself (localhost fixture). Any real flaky API
  behaves identically.

## Verification

Automated (negative-UX spec, part of the 18/18 browser suite): builds a tiny
workflow against `/crm/always500` through the UI/API, waits for the persisted
terminal state, then asserts the *rendered page* contains the HTTP-500 text,
the failed-node marker and the human hint — then archives the workflow.
