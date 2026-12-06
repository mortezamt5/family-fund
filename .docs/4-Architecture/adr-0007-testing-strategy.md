# ADR 0007 — Testing Strategy

**Status:** Proposed

## Decision

Use Jest for NestJS unit and integration tests and Supertest for API end-to-end tests. Run database integration tests on a disposable PostgreSQL instance with migrations applied. Use Vitest with React Testing Library for frontend logic and components, and Playwright for a small desktop and mobile browser suite.

Prioritize unit tests for allocations, credit and settlement arithmetic. Use integration tests for concurrent payment confirmation, transaction rollback, unique wins and ownership boundaries. Cover member payment reporting, admin review and updated debt in the browser. Add draw and settlement scenarios when the open business rules are approved.
