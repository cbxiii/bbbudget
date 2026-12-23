# Task and GitHub issue tracking

A Git origin is configured at https://github.com/cbxiii/bbbudget.git. The human authorized
creating a GitHub issue after each implementation task is created. GitHub issues provide
shared tracking; `docs/plan.md` remains the local ledger with stable task IDs and issue URLs.
Issue creation permissions must be verified by the operation; never invent an issue link.
The director updates it at every handoff. Each task has an ID, brief/spec links, status,
current role, GitHub issue URL, branch, dependencies, estimate, approval evidence and later
PR/merge evidence.

## Issue creation

- Immediately after writing a new implementation task brief and local ledger record,
  the director creates its issue directly in `cbxiii/bbbudget`, without a worker handoff
  or another approval request. This includes draft tasks awaiting plan/spec approval.
- First check the brief and ledger for an existing issue URL, then search GitHub issues
  (open and closed) for the exact task ID. Reuse a matching issue instead of duplicating it.
  After a timeout or uncertain response, search again before retrying creation.
- Title: `<task ID>: <task name>`. Body: task ID, draft/approval status, goal, scope,
  acceptance criteria, brief and UX paths, dependencies, estimate and verification plan.
  Use repository-relative paths when documents are not published yet; do not invent
  working branch links. Include only project information, never personal data or secrets.
- Record the returned issue number and URL in both the task brief and `docs/plan.md`.
  Keep the issue's status, dependencies and PR link aligned with the ledger at handoffs.
  Creating an issue is tracking work, not implementation approval.
- If creation is unavailable, disabled or rejected, record `issue publication blocked`
  with the reason and required resolution beside the local task. Report the limitation
  and continue unblocked local planning; do not claim an issue exists or enable Issues,
  change repository settings, or use a workaround for rejected publication.
- Planning documents alone do not get a separate feature issue. Existing historical
  records are not automatically backfilled by this rule.

Statuses:

- `draft`: spec written, awaiting human approval.
- `approved`: human approved the plan and specs; record the evidence.
- `in-progress`: include current role and next handoff.
- `blocked`: include reason, owner and required resolution.
- `review`: tester verification complete; awaiting review or human merge.
- `closed`: human merge observed; record merge evidence and actual hours.

Split large work into child task IDs and track dependencies. Close a parent only when all
children are closed. Do not mark a proposed task as approved or setup as a deployed feature.
No task may start app implementation without plan/spec approval.

Planning and spec generation are the director's first phase of implementation. Track
the proposed implementation tasks as drafts; adding their plans, briefs and UX specs to
docs is not a separate feature task. The director checks the documents and presents them
for human approval without subsequent agent handoffs. Do not require a planning-only
tester/merger cycle or planning-only PR/merge before approved implementation can begin.
Human-only merges still apply to any PRs, and independently required setup or feature
dependencies remain in force.

Preserve local IDs and history when linking issues. Ask before creating labels or changing
repository settings. Use existing draft, approved, in-progress, blocked and review labels
when available; otherwise put the status in the issue body. Reference the actual issue in
the implementation PR with closure text; the human performs every merge. Check tool
support before using sub-issues. Never send real transactions or secrets to an issue.

## What is enforced

- `.github/workflows/check.yml` runs `npm run lint && npm run build` on pull requests
  once this repository is hosted on GitHub with Actions enabled. It is not running on
  a server now and does not test application behavior.
- `.codex/rules/safety.rules` forbids matching merge and default-branch push command
  prefixes when Codex evaluates commands for execution outside its sandbox. Project
  rules load only from a trusted project configuration layer, after starting a new session.
  Validate examples with `codex execpolicy check --rules .codex/rules/safety.rules -- git merge feature/example`.
- The active session's managed sandbox and approval policy remain authoritative.
  Role files do not create separate worker sandboxes.

## What is instructional or not yet enforced

- Role write boundaries, no secret-file reads, no real personal data, approval gates and
  human-only merges are instructions. Command-prefix rules cannot implement a universal
  secret-file read restriction across shell, scripts, browser and connector tools.
- Issue creation and synchronization are agent instructions, not an installed automatic
  GitHub integration or hook. This workflow edit creates no issues by itself.
- Listed push rules cover direct `git push origin main` / `master` forms, common force
  variants, and bulk pushes. They do not resolve arbitrary remotes/refspecs, aliases,
  `git -C`, scripts or API calls. They are defense in depth, not branch protection.
- No Git hook is installed or enabled. A default-branch pre-push hook is optional;
  ask the human before adding or activating it. Hooks can be bypassed.
- Recommend GitHub branch protection on `main` requiring the `check` job and pull requests,
  with bypass restrictions appropriate to the repository. No repository settings changed.
- The workflow edits do not create labels, hosted issues, PRs or protection settings.
  The configured origin is listed above. No local model or extra AI tool is configured.

Official references: [Codex agents](https://learn.chatgpt.com/docs/agent-configuration/subagents),
[AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md), and
[command rules](https://learn.chatgpt.com/docs/agent-configuration/rules).
