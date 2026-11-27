# Use-case 1 — Zero to a real execution in two minutes

**Who it's for:** anyone evaluating whether an automation engine is usable by
non-specialists, without becoming its manual QA operator.

## What happens

1. Sign in with the seeded demo account. An onboarding dialog explains the
   three ideas (trigger → action → result) and points at one button.
2. The **Guided demo** page shows a *published, real workflow* — "CRM deal
   digest" — in plain language: *fetch open deals (GET `/crm/deals`), keep
   deals ≥ $20k, sort by value, record a note per deal*. Endpoints are shown as
   paths on the bundled local demo service, never as internal hosts.
3. One click on **Run demo** executes it on the real engine: the manual trigger,
   a real HTTP node against the fixture CRM, a filter, a sort, and a per-record
   note POST. Live status per step, then a persisted `succeeded` row you can
   reopen — from history, after a browser refresh, and again and again.
4. **Open in editor** reveals the same workflow as a real connected graph
   (React Flow nodes + edges that survive reload), so the concept "what you
   click was a real workflow" is undeniable — and editable.

![Onboarding](media/01_onboarding.png)
![Guided page](media/02_guided_page.png)
![Run succeeded](media/03_guided_run_success.png)
![Real per-node data](media/04_execution_detail.png)

## What's real vs demo

- **Real:** engine, queue (Postgres + Redis), execution/node-run persistence,
  per-node input/output capture, history, graph editor, RBAC, credentials vault.
- **Demo:** the fixture CRM service (fake company data, `:3410`, localhost-only)
  and the seeded tenant. Swap the URL for any real API and it's production
  behavior — including credential headers.

## Verification

This exact journey is an automated test (`e2e/guided.spec.ts`, Playwright
chromium, 2026-11-22: **18/18** suite): asserts the run reaches `succeeded`,
5 step badges with real in→out counts ("3 in → 3 out"), the graph has 4 edges
and still has them after reload, the reopened history row shows the same
completed run, and the derived output JSON contains exactly the three
negotiation deals ≥ $20k — and *not* the sub-threshold one. The screenshots
above are captured by that test.
