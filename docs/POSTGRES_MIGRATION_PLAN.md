# PostgreSQL Migration Plan

## Objective

Migrate FreeLLMAPI from SQLite to PostgreSQL using Neon, while preserving existing functionality and protecting user data.

## Working branch

All migration work must happen in `feature/neon-postgres`.

The `main` branch must remain untouched until the migration is complete and validated.

## Current architecture

The application currently relies heavily on SQLite and synchronous database operations.

Important dependencies include:

- `better-sqlite3`
- `node:sqlite`
- Synchronous database statements and transactions
- SQLite-specific SQL syntax
- SQLite migration runner
- File-based database backups and restoration

## Migration requirements

1. Inspect all database access points before changing the architecture.
2. Introduce PostgreSQL support without silently breaking existing SQLite functionality.
3. Adapt database operations to the asynchronous PostgreSQL driver.
4. Review and adapt all migrations for PostgreSQL compatibility.
5. Replace SQLite-specific SQL statements.
6. Review transactions, constraints, indexes and data types.
7. Replace file-based SQLite backups with a PostgreSQL-compatible strategy.
8. Preserve authentication, API keys, users, settings and application history.

## Safety rules

- Never modify `main` during development.
- Never delete existing migrations without a verified replacement.
- Never expose database credentials or encryption keys.
- Never run destructive database operations against production.
- Do not deploy until the migration has passed validation.

## Validation checklist

- [ ] PostgreSQL connection works.
- [ ] Database migrations execute successfully.
- [ ] User registration and login work.
- [ ] API key creation and validation work.
- [ ] Settings can be saved and retrieved.
- [ ] Existing application features remain functional.
- [ ] Automated tests pass.
- [ ] Backup and restoration strategy is validated.
- [ ] Deployment works without relying on local SQLite files.

## Completion criteria

The migration is complete only after the application builds successfully, tests pass, critical features are validated and the deployment uses persistent PostgreSQL storage.
