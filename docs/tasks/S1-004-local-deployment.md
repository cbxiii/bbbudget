# Task S1-004: Deployment documentation and acceptance

Issue: Issue publication blocked — 2026-12-22: GitHub issue creation returned HTTP 403, “Resource not accessible by integration”. No issue created. Owner: human; required resolution: grant the GitHub integration Issues write access to cbxiii/bbbudget, then retry after checking for duplicates.
Reader: an AI agent with no prior context. Do only what is written here.
Status and approval: approved; see `docs/decisions.md` approval evidence dated 2026-12-22.
Goal: Run Vite/API/PostgreSQL locally with reproducible instructions and verified persistence.
Branch: `feat/s1-004-local-deployment`; director creates it before implementation.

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

Builder may change only `README.md`, `Dockerfile`, `compose.yaml`, `.dockerignore`,
`.gitignore`, `scripts/init-local.mjs`.
Tester may change only `docs/tasks/S1-004-verification.md`.
Read all earlier sprint briefs, verification evidence and UX; do not alter their criteria.
Director owns ledger/estimates; merger does not repair code/scenarios.

Tests: `docs/tasks/S1-004-verification.md`; manual scenarios only. No test runner approved.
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

- Given documented initialization/start commands, the app is available at http://127.0.0.1:3000 through Vite, with API/database ready.
- Given a synthetic save and app/database restart or redeployment, the entry survives in the named volume.
- Given normal stop/redeploy instructions, the volume and credentials are preserved; initialization never overwrites existing credentials or prints them.
- Given service configuration inspection, only frontend loopback access is published; API and PostgreSQL remain internal.
- Given documentation, manual startup/no backups/volume-loss consequences are explicit; Vite qualifies as deployment and production build remains a check.
- Given final verification, scenario results distinguish passed, failed and unrun checks; human review/merge and deployment evidence are recorded without personal data.

## Estimate, dependencies and handoff

Size and estimate: M, 4 estimated hours contributing to the complete deployed sprint,
including the task's verification/review share. These task allocations total 16 hours plus
2 hours shared contingency; do not double-count cross-task deployment/review. Actual hours unknown.
Dependencies: Observed human merges of S1-002 and S1-003; human approval/merge before final deployment acceptance.
Handoff record: 2026-12-22 director materialized the approved brief. See `docs/plan.md`
for current role, timestamps, checks, blockers, next handoff and approval/PR/merge evidence.
