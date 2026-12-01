---
name: git-branch-workflow
description: Git conventions and safety for agents - one worktree/branch/PR per feature, commit after every step, checkpoint tags and pushes via scripts only, Conventional Commits, no history rewriting, recovery by revert. Use when creating branches, committing, pushing or opening PRs.
triggers:
  - user
  - model
---

# Git Branch Workflow

## One feature = one worktree = one branch = one PR
- Worktree `<REPO_ROOT>/.worktrees/<FEAT-ID>`, branch `feature/<feat-id-lower>-<slug>`, created from `origin/<base>`
  by the orchestrator. Keep worktrees until the PR is merged (cleanup is a human step).
- Run every command with the worktree as working directory. `git -C`, `git -c`, `--git-dir`, `--work-tree` are blocked.
- Only `feature/*` branches are ever pushed. The integration branch per wave is local only.

## Save work often
- **Commit after every step**: red tests, stubs, each layer (migration+entity, repository, service, API, config),
  refactor, each review fix. Never one big commit at the end. Every commit compiles.
- Checkpoint after every step: `powershell -NoProfile -File .devin/scripts/sdlc-checkpoint.ps1 -Feature <ID> -Stage <stage>`
  (tags `feat-xxx/red`, `feat-xxx/green`, `feat-xxx/refactor`, pushes, creates/updates the draft PR).
- No uncommitted changes when an agent exits. **No `git stash`** as storage (blocked).

## Push and PR
- Only through `.devin/scripts/sdlc-push.ps1` / `sdlc-checkpoint.ps1` (direct `git push` is blocked). Never force.
- PRs are draft until the reviewer APPROVED the exact HEAD; `-Ready` checks this. Agents never merge.
- Humans squash-merge in the merge order published by the orchestrator (slot order).

## Commits (Conventional Commits)
```
<type>(<scope>): <imperative summary> [<FEAT-ID>]

<why - optional body>
Refs: FR-4, AC-2
```
Types `feat`, `fix`, `test`, `refactor`, `docs`, `build`, `chore`. Pre-commit hooks (formatter, gitleaks, large/binary
files) must pass - `--no-verify` and `--amend` are blocked. Commits are signed with the bot identity (human setup).

## Updating with the base branch
- Unpushed branch: `git rebase origin/<base>` is allowed.
- Pushed branch: **merge** `origin/<base>` into it (rebasing pushed branches is blocked), re-run gates.

## Recovery
- Lost work: recover from the pushed branch / checkpoint tags or `git reflog` (read-only) - never by rewriting history.
- Bad commit: `git revert <sha>` (reset to other commits is blocked).
- Conflicts you cannot resolve within the touch-set: stop and escalate to the orchestrator.

## Blocked for all agents (guard-enforced)
push (direct), `--force`/`-f`/`--force-with-lease`, `reset --hard`/moving HEAD, `clean`, `branch -D/-d/-m`,
`worktree remove/prune`, `filter-branch`/`filter-repo`, `update-ref`, `reflog expire`, `gc`, `stash`, `config`,
`checkout`/`switch`/`restore` of the working tree, `commit --amend/--no-verify`, tag delete/move, `gh pr merge`.
