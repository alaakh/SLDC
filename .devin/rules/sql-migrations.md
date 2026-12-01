---
description: Flyway migration rules - points to the flyway-migrations skill
trigger: glob
globs: "**/db/migration/**"
---

When creating database migrations follow the `flyway-migrations` skill (`.devin/skills/flyway-migrations/SKILL.md`):
version inside the feature's range, never edit a merged migration, expand -> migrate -> contract, schema and data in
separate scripts, rollback note for destructive changes.
