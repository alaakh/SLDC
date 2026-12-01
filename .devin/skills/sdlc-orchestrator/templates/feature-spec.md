# <FEAT-ID>: <Feature title>

## Summary
<1-3 sentences: what the user/system can do after this feature ships.>

## Traceability
| Source | Reference |
|---|---|
| Requirements lock | <commit sha from docs/sdlc/requirements-lock.md> |
| PRD goals | <G-1, G-3> |
| FRD requirements | <FR-4, FR-5> |
| NFRs | <NFR-2 (p95 < 300 ms), NFR-5 (audit)> |
| ERD entities | <Order (owner), OrderLine (owner), Customer (read)> |

## Planning
| Item | Value |
|---|---|
| Wave / slot | <1 / 2> |
| Depends on | <FEAT-000 | FEAT-001> (must be merged before this wave) |
| Branch | `feature/<feat-id>-<slug>` |
| Touch-set | `src/main/java/<base>/<feature>/**`, `src/test/java/<base>/<feature>/**`, `docs/sdlc/features/<FEAT-ID>/**` |
| Shared files needed | <none | GlobalExceptionHandler (owner FEAT-000) - requested change: ...> |
| Migration range | <V1200 - V1299> |
| Tables owned | <orders, order_lines> |
| Size estimate | <~350 changed lines> (max 400) |
| Tags | <auth, pii, schema, security-config> -> security reviewer required if any |
| Feature flag | <orders.create.enabled (default false)> |

## Scope
### In scope
- <item>
### Out of scope
- <item explicitly deferred>

## Contracts (from docs/design, do not redefine here)
- Endpoints: <operationIds in openapi.yaml>
- DTOs / interfaces: <names from interfaces.md>
- Error codes: <ORD-001, ORD-002 from error-codes.md>

## Business rules
- <invariants, validation, calculations from the FRD>

## Acceptance criteria
Each criterion is verified by at least one automated test named `AC-n: ...`.
- **AC-1** - Given <context>, when <action>, then <observable outcome>.
- **AC-2 (validation)** - Given <invalid input>, when ..., then 400 with code <ORD-001>.
- **AC-3 (authz)** - Given a user without role <X>, when ..., then 403.
- **AC-4 (not found / conflict)** - ...
- **AC-5 (NFR)** - Given <load/data>, when ..., then p95 < <n> ms / audit entry written / message localized.

## Risk and rollback
- Risk: <what can go wrong in production>
- Rollback: <feature flag off | revert PR | contract migration step>; DB: <expand-only, no rollback needed | rollback script>

## Feature-specific Definition of Done additions
- <e.g. runbook docs/runbooks/<feature>.md updated>
