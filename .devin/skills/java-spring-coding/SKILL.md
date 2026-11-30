---
name: java-spring-coding
description: Java / Spring Boot coding standards for this project (architecture, layering, persistence, API, validation, errors, security, logging). Use whenever writing or reviewing Java code.
triggers:
  - user
  - model
---

# Java / Spring Boot Coding Standards

Existing code conventions in the repo WIN over this document. Read neighbouring code first and mimic it.

## Architecture & packaging
- Package by feature: `com.<org>.<module>.<feature>` containing `api` (controllers, DTOs),
  `domain` (entities, value objects, domain services), `application` (use-case services),
  `infrastructure` (repositories, clients, config). Follow the existing layout if it differs.
- Dependency direction: `api -> application -> domain`; `infrastructure` implements domain ports.
  Controllers never call repositories directly.
- Constructor injection only (`final` fields, no `@Autowired` on fields). Prefer Lombok
  `@RequiredArgsConstructor` only if Lombok is already used.

## Language
- Target the Java version in `pom.xml`/`build.gradle`. Use records for DTOs and immutable values.
- No `null` returns from public methods – use `Optional` for "may be absent" lookups, empty collections otherwise.
- No raw types, no wildcard imports, no `System.out`, no swallowed exceptions.
- Methods short and single-purpose; meaningful names; no magic numbers/strings (use constants/enums).

## Persistence (from the ERD)
- Every ERD entity -> JPA `@Entity` with exact table/column names, nullability, lengths, unique
  constraints and FKs as defined in the ERD.
- Schema changes ONLY via the migration tool already in use (Flyway `V<n>__<desc>.sql` or Liquibase).
  Never `ddl-auto=update`. Migrations are immutable once merged; add new ones instead.
- IDs: follow the ERD (UUID or sequence). Use `@Version` for optimistic locking on aggregates that are updated concurrently.
- Relationships `LAZY` by default; avoid N+1 with fetch joins / `@EntityGraph`. Never expose entities in the API.
- `@Transactional` on application-service methods (readOnly = true for queries), never on controllers.

## REST API
- Resource-oriented paths, plural nouns: `GET /api/v1/orders/{id}`.
- Request/response DTOs (records) with Bean Validation (`@NotNull`, `@Size`, `@Valid`...).
- Status codes: 200 read/update, 201 create (+ `Location`), 204 delete, 400 validation, 404 not found,
  409 conflict, 422 business-rule violation, 403 forbidden.
- Errors: one `@RestControllerAdvice` returning RFC 7807 `ProblemDetail` with a stable error `code`.
- Collections are paginated (`Pageable`) – never return unbounded lists.
- Document endpoints with springdoc/OpenAPI annotations if springdoc is present.

## Business rules
- Enforce invariants in the domain/application layer, not only in DTO validation.
- Throw specific domain exceptions (`OrderNotFoundException`, `InsufficientStockException`), mapped centrally.

## Security
- Apply method or route security per the PRD/FRD roles (`@PreAuthorize`). Deny by default.
- Never log or return secrets, tokens, passwords or full PII. Config secrets via env/secret store only.
- Parameterised queries only (JPA/Spring Data or named parameters). No string-concatenated SQL/JPQL.

## Logging & observability
- SLF4J, parameterised messages (`log.info("Order {} created", id)`). INFO for business events,
  DEBUG for detail, WARN/ERROR with the exception object.

## Configuration
- `@ConfigurationProperties` records over scattered `@Value`. Defaults in `application.yml`,
  environment overrides via profiles/env vars.

## Done means
Code compiles without warnings introduced by you, formatter/linters already configured in the build
(Spotless, Checkstyle, PMD, SpotBugs) pass, and the `java-testing` skill is satisfied.
