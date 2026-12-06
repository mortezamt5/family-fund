# ADR 0005 — Frontend Architecture

**Status:** Proposed

## Decision

Use React, TypeScript, Vite, and React Router. Organize by features, with separate admin and member layouts and shared UI and API utilities. Keep form state local and filters or pagination in the URL when they should survive navigation.

Use Zustand for client state such as the active session and layout preferences. Use TanStack Query for API data, request deduplication, and cache invalidation. Invalidate affected debts, balances and lists after successful mutations. Clear private query data on logout or account change. Keep API data and access tokens in memory. Persist only non-sensitive UI preferences.

Use one API client for error parsing and session refresh. Coordinate concurrent refresh attempts and retry authentication failures once. Route guards control navigation. The API enforces access.
