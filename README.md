# SDLC Orchestrator for Devin (v2)

A Markdown-only multi-agent delivery framework for Java / Spring Boot modules, built on Devin skills, custom subagents
and rules (no scripts, no Devin hooks). It turns a module's **PRD, FRD and ERD** into an approved design and backlog, then
delivers features in parallel waves with a TDD gate, independent review, CI-enforced quality/security gates and one
GitHub PR per feature. Agents never merge; humans review and merge every PR.

![SDLC orchestrator architecture](docs/images/sdlc-architecture.svg)

**Full guide with flow diagrams, every agent/skill/rule and a worked example: [docs/SDLC-GUIDE.md](docs/SDLC-GUIDE.md).**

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
| Lead (module) | `.devin/skills/sdlc-orchestrator` | session | all | `docs/sdlc/**` (state, status, metrics), worktrees |
| Lead (feature) | `.devin/agents/feature-orchestrator.md` | default | all, max-nesting 2 | own state file, checkpoints (tag + push `feature/*`), PR |
| Architect | `.devin/agents/architect.md` | opus | read/edit/exec | FEAT-000 worktree (design, contracts, ADRs) |
| Tester | `.devin/agents/tester.md` | sonnet | read/edit/exec | own worktree, touch-set (tests + stubs) |
| Engineer | `.devin/agents/engineer.md` | sonnet | read/edit/exec | own worktree, touch-set; commit, no push |
| Reviewer | `.devin/agents/reviewer.md` | gpt | read + exec | nothing (verdict only) |
| Security reviewer | `.devin/agents/security-reviewer.md` | opus | read + exec | nothing (verdict only) |

Change `model:` in the agent frontmatter to tune cost (strong models for architect/reviewers, cheaper for routine work).

### Skills (loaded on demand)
| Skill | Purpose |
|---|---|
| `sdlc` | Router - single entry point |
| `sdlc-orchestrator` | Module orchestrator: INTAKE, WAVE, RESUME (+ feature spec template) |
| `sdlc-operations` | Policy, state files and transitions, touch-sets, checkpoints, integration branch, local gates, requirements lock, metrics, template install, dependency rule |
| `requirements-intake`, `change-request` | Validate/freeze requirements; re-plan only impacted features |
| `api-contracts`, `flyway-migrations` | Contract-first APIs; migration ranges, forward-only, expand/contract |
| `java-spring-coding`, `java-testing`, `security-standards` | Coding, testing, security standards |
| `quality-gates`, `definition-of-done`, `git-branch-workflow` | Gates, DoD + review report, git safety |

Rules: `AGENTS.md` (small, shared), `.devin/rules/java-coding.md` (`*.java`), `.devin/rules/sql-migrations.md` (`db/migration/**`).

## Where enforcement comes from
Inside Devin the framework is **instructions only** - agents are told what not to do, but nothing parses their commands.
Hard enforcement is external:

| Layer | Enforces | Where |
|---|---|---|
| Agent `allowed-tools` | Reviewers/security reviewer have no edit tools | `.devin/agents/*.md` |
| Devin permissions | Deny rules for force-push, history rewrites, `gh pr merge`, protected paths; allow-list for background agents. **Prefix match only** - `git -C x push -f` is not caught | `.devin/config.json` |
| GitHub rulesets | No direct push/force-push/deletion on base branches, PR + CODEOWNERS review + required checks, signed commits, only `feature/*` writable, immutable checkpoint tags | `setup/README.md` |
| CODEOWNERS | Human review for `.devin/`, CI, quality config, migrations, security code, `pom.xml`, requirements, approvals | `.github/CODEOWNERS` (installed by FEAT-000) |
| CI required checks | Every quality/security gate (below) | `.github/workflows/ci.yml` (installed by FEAT-000) |
| Human review | Every PR | GitHub |

Instruction-level only (not hard-enforced, checked by the reviewer): touch-sets, migration ranges, TDD order, dependency
approvals, network allowlist (unless you run `devin --sandbox` with `setup/sandbox-user-config.json`), audit trail
(use git history, PRs and Devin session history instead).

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
  skills/            router, module orchestrator, sdlc-operations, standards
  rules/             glob-activated pointers to skills
  templates/         repo/ (CI, PR template, CODEOWNERS, quality config, pre-commit, gitleaks), maven/, java/, docs/
  config.json        Devin permissions (allow/ask/deny)
setup/               human-only setup: rulesets, bot identity, sandbox, approvals, CI secrets
docs/requirements/   PRD.md, FRD.md, ERD.md (input, frozen per run)
docs/sdlc/           questions, intake report, requirements-lock, design plan, backlog, state/<ID>.md, status,
                     pr/<ID>.md, reviews/, integration/, metrics, approvals/ (human-only)
.worktrees/          one worktree per feature + integration worktrees (git-ignored)
```

## Getting started
1. Follow [setup/README.md](setup/README.md) (install, rulesets, bot identity, sandbox, approvals, CI secrets).
2. Put the requirement docs in `docs/requirements/` (see [docs/requirements/README.md](docs/requirements/README.md)) and commit.
3. In Devin: `/sdlc build the module from docs/requirements` -> answer `docs/sdlc/questions.md` -> approve design + backlog
   -> review and merge the FEAT-000 PR.
4. `/sdlc next wave` for each wave; review and squash-merge PRs in the published merge order.
5. `/sdlc status`, `/sdlc resume`, `/sdlc change request` as needed.

## State, resume and metrics
- One state file per feature, `docs/sdlc/state/<ID>.md`, with the state machine
  `PLANNED -> RED -> CONFLICT_CHECK -> GREEN -> REVIEW -> PR_OPEN -> MERGED` (+ `CHANGES_REQUESTED`, `BLOCKED`, `PAUSED`),
  updated before/after every step. Only that feature's orchestrator writes it, so parallel agents never collide.
  `docs/sdlc/status.md` is regenerated from the state files.
- `docs/sdlc/features/<ID>/context.md` keeps decisions and open questions across agents and crashes.
- Checkpoints push after every step, so work survives a lost worktree. Recovery is by revert, never by history rewrite.
- `docs/sdlc/metrics.md`: event log + summary (first-pass approval rate, iterations, build/integration failures, time per
  feature). Budgets (in `sdlc-operations`): 3 parallel features, 3 review iterations, 45 min per step, 240 min per feature.

## Known limitations
- No command-level enforcement inside Devin: an agent that ignores its instructions can still run a command the deny
  rules do not prefix-match. GitHub rulesets, CODEOWNERS, CI and human review are the controls that cannot be bypassed.
- State transitions, touch-sets and migration ranges are checked by agents and reviewers, not by code.
- Custom subagents, `max-nesting` and sandbox network filtering are experimental/unstable Devin features.
- There is no token-budget API; budgets are approximated with iteration caps, time limits and the parallelism cap.
- Fintech-specific rules (idempotency keys, outbox for money movement, PCI) are out of scope for this version.
