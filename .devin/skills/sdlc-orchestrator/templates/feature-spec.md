# <FEAT-ID>: <Feature title>

## Summary
<1-3 sentences: what the user/system can do after this feature ships.>

## Traceability
| Source | Reference |
|---|---|
| PRD goals | <G-1, G-3> |
| FRD requirements | <FR-4, FR-5> |
| ERD entities | <Order, OrderLine (create), Customer (read)> |

## Scope
### In scope
- <item>

### Out of scope
- <item explicitly deferred to another feature>

## Dependencies
- Depends on: <FEAT-001 | none>
- Base branch: <main | feature/feat-001-...>

## Technical notes
- Entities / tables / migrations: <list, with columns + constraints from ERD>
- API endpoints: <METHOD /path – request/response summary, status codes>
- Business rules: <validation, invariants from FRD>
- Non-functional: <security/roles, performance, audit, logging>

## Acceptance criteria
Each criterion must be verifiable by an automated test.

- **AC-1** – Given <context>, when <action>, then <observable outcome>.
- **AC-2** – Given ..., when ..., then ...
- **AC-3 (error)** – Given <invalid input>, when ..., then <HTTP 400 with error code X>.

## Feature-specific Definition of Done additions
- <e.g. Flyway migration is backward compatible>
