# Task S1-003: Expense screen

Issue: Issue publication blocked — 2026-12-22: GitHub issue creation returned HTTP 403, “Resource not accessible by integration”. No issue created. Owner: human; required resolution: grant the GitHub integration Issues write access to cbxiii/bbbudget, then retry after checking for duplicates.
Reader: an AI agent with no prior context. Do only what is written here.
Status and approval: approved; see `docs/decisions.md` approval evidence dated 2026-12-22.
Goal: Add a categorized expense, see this month’s total/list and delete mistakes.
Branch: `feat/s1-003-expense-screen`; director creates it before implementation.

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

Builder may change only `src/App.tsx`, `src/App.css`, `src/index.css`,
`src/expenses.ts`, `src/api.ts`.
Tester may change only `docs/tasks/S1-003-verification.md`.
Read additionally `src/shared/expenses.ts`, `src/server/server.ts` and the S1-002 brief;
those are read-only. Director owns tracking; merger does not repair code/scenarios.

Tests: `docs/tasks/S1-003-verification.md`; manual scenarios only. No test runner approved.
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

- Given an empty month, show $0.00 and the specified empty wording.
- Given a valid current-month save, update the total/list only after server confirmation; clear amount, retain date/category and focus amount.
- Given a past-month save, persist it and explain its exclusion from the current month.
- Given invalid fields, preserve input, display the specified messages and focus the first error.
- Given double submission/uncertain response, retry the original submission identity without duplicates; after success a fresh identical entry remains allowed.
- Given load/refresh/save/delete failures, use the specified states and preserve confirmed data.
- Given confirmed deletion, update the total/list and restore focus as specified; cancellation changes nothing.
- Given keyboard use, 320px layout, month rollover or timezone change, the approved UX remains usable and correct.

## Estimate, dependencies and handoff

Size and estimate: M, 4 estimated hours contributing to the complete deployed sprint,
including the task's verification/review share. These task allocations total 16 hours plus
2 hours shared contingency; do not double-count cross-task deployment/review. Actual hours unknown.
Dependencies: Observed human merge of S1-002 and its shared API contract.
Handoff record: 2026-12-22 director materialized the approved brief. See `docs/plan.md`
for current role, timestamps, checks, blockers, next handoff and approval/PR/merge evidence.
