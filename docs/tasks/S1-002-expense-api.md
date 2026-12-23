# Task S1-002: Database, API and local runtime

Issue: Issue publication blocked — 2026-12-22: GitHub issue creation returned HTTP 403, “Resource not accessible by integration”. No issue created. Owner: human; required resolution: grant the GitHub integration Issues write access to cbxiii/bbbudget, then retry after checking for duplicates.
Reader: an AI agent with no prior context. Do only what is written here.
Status and approval: approved; see `docs/decisions.md` approval evidence dated 2026-12-22.
Goal: Persist valid expenses and expose a safe local API.
Branch: `feat/s1-002-expense-api`; director creates it before implementation.

Read first: `AGENTS.md`, `docs/agents/<assigned-role>.md` (use the exact role file
for ux-designer, tester, builder or merger), this brief, `docs/agents/tracking.md`,
`docs/decisions.md`, `docs/plan.md`, and `docs/ux/expense-entry.md`.
UX: `docs/ux/expense-entry.md` is authoritative, including wording, loading, empty, failure,
success, retry, keyboard, focus, small-screen and deletion states.
Out of scope: Supabase, accounts/auth, remote hosting, editing, notes, custom categories,
month navigation, budgets, reports, analytics, payments, bank integrations, backups,
automatic reboot startup and automated test tooling. Do not touch unrelated work.
Verify with: `npm run lint && npm run build` (Oxlint, TypeScript, production build; no tests).
Stop and report BLOCKED for missing decisions, unapproved paths/dependencies, scope/cost/UX
or data-handling changes, two failed attempts, or required human merge not observed.
Director creates the branch and updates tracking at each handoff. Shared-checkout writers
run sequentially. Tester writes scenarios before builder; tester verifies afterward;
merger reviews and prepares a PR. Human performs every merge. Never push main or merge.

## May change by role

Builder may change only:
`src/server/server.ts`, `src/server/database.ts`, `src/server/validation.ts`,
`src/server/migrations/001-expenses.sql`, `src/shared/expenses.ts`,
`package.json`, `package-lock.json`, `tsconfig.json`, `tsconfig.app.json`,
`tsconfig.server.json`, `vite.config.ts`, `Dockerfile`, `compose.yaml`,
`.dockerignore`, `.gitignore`, `scripts/init-local.mjs`.
Tester may change only `docs/tasks/S1-002-verification.md`.
Director owns ledger/handoff updates. Merger does not repair code or scenarios.

Tests: `docs/tasks/S1-002-verification.md`; manual scenarios only. No test runner approved.
Behavior verification: follow every scenario in that file with synthetic data; record expected
preimplementation failures, actual verification results and shared-check output separately.

## Approved data decisions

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

## Acceptance criteria

- Given a valid expense, POST persists it; GET for its month returns it and the exact checked total.
- Given a malformed body, invalid date/category/amount or unsafe resulting monthly total, the request fails without changing data.
- Given identical UUID/payload retries, only one record exists; conflicting UUID reuse fails without writing.
- Given deletion, repeating it succeeds safely; subsequent monthly results omit the expense.
- Given a browser timezone different from the server timezone, calendar dates and month membership remain unchanged.
- Given stop/start without volume deletion, the synthetic expense remains.
- Given Compose startup, only Vite is published at 127.0.0.1:3000; API and database have no published host ports.

## Estimate, dependencies and handoff

Size and estimate: M, 6 estimated hours contributing to the complete deployed sprint,
including the task's verification/review share. These task allocations total 16 hours plus
2 hours shared contingency; do not double-count cross-task deployment/review. Actual hours unknown.
Dependencies: Approved S1-001 and observed human merge of workflow setup/planning prerequisite. Docker daemon/images available; do not alter existing databases.
Handoff record: 2026-12-22 director materialized the approved brief. See `docs/plan.md`
for current role, timestamps, checks, blockers, next handoff and approval/PR/merge evidence.

## Implementation contract

Node 24 HTTP server with pg; approved additions are `pg` and `@types/pg` only. No ORM/server
framework. Include server TypeScript in `npm run build`; keep server/database imports out of
the browser bundle. Use parameterized queries and generic unavailable responses. Reject
invalid JSON, invalid fields and unsafe integers. Never log payloads/query parameters.

Compose services: Vite frontend, Node API and PostgreSQL 18. Only frontend publishes
127.0.0.1:3000. Vite proxies /api to the internal API service. Use retained PostgreSQL volume
and image-appropriate volume layout. Generate credentials locally into ignored files without
printing/overwriting them; runtime services consume secrets, agents never inspect the files.
Schema startup is repeatable and nondestructive. No automatic startup or backups.

Expense: UUID, amountCents (integer, 1..99,999,999), fixed category, expenseDate (SQL DATE),
createdAt (server timestamp). Return expenseDate as YYYY-MM-DD without Date/UTC conversion.
GET /api/expenses?month=YYYY-MM -> { expenses, totalCents } from one consistent snapshot;
order by date descending, creation time descending, UUID for deterministic ties.
POST /api/expenses -> accepts { id, amountCents, category, expenseDate, timeZone };
validate the IANA timezone and local today, persist before responding, return the expense.
Exact UUID/payload retry returns the existing expense; conflicting reuse returns conflict.
DELETE /api/expenses/:id -> idempotent success, including already absent entries.
GET /api/health -> readiness including database/schema.
Serialize mutations; compute affected-month SUM in PostgreSQL and validate before converting
any aggregate to a JavaScript number. Invalid submissions return field errors without writes;
unavailable database returns a generic unavailable error without sensitive diagnostics.
