# Context: <FEAT-ID> <title>

Read at the start of every agent step; update and commit before exiting. Summaries may shorten history, but never
remove the spec reference, contracts or open decisions.

## Pointers (never drop)
- Spec: `docs/sdlc/features/<FEAT-ID>/spec.md`
- Contracts: `docs/design/openapi.yaml` (operationIds: ...), `docs/design/error-codes.md`, `docs/design/interfaces.md`
- Requirements lock: `<sha>`
- Touch-set / migration range: `docs/sdlc/state/<FEAT-ID>.md` (main checkout)

## Current state
- Pipeline state: <RED | CONFLICT_CHECK | GREEN | REVIEW | ...> (source of truth: docs/sdlc/state/<FEAT-ID>.md)
- Last checkpoint: <tag / sha>
- Next step: <...>

## AC -> test map
| AC | Test | Status |
|---|---|---|

## Decisions
| Date | Decision | By | Why |
|---|---|---|---|

## Open questions / blockers
- <question> -> asked <whom>, <date>

## History summary
<short log of steps; compress older entries>
