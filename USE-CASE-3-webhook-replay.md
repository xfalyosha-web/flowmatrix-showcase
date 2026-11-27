# Use-case 3 — Webhooks that survive replay

**Who it's for:** anyone wiring event-driven automation to the messy real world,
where the other side retries deliveries and "exactly once" is a promise, not a
fact.

## What happens

- Create a webhook endpoint in the UI/API (bound to a workflow + router node);
  FlowMatrix gives you a unique token URL on your own host.
- The caller sends `X-FM-Event-Id: <id>`. Deliver that exact event **twice** —
  the first triggers an execution, the second gets `200 {"status":"duplicate"}`
  and starts nothing. The dedup window is durable (Postgres-backed), not
  in-memory.
- Wait-mode webhooks can return data to the caller; approval-gated flows pause
  durably until a human approves (the same durability machinery).

## What's real vs demo

- **Real:** token URL issuance, event-id dedup, execution attribution,
  replay-safe router semantics — production code paths exercised end-to-end.
- **Demo:** none — this use-case is demonstrated with the real API; the
  workflow behind the webhook is a tiny manual-trigger flow.

## Verification

Automated in the 18/18 browser suite (`negative.spec.ts`): creates a webhook,
POSTs the same `X-FM-Event-Id` payload twice, asserts the second response is
the duplicate status and that the workflow has **exactly one** execution.
Public ingest routes have their own rate limits (fail-closed), and unauthenticated
probes of the deployed stack return 401/404 everywhere except the declared
`/api/docs` reference — also an automated test.
