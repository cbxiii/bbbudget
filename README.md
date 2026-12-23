# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend enabling type-aware lint rules by installing `tsrs` and editing `.oxlintrc.json`:

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["react", "typescript", "oxc"],
  "options": {
    "typeAware": true
  },
  "rules": {
    "react/rules-of-hooks": "error",
    "react/only-export-components": ["warn", { "allowConstantExport": true }]
  }
}
```

See the [Oxlint rules documentation](https://oxc.rs/docs/guide/usage/linter/rules) for the full list of rules and categories.

## Codex agent workflow

This is a personal budgeting app. The first sprint goal is to add an expense with a
category and see this month's total. Supabase is deferred. Use synthetic data only.

Start with [AGENTS.md](AGENTS.md). The main session is director, and worker definitions
in `.codex/agents/` point to [the shared role instructions](docs/agents/).
All roles inherit your current Codex model; no local model or extra provider is configured.
Restart Codex in this repository after setup so it discovers the new instructions and
project agents. Project command rules require a trusted project configuration layer.
Do not override managed sandbox or approval settings to activate them.

The shared check is:

```sh
npm run lint && npm run build
```

This runs Oxlint, TypeScript and Vite's production build. There is no automated test
runner; ask before adding one. Until then, tester-authored manual scenarios live alongside
the task briefs in `docs/tasks/`. Future automated tests belong in `tests/` after approval.
The PR workflow runs the same check once hosted on GitHub with Actions enabled.

The director directly drafts UX specs, task briefs and estimates as the first phase of
implementation, tracks planned implementation tasks in [docs/plan.md](docs/plan.md), then
waits for your approval. Adding plans and specs to docs is not a separate feature and
does not trigger other agents, a planning-only PR or a prerequisite planning merge.
After creating each implementation task brief, the director directly creates its GitHub
issue in `cbxiii/bbbudget` and links it in the brief and ledger, including for draft tasks.
Existing issues are reused; publication failures are recorded locally. Issue creation
does not approve implementation. This is an agent workflow rule, not an installed hook.
After approval and authorization to implement, workers proceed sequentially on each
implementation task branch: tester, builder, tester, merger. You approve and perform every merge.
A Git origin is configured; issue and PR publication can still fail if access is unavailable.
Local task IDs in docs/plan.md remain stable and are linked to their GitHub issues.

[Tracking and enforcement limits](docs/agents/tracking.md) distinguish command rules
from instructions. Secret-file read restrictions and role boundaries are instructional;
prefix rules cannot prevent every equivalent command or connector action. No repository
settings or Git hooks were changed. When GitHub is configured, require the `check` job
and pull requests on `main` using branch protection. An optional pre-push hook to reject
default-branch pushes can be added with your approval.

Start the first sprint with:

> Plan a one-week sprint. Goal: add an expense with a category and see this month's total.
> Ask me questions first, then write UX specs, task briefs and estimates. Wait for my approval.
