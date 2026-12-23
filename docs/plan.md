# Plan and local task ledger

## GitHub task tracking — 2026-12-22

The human requested a GitHub issue after each task is created. For new implementation
tasks, the director creates or reuses an issue in `cbxiii/bbbudget` immediately after
writing the brief, then records its returned number and URL in the brief and this ledger.
Draft tasks remain unapproved. This adds no agent handoff and no separate planning feature
issue. Publication failures are recorded explicitly; see [tracking](agents/tracking.md).
This workflow update creates no new task issues and does not backfill historical records.

## Requested issue backfill — 2026-12-22

The human explicitly requested issues for each existing task, including the historical
S1-001 planning record. Open and closed issue searches for each exact task ID found no
matches. Creation was attempted for S1-001, S1-002, S1-003 and S1-004; GitHub rejected
each with HTTP 403, “Resource not accessible by integration”. No issues or URLs exist
from these attempts; no settings were changed and no alternate publication was attempted.

| Task | GitHub issue publication | Owner / required resolution |
| --- | --- | --- |
| S1-001 | issue publication blocked; HTTP 403 | Human: grant integration Issues write access to cbxiii/bbbudget |
| S1-002 | issue publication blocked; HTTP 403 | Human: grant integration Issues write access to cbxiii/bbbudget |
| S1-003 | issue publication blocked; HTTP 403 | Human: grant integration Issues write access to cbxiii/bbbudget |
| S1-004 | issue publication blocked; HTTP 403 | Human: grant integration Issues write access to cbxiii/bbbudget |

Retry requested by human on 2026-12-22: fresh open/closed searches for all four task
IDs again found no matches. Retrying S1-001 creation returned the same HTTP 403,
“Resource not accessible by integration”. Stopped further creation attempts because the
integration access blocker persists. No issues were created; all four publication blockers
remain unresolved. Human must verify the connected integration has Issues write access to
this repository before another retry.

Second human-requested retry on 2026-12-22: all four exact-ID open/closed searches
returned no matches; S1-001 creation again returned HTTP 403, “Resource not accessible
by integration”. No further creation attempts were made in this retry. The issue
publication blocker remains unresolved for every task; no issues were created.

Third human-requested retry on 2026-12-22: fresh open/closed searches found no
matching issues for any of the four tasks. S1-001 creation still returned HTTP 403,
“Resource not accessible by integration”. Stopped creation attempts; no issues created.
All four issue publication blockers remain unresolved.

After access is resolved, search open and closed issues again before retrying creation.
Task approval, implementation and dependency statuses remain as recorded below.

## Planning workflow correction — 2026-12-22

The human clarified that generating plans and specs is the first phase of implementation,
not a separate feature. The director writes and checks these documents directly; no
other agents are invoked after creating them for planning-only verification or publication.
The earlier S1-001 handoffs below are historical and are not the workflow to repeat.
S1-001 is a historical planning record, not an outstanding feature delivery gate; its
planning-only PR/merge requirement and that part of S1-002's dependency are superseded.
This does not claim a merge occurred or remove independently required workflow setup or
feature dependencies. Implementation still requires human plan/spec approval and
authorization; implementation handoffs and human-only merges remain in force.

## Approved sprint

Goal: add an expense with a category and see this month's total. December 23–29, 2026;
16 estimated hours plus 2h contingency, hard ceiling 20h. Vite dev server connected to the
local Node API/PostgreSQL counts as deployment. Product decisions: [decisions](decisions.md).
Approval: 2026-12-22 human said “Implement the plan.” after correcting Vite deployment.
This includes the exact builder path exception, not permission for agents to merge.

Origin is configured at https://github.com/cbxiii/bbbudget.git. Publishing permissions,
Actions, protection and hosted issue availability have not been verified. Local IDs remain
canonical; no hosted issue or PR link has been invented.

| ID | Brief / UX | Status / current role | Branch / dependencies | Estimate | Approval / PR / merge / actuals |
| --- | --- | --- | --- | --- | --- |
| S1-001 | [brief](tasks/S1-001-planning.md) / [UX](ux/expense-entry.md) | review / merger (publication authorized) | docs/s1-001-planning; setup/planning human review required | 2h | Approved in conversation 2026-12-22; reviewed local commit 37f5e8a8a1f91dd83f895c3874f3e3a043802144; push rejected; no PR/merge; actual unknown |
| S1-002 | [brief](tasks/S1-002-expense-api.md) / [UX](ux/expense-entry.md) | blocked / director | feat/s1-002-expense-api; human merge of workflow setup/planning required | 6h | Approved; no implementation/PR/merge; actual unknown |
| S1-003 | [brief](tasks/S1-003-expense-screen.md) / [UX](ux/expense-entry.md) | approved / director | feat/s1-003-expense-screen; human merge S1-002 | 4h | Approved; not started; actual unknown |
| S1-004 | [brief](tasks/S1-004-local-deployment.md) / [UX](ux/expense-entry.md) | approved / director | feat/s1-004-local-deployment; human merges S1-002/S1-003 | 4h | Approved; not started; actual unknown |

## Handoffs / evidence

- 2026-12-22: workflow setup was approved earlier (recorded “yes” in setup conversation).
  Existing setup branch was chore/codex-agent-workflow; changes remain uncommitted.
  No human merge has been observed. Preserve existing files; no feature deployment claimed.
- 2026-12-22: human approved revised sprint with “Implement the plan.” Director created
  docs/s1-001-planning and materialized approved briefs/decisions/estimates. Next: UX
  designer writes approved spec, tester checks planning package, merger reviews/publishes
  only authorized files. Feature implementation waits for required prerequisite merge.
- Baseline before implementation: npm run lint && npm run build passed. No behavioral
  verification or deployment performed. No automatic test runner approved.

Tracking rules: [tracking](agents/tracking.md). Estimates: [estimates](estimates.md).

- 2026-12-22 UX designer → director: wrote only docs/ux/expense-entry.md from approved
  decisions; npm run lint && npm run build passed; no behavior verification. Director
  handed S1-001 to tester for document/approval/path/link verification. Existing approved
  workflow scaffold will be reviewed as prerequisite context in the same PR; no unrelated
  files may be staged. Human merge remains the S1-002 gate.
- 2026-12-22 GitHub connector verified repository read/push permission and public default
  branch main. Remote docs/plan.md returned 404; no remote setup/planning merge observed.

- 2026-12-22 tester → director: S1-001-verification.md records manual documentation checks;
  lint/build passed and local links resolved. Two UX mismatches remain: refresh failure
  must disable mutations until refreshed; storage note must use the agreed wording.
  Director handed only those corrections to UX designer; no app behavior verified.

- 2026-12-22 UX designer corrected only F01/F02 in the UX document: initial/refresh
  failure disables save/delete until refreshed; supporting wording matches the approved
  plan. Lint/build passed. Director handed targeted re-verification to tester.

- 2026-12-22 tester → director: targeted recheck resolved F01/F02; S1-001 documentation
  verification DONE, lint/build passed, no application behavior verified. Director handed
  exact reviewed setup/planning paths to merger for review, task-branch commit/push and PR.
  Human merge is still outstanding; S1-002 remains blocked. No task is closed.

- 2026-12-22 merger review passed; committed the exact approved 25-file manifest locally as
  37f5e8a8a1f91dd83f895c3874f3e3a043802144. Lint, TypeScript, production build and staged
  whitespace checks passed. No app code, behavioral verification or deployment.
- 2026-12-22 publication BLOCKED: automatic approval review rejected pushing
  docs/s1-001-planning to https://github.com/cbxiii/bbbudget.git because explicit user
  authorization to export the planning/workflow documents to that external destination
  was not established. No push or PR occurred; no workaround attempted. Owner: human;
  required resolution: explicitly authorize this branch publication/PR, then perform the
  prerequisite human merge. S1-002 remains blocked; no task closed.

- Publication authorization resolved: after the director explicitly asked to push
  docs/s1-001-planning to the public cbxiii/bbbudget repository and open a PR, the human
  answered “yes”. This authorizes that branch publication and PR only; human-only merges
  and the S1-002 prerequisite remain unchanged. Director handed the ledger update and
  reviewed branch to merger to commit, push and open the prerequisite PR.
