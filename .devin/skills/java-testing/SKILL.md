---
name: java-testing
description: Testing standards for Java / Spring Boot features - how to prove every acceptance criterion with JUnit 5, Mockito, Spring slices and Testcontainers. Use when writing or reviewing tests.
triggers:
  - user
  - model
---

# Java Testing Standards

## Principle: every acceptance criterion is a test
- Each `AC-n` has at least one automated test whose name or `@DisplayName` references it:
  `@DisplayName("AC-2: rejects order when stock is insufficient")`.
- The test asserts the observable "then" outcome (status code, body fields, persisted state, event
  published) – never only "no exception thrown".
- Cover the happy path, each validation/error AC, and relevant edge cases (empty, boundary, duplicate,
  unauthorized).

## Test pyramid
| Level | Tooling | Use for |
|---|---|---|
| Unit | JUnit 5 + AssertJ + Mockito | domain logic, application services |
| Web slice | `@WebMvcTest` + `MockMvc` | controller mapping, validation, error -> ProblemDetail, security |
| Persistence slice | `@DataJpaTest` + Testcontainers (real DB engine of the project) | repositories, queries, constraints, migrations |
| Integration | `@SpringBootTest` + Testcontainers | 1-2 end-to-end flows per feature covering the main AC |

Use what the project already has; if Testcontainers is not available, use the existing integration setup
(do not silently switch to H2 if the project uses Postgres/Oracle/etc. without saying so in the report).

## Conventions
- Location mirrors main: `src/test/java/<same package>/<ClassName>Test.java` (unit/slice),
  `<ClassName>IT.java` for integration tests if the build separates them (Failsafe).
- Given/When/Then structure in the method body; one behaviour per test.
- Test data via builders/fixtures, no real PII, no dependency on test order or wall-clock time
  (inject `Clock`).
- No `Thread.sleep`; use Awaitility for async.
- Never `@Disabled`, comment out, or weaken assertions to make the build green.

## Coverage
- New/changed code: aim >= 80% line coverage (JaCoCo if configured); 100% of ACs covered.
- If a JaCoCo threshold exists in the build, it must pass.

## Running
- Maven wrapper: `./mvnw -B verify` (Windows: `mvnw.cmd -B verify`); Maven: `mvn -B verify`;
  Gradle: `./gradlew build`.
- Report: tests run / failed / skipped and the exact command used.
