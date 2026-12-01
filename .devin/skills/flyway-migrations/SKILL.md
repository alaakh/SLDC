---
name: flyway-migrations
description: Database migration rules (Flyway) for parallel feature work - version ranges per feature, table ownership, forward-only, expand/migrate/contract, separate schema and data scripts, non-locking indexes, rollback notes, validation in CI. Use whenever a change touches the database.
triggers:
  - model
  - user
---

# Flyway migration rules

## Versions and ownership
- Each feature gets a **version range** in its touch-set (`migrationRange`), assigned by the orchestrator:
  `migrationBase + wave*1000 + slot*100 + 1 .. +99` (above the highest existing version). Never create a version outside it; the reviewer rejects it.
- File names: `V<version>__<verb>_<object>.sql`, e.g. `V1101__create_orders.sql`, `V1102__add_orders_status_index.sql`.
- PRs of a wave are merged in slot order, so versions apply in ascending order (no `outOfOrder`).
- **One owner per table per wave.** Shared tables are created by FEAT-000. Another feature needing a change to a table it
  does not own -> `NEEDS_TOUCHSET` to the orchestrator.

## Forward-only
- Never edit a migration that exists on the base branch (check: `git cat-file -e origin/<base>:<path>`). Fix forward
  with a new version. CODEOWNERS makes migration changes require architect/DBA review.
- No `ddl-auto` other than `validate`/`none`; `spring.flyway.validate-on-migrate=true`; `flyway validate` runs in the build.
- All migrations must run on an **empty database** (Testcontainers, the real engine) in CI.

## Backward compatibility: expand -> migrate -> contract
1. **Expand** (this release): add nullable column / new table / new index; app writes both old and new.
2. **Migrate**: backfill data in a separate data migration (batched for large tables).
3. **Contract** (a later release, separate feature): drop the old column/constraint once no code reads it.
Renames = add new + copy + drop later. Never drop or rename in the same release that stops using it.

## Scripts
- Schema (DDL) and data (DML) changes in **separate** scripts.
- Indexes on large tables without locking (PostgreSQL: `CREATE INDEX CONCURRENTLY` in its own non-transactional
  migration; MySQL: `ALGORITHM=INPLACE, LOCK=NONE`; Oracle: `ONLINE`).
- Seed/demo data only in the test profile (`src/test/resources/db/testdata` or `spring.flyway.locations` per profile).
- Every constraint from the ERD (NOT NULL, UNIQUE, FK with delete rule, CHECK) is in the DDL; names follow
  `pk_<table>`, `fk_<table>_<ref>`, `uk_<table>_<cols>`, `ix_<table>_<cols>`.

## Rollback
Every destructive change (drop, type change, data rewrite) has a rollback note in the PR (and a `U<version>__` undo script or a
documented restore procedure). Expand-only changes state "rollback: not needed, backward compatible".

## Tests
`@DataJpaTest` + Testcontainers verifies the migration applies, constraints hold (violations throw), and repository queries work.
