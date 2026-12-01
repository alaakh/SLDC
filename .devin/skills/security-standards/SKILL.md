---
name: security-standards
description: Security rules for Java/Spring features - OWASP Top 10 checklist, authorization on every endpoint, input validation, injection, secrets, PII and logging, dependency CVEs, SAST, when the security reviewer is mandatory. Use when writing or reviewing any code that handles requests, data or configuration.
triggers:
  - model
  - user
---

# Security standards

## Always
- **Authorization on every endpoint** (`@PreAuthorize` or route config) matching the FRD roles; deny by default; object-level
  checks (the caller may access *this* record) to prevent IDOR. Tests: 401 unauthenticated, 403 wrong role, 403/404 other owner.
- **Validation**: Bean Validation on all DTOs + domain invariants; size limits on strings/collections/uploads.
- **Injection**: Spring Data / JPA parameters only; no string-built SQL/JPQL/native queries, LDAP filters, shell commands,
  file paths from user input.
- **Secrets**: never in code, config files, tests, logs, commits or prompts. Config via environment/secret store;
  no production credentials anywhere in the dev/agent environment; databases only via Testcontainers.
- **Logging**: structured, with correlation id; never log passwords, tokens, full PII, request bodies with PII, card data.
  Mask (e.g. `j***@example.com`). Error responses never include stack traces or internal details.
- **Dependencies**: approved by a human, pinned, aligned with the Spring Boot BOM, no snapshots, no unknown repositories;
  OWASP Dependency-Check fails on CVSS >= 7.
- **SAST**: SpotBugs + FindSecBugs in the build (plus Semgrep CE in CI if enabled).

## OWASP Top 10 review checklist
A01 access control - A02 crypto (standard libs, TLS, no custom crypto) - A03 injection - A04 insecure design (threat model
for auth/PII features) - A05 misconfiguration (CORS, CSRF, headers, actuator exposure) - A06 vulnerable components -
A07 authentication (session/token handling, brute force) - A08 integrity (deserialization, signed artifacts) -
A09 logging/monitoring (security events logged, no sensitive data) - A10 SSRF (no user-controlled outbound URLs).

## Security reviewer is mandatory when
the feature is tagged `auth`, `pii`, `security-config` or `schema`, or changes `SecurityConfig`, filters, crypto, token
handling, CORS/CSRF, actuator, file upload/download, or adds a dependency. Human approval on the PR remains required.
