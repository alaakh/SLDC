---
name: sdlc-operations
description: Step-by-step procedures (no scripts) for SDLC bookkeeping and git operations - policy limits, feature state machine, touch-sets and overlap checks, checkpoints (commit, tag, push, draft PR), wave integration branch, local gates, requirements lock, metrics, template installation. Used by the orchestrators and role agents.
triggers:
  - model
  - user
---

# SDLC operations

These are **instructions, not enforced code**. Hard enforcement comes from GitHub rulesets, CODEOWNERS, CI and the deny
rules in `.devin/config.json`. Follow every step exactly; if a step cannot be done, stop and escalate - never improvise
a workaround. Run all git commands with the worktree (or REPO_ROOT) as working directory; never `git -C`/`git -c`.

## 1. Policy (single source of truth)
| Setting | Value |
|---|---|
| Branch prefix (only pushed branches) | `feature/` |
| Max parallel features per wave | 3 |
| Max review iterations | 3 (fresh reviewer on the last) |
| Max changed lines per feature | 400 (split otherwise) |
| Step timeout / feature wall clock | 45 min / 240 min |
| Allowed network hosts | repo.maven.apache.org, repo1.maven.org, github.com, api.github.com, *.githubusercontent.com |
| Protected paths (agents never edit) | `.devin/**`, `.github/**`, `.githooks/**`, `config/quality/**`, `.gitleaks.toml`, `docs/requirements/**`, `docs/sdlc/approvals/**`, `**/.env*`, `**/application-prod*` |
| Main checkout writable by agents | `docs/sdlc/**` only (except `docs/sdlc/approvals/**`) |
| Forbidden build flags | `-DskipTests`, `-DskipITs`, `-Dmaven.test.skip`, `-Dmaven.test.failure.ignore`, any `-D<plugin>.skip`, `-Dsurefire.rerunFailingTestsCount`, Gradle `-x test`, custom `-s settings.xml` |
| Forbidden git | `push --force/-f/--force-with-lease`, push to non-`feature/*`, `reset --hard`, `clean`, `branch -D`, `worktree remove/prune`, `filter-branch`, `stash`, `config`, `commit --amend/--no-verify`, `checkout/switch/restore` that discards work, rebase of pushed branches, tag delete/move, `gh pr merge`, `gh api` writes |

## 2. Feature state
One file per feature, `docs/sdlc/state/<FEAT-ID>.md` (main checkout). Only the owning feature-orchestrator (or the
module orchestrator) writes it, so parallel agents never edit the same file.
```
# <FEAT-ID> state
| Field | Value |
|---|---|
| title | <title> |
| wave / slot | 1 / 2 |
| branch | feature/feat-002-create-order |
| base | main |
| worktree | <REPO_ROOT>/.worktrees/FEAT-002 |
| tags | auth, pii |
| state | GREEN |
| iterations | 1 |
| last verdict | CHANGES_REQUESTED |
| reviewed sha | <sha> |
| pr | <url> |
| touch-set | src/main/java/acme/order/**, src/test/java/acme/order/**, docs/sdlc/features/FEAT-002/** |
| migration range | V1201 - V1299 |

## History
| UTC time | from | to | note |
|---|---|---|---|
```
Allowed transitions (anything else is an error - stop and report):
| From | To |
|---|---|
| PLANNED | RED, BLOCKED, PAUSED |
| RED | CONFLICT_CHECK, BLOCKED, PAUSED |
| CONFLICT_CHECK | GREEN, RED, BLOCKED, PAUSED |
| GREEN | REVIEW, BLOCKED, PAUSED |
| REVIEW | CHANGES_REQUESTED, PR_OPEN, BLOCKED, PAUSED |
| CHANGES_REQUESTED | GREEN, BLOCKED, PAUSED |
| PR_OPEN | CHANGES_REQUESTED, MERGED, BLOCKED, PAUSED |
| BLOCKED / PAUSED | back to the state recorded before blocking |
Rules: write the state **before and after** every step; `PR_OPEN` only with last verdict `APPROVED` on the current HEAD;
`BLOCKED`/`PAUSED` need a note stating exactly what is needed; `CHANGES_REQUESTED` increments iterations. Setting the
current state again is a no-op, so every step is safe to re-run. After changing any state file, regenerate
`docs/sdlc/status.md` (one table row per state file: feature, title, wave/slot, state, iterations, verdict, branch, PR).

## 3. Touch-sets
- Defined in the design plan and copied into the state file. A feature edits only files matching its touch-set
  (plus build output `target/`, `build/`). Shared files (exception handler, security config, `application.yml`, `pom.xml`,
  shared tables) belong to FEAT-000.
- **Overlap check before dispatch**: for every pair of features in the wave compare the globs. Overlap if the same glob,
  if a literal path matches the other glob, or if one glob's literal prefix (before the first `*`) starts with the
  other's. Also compare migration ranges. Any overlap = do not dispatch; re-plan.
- **Verify** (before every checkpoint): `git diff --name-only origin/<base>...HEAD` plus `git status --porcelain`; every
  file must match the touch-set. Outside = stop, revert that change with a new commit, report `NEEDS_TOUCHSET`.
- **Extend**: only the feature-orchestrator, only if the new glob does not overlap any other active feature; record the
  reason in the state history.

## 4. Checkpoint (after every step: red, green, refactor, each fix)
1. `git status --porcelain` must be empty - commit first (no stash). `git branch --show-current` == feature branch.
2. Touch-set verify (section 3).
3. Tag red/green/refactor: `git tag -a <feat-id-lower>/<stage> -m "<FEAT-ID> <stage> checkpoint"`; if the tag exists on
   another commit use `<stage>-2`, `-3`...; never move or delete tags.
4. Push (never force): `git push -u origin refs/heads/<branch>:refs/heads/<branch>` and
   `git push origin refs/tags/<tag>:refs/tags/<tag>`. Branch must start with `feature/`. A rejected push = stop and report.
5. PR: `gh pr view <branch> --json url` - if none: `gh pr create --draft --base <base> --head <branch> --title "<FEAT-ID>: <title>" --body-file <REPO_ROOT>/docs/sdlc/pr/<FEAT-ID>.md`;
   otherwise `gh pr edit <branch> --body-file ...`. Record the URL in the state file.
6. Ready for human review only when: state REVIEW, verdict APPROVED, reviewed sha == `git rev-parse HEAD` ->
   `gh pr ready <branch>`, then state `PR_OPEN`.

## 5. Wave integration branch (local only, never pushed)
1. `git fetch origin`; `git worktree add -b integration/wave-<N>-<mode>-<yyyyMMdd-HHmmss> .worktrees/integration-wave-<N>-<mode>-<stamp> origin/<base>`
   (always a new one - never reset or delete the old ones).
2. Merge the feature branches in slot order: `git merge --no-ff --no-edit <branch>`. Conflict -> record the files
   (`git diff --name-only --diff-filter=U`), `git merge --abort`, result FAIL.
3. Overlap: `git diff --name-only origin/<base>...<branch>` per feature; any file changed by two features = FAIL.
4. Mode `red`: test compile must pass (`./mvnw -B -q test-compile`); new AC tests are expected to fail.
   Mode `green`: full build must pass (`./mvnw -B verify`).
5. Write `docs/sdlc/integration/wave-<N>-<mode>-<stamp>.md` (merge order, conflicts, overlaps, build command + result) and
   publish the merge order in every PR body. Never edit files in an integration worktree.

## 6. Local gates (CI remains the source of truth)
In the feature worktree, record each result in the review/hand-over report:
1. Touch-set verify.
2. TDD order: tag `<feat>/red` exists, `git merge-base --is-ancestor <feat>/red HEAD`, and the red commit diff
   (`git diff --name-only origin/<base>...<feat>/red`) contains `src/test/` files and only stubs in `src/main/`.
3. Hygiene on added lines (`git diff -U0 origin/<base>...HEAD`): no TODO/FIXME, `System.out/err`, `printStackTrace`,
   `@Disabled/@Ignore`, `Thread.sleep`, commented-out code.
4. Size: `git diff --numstat origin/<base>...HEAD` (excluding docs) <= 400 changed lines, else WARN + justify/split.
5. Secrets: `gitleaks git --redact --log-opts=origin/<base>..HEAD` if installed (CI always runs it).
6. Build twice: `./mvnw -B verify -Psdlc-gates` (Windows `mvnw.cmd`); different results between runs = flaky = BLOCKER.

## 7. Requirements lock
- Requirements must be committed (`git status --porcelain docs/requirements` empty).
- Record in `docs/sdlc/requirements-lock.md`: commit `git log -1 --format=%H -- docs/requirements`, date, and
  `git hash-object` of each file.
- Verify at the start of every run: `git diff --stat <lock commit> HEAD -- docs/requirements`; any change ->
  `change-request` skill.

## 8. Metrics
Append one row per event to `docs/sdlc/metrics.md` (`| UTC time | feature | event | detail |`; events: state change,
verdict, build failure, integration result, push). At the end of every run add a summary: first-pass approval rate,
review iterations per feature, build/integration failures, hours per feature. Escaped defects are added by humans.

## 9. Installing repository templates (FEAT-000 only)
Copy `.devin/templates/repo/**` into the FEAT-000 worktree without overwriting existing files (CI workflow, PR template,
CODEOWNERS, quality config, `.gitleaks.toml`, `.githooks/`), and merge `.devin/templates/maven/quality-plugins.xml` into
`pom.xml`. This is the only time agents create files under protected paths; later changes need a human PR.

## 10. Dependencies
New dependency or plugin -> stop with `NEEDS_DEPENDENCY` (groupId:artifactId:version, reason). Only add it after a human
has added it to `docs/sdlc/approvals/dependencies.md`. Pinned versions, aligned with the Spring Boot BOM, no SNAPSHOTs,
no new repositories.
