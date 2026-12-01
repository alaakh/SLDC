---
name: api-contracts
description: Contract-first API rules - OpenAPI spec before code, versioned paths, error-code catalog, compatibility (oasdiff in CI, breaking change = blocker), deprecation, consumer contract tests for APIs and events. Use when designing, implementing, testing or reviewing APIs or events.
triggers:
  - model
  - user
---

# API contracts

## Contract first
- `docs/design/openapi.yaml` (owned by the architect / FEAT-000) is the source of truth. Code implements it; it is not
  generated after the fact. A feature never changes the contract on its own - it asks the orchestrator (contract change
  -> affected features PAUSED, architect follow-up).
- Error responses: RFC 7807 `ProblemDetail` with `code` from `docs/design/error-codes.md`, `traceId`, no stack traces.
- springdoc (if present) output must match the contract; a test compares the generated `/v3/api-docs` with the spec
  for the feature's operations (or use an OpenAPI validator in `@WebMvcTest`).

## Versioning and compatibility
- Paths versioned: `/api/v1/...`. Breaking changes require `/api/v2` and an ADR.
- Breaking = removing/renaming a path, field, enum value or response code; making an optional field required; changing types.
- CI runs `oasdiff breaking` base vs PR; any breaking change fails the build.
- Deprecate before removing: `deprecated: true` + `Deprecation`/`Sunset` headers, removal in a later release.

## Consumer contract tests
- If the project uses Spring Cloud Contract or Pact, every new/changed endpoint or event has a contract and a provider test.
- Events (Kafka/JMS/etc.): schema in `docs/design/events/` (AsyncAPI or JSON Schema), versioned, backward compatible,
  idempotent consumers (dedupe key), outbox pattern for publishing from a transaction.

## Pagination and conventions
`page`, `size` (max 100), `sort`; response with `content`, `page`, `size`, `totalElements`. Dates ISO-8601 UTC. IDs opaque.
