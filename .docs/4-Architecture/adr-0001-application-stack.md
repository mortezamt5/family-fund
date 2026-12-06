# ADR 0001 — Application Stack

**Status:** Proposed

## Decision

One family fund runs on one host. Use a TypeScript modular monolith with NestJS, TypeORM, and PostgreSQL. Build one React SPA with Vite for the Persian admin dashboard and member portal. Use shadcn/ui and Tailwind CSS for UI components and layout. Serve the SPA and API from one origin with Nginx and Docker Compose.

| Decision | ADR |
| --- | --- |
| Backend | [ADR 0002](adr-0002-backend-architecture.md) |
| Authentication and authorization | [ADR 0003](adr-0003-authentication-authorization.md) |
| API | [ADR 0004](adr-0004-api-design.md) |
| Frontend | [ADR 0005](adr-0005-frontend-architecture.md) |
| UI | [ADR 0006](adr-0006-ui-design.md) |
| Testing | [ADR 0007](adr-0007-testing-strategy.md) |
| Deployment | [ADR 0008](adr-0008-deployment-infrastructure.md) |
| Development standards | [ADR 0009](adr-0009-development-standards.md) |

References: [PRD](../2-PRD/prd.md), [ERD](../3-ERD/erd.md).
