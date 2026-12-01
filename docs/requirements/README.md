# Requirements input

Place the module's source documents here (Markdown). They are **validated before planning** by the
`requirements-intake` skill and **frozen** (commit SHA) for the run. Agents cannot edit this folder.

| File | Must contain |
|---|---|
| `PRD.md` | Goals `G-n`, roles/personas, scope in/out, measurable NFRs `NFR-n` (number + unit) |
| `FRD.md` | Requirements `FR-n`, each with acceptance criteria, error cases (validation, not found, conflict, unauthorized) and allowed roles |
| `ERD.md` | Entities with attribute types, nullability, lengths/precision, PK/FK/unique/check constraints, cardinalities, delete rules, PII markers (Mermaid `erDiagram` welcome) |

Flow:
1. Add/update the documents and **commit** them.
2. `/sdlc build the module from docs/requirements` -> the intake writes `docs/sdlc/questions.md`.
3. Answer every blocking question in `docs/sdlc/questions.md`, update the docs if needed, commit.
4. Tell Devin to continue -> requirements are locked (`docs/sdlc/requirements-lock.md`), design + backlog are proposed for approval.

Changing requirements later: commit the change and run `/sdlc change request` - only impacted features are paused and re-planned.
