# ADR 0002 — Backend Architecture

**Status:** Proposed

## Decision

Use feature modules for identity, members and shares, cycles and installments, payments, draws and prizes, settlement, ledger, and audit. Controllers handle HTTP and DTOs. Services enforce business rules and own transaction boundaries. Use injected TypeORM repositories directly for ordinary queries. Extract specialized queries when they become difficult to read or reuse.

Use PostgreSQL foreign keys, unique constraints and targeted indexes. For payment confirmation, draw finalization and settlement, use one transaction with the transaction-scoped EntityManager, lock or conditionally update relevant rows, and enforce unique operation references to prevent duplicate posting. Keep ledger entries append-only and record corrections as reversals or adjustments. Store money as BIGINT in integer Toman and serialize it as a decimal string at the API boundary.

Generate due installments with an idempotent job in the API process. On startup, reconcile missed due periods. Enforce one installment per share and period in the database.
