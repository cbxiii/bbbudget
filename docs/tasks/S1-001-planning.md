# Task S1-001: Planning package

Issue: Issue publication blocked — 2026-12-22: GitHub issue creation returned HTTP 403, “Resource not accessible by integration”. No issue created. Owner: human; required resolution: grant the GitHub integration Issues write access to cbxiii/bbbudget, then retry after checking for duplicates.
Reader: an AI agent with no prior context. Do only what is written here.
Status and approval: approved; see `docs/decisions.md` approval evidence dated 2026-12-22.
Goal: Write the approved sprint package and prepare human review.
Branch: `docs/s1-001-planning`; director creates it before implementation.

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

Director may change this brief, the other three sprint briefs, `docs/plan.md`,
`docs/decisions.md`, `docs/estimates.md`, `docs/agents/builder.md`,
`docs/agents/tracking.md`, `docs/ux/README.md`, and only the stale remote sentence in README.md.
UX designer may change only `docs/ux/expense-entry.md`.
Tester may change only `docs/tasks/S1-001-verification.md`.
Merger may review and commit the previously approved workflow scaffold as prerequisite
context together with S1-001. This is the setup handoff: its prior approval is recorded in
`docs/plan.md` (2026-12-22 “yes” to the workflow files); the human now approved implementing
the sprint. Exact additional context paths: `AGENTS.md`, `README.md`,
`.codex/agents/builder.toml`, `.codex/agents/tester.toml`, `.codex/agents/merger.toml`,
`.codex/agents/ux-designer.toml`, `.codex/rules/safety.rules`, `.github/workflows/check.yml`,
`docs/agents/director.md`, `docs/agents/tester.md`, `docs/agents/merger.md`,
`docs/agents/ux-designer.md`, `docs/tasks/TEMPLATE.md`. Review these existing files without
rewriting their contents. Include only reviewed setup/planning files; never stage unrelated
changes. One prerequisite setup/planning PR is intended; human must merge it before S1-002.

Tests: `docs/tasks/S1-001-verification.md`; manual scenarios only. No test runner approved.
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

- Given the completed interview and revised approved plan, each product decision and approval quote is recorded without inventing actual hours or merge evidence.
- Given the UX specification and briefs, another agent can identify exact paths, contract, acceptance checks, dependencies and stop conditions.
- Given a configured origin, docs distinguish configured remote from verified publishing permissions.
- Given outstanding setup/feature merges, tracking does not claim feature deployment or closed tasks.

## Estimate, dependencies and handoff

Size and estimate: S, 2 estimated hours contributing to the complete deployed sprint,
including the task's verification/review share. These task allocations total 16 hours plus
2 hours shared contingency; do not double-count cross-task deployment/review. Actual hours unknown.
Dependencies: Human approved this package. Existing workflow setup remains uncommitted; its human merge is required before feature work.
Handoff record: 2026-12-22 director materialized the approved brief. See `docs/plan.md`
for current role, timestamps, checks, blockers, next handoff and approval/PR/merge evidence.
