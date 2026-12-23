# Decisions

## 2026-12-22 — Workflow setup

- Codex only. The root session is director; four project worker definitions point to
  shared role Markdown. Inherit the current Codex model and reasoning settings; do not
  add a model provider, local model or per-role model override.
- React and TypeScript with existing Vite/npm/Oxlint tooling. Application source is `src/`.
- Shared check: `npm run lint && npm run build`. No automated test tooling installed
  or approved. Reserve `tests/` for future tooling; use task-specific manual scenarios in
  `docs/tasks/` until then. Lint/build success is not behavioral test coverage.
- Money uses integer minor units with safe bounds. Synthetic development data only;
  no secret reads or personal transaction data in logs, source, issues or screenshots.
- Supabase is deferred. Auth, database migrations, telemetry, payments and bank integration
  require later explicit scope approval.
- No Git remote/tracker found, so use local task statuses in `docs/plan.md`.
- The human approves plans/specs and performs every merge. No branch protection, labels,
  hooks, remote or repository settings are changed by setup.
- The first sprint goal is adding a categorized expense and displaying this month's total.
  Currency, amount limits, categories, dates, month timezone and persistence remain open
  for sprint planning; no feature spec or implementation has been approved.

Baseline inspection: `npm run lint && npm run build` passed before setup. Codex CLI
0.180.0 is installed. Current official documentation was checked for project agent TOML
and command rules; enforcement limits are recorded in `docs/agents/tracking.md`.

## Approval evidence — 2026-12-22

The human completed the grilling interview (Q1–Q20), corrected the definition of deployment
with “Vite's dev server does count as deployment”, and then approved the revised plan with
“Implement the plan.” This authorizes the revised sprint and its limited builder-path
exception, not human-only merges, unrelated changes or repository settings.

Approved dates: December 23–29, 2026. Estimated effort: 16 hours plus 2 hours contingency;
hard ceiling 20 hours. Feedback assumed within one working day. Actual hours are unknown.

## Approved sprint decisions

USD only; one personal budget. Parse decimal text directly to integer cents without
floating-point multiplication. Per expense: 1–99,999,999 cents. All amounts and totals must
be safe integers; serialize mutations and reject an addition if the affected month's total
would exceed Number.MAX_SAFE_INTEGER. Format dollars only for display.
Categories: Food, Transport, Housing, Utilities, Health, Entertainment, Shopping, Other.
Expense dates are calendar dates from 1900-01-01 through browser-local today. Never convert
stored dates through UTC. Browser local timezone defines today and this month; server
validates the submitted timezone and date. Refresh on local month rollover, focus and
visibility restoration. Past-month saves persist but are excluded from the current view.
Persistence: isolated local PostgreSQL 18 named volume; no account, sync or backups.
All development/verification data must be synthetic. Never read secret files or print
credentials, transaction payloads or query parameters.

Deployment is the documented Vite dev server plus Node API and PostgreSQL running locally
through Docker Compose; Vite counts as deployment. Production build remains a required check.
No automatic reboot startup; normal stop/redeploy retains the sole database volume.
Screen: form, current-month total/list, permanent confirmed deletion. Manual scenarios only.
Approved dependencies: pg, @types/pg; Node 24 HTTP server, no ORM/server framework.
Builder exception is limited to exact non-src paths in S1-002/S1-004; no general role expansion.
Human merges remain required at prerequisite boundaries. No merge has been observed.
Observed origin: https://github.com/cbxiii/bbbudget.git. Access/Actions/PR permissions unverified.
