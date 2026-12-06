# ADR 0008 — Deployment and Infrastructure

**Status:** Proposed

## Decision

Run Nginx, NestJS and PostgreSQL on one host with Docker Compose. Nginx terminates HTTPS, serves the Vite build with SPA routing and proxies /api to NestJS. PostgreSQL uses a persistent volume and is reachable only within the Docker network. Keep runtime secrets outside Git.

Deploy by taking a backup before schema changes, running migrations once and checking app and database readiness after rollout. Retain the previous image. Restore the database from backup if an incompatible schema migration cannot be safely reversed.

Run a daily pg_dump in custom format. Keep 14 daily copies in encrypted off-host storage, alert on failed jobs and verify restore to an isolated database quarterly. The initial proposed objectives are up to 24 hours of data loss and four hours to restore, subject to a timed restore test.

Emit structured application logs to stdout with request IDs, severity and safe context. Rotate container logs. Keep financial audit history in PostgreSQL. Exclude credentials, tokens and sensitive payloads from logs.
