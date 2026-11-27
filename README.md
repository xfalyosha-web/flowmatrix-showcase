# FlowMatrix

**Self-hosted visual workflow automation with a durable, observable execution engine.**
Build business workflows on a drag-and-drop canvas — triggers, HTTP calls, data
transforms, AI steps, human approvals — and run them on **your own box** with
strong defaults: Postgres-backed durability, encrypted credentials, SSRF
deny-by-default egress, multi-tenant isolation.

> This repository is a **public showcase** of a proprietary commercial
> product: verified screenshots, a recorded product tour, architecture and
> quality evidence. The implementation itself is not published here — see
> [Licensing & evaluation](#licensing--evaluation).

## Why FlowMatrix

| Pain it removes | How FlowMatrix handles it |
|---|---|
| Fragile cron/glue scripts nobody can audit | Versioned workflows with immutable published versions; every execution pinned to a version, replayable, auditable |
| "Did the integration run? What did it return?" | Live per-node execution trail, timelines, Prometheus `/metrics`, audit log |
| Secrets sprawl across env files | Per-tenant encrypted credential vault (Fernet, versioned, rotating) |
| Half-baked "automation" tools | 7 trigger types, 44 typed node types, 12 production-shaped templates, public REST API + OpenAPI |
| Outsider SaaS pricing and data egress | Single `docker compose` deployment on your infrastructure; Postgres + Redis only |
| Risky outbound calls from automation | SSRF deny-by-default resolver with DNS pinning; scoped API keys; RBAC + MFA |

## See it work — real captures, no mockups

Recorded product tour (25 s, captured by the test suite against the
production-built frontend — one click runs a 5-node workflow on the real engine):

**▶ [media/product-tour.mp4](media/product-tour.mp4)**

First-run onboarding — a guided demo tenant runs a real 5-node workflow with zero configuration:

![Onboarding](media/01_onboarding.png)

The guided demo page — the workflow explained in plain language before you run it:

![Guided demo page](media/02_guided_page.png)

A real engine run: all five steps green, with real per-node data:

![Guided run success](media/03_guided_run_success.png)

Execution detail — per-node inputs/outputs/durations on the timeline:

![Execution detail](media/04_execution_detail.png)

Typed config forms (schema-driven from the backend) with actionable validation:

![Schema-driven form validation](media/05_schema_form_validation.png)

Failures a human can act on — readable upstream error text, not stack noise:

![Readable failure text](media/06_failed_endpoint_readable.png)

Missing-credential errors point you to the exact fix:

![Missing credential hint](media/07_missing_credential.png)

## What it does (verified capability matrix)

We publish an **honesty charter**: claims below are tiered by what our
automated suites actually prove.

| Tier | What's in it | Evidence level |
|---|---|---|
| **Verified end-to-end** (local fixtures + real engine) | manual / schedule / webhook triggers; HTTP request-response nodes; filter / sort / parse / map / dedupe transforms; CSV generate & parse; durable approval gate; retry + failure visibility; webhook replay-idempotency; Postgres query node; AI nodes (classify / extract / generate / summarize) against a local fixture AI endpoint | 371 backend tests + 18 Playwright browser scenarios + template executions — all green on 2026-11-22, dated logs ship with the product |
| **Implemented connectors, tested against local mocks/harnesses only** | Slack post, Telegram send, Discord post, Airtable record, GitHub workflow-dispatch, SMTP email (incl. STARTTLS semantics) | protocol-level tests with local mock servers; **not run against the real services** (no authorized credentials) |
| **Wired, not live-tested** | any real third-party SaaS tenant, real SMTP relay, OAuth browser flows against live providers | shipped code + local mocks; treat as "bring your credentials + your QA" |

Product surface at a glance:

- **Visual editor** — React Flow canvas, 44 node types, JSON-Schema validated
  config forms, drag-connect, keyboard workflow.
- **Triggers (7)** — webhook (HMAC-signed), schedule (cron), manual, queue
  (RabbitMQ / PostgreSQL / NATS / Redis / MQTT), email, device/USB polling, composite.
- **Execution engine** — Postgres-backed durable queue
  (`SELECT … FOR UPDATE SKIP LOCKED` + leases), multiple stateless workers,
  idempotency constraints, crash recovery. Redis delivers wake-ups and SSE
  fan-out — it is **never** the source of truth.
- **Versioned workflows** — drafts vs immutable published versions; executions
  pinned to a version.
- **Durable human approvals** — approval gates survive worker restarts; no
  parked threads.
- **Multi-tenant security** — RLS on all tables, RBAC + MFA (TOTP),
  encrypted credential vault, scoped API keys, rate limiting.
- **Observability** — per-node event stream, execution timelines,
  Prometheus `/metrics`, worker heartbeats, audit log.
- **Templates** — 12 production-shaped workflows import into any workspace.
- **API-first** — public REST API with scoped keys and OpenAPI reference.

## Architecture

```mermaid
flowchart LR
  B[Browser] --> UI["Next.js UI :3400"]
  UI -->|"REST + OpenAPI"| API["FastAPI API :3401"]
  API --> PG[("PostgreSQL 16 - single source of truth: workflows, durable queue, leases, RLS")]
  API -->|"transactional outbox XADD"| RD[("Redis 7 - wake-ups, SSE fan-out, rate limits, scheduler lock")]
  RD -.->|"wake-ups only"| W["Stateless workers x N"]
  W -->|"FOR UPDATE SKIP LOCKED + lease claim"| PG
  W -->|"egress guarded: SSRF deny-by-default, DNS pinning"| EXT["External APIs / your AI provider"]
  V[["Encrypted credential vault - Fernet, versioned, per-tenant"]] -.-> W
```

Durability model: every state transition is a Postgres transaction
(record node result + plan successors + enqueue jobs + outbox insert are one
transaction). A crashed worker delays a job by at most the lease TTL — work is
re-claimed, never lost. Delivery is at-least-once with idempotency keys; we
never claim exactly-once and we say so.

### Technology stack

| Layer | Choice |
|---|---|
| Frontend | Next.js (App Router) · React · TypeScript strict · Tailwind · @xyflow/react (React Flow v12) · TanStack Query · SSE |
| Backend | Python · FastAPI · Pydantic v2 · SQLAlchemy · Alembic migrations |
| Data / truth | PostgreSQL 16 (queue, state, RLS) · Redis 7 (wake-ups, SSE, rate limits — never truth) |
| Security | Fernet credential vault · RBAC + MFA (TOTP) · SSRF deny-default resolver with DNS pinning · scoped API keys |
| Delivery | Docker Compose · health-checked services · tested backup/restore drill |

## Workflow automation examples

1. **[Zero to first real run in 2 minutes](USE-CASE-1-guided-demo.md)** —
   onboarding plus a seeded, published 5-node CRM digest workflow you run with
   one click; live per-step status, persisted history, reopen in the editor.
2. **[When an endpoint misbehaves](USE-CASE-2-reliability.md)** — durable
   retries with backoff, per-node status, failure text a human can act on.
3. **[Webhooks that survive replay](USE-CASE-3-webhook-replay.md)** — the same
   event delivered twice executes exactly once (HMAC + idempotency).

Typical shipped template shape: *webhook in → HTTP fetch from your CRM →
filter/sort → Postgres write → AI summary → Slack post*, with an approval gate
before the outbound side-effect.

## Integration capabilities

- **Webhooks**: path-token endpoints with HMAC signature verification,
  replay-idempotent ingestion, sync or async response modes.
- **Message queues**: trigger directly from RabbitMQ, PostgreSQL, NATS,
  Redis, MQTT.
- **HTTP/OpenAPI calls**: typed request node through a guarded client
  (deny-by-default outbound policy, optional admin-managed allowlist).
- **Connectors (shipped)**: Slack, Telegram, Discord, Airtable, GitHub
  workflow-dispatch, SMTP — via an OAuth2-PKCE-ready connector framework.
- **AI steps**: provider abstraction (OpenAI / Anthropic / Ollama / generic
  HTTP) with a deterministic `ai_test` provider for CI — no vendor lock-in.
- **Email + device triggers**: inbound email and device/USB polling as
  first-class triggers.

> Honest tier note above applies: connector protocols are unit/integration
> tested against local mock servers; live-service QA is your credentials +
> your QA (or ours, under evaluation — see below).

## Quality assurance — verified results (all 2026-11-22, final release source)

| Gate | Result |
|---|---|
| Backend suite (fresh DROP/CREATE + migrated DB) | **371 passed, 0 skipped** — includes 9 crash-recovery tests |
| Security & connector battery | **89 passed** |
| Playwright browser E2E (chromium) | **18/18** — incl. guided-demo acceptance + 5 negative-UX scenarios |
| Recorded product-tour lane | **1/1** (the video on this page is that lane's artifact) |
| Frontend units | **13/13** vitest; `tsc` strict clean |
| Template gate | **12/12** templates import + validate + publish; **3/3** fixture-safe ones execute to `succeeded` |
| Clean install from release archive | **passed**, then torn down |
| Backup/restore drill | sha256-verified set; vault decrypt **20/20**; `verify_restore: OK` |
| Worker-kill drill | **25/25** executions succeeded; **6/6** victim jobs re-claimed under survivors; zero duplicates |
| Scale run | 100-node graph × 1,000 executions → **1,001/1,001 succeeded, 0 failures**; **53.4 node-jobs/s steady state** across 3 workers (throughput deliberately HTTP-latency-bound, like real integrations) |

**Disclosed history (we keep it public, not buried):** the first final-polish
gate run was 11/12 — it surfaced a hydration bug (fixed, forensics logs kept,
then 12/12); the first release battery was 15/18 — our scripted client tripped
the product's own 240 req/min rate limiter, fixed client-side with backoff,
server limits untouched (re-run 18/18). Known defects live in a tracked ledger
shared during evaluation, not hidden.

## Deployment experience

The full product (proprietary — **not in this showcase repo**) ships as a
single Docker Compose delivery. From a licensed evaluation copy, a first run
is three commands:

```bash
./scripts/setup.sh                        # generates secrets/.env in place
docker compose --profile fixtures up -d   # migrate + bring up UI, API, workers
# optional: seed the zero-configuration guided demo tenant
```

…then the guided demo runs a real 5-node workflow on the real engine against a
bundled fake-data fixture service — zero external calls, zero credentials.

v1 runs on a single box (Postgres-backed queue, honest ~53 jobs/s across 3
workers); multi-node HA of the API tier is out of scope, and we say so up
front.

## Licensing & evaluation

FlowMatrix is **proprietary commercial software**. This repository contains
only curated showcase material (documentation, screenshots, tour video) —
**no source code, credentials, internal configuration, databases or audit
scratch**, and it carries **no open-source license**. The showcase itself is
© the author, all rights reserved; redistribution requires permission.

Prospective clients: for a licensed evaluation you receive the full product,
reproduction recipes for every number above, and the complete defect ledger.

## Contact

Open an **issue on this repository**, or reach the account owner on GitHub:
**[github.com/xfalyosha-web](https://github.com/xfalyosha-web)**.
