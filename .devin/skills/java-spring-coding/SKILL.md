---
name: java-spring-coding
description: Java / Spring Boot coding standards (architecture, layering, persistence, API, validation, errors, configuration, feature flags, observability, logging). Use whenever writing or reviewing Java code.
triggers:
  - user
  - model
---

# Java / Spring Boot Coding Standards

Existing conventions in the repo WIN over this document (read neighbouring code first). Contracts in `docs/design/**`
win over local preferences. Gate thresholds: see the `quality-gates` skill.

## Architecture & packaging
- Package by feature: `<base>.<feature>.{api,application,domain,infrastructure}` (or the layout in `docs/design/package-layout.md`).
- Dependency direction `api -> application -> domain`; `infrastructure` implements domain ports. Controllers never call
  repositories. Enforced by ArchUnit (`ArchitectureTest`).
- Constructor injection only (`final` fields). Lombok only if already used.
- Shared code (exception handler, security config, base config) is owned by FEAT-000; request changes, do not edit.

## Language
- Target the Java version of the build. Records for DTOs/value objects; sealed types where they clarify.
- No `null` returns from public methods (`Optional` for lookups, empty collections otherwise).
- No raw types, wildcard imports, `System.out`, `printStackTrace`, swallowed exceptions, TODO/FIXME, commented-out code.
- Small methods (<= 30 lines, <= 4 params, complexity <= 10, nesting <= 3), classes <= 300 lines.
- Inject `java.time.Clock`; never call `LocalDateTime.now()` directly in logic.

## Persistence (from the ERD)
- Entity per ERD entity with exact table/column names, types, nullability, lengths, constraints and FKs.
- Schema only via Flyway (see `flyway-migrations`). `ddl-auto=validate`.
- `@Version` for optimistic locking on aggregates updated concurrently. Relationships `LAZY`; avoid N+1 (fetch join /
  `@EntityGraph`). Never expose entities in the API.
- `@Transactional` on application services (`readOnly = true` for queries), never on controllers.
- Money/decimal values: `BigDecimal` with explicit scale and rounding.

## REST API (see `api-contracts`)
- Implement exactly the OpenAPI contract: versioned paths, DTO records with Bean Validation.
- Status codes: 200, 201 + `Location`, 204, 400, 401, 403, 404, 409, 422.
- Errors via the shared `@RestControllerAdvice` -> `ProblemDetail` with `code` from the error catalog.
- Collections paginated (`Pageable`, max page size 100).

## Business rules
Invariants in domain/application layer (not only DTO validation). Specific domain exceptions mapped centrally.

## Security (see `security-standards`)
`@PreAuthorize` on every endpoint/use case per FRD roles, object-level checks, parameterised queries only, no secrets/PII in logs.

## Configuration & feature flags
- `@ConfigurationProperties` records (validated with `@Validated`) instead of scattered `@Value`; nothing hardcoded
  (URLs, limits, timeouts, credentials).
- Defaults in `application.yml`; per-environment overrides via profiles/env vars; no `application-prod*` in the repo.
- New behaviour behind a feature flag (`<feature>.enabled`, default `false` = dark launch) unless the spec says otherwise.

## Observability
- SLF4J structured logging (key=value or JSON encoder if configured), parameterised messages; INFO business events,
  DEBUG details, WARN/ERROR with the exception. Correlation id via MDC (`traceId`) propagated from the request.
- Micrometer metrics on new endpoints/use cases (`@Timed` or `Timer`/`Counter` with low-cardinality tags); tracing via
  Micrometer Tracing/OpenTelemetry if present. Critical flows: document alerts in the runbook.

## Documentation
Update in the same PR: OpenAPI annotations (if springdoc), ADR for significant decisions, `docs/runbooks/<feature>.md`.
