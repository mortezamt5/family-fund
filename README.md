# Family Fund

A lightweight application for managing a single family rotating savings fund. The administrator manages cycles, members, shares, installments, draws, and settlements. Members can view outstanding balances by share, report payments, and check payment approval and prize status.

The administrator and member portals use a responsive Persian right-to-left interface. Dates are displayed in the Solar Hijri calendar, and amounts are recorded in Toman.

## Project Status

The project is in the design and MVP planning phase. Application code and local setup instructions are pending.

## Documentation

| Document | Contents |
| --- | --- |
| [Business Rules](.docs/1-Business%20Analysis/business-rules.md) | Membership, installments, payments, draws, and settlements |
| [Product Requirements](.docs/2-PRD/prd.md) | Version-one scope, administrator and member workflows, and acceptance criteria |
| [Entity-Relationship Diagram](.docs/3-ERD/erd.md) | Data model, table relationships, and financial constraints |
| [Architecture Decision Records](.docs/4-Architecture/adr-0001-application-stack.md) | Application stack and index of architecture decisions |

## Proposed Technology Stack

- **Backend** uses NestJS, TypeORM, and PostgreSQL in a modular monolith.
- **Frontend** uses React, Vite, shadcn/ui, and Tailwind CSS.
- **Deployment** uses Docker Compose and Nginx on a single server.
