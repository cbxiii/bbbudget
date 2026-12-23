# Task NNN: <name>

Use this template for an implementation task. The director drafts its plan and specs
as the initial phase, checks them directly and presents them for human approval. Do not
create a separate feature task or invoke other agents solely to process those documents.

Task ID: <stable local ID in docs/plan.md>
GitHub issue: <actual #number and URL; director creates immediately after this brief,
or records issue publication blocked with reason; check for duplicates first>
Reader: an AI agent with no prior context. Do only what is written here.
Status and approval: <draft; link to human approval evidence before implementation>
Goal: <what the user can do when this is done>
Read first: `AGENTS.md`, `docs/agents/<assigned-role>.md`, <exact additional paths>
May change: <exact paths per role; builder restricted to listed src/ paths>
Tests: <exact tests/ paths only after tooling approval, or docs/tasks/NNN-verification.md for manual scenarios>
Out of scope: <what not to touch or add; Supabase remains deferred unless explicitly approved>
UX: <exact docs/ux/ file; loading, empty, error and success states>
Data: <approved currency, integer amount bounds, dates, month timezone, categories, persistence and synthetic fixtures>

Acceptance criteria:

- Given <state>, when <action>, then <observable result>.
- Given <invalid input>, when <submission>, then <specified error and unchanged data>.
- Given <boundary case>, when <action>, then <specified result>.

Verify with: `npm run lint && npm run build` (lint, TypeScript and build; no tests).
Behavior verification: <approved automated test command, or exact manual scenario path and procedure>
Size and estimate: <S/M/L, hours until deployed; include review/deployment assumptions>
Dependencies: <task IDs, approvals and environment prerequisites>
Stop and report BLOCKED if: <missing decisions, unapproved dependencies/tooling, out-of-scope changes, two failed attempts>

Handoff record: <role, timestamp, outcome, checks, remaining questions; no real user data>
