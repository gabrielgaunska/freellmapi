# Supabase PostgreSQL Migration

## Scope

Move FreeLLMAPI's server persistence from SQLite to Supabase PostgreSQL while preserving the existing SQLite mode for local installs until PostgreSQL parity is proven.

## Non-negotiable safety rules

- All work stays on `feat/supabase-postgres`; do not modify `main`.
- Never run schema changes or destructive queries against production while developing.
- Never commit `DATABASE_URL`, `ENCRYPTION_KEY`, passwords, or Supabase connection strings.
- Do not switch production to PostgreSQL until migrations, data access, authentication, API keys, settings, and backup behavior are validated.
- Do not treat a successful Vercel build as proof that persistence works.

## Confirmed current constraints

- The current `Db` interface is synchronous and models better-sqlite3.
- `getDb()` is consumed throughout the server; the repository has thousands of call sites.
- Startup calls `initDb()` synchronously and invokes SQLite-specific migration code.
- Migrations contain SQLite-specific SQL and assumptions (including `sqlite_master`, `AUTOINCREMENT`, `INSERT OR IGNORE`, PRAGMA, and `datetime('now')`).
- File-based SQLite backup/restore cannot be reused for a remote PostgreSQL database.
- Therefore, adding a PostgreSQL driver or setting `DATABASE_URL` alone is not a valid migration.

## Implementation sequence

1. **Inventory and contract design**
   - Enumerate every database call pattern and transaction boundary.
   - Define an asynchronous database contract and error/transaction semantics.
   - Identify raw SQLite SQL that needs dialect-specific replacements.
2. **Driver and configuration**
   - Add the PostgreSQL driver and lockfile changes.
   - Use `DATABASE_URL` only when configured; retain SQLite for local mode.
   - Configure TLS and connection pooling for Supabase's supported pooler.
   - Ensure secrets never appear in logs.
3. **Migration engine**
   - Create PostgreSQL schema migrations independently of SQLite migrations.
   - Add migration tracking, locking, and safe retry behavior.
   - Never execute SQLite migration files against PostgreSQL.
4. **Data-access migration**
   - Convert call sites to async in coherent service groups.
   - Replace placeholders, upserts, returning IDs, row counts, JSON, and date handling.
   - Preserve transaction boundaries and concurrency guarantees.
5. **Persistence and operations**
   - Replace SQLite file backup/restore with a PostgreSQL-compatible backup/restore strategy.
   - Review startup, shutdown, health checks, and serverless connection lifecycle.
6. **Validation**
   - Build and run unit/integration tests against both SQLite and PostgreSQL.
   - Validate registration/login, API keys, encrypted provider secrets, settings, routing, analytics, and application history.
   - Verify clean deployment and persistence across restarts before production cutover.

## Completion criteria

The migration is not complete until the PostgreSQL integration tests pass, critical user flows are verified against Supabase, backup/recovery is addressed, and production deployment is explicitly validated.
