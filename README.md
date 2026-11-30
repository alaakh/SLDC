# SDLC Orchestrator for Devin

A multi-agent software development lifecycle for Java / Spring Boot modules, built on Devin skills,
custom subagents and rules. It turns a module's **PRD, FRD and ERD** into features, implements each
feature on its own branch, reviews it against its acceptance criteria and Definition of Done, and opens
a GitHub pull request.

## Architecture

```
/sdlc-orchestrator                      Module orchestrator (skill, runs in your session)
 ├─ Read PRD / FRD / ERD
 ├─ Decompose into features  -> docs/sdlc/features/<FEAT-ID>.md + docs/sdlc/backlog.md
 ├─ Wait for your approval of the backlog
 ├─ Plan waves by dependency
 └─ Spawn one feature-orchestrator per feature (parallel, background)
       │
       feature-orchestrator             Sub-orchestrator (one per feature)
        ├─ git worktree .worktrees/<FEAT-ID> on branch feature/<feat-id>-<slug>
        ├─ feature-implementer          Writes code + tests, commits
        ├─ feature-reviewer             Verifies ACs + DoD, returns verdict
        │    └─ CHANGES_REQUESTED -> back to implementer (max 3 iterations)
        └─ APPROVED -> reviewer pushes branch + `gh pr create` with DoD in the PR body
```

| Component | Type | File |
|---|---|---|
| Module orchestrator | Skill | `.devin/skills/sdlc-orchestrator/SKILL.md` |
| Feature spec template | Template | `.devin/skills/sdlc-orchestrator/templates/feature-spec.md` |
| Feature sub-orchestrator | Custom subagent | `.devin/agents/feature-orchestrator.md` |
| Implementation agent | Custom subagent | `.devin/agents/feature-implementer.md` |
| Review agent (read-only + exec) | Custom subagent | `.devin/agents/feature-reviewer.md` |
| Java / Spring Boot standards | Skill | `.devin/skills/java-spring-coding/SKILL.md` |
| Testing standards | Skill | `.devin/skills/java-testing/SKILL.md` |
| Git / branch / PR conventions | Skill | `.devin/skills/git-branch-workflow/SKILL.md` |
| Definition of Done + report/PR templates | Skill | `.devin/skills/definition-of-done/SKILL.md` |
| Project rules | Rules | `AGENTS.md`, `.devin/rules/java-coding.md` |
| Tool permissions | Config | `.devin/config.json` |

## Prerequisites

- Devin CLI / Devin Desktop with subagents enabled
- A git repository of a Java / Spring Boot project with an `origin` remote on GitHub
- GitHub CLI authenticated: `gh auth login`
- Maven (`mvnw` / `mvn`) or Gradle (`gradlew`) build that runs tests

## Setup

1. Copy `.devin/`, `AGENTS.md`, `.gitignore` entries and `docs/` into the root of your target repository.
2. Add the requirement documents to `docs/requirements/` (see [docs/requirements/README.md](docs/requirements/README.md)):
   - `PRD.md` – goals, roles, scope, non-functional requirements
   - `FRD.md` – functional requirements, use cases, business rules
   - `ERD.md` – entities, attributes, relationships, constraints
3. Use stable IDs (`G-1`, `FR-1`, `NFR-1`) so features, commits and PRs are traceable.

## Usage

From the repository root in Devin:

```
/sdlc-orchestrator
/sdlc-orchestrator base-branch=develop
/sdlc-orchestrator requirements-dir=docs/requirements
/sdlc-orchestrator only=FEAT-003            # re-run selected features
```

Flow:
1. **Preflight** – checks git repo, clean tree, `origin/<base>`, `gh auth status`, build tool.
2. **Analysis & decomposition** – writes feature specs and the backlog with FR -> feature traceability.
3. **Approval** – you review/edit `docs/sdlc/backlog.md` before any code is written.
4. **Delivery** – features run in parallel per wave, each in its own worktree and branch.
5. **Report** – table of features with branch, PR URL, verdict and iterations; blocked items with reasons.

## Generated artifacts

| Path | Content |
|---|---|
| `docs/sdlc/backlog.md` | Feature table, waves, status, PR links, traceability matrix |
| `docs/sdlc/features/<FEAT-ID>.md` | Feature spec with scope, technical notes, acceptance criteria |
| `docs/sdlc/reviews/<FEAT-ID>.md` | Final review report (AC status, build, DoD, findings) |
| `.worktrees/<FEAT-ID>/` | Git worktree per feature (git-ignored, kept after PR for follow-ups) |

## Conventions

- **Branch:** `feature/<feat-id>-<slug>`, e.g. `feature/feat-002-create-order`
- **Commits:** Conventional Commits with feature ID, e.g. `feat(order): create order endpoint [FEAT-002]`
- **PR title:** `<FEAT-ID>: <feature title>`; body contains AC table and Definition of Done checklist
- **Stacked PRs:** a feature depending on an unmerged feature branches from, and targets, that feature's branch

## Safety

`.devin/config.json` pre-approves only what background agents need (git, `gh pr`, Maven/Gradle, writes
under `.worktrees/` and `docs/sdlc/`) and denies destructive actions: force-push, `git reset --hard`,
`git clean`, `git branch -D`, `git worktree remove`, `gh pr merge`, `rm -rf`, writing `.env` files.

Agents never merge PRs or push to the base branch – merging stays a human decision.

Note: deny rules match command prefixes, so agents run git from inside the worktree instead of using
`git -C`. Flags appended later in a command (e.g. `git push -u origin x --force`) are only prevented by
the agents' instructions.

## Customisation

- **Coding standards:** edit `.devin/skills/java-spring-coding/SKILL.md` and `java-testing/SKILL.md`.
- **Definition of Done / PR template:** edit `.devin/skills/definition-of-done/SKILL.md`.
- **Review iterations:** change `MAX_REVIEW_ITERATIONS` in the orchestrator skill (default 3).
- **Models:** add `model: <name>` to an agent's frontmatter (e.g. a stronger model for the implementer).
- **Other stacks / Git hosts:** replace the Java skills and the `gh` commands in the reviewer and
  git workflow skill.

## Notes

- Custom subagents and nested subagents (`max-nesting`) are experimental Devin features.
- Each feature uses at least three agents, plus extra implementer/reviewer runs per review iteration – cost
  scales with feature count.
- If a background agent fails on a denied permission, resume it in the foreground to approve it, or add
  the permission to `.devin/config.json`.
