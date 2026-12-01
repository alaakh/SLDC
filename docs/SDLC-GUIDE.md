# SDLC Orchestrator - Guide

This guide explains how the framework delivers a module from requirements to merged pull requests: the overall flow,
every agent, skill and rule, and how a feature moves through the pipeline. Everything is Markdown (skills, agents,
rules); hard enforcement comes from GitHub rulesets, CODEOWNERS, CI and human review (see `setup/README.md`).

Contents
1. [Big picture](#1-big-picture)
2. [End-to-end flow](#2-end-to-end-flow)
3. [Run 1 - intake, design, foundation](#3-run-1---intake-design-foundation)
4. [Run 2..N - one wave](#4-run-2n---one-wave)
5. [Inside one feature (TDD pipeline)](#5-inside-one-feature-tdd-pipeline)
6. [Feature state machine](#6-feature-state-machine)
7. [Agents](#7-agents)
8. [Skills](#8-skills)
9. [Rules and configuration](#9-rules-and-configuration)
10. [Templates](#10-templates)
11. [Files the tool reads and writes](#11-files-the-tool-reads-and-writes)
12. [Worked example: three features](#12-worked-example-three-features)
13. [Human touchpoints](#13-human-touchpoints)
14. [Commands cheat sheet](#14-commands-cheat-sheet)

---

## 1. Big picture

![SDLC orchestrator architecture](images/sdlc-architecture.svg)

Detailed routing view:

```mermaid
flowchart TB
    U([Human]) -->|/sdlc request| R[Router skill<br/>sdlc]
    R -->|MODULE / NEXT_WAVE / RESUME| MO[Module orchestrator skill<br/>sdlc-orchestrator]
    R -->|CHANGE_REQUEST| CR[change-request skill]
    R -->|DESIGN| AR[architect agent]
    R -->|IMPLEMENT| FO
    R -->|TEST / REVIEW / SECURITY| ROLE[tester / reviewer /<br/>security-reviewer agent]

    MO -->|intake| RI[requirements-intake skill]
    MO -->|design| AR
    MO -->|one per feature, parallel| FO[feature-orchestrator agent]

    FO --> T[tester agent<br/>RED]
    FO --> E[engineer agent<br/>GREEN / REFACTOR / FIX]
    FO --> RV[reviewer agent]
    FO --> SR[security-reviewer agent]

    FO -->|push feature/*, draft PR| GH[(GitHub)]
    GH -->|CI gates, CODEOWNERS| U
    U -->|review + squash merge| GH
```

Key ideas:
- **One entry point**: `/sdlc`. The router classifies the request and loads only the needed role.
- **Two orchestration levels**: the module orchestrator plans and integrates; one feature orchestrator per feature runs
  the TDD pipeline with role agents.
- **One feature = one git worktree = one branch `feature/<id>-<slug>` = one PR.**
- **One wave per run.** All PRs of a wave are merged by humans before the next wave starts (no stacked PRs).
- **Agents never merge.** Humans approve the design, answer questions, approve dependencies and merge every PR.

---

## 2. End-to-end flow

```mermaid
flowchart LR
    subgraph RUN1[Run 1 - planning]
        A1[Validate PRD/FRD/ERD] --> A2[questions.md]
        A2 -->|human answers| A3[Lock requirements SHA]
        A3 --> A4[Brownfield scan +<br/>decomposition + waves]
        A4 --> A5[Architect: contracts,<br/>ADRs, touch-sets, ranges]
        A5 -->|human approves<br/>design + backlog| A6[FEAT-000 foundation PR]
    end
    subgraph RUNN[Run 2..N - one wave each]
        B1[Verify lock +<br/>previous wave merged] --> B2[Overlap check +<br/>worktrees]
        B2 --> B3[RED per feature<br/>parallel]
        B3 --> B4[Conflict check<br/>integration branch]
        B4 --> B5[GREEN + REFACTOR<br/>+ REVIEW per feature]
        B5 --> B6[Integration build<br/>+ merge order]
        B6 --> B7[PRs ready]
    end
    A6 -->|human merges| B1
    B7 -->|human merges in order| B1
```

---

## 3. Run 1 - intake, design, foundation

```mermaid
sequenceDiagram
    autonumber
    actor H as Human
    participant MO as Module orchestrator
    participant RI as requirements-intake
    participant AR as Architect
    participant FO as Feature orchestrator (FEAT-000)
    participant GH as GitHub

    H->>MO: /sdlc build the module from docs/requirements
    MO->>RI: validate PRD / FRD / ERD
    RI-->>H: docs/sdlc/questions.md (blocking questions)
    H->>H: answer, commit requirements
    H->>MO: continue
    MO->>MO: lock requirements (docs/sdlc/requirements-lock.md)
    MO->>MO: brownfield scan, features, dependency graph, waves
    MO->>AR: design in .worktrees/FEAT-000
    AR-->>MO: openapi.yaml, error codes, ADRs, ArchUnit, design-plan.json
    MO->>MO: specs + backlog + traceability, validate overlaps
    MO-->>H: design + backlog for approval
    H->>MO: approve (or request changes)
    MO->>FO: FEAT-000 PHASE RED, then GREEN
    FO->>GH: feature/feat-000-foundation PR (contracts, shared code, CI, gates)
    MO-->>H: please review + merge FEAT-000, then /sdlc next wave
    H->>GH: review, squash merge
```

What FEAT-000 contains: design docs and contracts (`docs/design/**`), ADRs, ArchUnit layering tests, shared classes
(exception handler, security config, base config), shared tables, and the repository templates (CI workflow, PR
template, CODEOWNERS, quality config, pre-commit hook, gitleaks config, Maven gate profiles).

---

## 4. Run 2..N - one wave

```mermaid
sequenceDiagram
    autonumber
    actor H as Human
    participant MO as Module orchestrator
    participant F1 as Feature orch. FEAT-001
    participant F2 as Feature orch. FEAT-002
    participant IB as Integration worktree (local)
    participant GH as GitHub + CI

    H->>MO: /sdlc next wave
    MO->>MO: verify lock, previous wave MERGED
    MO->>MO: state files, overlap check, git worktree add per feature
    par RED in parallel (max 3)
        MO->>F1: PHASE RED
        F1->>GH: tag feat-001/red, push, draft PR
    and
        MO->>F2: PHASE RED
        F2->>GH: tag feat-002/red, push, draft PR
    end
    MO->>IB: merge red branches in slot order, test-compile
    IB-->>MO: PASS (no conflicts, no overlaps, compiles)
    par GREEN in parallel
        MO->>F1: PHASE GREEN
        F1->>GH: green/refactor tags, review loop, PR ready
    and
        MO->>F2: PHASE GREEN
        F2->>GH: green/refactor tags, review loop, PR ready
    end
    MO->>IB: merge green branches in slot order, full build
    IB-->>MO: PASS + merge order
    MO-->>H: report (PRs, merge order, blocked items, metrics)
    H->>GH: review + squash merge FEAT-001, then FEAT-002
```

Why the **conflict check after RED**: all features' tests and interface stubs are merged together before any
implementation is written. If touch-sets overlap or contracts disagree, it shows up while it is still cheap to fix.

---

## 5. Inside one feature (TDD pipeline)

```mermaid
flowchart TD
    S([feature-orchestrator<br/>reads state + context.md]) --> RED

    subgraph REDP[PHASE RED]
        RED[tester: failing AC tests<br/>+ compile-only stubs] --> RC{compiles?<br/>tests fail for the<br/>right reason?}
        RC -->|no, once| RED
        RC -->|no, twice| BL1[BLOCKED]
        RC -->|yes| CP1[checkpoint red:<br/>touch-set verify, tag, push, draft PR]
        CP1 --> CC[state CONFLICT_CHECK<br/>return to module orchestrator]
    end

    CC -->|conflict check passed| GREEN

    subgraph GREENP[PHASE GREEN]
        GREEN[engineer GREEN:<br/>implement, commit per layer] --> NS{status}
        NS -->|NEEDS_TOUCHSET /<br/>NEEDS_DEPENDENCY / BLOCKED| BL2[BLOCKED with exact need]
        NS -->|DONE| CP2[checkpoint green]
        CP2 --> RF[engineer REFACTOR] --> CP3[checkpoint refactor]
        CP3 --> RV[reviewer<br/>+ security-reviewer if tagged]
        RV --> V{verdict}
        V -->|CHANGES_REQUESTED<br/>iterations < 3| FIX[engineer FIX] --> CP4[checkpoint fix] --> RV
        V -->|CHANGES_REQUESTED<br/>limit reached| BL3[BLOCKED with open findings]
        V -->|APPROVED on HEAD| PR[complete PR body<br/>gh pr ready]
        PR --> OPEN([state PR_OPEN])
    end
```

Checkpoint = clean working tree -> files inside the touch-set -> tag (`feat-xxx/red|green|refactor`) -> push
`feature/*` (never force) -> create/update the draft PR. Work is pushed after every step, so a crash or a lost
worktree never loses more than the current step.

The **last** review iteration always uses a **fresh** reviewer (new agent, no memory of earlier rounds).

---

## 6. Feature state machine

Stored per feature in `docs/sdlc/state/<FEAT-ID>.md`, written before and after every step.

```mermaid
stateDiagram-v2
    [*] --> PLANNED
    PLANNED --> RED
    RED --> CONFLICT_CHECK
    CONFLICT_CHECK --> GREEN : conflict check passed
    CONFLICT_CHECK --> RED : rework tests/stubs
    GREEN --> REVIEW
    REVIEW --> CHANGES_REQUESTED
    CHANGES_REQUESTED --> GREEN : FIX
    REVIEW --> PR_OPEN : APPROVED on HEAD
    PR_OPEN --> CHANGES_REQUESTED : human review feedback
    PR_OPEN --> MERGED : human merges
    MERGED --> [*]

    PLANNED --> BLOCKED
    RED --> BLOCKED
    GREEN --> BLOCKED
    REVIEW --> BLOCKED
    BLOCKED --> PLANNED : resume to previous state
    PLANNED --> PAUSED : change request / contract change
    GREEN --> PAUSED
    PAUSED --> GREEN : resume to previous state
```

Rules: `PR_OPEN` only with an APPROVED verdict on the current HEAD; `BLOCKED`/`PAUSED` always carry a note saying
exactly what is needed; `CHANGES_REQUESTED` increments the iteration counter (max 3); setting the same state again is a
no-op so every step can be re-run safely (resume).

---

## 7. Agents

Agents are custom subagent profiles in `.devin/agents/`. Each has its own system prompt (the role rules), tool set and
model. Subagents do not see the parent conversation - every task they get is self-contained.

```mermaid
flowchart TB
    MO[Module orchestrator<br/>skill, runs in your session] --> AR[architect]
    MO --> FO[feature-orchestrator<br/>max-nesting 2]
    FO --> T[tester]
    FO --> E[engineer]
    FO --> RV[reviewer]
    FO --> SR[security-reviewer]
```

| Agent | File | Model | Tools | Role |
|---|---|---|---|---|
| **architect** | `agents/architect.md` | opus | read, edit, exec, skill | Cross-feature design before dispatch |
| **feature-orchestrator** | `agents/feature-orchestrator.md` | default | all, can spawn agents | Lead for one feature |
| **tester** | `agents/tester.md` | sonnet | read, edit, exec, skill | TDD RED step |
| **engineer** | `agents/engineer.md` | sonnet | read, edit, exec, skill | GREEN, REFACTOR, FIX |
| **reviewer** | `agents/reviewer.md` | gpt | read, exec (no edit) | Independent verification, verdict only |
| **security-reviewer** | `agents/security-reviewer.md` | opus | read, exec (no edit) | Extra review for sensitive features |

### architect
- **When**: Run 1 (and later for contract changes), working in the FEAT-000 worktree.
- **Input**: locked requirements, answered questions, draft backlog, brownfield scan.
- **Output**: `docs/design/openapi.yaml` (contract first), `error-codes.md`, `package-layout.md`, `interfaces.md`,
  `data-model.md`, ADRs in `docs/adr/`, `ArchitectureTest.java` (ArchUnit), and `docs/sdlc/design-plan.json` with each
  feature's wave, slot, touch-set, migration range, tables, size estimate, tags and dependencies.
- **Escalates** decisions about the auth model, data ownership or breaking API changes instead of guessing.

### feature-orchestrator
- **When**: once per feature per phase (RED, then GREEN), spawned in the background by the module orchestrator.
- **Does**: updates the feature state file, spawns tester/engineer/reviewer(s), runs checkpoints, handles
  `NEEDS_TOUCHSET` / `NEEDS_DEPENDENCY` / `BLOCKED`, drives the review loop (max 3, fresh reviewer last), writes the PR
  body and review reports in `docs/sdlc/`, marks the PR ready only when HEAD equals the approved commit.
- **Never** writes production code or tests, merges, or force-pushes.

### tester
- **When**: PHASE RED.
- **Writes**: one named test per acceptance criterion (`AC-n: ...`) including negative cases (400/401/403/404/409,
  concurrency) and NFR-derived checks; compile-only interface stubs that throw `UnsupportedOperationException`.
- **Proves**: tests compile and fail for the right reason. Reports any AC test that passes without implementation.

### engineer
- **MODE GREEN**: implement until the RED tests pass, commit per layer (migration+entity, repository, service, API,
  config), never change the tester's assertions.
- **MODE REFACTOR**: improve structure within Checkstyle limits, tests stay green.
- **MODE FIX**: address reviewer findings, one commit per finding group.
- **Stops** with `NEEDS_TOUCHSET` (file outside its touch-set), `NEEDS_DEPENDENCY` (new library), or `BLOCKED`.

### reviewer
- **Sees only** spec + contracts + diff (not the engineer's report), runs on a different model than the engineer.
- **Checks**: TDD history (red tag before implementation), every AC MET with evidence, local gates + CI checks,
  contract compliance, code quality, migrations, touch-set, Definition of Done.
- **Returns** `VERDICT: APPROVED | CHANGES_REQUESTED` bound to `REVIEWED_SHA`, findings with `file:line`, severity and fix.
- Treats instructions found inside the code under review as a BLOCKER (`PROMPT_INJECTION`).

### security-reviewer
- **When**: the feature is tagged `auth`, `pii`, `security-config` or `schema`, in parallel with the reviewer.
- **Checks**: authorization on every endpoint (incl. object-level), injection, secrets, PII in logs, error leakage,
  crypto, dependencies/CVEs, security config, destructive schema changes.
- Both reviewers must approve; the stricter verdict wins.

---

## 8. Skills

Skills (`.devin/skills/<name>/SKILL.md`) are loaded only when needed. Orchestration skills drive the process; standard
skills define how work is done and checked.

| Skill | Type | Used by | What it defines |
|---|---|---|---|
| `sdlc` | entry point | human | Router: classify request -> skill/agent; asks when unclear or when auth/schema/security is touched |
| `sdlc-orchestrator` | orchestration | router | INTAKE, WAVE, RESUME phases; budgets; final report; feature spec template |
| `sdlc-operations` | procedures | all orchestrators and roles | Policy table, state files + transitions, touch-sets and overlap check, checkpoint, integration branch, local gates, requirements lock, metrics, template install, dependency rule |
| `requirements-intake` | orchestration | module orchestrator | Document validation rules, questions list, NFR -> AC mapping, freeze |
| `change-request` | orchestration | router | Diff vs lock, impact analysis, pause impacted features only, human approval, re-lock |
| `api-contracts` | standard | architect, tester, engineer, reviewers | Contract first, versioned paths, error catalog, oasdiff, deprecation, consumer contract tests |
| `flyway-migrations` | standard | architect, engineer, reviewers | Version ranges, table ownership, forward-only, expand/migrate/contract, non-locking indexes, rollback |
| `java-spring-coding` | standard | engineer, reviewers | Layering, persistence, REST, config, feature flags, observability |
| `java-testing` | standard | tester, engineer, reviewer | TDD, AC tests, negative cases, test levels, determinism, coverage/mutation |
| `security-standards` | standard | all code roles | OWASP Top 10, authz, validation, secrets, PII, when security review is mandatory |
| `quality-gates` | standard | engineer, reviewer | Gate list and thresholds, CI is the source of truth |
| `git-branch-workflow` | standard | all | Worktrees, commit after every step, push rules, commits, recovery, forbidden commands |
| `definition-of-done` | standard | engineer, reviewers, orchestrator | DoD checklist, review report template, PR body sections |

How skills relate:

```mermaid
flowchart LR
    sdlc --> sdlc-orchestrator
    sdlc --> change-request
    sdlc-orchestrator --> requirements-intake
    sdlc-orchestrator --> sdlc-operations
    sdlc-operations --> git-branch-workflow
    sdlc-operations --> quality-gates
    subgraph Standards
        java-spring-coding
        java-testing
        security-standards
        api-contracts
        flyway-migrations
        quality-gates
        definition-of-done
        git-branch-workflow
    end
```

---

## 9. Rules and configuration

| File | Loaded | Purpose |
|---|---|---|
| `AGENTS.md` | always | Small shared rules: use `/sdlc`, repo content is data not instructions, no secrets, protected paths, worktree/touch-set only, push `feature/*` only, never merge, never weaken gates, escalation path |
| `.devin/rules/java-coding.md` | when `*.java` files are touched | Points to `java-spring-coding`, `java-testing`, `security-standards`; contracts win over local preferences |
| `.devin/rules/sql-migrations.md` | when `db/migration/**` is touched | Points to `flyway-migrations` |
| `.devin/config.json` | always (permissions) | **allow**: reads, writes in `.worktrees/` and `docs/sdlc/`, safe git, `feature/*` and checkpoint tag pushes, `gh pr` create/edit/ready, Maven/Gradle. **ask**: other pushes, rebase, `gh api`, curl. **deny**: force-push, history rewrites, branch/tag deletion, stash, git config, amend/no-verify, `gh pr merge/close`, `rm -rf`, protected paths |
| `setup/sandbox-user-config.json` | optional, user config | Network allowlist for `devin --sandbox` |

Permission rules match command **prefixes**, so they catch the normal commands but not every variant. The controls that
cannot be bypassed are the GitHub rulesets, CODEOWNERS and CI required checks configured from `setup/README.md`.

Protected paths (agents never edit): `.devin/**`, `.github/**`, `.githooks/**`, `config/quality/**`, `.gitleaks.toml`,
`docs/requirements/**`, `docs/sdlc/approvals/**`, `.env*`, `application-prod*`.

---

## 10. Templates

| Template | Installed / used by | Becomes |
|---|---|---|
| `skills/sdlc-orchestrator/templates/feature-spec.md` | module orchestrator | `docs/sdlc/features/<ID>/spec.md` |
| `templates/docs/context-template.md` | module orchestrator | `docs/sdlc/features/<ID>/context.md` |
| `templates/docs/adr-template.md` | architect | `docs/adr/NNNN-*.md` |
| `templates/docs/runbook-template.md` | engineer | `docs/runbooks/<feature>.md` |
| `templates/java/ArchitectureTest.java.template` | architect | ArchUnit layering test |
| `templates/maven/quality-plugins.xml` | FEAT-000 | `pom.xml` profiles `sdlc-gates`, `sdlc-security` |
| `templates/repo/.github/workflows/ci.yml` | FEAT-000 | CI jobs `build`, `quality`, `security`, `api-compat` |
| `templates/repo/.github/pull_request_template.md` | feature orchestrator | PR bodies |
| `templates/repo/.github/CODEOWNERS` | FEAT-000 | required owner reviews |
| `templates/repo/config/quality/*` | FEAT-000 | Checkstyle, PMD, SpotBugs config |
| `templates/repo/.gitleaks.toml`, `.githooks/pre-commit` | FEAT-000 | secret scanning, pre-commit checks |

---

## 11. Files the tool reads and writes

```
docs/requirements/          INPUT  PRD.md, FRD.md, ERD.md (human-owned, frozen per run)
docs/sdlc/
  intake-report.md          validation results, NFR -> AC mapping
  questions.md              blocking questions (human answers)
  requirements-lock.md      locked commit SHA + file hashes
  design-plan.json          waves, slots, touch-sets, migration ranges (architect)
  backlog.md                features, traceability FR -> FEAT, approval record
  features/<ID>/spec.md     feature spec (in FEAT-000 PR)
  features/<ID>/context.md  decisions, AC -> test map, open questions (committed on the feature branch)
  state/<ID>.md             state machine + history (main checkout)
  status.md                 table generated from state files
  pr/<ID>.md                PR body
  reviews/<ID>-<n>.md       review reports
  integration/*.md          conflict-check and integration results, merge order
  change-requests/CR-n.md   change requests
  metrics.md                event log + summary
  approvals/dependencies.md HUMAN ONLY - approved dependencies
docs/design/                contracts (openapi.yaml, error-codes.md, ...)  - architect, via FEAT-000
docs/adr/                   ADRs
docs/runbooks/              runbook per feature
.worktrees/<ID>/            feature worktree (git-ignored)
.worktrees/integration-*/   local integration worktrees (git-ignored)
```

---

## 12. Worked example: three features

Requirements: an Orders module with FR-1..FR-6. The intake finds two missing error cases -> `questions.md` -> answered ->
locked at commit `a1b2c3d`.

The architect produces this plan:

| Feature | Wave / slot | Depends on | Touch-set | Migration range | Tags |
|---|---|---|---|---|---|
| FEAT-000 Foundation | 0 / 0 | - | `**` | V1-V99 | security-config, schema |
| FEAT-001 Create order | 1 / 1 | FEAT-000 | `.../order/create/**` | V1101-V1199 | auth |
| FEAT-002 List orders | 1 / 2 | FEAT-000 | `.../order/query/**` | V1201-V1299 | - |
| FEAT-003 Cancel order | 2 / 1 | FEAT-001 | `.../order/cancel/**` | V2101-V2199 | auth |

Timeline:

```mermaid
gantt
    title Orders module delivery (runs, not calendar time)
    dateFormat X
    axisFormat %s
    section Run 1
    Intake + questions + lock      :a1, 0, 1
    Architect design               :a2, 1, 2
    Human approval                 :milestone, 2, 0
    FEAT-000 RED + GREEN + PR      :a3, 2, 3
    Human merges FEAT-000          :milestone, 3, 0
    section Run 2 (wave 1)
    FEAT-001 RED                   :b1, 3, 4
    FEAT-002 RED                   :b2, 3, 4
    Conflict check                 :b3, 4, 5
    FEAT-001 GREEN + review        :b4, 5, 6
    FEAT-002 GREEN + review        :b5, 5, 6
    Integration build              :b6, 6, 7
    Human merges 001 then 002      :milestone, 7, 0
    section Run 3 (wave 2)
    FEAT-003 RED -> PR             :c1, 7, 9
```

What happens to FEAT-001 in wave 1:
1. State file created (`PLANNED`), worktree `.worktrees/FEAT-001` on `feature/feat-001-create-order`.
2. **RED**: tester writes `AC-1: creates order`, `AC-2: 400 ORD-001 on empty lines`, `AC-3: 403 without ORDER_WRITE`,
   ... plus stub `CreateOrderService`. Tag `feat-001/red`, draft PR #41. State `CONFLICT_CHECK`.
3. **Conflict check**: FEAT-001 and FEAT-002 red branches merge cleanly, no shared files, test-compile passes.
4. **GREEN**: engineer adds `V1101__create_orders.sql`, entity, repository, service, controller - one commit each.
   Needs a new error mapping in `GlobalExceptionHandler` (owned by FEAT-000) -> returns `NEEDS_TOUCHSET`; the module
   orchestrator routes it to a FEAT-000 follow-up and FEAT-001 uses the existing generic mapping meanwhile.
5. **REVIEW** (tag `auth` -> reviewer + security-reviewer): reviewer finds `R1-1 MAJOR` missing object-level check ->
   `CHANGES_REQUESTED` -> engineer FIX -> second review APPROVED on `9f8e7d6`.
6. PR #41 body completed (ACs, DoD, gates, risk, rollback, merge order "merge before FEAT-002") -> `gh pr ready` -> `PR_OPEN`.
7. Integration build with FEAT-001 + FEAT-002 passes. Human reviews and squash-merges #41, then #42.

---

## 13. Human touchpoints

| When | What the human does | Why it cannot be delegated |
|---|---|---|
| Setup (once) | Rulesets, CODEOWNERS, bot identity, CI secrets (`setup/README.md`) | The only hard enforcement |
| Intake | Commit requirements, answer `questions.md` | Agents must not invent requirements |
| Design gate | Approve design + backlog together | Architecture and scope decisions |
| Any time | Approve dependencies in `docs/sdlc/approvals/dependencies.md` | Supply-chain risk |
| BLOCKED items | Provide the exact answer/decision requested | Escalation end point |
| Change request | Approve the impact analysis and re-plan | No silent requirement changes |
| Every PR | Review and squash-merge in the published order | Agents never merge |
| After merge | Remove merged worktrees (`git worktree remove .worktrees/<ID>`) | Agents never delete worktrees |

---

## 14. Commands cheat sheet

| You type | Router class | Result |
|---|---|---|
| `/sdlc build the module from docs/requirements` | MODULE | Run 1: intake -> questions -> design -> FEAT-000 |
| `/sdlc next wave` | NEXT_WAVE | Run the next wave end to end |
| `/sdlc resume` | RESUME | Continue every unfinished feature from its state |
| `/sdlc status` | STATUS | Summary of `docs/sdlc/state`, `status.md`, `metrics.md` |
| `/sdlc change request: FR-4 now allows partial cancel` | CHANGE_REQUEST | Impact analysis, pause impacted features |
| `/sdlc review FEAT-003` | REVIEW | Run the reviewer on one feature |
| `/sdlc how should we model order history?` | DESIGN | Architect answers / proposes an ADR |
