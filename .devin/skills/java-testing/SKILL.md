---
name: java-testing
description: Testing standards for Java / Spring Boot - TDD red/green, one named test per acceptance criterion, negative cases, unit/slice/integration with Testcontainers, contract tests, flaky detection, performance smoke tests, JaCoCo and PIT thresholds. Use when writing or reviewing tests.
triggers:
  - user
  - model
---

# Java Testing Standards

## TDD
- RED (tester): tests + compile-only stubs first, committed and tagged `<feat>/red`; tests fail for the right reason.
- GREEN (engineer): implement until green without changing assertions. REFACTOR: tests stay green.
- The reviewer checks the git history: tests before code.

## Every acceptance criterion is a named test
- `@DisplayName("AC-2: rejects order when stock is insufficient")` (or method name `ac2_...`).
- Assert the observable outcome (status, body fields, error `code`, persisted state, event, audit entry) - never just
  "no exception". A test must fail without the implementation.

## Negative cases (mandatory where applicable)
Validation (400 + code), 401 unauthenticated, 403 wrong role / other owner, 404 not found, 409 conflict/duplicate,
optimistic-locking concurrency (two updates, one fails), boundary values, empty collections.

## Levels
| Level | Tooling | For |
|---|---|---|
| Unit | JUnit 5 + AssertJ + Mockito | domain logic, services |
| Web slice | `@WebMvcTest` + MockMvc (+ `spring-security-test`) | mapping, validation, ProblemDetail, security |
| Persistence | `@DataJpaTest` + Testcontainers (real DB engine) | repositories, constraints, migrations |
| Integration | `@SpringBootTest` + Testcontainers | 1-2 end-to-end flows per feature |
| Contract | Spring Cloud Contract / Pact / OpenAPI validation | every endpoint and event |
| Architecture | ArchUnit | layering (shared `ArchitectureTest`) |
| Performance smoke | JUnit + timing on Testcontainers | endpoints with NFR latency ACs (e.g. 50 calls, p95 < limit) |
Never switch to H2 when production uses another engine.

## Determinism
- No `Thread.sleep` (Awaitility), inject `Clock`, fixed seeds, no test-order dependence, no shared mutable state.
- Deterministic synthetic data via builders; **no real PII**, no production data, no secrets.
- Flaky = BLOCKER. The suite runs twice (`sdlc-gates.ps1 -Twice`, CI). Never retry-to-green, never `@Disabled`.

## Coverage and mutation
- JaCoCo: >= 80 % lines on new/changed code; 100 % of ACs covered.
- PIT: mutation score >= 70 % on changed classes.

## Conventions and running
- Mirror main packages; `*Test` (unit/slice), `*IT` (integration, Failsafe).
- Given/When/Then structure, one behaviour per test.
- Run: `./mvnw -B verify` (Windows `mvnw.cmd -B verify`), gates profile `-Psdlc-gates`; Gradle `./gradlew build`.
- Report: tests run / failed / skipped and the exact command.
