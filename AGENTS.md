# AGENTS.md

## Project
- ETL that transforms data ingested from two sources: a transactional PostgreSQL database and a MongoDB document database.
- The repo was empty when this file was written: no manifests, build/test commands or entrypoints exist yet. Add them here once they are created (exact run, test, single-test, lint commands).

## Code rules
- Write clean code: small, intention-revealing functions and names; no dead code.
- Follow SOLID in all new code. For the ETL this means:
  - Separate extract, transform and load into distinct components (single responsibility).
  - Depend on abstractions (e.g. source/repository/loader interfaces), not concrete Postgres or Mongo clients (dependency inversion). Adding a new source or transform must not require editing existing ones (open/closed).
  - Keep connection and credential config out of business logic; load it from environment variables.

## Git
- Commit messages must follow Conventional Commits (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`, with optional scope).
- Never add a `Co-authored-by` trailer (or any agent attribution) to commits.
