# ADR 0009 — Development Standards

**Status:** Proposed

## Decision

Use strict TypeScript, ESLint and Prettier. Use kebab-case filenames, PascalCase TypeScript types and React components, camelCase variables and methods, and snake_case database names. Keep enum values consistent across API and data model.

Use TypeORM migrations with synchronize disabled. Review generated SQL, verify migrations on clean and existing test databases, and document recovery for destructive changes. Keep applied migrations immutable. Use synthetic seed data in development and tests.

Run lint, type checks, tests and production builds in CI. Maintain a README for local setup, a sample environment file without secrets, OpenAPI for the API, and a deployment runbook for migration and recovery. Update the PRD, ERD or ADR when the corresponding decision changes.
