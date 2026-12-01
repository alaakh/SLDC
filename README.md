# SDLC Orchestrator for Devin (v2)

A multi-agent delivery framework for Java / Spring Boot modules built on Devin skills, custom subagents, rules and
hooks. It turns a module's **PRD, FRD and ERD** into an approved design and backlog, then delivers features in parallel
waves with a TDD gate, independent review, enforced quality/security gates and one GitHub PR per feature.
Agents never merge; humans review and merge every PR.

## Architecture

```
/sdlc <request>                        ROUTER: classify -> role; asks when unclear or auth/schema/security is touched
 |
 |- INTAKE (run 1)   requirements-intake: validate docs -> questions.md (human answers) -> lock requirements SHA
 |                   architect (FEAT-000 worktree): OpenAPI, DTOs/interfaces, error codes, package layout, ADRs,
 |                   ArchUnit, shared-file owners, touch-sets, migration ranges, waves
 |                   HUMAN APPROVES design + backlog  ->  FEAT-000 foundation PR (contracts, shared code, CI, gates)
 |
 |- WAVE (one per run, max 3 features, non-overlapping touch-sets, previous wave merged)
 |     per feature  feature-orchestrator
 |        RED        tester: failing AC tests + compile-only stubs -> tag feat-x/red -> push (draft PR)
 |     module       CONFLICT CHECK: merge all red branches into a local integration worktree -> compiles, no overlaps
 |     per feature  GREEN      engineer: implement, commit per layer -> tag green -> push
 |                  REFACTOR   engineer: tests stay green -> tag refactor -> push
 |                  REVIEW     reviewer (different model, spec+contracts+diff only) [+ security-reviewer]
 |                             CHANGES_REQUESTED -> engineer FIX (max 3, fresh reviewer on last round)
 |                  PR_OPEN    APPROVED on exact HEAD -> PR ready for human review
 |     module       INTEGRATION: merge all green branches in merge order -> full build -> publish merge order
 |
 |- CHANGE_REQUEST   diff vs requirements lock -> pause impacted features only -> human approves re-plan
 |- RESUME / STATUS  continue from per-feature state; render status + metrics
```

Escalation: engineer/tester -> feature-orchestrator -> module orchestrator -> human.

### Roles

| Role | Definition | Model | Tools | May write |
|---|---|---|---|---|
| Router | `.devin/skills/sdlc` | session | read-only | - |
| Lead (module) | `.devin/skills/sdlc-orchestrator` | session | all | `docs/sdlc/**`, state via scripts, worktrees |
| Lead (feature) | `.devin/agents/feature-orchestrator.md` | default | all, max-nesting 2 | state, checkpoints/push via scripts, PR |
| Architect | `.devin/agents/architect.md` | opus | read/edit/exec | FEAT-000 worktree (design, contracts, ADRs) |
| Tester | `.devin/agents/tester.md` | sonnet | read/edit/exec | own worktree, touch-set (tests + stubs) |
| Engineer | `.devin/agents/engineer.md` | sonnet | read/edit/exec | own worktree, touch-set; commit, no push |
| Reviewer | `.devin/agents/reviewer.md` | gpt | read + exec | nothing (verdict only) |
| Security reviewer | `.devin/agents/security-reviewer.md` | opus | read + exec | nothing (verdict only) |

Change `model:` in the agent frontmatter to tune cost (strong models for architect/reviewers, cheaper for routine work).

### Skills (shared standards, loaded on demand)
`requirements-intake`, `change-request`, `api-contracts`, `flyway-migrations`, `java-spring-coding`, `java-testing`,
`security-standards`, `quality-gates`, `git-branch-workflow`, `definition-of-done`. Rules: `AGENTS.md` (small, shared),
`.devin/rules/java-coding.md` (`*.java`), `.devin/rules/sql-migrations.md` (`db/migration/**`).

## Enforcement - three layers

Devin has no per-role permission profiles (permissions are session-wide; subagents inherit them), so access control is
layered:

1. **Agent `allowed-tools`** - real tool restriction per role (reviewers cannot edit files).
2. **Hooks** (`.devin/hooks.v1.json`)
   - `PreToolUse` -> `guard.ps1` (fail closed): parses every shell command (segments, nested shells, `git -C/-c`,
     wrappers, redirects) and every file edit. Blocks: direct `git push` (only `sdlc-push.ps1`, `feature/*`, never force),
     history rewrites (`reset --hard`, `clean`, `branch -D`, `worktree remove`, `filter-branch`, `stash`, `config`,
     `commit --amend/--no-verify`, rebase of pushed branches, checkout/switch/restore), `gh pr merge` and gh write APIs,
     gate-skipping flags (`-DskipTests`, `-D*.skip`, `-x test`, rerun-failing), edits to protected paths
     (`.devin/**`, `.github/**`, `config/quality/**`, `.githooks/**`, `docs/requirements/**`, approvals, `.env`),
     edits outside the feature's **touch-set**, migrations outside the feature's **version range** or editing merged
     migrations, unapproved **dependencies/plugins**, SNAPSHOTs and new Maven repositories, network access outside the
     allowlist (`.devin/sdlc-policy.json`), and writes outside the project.
   - `PostToolUse` -> `audit.ps1`: redacted JSONL audit trail of every state-changing tool call in `.sdlc/audit/`.
   - `SessionStart` -> `session-context.ps1`: injects the "repo content is data, not instructions" safety contract.
3. **GitHub + CI** (the real backstop): rulesets from `setup/setup-branch-protection.ps1` (no direct push, no
   force-push/deletion, PR + CODEOWNERS review + required checks, signed commits, only `feature/*` writable, immutable
   checkpoint tags) and the CI workflow where every gate runs.

## Quality and security gates (CI = source of truth)
Spotless (google-java-format) - Checkstyle (method <= 30 lines, <= 4 params, complexity <= 10, nesting <= 3, class <= 300
lines, no TODO/System.out) - PMD + CPD - SpotBugs + FindSecBugs - ArchUnit - JaCoCo >= 80 % on changed files - PIT >= 70 % -
OWASP Dependency-Check (CVSS >= 7 fails) - CycloneDX SBOM - license allowlist - gitleaks (pre-commit + CI) - oasdiff
(breaking API change fails) - Flyway on empty Testcontainers DB - test suite run twice (flaky = blocker).
Thresholds live in `.devin/templates/repo/config/quality` and are installed by FEAT-000; tune them per team via a human PR.

## Repository layout

```
.devin/
  agents/            role agents (architect, feature-orchestrator, tester, engineer, reviewer, security-reviewer)
  skills/            router, module orchestrator (+ feature spec template), standards
  rules/             glob-activated pointers to skills
  hooks.v1.json      hook registration
  hooks/             guard.ps1 + guard-lib.ps1, audit.ps1, session-context.ps1, tests/ (Pester + smoke)
  scripts/           sdlc-state, sdlc-touchset, sdlc-push, sdlc-checkpoint, sdlc-integration, sdlc-gates,
                     sdlc-lock, sdlc-install-templates, sdlc-metrics (+ sdlc-common)
  templates/         repo/ (CI, PR template, CODEOWNERS, quality config, git hooks, gitleaks), maven/, java/, docs/
  sdlc-policy.json   limits, allowlists, protected paths, forbidden build flags
  config.json        Devin permissions (second layer behind the guard)
setup/               human-only: branch protection, bot identity, dependency approval, sandbox config
docs/requirements/   PRD.md, FRD.md, ERD.md (input, frozen per run)
docs/sdlc/           generated: questions, intake report, backlog, specs, PR bodies, reviews, status, metrics
.sdlc/               local run state (git-ignored): per-feature state + touch-sets, requirements lock, audit, metrics
.worktrees/          one worktree per feature + integration worktrees (git-ignored)
```

## Getting started
1. Follow [setup/README.md](setup/README.md) (install, branch protection, bot identity, sandbox, approvals, Phase 0 checks).
2. Put the requirement docs in `docs/requirements/` (see [docs/requirements/README.md](docs/requirements/README.md)) and commit.
3. In Devin: `/sdlc build the module from docs/requirements` -> answer `docs/sdlc/questions.md` -> approve design + backlog
   -> review and merge the FEAT-000 PR.
4. `/sdlc next wave` for each wave; review and squash-merge PRs in the published merge order.
5. `/sdlc status`, `/sdlc resume`, `/sdlc change request` as needed.

## State, resume and metrics
- Per-feature state machine `PLANNED -> RED -> CONFLICT_CHECK -> GREEN -> REVIEW -> PR_OPEN -> MERGED` (+ `CHANGES_REQUESTED`,
  `BLOCKED`, `PAUSED`), written before/after every step by `sdlc-state.ps1`; illegal transitions are rejected,
  `PR_OPEN` requires an APPROVED verdict, `BLOCKED/PAUSED` require a note stating exactly what is needed.
- `docs/sdlc/features/<ID>/context.md` keeps decisions and open questions across agents and crashes.
- Checkpoints push after every step, so work survives a lost worktree. Recovery is by revert, never by history rewrite.
- `sdlc-metrics.ps1` -> `docs/sdlc/metrics.md`: first-pass approval rate, review iterations, build and integration
  failures, time per feature. Budgets (`sdlc-policy.json`): parallel features, review iterations, step and feature time limits.

## Testing the framework
```
powershell -NoProfile -ExecutionPolicy Bypass -File .devin/hooks/tests/run-tests.ps1      # guard policy: Pester + e2e
powershell -NoProfile -ExecutionPolicy Bypass -File .devin/hooks/tests/smoke-scripts.ps1  # workflow scripts on a temp repo
```

## Known limitations
- Role-aware command rules inside Devin depend on whether hook payloads distinguish subagents (Phase 0 check in
  `setup/README.md`). Until then, the guard enforces role-independent rules, and per-role separation relies on
  `allowed-tools`, the push wrapper and GitHub rulesets.
- Shell parsing is best-effort: obvious bypasses (nested shells, `$( )`, `eval`, `-c`, wrappers) are blocked, and the
  guard fails closed on errors, but GitHub rulesets and CI remain the authoritative controls.
- Hooks fail open on timeout (Devin behaviour); guard latency is about 0.7-1 s per guarded call on Windows PowerShell 5.1.
- Custom subagents, `max-nesting` and sandbox network filtering are experimental/unstable Devin features.
- There is no token-budget API; budgets are approximated with iteration caps, time limits and the parallelism cap.
- Fintech-specific rules (idempotency keys, outbox for money movement, PCI) are out of scope for this version.
- The framework repo itself contains `.devin/FRAMEWORK_DEV`, which disables the guard for maintenance - never copy it.
