# Local issue tracking and enforcement

A Git origin is configured at https://github.com/cbxiii/bbbudget.git. Access and hosted
issue/PR permissions are unverified; no external issue tracker is configured for this sprint.
`docs/plan.md` remains the issue ledger.
The director updates it at every handoff. Each task has an ID, brief/spec links, status,
current role, branch, dependencies, estimate, approval evidence and later PR/merge evidence.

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

If a remote/tracker is later approved, migrate IDs and links while preserving history.
Ask before creating labels or changing repository settings. For GitHub, use draft,
approved, in-progress, blocked and review labels; merging closes the issue. Check CLI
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
- Listed push rules cover direct `git push origin main` / `master` forms, common force
  variants, and bulk pushes. They do not resolve arbitrary remotes/refspecs, aliases,
  `git -C`, scripts or API calls. They are defense in depth, not branch protection.
- No Git hook is installed or enabled. A default-branch pre-push hook is optional;
  ask the human before adding or activating it. Hooks can be bypassed.
- Recommend GitHub branch protection on `main` requiring the `check` job and pull requests,
  with bypass restrictions appropriate to the repository. No repository settings changed.
- No remote, labels, hosted issues, PRs or protection settings were created. A future
  publishing task needs a configured remote. No local model or extra AI tool is configured.

Official references: [Codex agents](https://learn.chatgpt.com/docs/agent-configuration/subagents),
[AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md), and
[command rules](https://learn.chatgpt.com/docs/agent-configuration/rules).
