# ADR 0004 — API Design

**Status:** Proposed

## Decision

Expose resource-oriented REST endpoints under `/api/v1`. Publish OpenAPI with NestJS Swagger. Enable Swagger UI for development. Use explicit request and response DTOs validated with a global ValidationPipe, allowing declared fields and rejecting unexpected fields.

Use a global exception filter returning `code`, `message`, optional `fieldErrors`, and `requestId`. Use 400 for malformed input, 401 for missing authentication, 403 for denied actions, 404 for absent resources, 409 for conflicting state and 500 for unexpected failures. The UI localizes stable error codes.

Use page-based pagination on lists. Default to 20 items and cap page size at 100. Return `items`, `page`, `pageSize`, and `total`. Use stable sorting with an ID tie-breaker and allow-listed filters. Exchange dates as ISO dates, instants as UTC ISO timestamps, and monetary amounts as integer Toman decimal strings.
