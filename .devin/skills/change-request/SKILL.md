---
name: change-request
description: Handles requirement changes mid-run. Diffs requirements against the lock, finds impacted features via the traceability matrix, pauses only those, re-plans them with human approval and re-locks. Never applies changes silently.
triggers:
  - model
  - user
allowed-tools:
  - read
  - grep
  - glob
---

# Change request

1. Read the lock commit from `docs/sdlc/requirements-lock.md`; `git diff --stat <lock commit> HEAD -- docs/requirements`
   and `git diff <lock commit> HEAD -- docs/requirements` -> exact changes. Changes must be committed by a human.
2. Classify each change: new FR, changed FR/AC, removed FR, NFR change, ERD change (entity/attribute/constraint), wording only.
3. Impact analysis with `docs/sdlc/backlog.md` (traceability FR -> FEAT) and `docs/sdlc/design-plan.json` (tables, contracts):
   | Change | Impacted features | State now | Impact (spec / contract / migration / tests) | Proposal |
   Contract or ERD changes also impact every feature that consumes the contract or table.
4. Pause impacted in-flight features: set state `PAUSED` with note `CR-<n>: <change>` in `docs/sdlc/state/<ID>.md`
   (sdlc-operations section 2).
   Unaffected features continue unchanged.
5. Write `docs/sdlc/change-requests/CR-<n>.md` (changes, impact table, proposal: update spec / new feature / architect
   follow-up in FEAT-000 / drop) and **ask the human to approve**. Nothing is re-planned without approval.
6. After approval: update the specs (and contracts via the architect), re-run `requirements-intake` validation for the
   changed parts, re-lock the requirements (sdlc-operations section 7), resume paused features from the appropriate state (RED if ACs changed,
   GREEN if only implementation is affected). Merged features needing changes get a new follow-up feature ID.
