---
title: "EF Core Implementation Notes"
owner: "Architecture / Data"
status: "draft"
last_reviewed: "2026-04-25"
project: "Unified E-POS + E-Commerce"
stack: ".NET Web API, Clean Architecture, React TypeScript, Tailwind CSS, TanStack Query, Zustand, PostgreSQL, EF Core"
source_documents:
  - "Updated BRD / Scope Document"
  - "Schema Design Document"
  - "Backend Architecture Document"
  - "Frontend Architecture Document"
tags:
  - "ef-core"
  - "backend"
  - "clean-architecture"
---

# EF Core Implementation Notes

## Purpose

This file guides EF Core implementation for the uploaded schema.
It keeps the database implementation aligned with .NET Web API Clean Architecture.

## Clean Architecture placement

| Concern | Recommended layer |
|---|---|
| Entity models | Domain or Infrastructure mapping model, depending on final architecture decision. |
| DbContext | Infrastructure / Persistence. |
| EF configurations | Infrastructure / Persistence / Configurations. |
| Repository implementations | Infrastructure. |
| Repository interfaces | Application common interfaces. |
| Business workflows | Application services/use cases. |
| Pure business rules | Domain. |
| Controllers and request models | API layer. |

## DbContext rules

- Use one application DbContext for the unified commerce database unless a future architecture decision splits bounded contexts.
- Apply tenant filters carefully; never hide the need for explicit tenant validation in write flows.
- Use transactions for workflows that update documents, payments, inventory, and audit together.
- Use PostgreSQL-specific mappings for `jsonb`, `citext`, partial indexes, and numeric precision.

## Mapping checklist

- [ ] UUID primary keys mapped consistently.
- [ ] `numeric(12,2)` mapped for money.
- [ ] `numeric(14,3)` mapped for quantities.
- [ ] `numeric(7,4)` mapped for tax rates.
- [ ] `citext` handled for email normalization where used.
- [ ] JSONB columns mapped for payloads and settings.
- [ ] Partial unique indexes configured for nullable unique rules.
- [ ] Check constraints added for status/type values where practical.
- [ ] All tenant-owned queries include tenant scope.

## Examples of important EF rules

| Schema rule | EF/Core implementation concern |
|---|---|
| `UNIQUE (tenant_id, normalized_email)` | Configure tenant-scoped unique index with nullable filter. |
| `UNIQUE (till_id) WHERE status = open` | Use PostgreSQL partial unique index. |
| `quantity` positive in `stock_movements` | Add check constraint and domain/application validation. |
| `tenant_settings.scope` target rule | Validate scope-specific fields before saving. |
| `returns` one source only | Enforce one of sale/order in service and database check. |

## Query pattern

Application services should pass tenant context into repository calls.

```csharp
await productsRepository.GetByIdAsync(tenantId, productId, cancellationToken);
```

Avoid repository methods that load tenant-owned records by ID only.

## Transaction boundaries

Use explicit transactions for:

- POS checkout completion
- E-Commerce order placement
- payment capture and allocation
- return refund creation
- exchange difference payment/refund
- stock transfer posting
- stocktake posting
- offline transaction sync apply

## Related files

- [migration-strategy.md](migration-strategy.md)
- [indexing-strategy.md](indexing-strategy.md)
- [offline-sync-data-model.md](offline-sync-data-model.md)
- [../05-backend/clean-architecture-rules.md](../05-backend/clean-architecture-rules.md)
