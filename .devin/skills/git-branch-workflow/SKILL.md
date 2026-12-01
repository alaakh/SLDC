---
name: git-branch-workflow
description: Git conventions and safety for agents - one worktree/branch/PR per feature, commit after every step, checkpoint tags and pushes (feature/* only, never force), Conventional Commits, no history rewriting, recovery by revert. Use when creating branches, committing, pushing or opening PRs.
triggers:
  - user
  - model
---

# Git Branch Workflow

These rules are instructions; GitHub rulesets (no force-push, no deletion, PR + review + CI required) are the backstop.
Exact checkpoint/push/PR steps: `sdlc-operations` skill, section 4.

## One feature = one worktree = one branch = one PR
- Worktree `<REPO_ROOT>/.worktrees/<FEAT-ID>`, branch `feature/<feat-id-lower>-<slug>`, created from `origin/<base>`
  by the orchestrator. Keep worktrees until the PR is merged (cleanup is a human step).
- Run every command with the worktree as working directory. Never use `git -C`, `git -c`, `--git-dir`, `--work-tree`.
- Only `feature/*` branches are ever pushed. The integration branch per wave is local only.

## Save work often
- **Commit after every step**: red tests, stubs, each layer (migration+entity, repository, service, API, config),
  refactor, each review fix. Never one big commit at the end. Every commit compiles.
- Checkpoint after every step (tag `feat-xxx/red|green|refactor`, push, create/update the draft PR).
- No uncommitted changes when an agent exits. **Never `git stash`** as storage.

## Push and PR
- `git push -u origin refs/heads/<branch>:refs/heads/<branch>` - only `feature/*`, never `--force`, `-f`,
  `--force-with-lease`, `--mirror`, `--delete` or `+refspec`. A rejected push means stop and report, not force.
- PRs stay draft until the reviewer APPROVED the exact HEAD. Agents never merge (`gh pr merge` is forbidden).
- Humans squash-merge in the merge order published by the orchestrator (slot order).

## Commits (Conventional Commits)
```
<type>(<scope>): <imperative summary> [<FEAT-ID>]

<why - optional body>
Refs: FR-4, AC-2
```
Types `feat`, `fix`, `test`, `refactor`, `docs`, `build`, `chore`. Pre-commit hooks (formatter, gitleaks, large/binary
files) must pass - never `--no-verify`, never `--amend`. Commits are signed with the bot identity (human setup).

## Updating with the base branch
- Unpushed branch: `git rebase origin/<base>` is allowed.
- Pushed branch: **merge** `origin/<base>` into it (never rebase pushed branches), re-run gates.

## Recovery
- Lost work: recover from the pushed branch / checkpoint tags or `git reflog` (read-only) - never by rewriting history.
- Bad commit: `git revert <sha>`, never `reset` to another commit.
- Conflicts you cannot resolve within the touch-set: stop and escalate to the orchestrator.

## Forbidden for all agents
`push --force/-f/--force-with-lease`, push to anything but `feature/*`, `reset --hard` or moving HEAD, `clean`,
`branch -D/-d/-m`, `worktree remove/prune`, `filter-branch`/`filter-repo`, `update-ref`, `reflog expire`, `gc --prune`,
`stash`, `config`, `checkout`/`switch`/`restore` that discards work, `commit --amend/--no-verify`, tag delete/move,
`remote add/set-url`, `gh pr merge`, `gh api` write calls.
