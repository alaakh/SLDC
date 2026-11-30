# Requirements input

Place the module's source documents here (Markdown preferred; export from Word/Confluence if needed):

| File | Content the orchestrator expects |
|---|---|
| `PRD.md` | Goals (`G-1`...), personas/roles, scope, non-functional requirements (`NFR-1`...) |
| `FRD.md` | Functional requirements (`FR-1`...), use cases, business rules, validation, error cases |
| `ERD.md` | Entities, attributes (type, nullability, length), keys, relationships, constraints (Mermaid `erDiagram` welcome) |

Stable IDs (`G-x`, `FR-x`, `NFR-x`) are strongly recommended – they are used for traceability in the
feature specs, commits and PRs.

Then run, from the repository root in Devin:

```
/sdlc-orchestrator
/sdlc-orchestrator requirements-dir=docs/requirements base-branch=develop
/sdlc-orchestrator only=FEAT-003          # re-run a single feature
```
