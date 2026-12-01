---
name: definition-of-done
description: Definition of Done checklist, Review Report template and PR body template for a feature. Use when finishing an implementation, reviewing a feature against its acceptance criteria and gates, or preparing a PR.
triggers:
  - user
  - model
---

# Definition of Done (DoD)

A feature is **Done** only when ALL items pass (plus feature-specific items in its spec). Human review on the PR is
still required - agent approval is necessary, not sufficient.

### Requirements & design
- [ ] DoD-1 Every acceptance criterion (incl. NFR-derived) is `MET` with a named test.
- [ ] DoD-2 Matches FRD rules, ERD (tables, columns, constraints) and the contracts in `docs/design/**` (no breaking change).
- [ ] DoD-3 No out-of-scope functionality; changed files within the touch-set; size <= 400 lines (or split justified).

### TDD & tests
- [ ] DoD-4 `<feat>/red` tag precedes implementation; red commit contains tests + stubs only.
- [ ] DoD-5 Negative cases covered (validation, 401/403, 404, 409, concurrency as applicable).
- [ ] DoD-6 Build green twice in a row (no flaky tests); 0 skipped/disabled new tests.
- [ ] DoD-7 Coverage >= 80 % on changed code; PIT >= 70 % on changed classes.

### Quality gates
- [ ] DoD-8 Spotless, Checkstyle, PMD/CPD, SpotBugs+FindSecBugs, ArchUnit pass; no TODO/System.out/commented-out code.
- [ ] DoD-9 No BLOCKER or MAJOR review findings open (reviewer and, if tagged, security reviewer).

### Security & data
- [ ] DoD-10 Authorization on every endpoint, input validation, no injection, OWASP checklist done.
- [ ] DoD-11 No secrets/PII in code, tests, logs, commits; gitleaks clean; dependency-check no CVSS >= 7; new deps approved.
- [ ] DoD-12 Migrations in range, forward-only, expand/contract respected, run on empty DB; rollback note for destructive changes.

### Operability & docs
- [ ] DoD-13 Config via `@ConfigurationProperties`; feature flag for new behaviour; structured logs with correlation id; metrics.
- [ ] DoD-14 ADR(s), API docs and `docs/runbooks/<feature>.md` updated in the same PR.
- [ ] DoD-15 Conventional, signed commits with FEAT-ID; every commit builds; worktree clean; PR body complete (below).

---

## Review Report template

```
VERDICT: APPROVED | CHANGES_REQUESTED
REVIEWED_SHA: <full sha>
FEATURE_ID: <id>   BRANCH: <branch>   ITERATION: <n>   REVIEWER MODEL: <model>

## Acceptance criteria
| AC | Status | Evidence (test / file:line) |
|----|--------|-----------------------------|

## TDD history
red tag <sha> -> first implementation commit <sha>: OK / VIOLATION (details)

## Gates (local gates, build twice + CI checks)
| Gate | Status | Detail |

## Definition of Done
| Item | Status | Note |

## Findings
| ID | Severity | Location | Problem | Suggested fix |
|----|----------|----------|---------|---------------|
| R1-1 | MAJOR | src/main/.../OrderService.java:57 | ... | ... |

## Summary
<2-4 lines>
```

---

## PR body template
The canonical template is `.github/pull_request_template.md` (installed from `.devin/templates/repo`). Sections:
Summary, Traceability (requirements lock SHA, PRD/FRD/NFR/ERD ids), Merge order, Changes, Acceptance criteria table
(AC, description, status, test), Definition of Done (verified), Gates, How to test, Risk, Rollback, Migrations,
Review summary (verdict, iterations, reviewer model, open MINOR/NIT), checklist for the human reviewer.
