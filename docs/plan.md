# Plan and local task ledger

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
| S1-001 | [brief](tasks/S1-001-planning.md) / [UX](ux/expense-entry.md) | review / human (prerequisite merge) | docs/s1-001-planning; setup/planning human review required | 2h | Approved; [PR #1](https://github.com/cbxiii/bbbudget/pull/1), published commit 893b41e44a940809a011ead872bc12b712bec383; awaiting human merge; actual unknown |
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

- Publication completed after explicit human authorization: merger committed the approval
  ledger update as 893b41e44a940809a011ead872bc12b712bec383 and pushed only
  docs/s1-001-planning to origin. Opened [PR #1](https://github.com/cbxiii/bbbudget/pull/1)
  targeting main. GitHub connector lacked PR-creation integration permission (403); the
  installed gh CLI completed the same authorized action after normal approval review.
  Lint, TypeScript, production build and whitespace checks passed. No merge, app code,
  behavior verification or deployment. Next owner: human, merge PR #1; after observing
  that merge, director may create the S1-002 task branch and hand off acceptance scenarios.
