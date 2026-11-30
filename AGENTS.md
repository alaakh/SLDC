# Project Rules

## SDLC workflow
- Module delivery is driven by the `/sdlc-orchestrator` skill: PRD/FRD/ERD in `docs/requirements/`
  -> feature specs in `docs/sdlc/features/` -> one `feature-orchestrator` subagent per feature
  -> `feature-implementer` + `feature-reviewer` subagents -> GitHub PR.
- Each feature is built in its own git worktree `.worktrees/<FEAT-ID>` on branch
  `feature/<feat-id>-<slug>`. Never edit feature code in the main checkout.

## Skills to use
- Writing/reviewing Java: `java-spring-coding`, `java-testing`
- Branches, commits, pushes, PRs: `git-branch-workflow`
- Finishing, reviewing, PR body: `definition-of-done`

## Hard rules
- Never merge PRs, force-push, or push directly to `main`/`develop`.
- Never commit secrets, `.env` files or real PII.
- Never disable or weaken tests to make a build pass.
