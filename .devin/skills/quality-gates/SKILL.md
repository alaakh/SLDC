---
name: quality-gates
description: The quality and security gates enforced in CI (format, Checkstyle limits, PMD/CPD, SpotBugs+FindSecBugs, JaCoCo, PIT, OWASP Dependency-Check, CycloneDX SBOM, licenses, gitleaks, ArchUnit, oasdiff, flaky check) and how to run them locally. CI is the source of truth.
triggers:
  - model
  - user
---

# Quality gates

Run locally before handing over: the local gates in `sdlc-operations` section 6 (touch-set, TDD order, hygiene, size,
secrets, `./mvnw -B verify -Psdlc-gates` twice). CI runs the same and more as required status checks; **CI decides**.
Nobody may skip, lower or edit a gate (`-DskipTests`, `-D*.skip`, threshold edits, `@Disabled` are forbidden; reviewers
reject them and CODEOWNERS protects `config/quality/**` and `.github/**`).

| Gate | Tool | Threshold (starting point, tune per team in config/quality) |
|---|---|---|
| Format | Spotless + google-java-format | `spotless:check` clean |
| Style/size | Checkstyle | method <= 30 lines, <= 4 params, cyclomatic complexity <= 10, nesting <= 3, class <= 300 lines, no TODO/FIXME, no System.out, no star imports |
| Static analysis | PMD | no new violations (failOnViolation) |
| Duplication | PMD CPD | no duplicated block >= 50 tokens in new code (~<= 3 %) |
| Bugs/security | SpotBugs + FindSecBugs | 0 bugs at threshold Medium |
| Architecture | ArchUnit | layering rules pass |
| Coverage | JaCoCo | >= 80 % line coverage on changed files (CI), bundle minimum in pom |
| Mutation | PIT (changed classes) | mutation score >= 70 % |
| Dependencies | OWASP Dependency-Check | fail on CVSS >= 7 |
| SBOM | CycloneDX | `target/bom.json` produced |
| Licenses | license-maven-plugin | only allow-listed licenses |
| Secrets | gitleaks (pre-commit + CI) | 0 findings |
| API compatibility | oasdiff | 0 breaking changes |
| Migrations | Flyway validate + migrate on empty Testcontainers DB | pass |
| Flaky | test suite run twice in CI | identical results; flaky = BLOCKER |
| Size | sdlc-gates | <= 400 changed lines (warn; split larger features) |

Also forbidden in new code: commented-out code, `Thread.sleep` in tests, `printStackTrace`, `@Disabled`/`@Ignore`,
TODO/FIXME, swallowed exceptions.

If a gate fails because the gate is wrong (false positive), do not suppress it locally: report it; a human changes
`config/quality/**` via a separate PR (CODEOWNERS).
