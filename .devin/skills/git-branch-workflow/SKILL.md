---
name: git-branch-workflow
description: Git conventions for feature delivery - worktrees per feature, branch naming, Conventional Commits, push and PR rules. Use when creating branches, committing, pushing or opening PRs.
triggers:
  - user
  - model
---

# Git Branch Workflow

## One feature = one worktree = one branch = one PR
- Worktree path: `<REPO_ROOT>/.worktrees/<FEAT-ID>` (`.worktrees/` is git-ignored).
- Branch: `feature/<feat-id-lowercase>-<kebab-slug>`, e.g. `feature/feat-002-create-order`.
- Create: `git fetch origin && git worktree add -b <branch> <path> origin/<base>`
- Reuse on re-run: `git worktree add <path> <branch>` (or just use the existing worktree).
- Run every git command with the worktree as working directory (`workdir` = `<path>`); do NOT use
  `git -C` (it is not pre-approved, so background agents get it denied).
- Check isolation before every change: `git branch --show-current` (in `<path>`).
- List: `git worktree list`. Do NOT remove worktrees or delete branches automatically.

## Commits (Conventional Commits)
```
<type>(<scope>): <imperative summary> [<FEAT-ID>]

<why, not what - optional body>
Refs: FR-4, FR-5
```
Types: `feat`, `fix`, `test`, `refactor`, `docs`, `build`, `chore`. Keep commits logically grouped
(e.g. migration+entity, service, API, tests) - small and buildable.

## Before pushing
- Build + tests green in the worktree.
- `git status` clean, no stray files (IDE, logs, `target/`, `build/`).
- Rebase onto latest base only if there are conflicts and only on your own unpushed feature branch:
  `git fetch origin && git rebase origin/<base>`.

## Push & PR
- `git push -u origin <branch>` - never `--force`, never push to `main`/`develop`/base.
- PR via GitHub CLI: `gh pr create --base <base> --head <branch> --title "<FEAT-ID>: <title>" --body ...`
- Stacked features: base = dependency's feature branch; say so in the PR body.
- Never `gh pr merge`; merging is a human decision.

## Forbidden
`git push --force`, `git push -f`, `git reset --hard`, `git clean -fd`, `git branch -D`,
`git worktree remove`, rewriting pushed history, committing secrets / `.env` files.
