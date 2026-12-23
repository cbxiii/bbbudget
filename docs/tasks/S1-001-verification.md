# S1-001 — manual planning-package verification

Task: `docs/tasks/S1-001-planning.md`. Role: `docs/agents/tester.md`.
Date: 2026-12-22. Branch observed: `docs/s1-001-planning`.
Approval source: revised plan in the conversation followed by “Implement the plan.”;
recorded in `docs/decisions.md`. Vite's dev server counts as deployment.

## Method and limits

These are repeatable manual documentation scenarios, not automated behavioral tests.
Read the approved conversation, UX, four briefs, decisions, estimates, ledger and role
boundaries. Inspect only non-secret project files. Never inspect credentials, `.env*`,
database contents, personal exports or private keys. Use synthetic examples exclusively.

Before the planning package was written, missing UX/briefs/estimates would have made
D01–D08 fail. That is an expected preimplementation result, not a claim that this tester
ran those checks on the earlier checkout. Current observations below come from document
inspection after materialization. No app, API or database behavior was exercised.

## Repeatable scenarios and first-pass results

| ID | Steps | Expected | Observed / result |
| --- | --- | --- | --- |
| D01 Approval and scope | Compare the final revised plan and user approval with `docs/decisions.md` and each brief. | Record USD, local deployment through Vite, local PostgreSQL, manual verification, no backups, no auto startup, exact builder exception and human-only merges. Do not claim approved merges or actual hours. | PASS: all four briefs link approval; no merge/actual hours invented. |
| D02 Money | Compare UX and all briefs for amount input/storage/limit and totals. | Decimal text parsed without floating multiplication; 1–99,999,999 integer cents; safe totals; server validation and atomic rejection. | PASS: consistent; S1-002 specifies serialized mutations and checked PostgreSQL SUM. No runtime arithmetic verified. |
| D03 Categories and dates | Read UX/data sections and API contract. | Eight fixed required categories, no initial selection; date 1900-01-01 through browser-local today; calendar dates unchanged by timezone; server validates submitted timezone. | PASS: explicit and consistent. |
| D04 Monthly view and rollover | Compare UX refresh rules with the revised plan. | Current month follows device timezone; earlier-month saves explained; refresh on rollover/focus/visibility; previous-month data is never relabeled as current-month data. | PASS: original month label is retained while stale data is shown; newer results cannot be overwritten by stale requests. |
| D05 Refresh-failure mutation guard | Read loading/refresh failure section and S1-003 acceptance criteria. | After refresh failure, retain same-month results, label stale state and disable both save and delete mutations until a successful refresh. | FAIL F01: UX retains results and offers retry but does not state that mutations are disabled until refreshed. The broad brief reference does not resolve the missing authoritative rule. |
| D06 Exact supporting text | Compare screen supporting text with revised approved plan. | Exactly “Saved on this computer. No sync or backups.” | FAIL F02: UX currently says “Saved in PostgreSQL on this computer. No sync or backups.” |
| D07 Save/delete/failure states | Inspect UX form/saving/delete/keyboard sections and S1-002/003 criteria. | Required validation/messages, preserved inputs, confirmed saves, past-month explanation, stable retry identity, intentional duplicates, permanent delete confirmation, safe retries and focus rules. | PASS except F01/F02: states, duplicate distinction and failure/read-after-write handling are specified. No behavior tested. |
| D08 Path and dependency boundaries | Read each task's role paths, branch and dependencies; compare builder exception. | Exact allowed change paths, tester-only verification path, approved dependencies only, sequential writers, prerequisite human merges. | PASS: exact paths listed; pg/@types/pg only; setup/planning merge gates S1-002, S1-002 merge gates S1-003, and both feature merges gate S1-004. |
| D09 Estimates and calendar | Sum task hours and compare all estimates/schedule statements. | 2+6+4+4 = 16h; 2h contingency = 18h; maximum 20h. Dec 23–29; review/calendar waits distinguished from effort; no fabricated actuals. | PASS: consistent. |
| D10 Links and records | Resolve Markdown links in README/AGENTS/docs to local targets; inspect ledger statuses. | Every local Markdown link resolves; future implementation/verification paths may be code-formatted planned destinations. No nonexistent PR/merge/deployment claimed. | PASS: checked 18 Markdown files; no missing Markdown link target. Future S1-002/003/004 implementation and verification files intentionally do not exist yet. |
| D11 Deployment definition | Compare UX, decisions, S1-002, S1-004 and estimates. | Compose Vite frontend + internal Node API + PostgreSQL; only 127.0.0.1:3000 published; retained volume; manual startup; Vite qualifies; production build remains required. | PASS: consistent. Docker readiness/ports/images/persistence have not been verified. |
| D12 Existing app and tooling | Inspect `src/App.tsx` and `package.json`; run shared checks. | Do not claim expense behavior or automated coverage from starter/build checks. | PASS for truthful reporting: source is still Vite starter, no test script/runner. Expense behavior remains unimplemented/unrun. |

The link check was a one-off read-only inspection, not installed test tooling. It searched
Markdown link syntax in README, AGENTS and docs and resolved local targets relative to each
file; it did not validate remote URLs, anchors or code-formatted future paths.

## Findings requiring owner action

### F01 — P1: missing refresh-failure mutation guard

File: `docs/ux/expense-entry.md`, Loading, empty, refresh and unavailable states.
Steps: compare D05 with the revised approved plan's refresh-failure rule.
Expected: save and delete remain disabled after refresh failure until refreshed.
Actual: authoritative UX only specifies retained data, stale wording and retry.
Owner: UX designer through director. Tester must not repair UX or weaken criteria.
Status: OPEN; planning-package signoff BLOCKED pending correction/re-verification.

### F02 — P2: supporting text differs from approved wording

File: `docs/ux/expense-entry.md`, Screen, steps and layout.
Steps: compare D06's expected exact text with the supporting-text paragraph.
Expected: “Saved on this computer. No sync or backups.”
Actual: adds the implementation detail “in PostgreSQL”.
Owner: UX designer through director. Status: OPEN pending exact wording correction.

## Required shared checks

First-pass execution: `npm run lint && npm run build` — PASS, exit 0.
Oxlint, TypeScript and Vite production build completed successfully. No source/test/spec
files were rewritten by these commands; generated build output is ignored. These checks
supply no expense/API/database behavior coverage.

## Explicitly unrun feature acceptance

S1-002/003/004 testers must write and run their own approved manual scenarios when their
prerequisites are met. Required coverage includes empty/valid/blank/malformed/huge/negative/
zero amounts, precision (synthetic $0.10 + $0.20 = $0.30), category validation, safe total
overflow, date bounds/month-year rollover/timezones, double submission and uncertain retries,
keyboard/focus/320px layout, failed requests, deletion, reload/restart/redeployment persistence,
health and loopback-only port exposure. None passes merely because this planning review or
lint/build passes. Human merge gates remain outstanding.

## Handoff

STATUS: BLOCKED for planning signoff by F01 and F02; other checked documentation scenarios pass.
Changes: only this verification document. No app/spec/role/ledger/dependency edits, no commits,
no branch switches and no new test tooling. Questions: no new product decision needed; route
the two exact approved-plan corrections to the UX designer, then request targeted recheck.

## Targeted re-verification — 2026-12-22

The preceding first-pass failures and BLOCKED handoff are historical observations, preserved
unchanged. This section supersedes their OPEN status and the earlier handoff outcome.
Scope: re-read the approved brief/tester role and check only the requested UX corrections;
no broad feature testing, app changes or criterion changes.

| Finding / scenario | Corrected observation | Current result |
| --- | --- | --- |
| F01 / D05 | Refresh-failure row now explicitly says: “Disable saving and deletion until a successful refresh, including while retrying.” Initial-load failure also keeps both unavailable until successful loading. | PASS; F01 RESOLVED. |
| F02 / D06 | Supporting text is now exactly “Saved on this computer. No sync or backups.” | PASS; F02 RESOLVED. |

Repeated required check: `npm run lint && npm run build` — PASS, exit 0. Oxlint,
TypeScript and Vite production build completed. No application/API/database behavior has
been verified; the app remains the starter. All other first-pass documentation results
stand; prerequisite human merge gates remain outstanding.

Current handoff: STATUS: DONE for S1-001 planning-document verification, ready for merger
review. Changes: only this verification document. Questions: none. This signoff does not
close S1-001, approve a human merge, or establish expense-feature/deployment acceptance.
