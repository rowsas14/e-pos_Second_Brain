---
title: Backend Architecture
folder: 02-architecture
status: draft
owner: backend-team
last_reviewed: 2026-04-25
tags: [backend, dotnet, clean-architecture, api, ef-core]
source_documents: [backend-architecture, schema-design, updated-brd]
---

# Backend Architecture

## Purpose

This file explains how the .NET Web API backend should be structured.
It is based on the uploaded backend architecture and aligned with the BRD and schema design.

## Backend Stack

| Area         | Technology             |
| ------------ | ---------------------- |
| API          | .NET Web API           |
| Architecture | Clean Architecture     |
| ORM          | Entity Framework Core  |
| Database     | PostgreSQL             |
| Module style | Feature-based grouping |

## Clean Architecture Shape

```text
POS.API
   ↓ calls
POS.Application
   ↓ uses
POS.Domain

POS.Infrastructure
   ↑ implements Application abstractions
```

Dependency rules:

- API depends on Application.
- Application depends on Domain and abstractions.
- Domain does not depend on API, EF Core, PostgreSQL, or external systems.
- Infrastructure implements persistence, repositories, gateways, and external integrations.

## API Layer

`POS.API` contains controllers, request models, response models, middleware, filters, and API configuration.

Responsibilities: accept HTTP requests, resolve authentication and tenant context, call Application services/use cases, return standard responses, and avoid business workflow logic inside controllers.

Uploaded structure pattern:

```text
POS.API/
├── Modules/
│   ├── Auth/
│   ├── Products/
│   ├── Orders/
│   ├── Payments/
│   └── Customers/
├── Middlewares/
├── Filters/
└── Extensions/
```

For this platform, the pattern should also support POS sales, inventory, returns, exchanges, settings, reporting, and onboarding modules.

## Application Layer

`POS.Application` owns use-case orchestration.

Responsibilities: execute workflows, enforce authorization and feature access, validate same-tenant relationships, coordinate domain/repository calls, manage transaction boundaries, and produce responses.

Uploaded example:

```text
POS.Application/Modules/Products/
├── ProductService.cs
├── ProductDto.cs
├── ProductValidator.cs
└── Interfaces/IProductService.cs
```

Strategies and factories are suitable when behavior switches by source, such as POS sale, online order, refund, or exchange difference.

## Domain Layer

`POS.Domain` contains pure business models and rules.

Responsibilities: entity invariants, value objects/enums, aggregate behavior, and pure domain services.

Do not place EF Core attributes, HTTP models, or gateway calls in Domain.

Important rules:

- Sellable flows operate at variant level.
- Inventory movement quantity is positive; movement type determines direction.
- Returns and exchanges are separate documents.
- Payment direction and purpose must match allocation use.
- Staff users are tenant-bound.

## Infrastructure Layer

`POS.Infrastructure` owns database and external system implementation.

Responsibilities: EF Core DbContext/configuration, PostgreSQL migrations, repositories, unit of work, payment gateways, SMS/WhatsApp readiness, AI/OCR onboarding integration, and provider logging.

Infrastructure should implement interfaces defined by Application or shared abstractions.

## Backend Use-Case Check Order

1. Resolve authenticated user and tenant context.
2. Check feature availability/configuration.
3. Check permission.
4. Validate same-tenant references.
5. Execute business workflow.
6. Persist with a transaction boundary.
7. Write audit log where required.

Read: [role-permission-capability-model.md](role-permission-capability-model.md).

## Database Alignment

| Schema rule | Backend impact |
|---|---|
| Platform users separate from tenant users | Separate platform administration use cases. |
| Tenant-owned operational tables | EF configurations and query filters must include tenant scope. |
| Variant-level sellable flow | Services should accept and validate `variant_id`. |
| Ledger/projection inventory | Write stock movements and update balances consistently. |
| Payment allocations | Validate direction, purpose, and captured amount before allocation. |
| Returns/exchanges separate | Create explicit return/exchange use cases. |

Read: [../03-data/ef-core-implementation-notes.md](../03-data/ef-core-implementation-notes.md).

## Integration Boundaries

| Integration | Where it belongs |
|---|---|
| Stripe / payment gateway | Infrastructure service behind Application interface. |
| SMS / WhatsApp | Infrastructure service behind notification interface. |
| AI onboarding / OCR | Infrastructure service called by onboarding Application use case. |
| Barcode scanner | Mostly frontend; backend resolves scanned barcode to variant. |
| Receipt printer | Mostly frontend; backend persists receipt payload/snapshot. |

## Backend Risks

| Risk | Avoid by |
|---|---|
| Fat controllers | Keep workflow in Application. |
| Tenant leakage | Centralize tenant context and same-tenant validation. |
| Generic transaction table | Keep POS sales and E-Commerce orders separate. |
| Inventory mismatch | Write movement ledger and balance projection together. |
| Payment over-allocation | Validate captured amount and payment purpose. |

## Related Files

- [system-overview.md](system-overview.md)
- [tenancy-architecture.md](tenancy-architecture.md)
- [../05-backend/README.md](../05-backend/README.md)
- [../03-data/database-overview.md](../03-data/database-overview.md)
