# Budget App

Personal budgeting app: React 19, TypeScript, Vite, npm and Oxlint. Supabase is deferred.

## Your role

If assigned a role, read `docs/agents/<role>.md`. Otherwise act as director and read `docs/agents/director.md`.
Use Codex subagents for implementation worker handoffs. Planning and spec generation are
the director's first phase of implementation: write the documents directly and stop for
human approval, without invoking other agents after creating them. Documentation in this
phase is not a separate feature or a tester/builder/merger workflow.
Role instructions live only in `docs/agents/`;
`.codex/agents/` contains pointers. Use the current session model; no local model is configured.

## Rules for every role

- Run `npm run lint && npm run build` before reporting work done. This runs lint, TypeScript checks and the production build; it does not run tests. There is no test runner yet. Ask before adding test tooling.
- Implement app changes from an approved brief in `docs/tasks/`, on a branch per task. Drafting plans and specs does not require a separate approved brief or feature task. Never push to the default branch (`main`) or merge. The human approves the plan and specs, and performs every merge.
- If the brief is missing, unclear or unapproved, report BLOCKED instead of implementing app code.
- After creating an implementation task brief, the director creates its GitHub issue in `cbxiii/bbbudget` and records the issue URL in the brief and `docs/plan.md`. Follow `docs/agents/tracking.md` for duplicate checks, issue content and publication failures. Creating an issue does not approve implementation or require a worker handoff.
- Store and sum money as integer minor units (cents for a two-decimal currency). Validate safe integer bounds for amounts and totals. Parse decimal text without floating-point multiplication. Format only at the display boundary.
- Currency, amount limits, transaction dates, month boundaries/timezone, categories and persistence must be resolved in the approved UX spec; do not silently decide them.
- Never read secret files, print keys or use real user data. Do not inspect `.env*`, credential stores, private keys, database dumps or personal transaction exports. Use synthetic fixtures and redact logs.
- Do not add transaction payloads or other personal data to logs, analytics, issue bodies, screenshots or committed fixtures.
- Supabase, sign-in, database changes, telemetry, bank integrations and payments are outside the initial setup. Ask before adding them. Future Supabase tasks must include ownership checks and row-level security acceptance criteria; never put service-role credentials in frontend code.
- Respect the approved paths and role boundaries. Ask if scope, cost, UX or data handling would change, dependencies are needed, or a task fails twice.
- Run workers sequentially when they edit the same checkout. The director creates the task branch before handing it off; workers never switch branches in parallel.
- End reports with STATUS (DONE or BLOCKED), changes, check results and questions. State missing tests and incomplete enforcement honestly.

## Project paths

- Application: `src/`; entry points: `src/main.tsx`, `src/App.tsx`; styling: `src/App.css`, `src/index.css`.
- Tests: reserve `tests/` for future approved test tooling. Until then, tester-authored manual scenarios live in `docs/tasks/` alongside their briefs. Never claim they are automated tests.
- Tracking and approval evidence: `docs/plan.md`. Read `docs/agents/tracking.md` before handoffs.
- Enforcement limits and setup: `docs/agents/tracking.md` and the agent workflow section of `README.md`.
