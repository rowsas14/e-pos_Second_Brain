---
project: Unified E-POS + E-Commerce
folder: 05-backend
stack: .NET Web API, Clean Architecture, PostgreSQL, EF Core
status: draft
source: Uploaded BRD, schema design, backend architecture, frontend architecture
last_reviewed: 2026-04-26
---
title: Backend Overview
tags: [backend, overview, clean-architecture, pos, ecommerce]

# Backend Overview

## Purpose

This file explains the backend direction for the Unified E-POS + E-Commerce multi-tenant SaaS platform.

Read this before implementing backend modules. Then read [clean-architecture-rules.md](clean-architecture-rules.md), [backend-folder-structure.md](backend-folder-structure.md), and [../04-api/api-overview.md](../04-api/api-overview.md).

## Backend Mission

The backend is the system authority for tenant-scoped commerce operations.

It must support POS, E-Commerce, AI Product Onboarding, Inventory, Customers, Payments, Returns, Exchanges, Reporting, Tenant Configuration, and Offline Sync without breaking tenant isolation.

## Technology Direction

| Area | Decision |
|---|---|
| Backend | .NET Web API |
| Architecture | Clean Architecture |
| Data access | Repository Pattern + EF Core |
| Workflow layer | Application Services |
| Database | PostgreSQL |
| Not allowed | CQRS pattern |

## High-Level Request Flow

```text
HTTP Controller
  -> Application Service
      -> Domain Entity / Domain Rule
      -> Repository Interface
          -> Infrastructure Repository
              -> EF Core / PostgreSQL
```

Controllers expose APIs. Application services coordinate workflows. Domain protects core rules. Infrastructure handles database and external systems.

## Backend Scope by Business Area

| Area | Backend responsibility |
|---|---|
| Platform administration | Platform admin identity, tenant creation, feature capability assignment |
| Tenant configuration | Tenant, outlet, theme, settings, feature flags |
| Identity and access | Staff users, roles, permissions, tenant/outlet role assignments |
| POS | Till sessions, sales, payments, receipts, returns, exchanges, cash movements |
| E-Commerce | Carts, orders, addresses, status history, online payment records |
| AI onboarding | Import review, validation, deduplication decisions, product creation after confirmation |
| Inventory | Stock movement ledger, balance projection, reservations, transfers, stocktakes |
| Customers | Tenant-specific customer records, memberships, addresses, customer auth |
| Payments | Sale/order collections, refunds, exchange differences, allocation rules |
| Reporting | Tenant/outlet/channel reports from trusted operational data |
| Audit | Sensitive action traceability |

## Non-Negotiable System Rules

| Rule | Backend meaning |
|---|---|
| Tenant isolation is mandatory | Every tenant-scoped command/query must enforce tenant scope |
| Platform admin and tenant users are separate | `platform_users` must not be mixed with tenant `users` |
| Staff users are tenant-bound | Staff cannot operate across tenants |
| Customer records are tenant-specific | Same email can exist under different tenants |
| Feature access is configurable | Do not hard-code role behavior |
| Variant is sellable unit | Sale, cart, order, stock, and price workflows use `variant_id` |
| Stock movements are authoritative | Stock changes must create ledger rows |
| Balances are projections | `inventory_balances` reflects computed current state |
| Returns/exchanges are separate documents | Do not model them as negative sales |
| Payments are allocated | Payment rows connect to sales/orders/refunds/exchanges through allocations |
| Offline POS must sync safely | Use idempotency, order, conflict handling, and audit |

## Backend Boundaries

### API Layer

Owns controllers, requests, responses, middleware, filters, and registration.

Must stay thin.

### Application Layer

Owns services, DTOs, validators, interfaces, repository contracts, Unit of Work contracts, and workflow orchestration.

### Domain Layer

Owns entities, business invariants, domain methods, and pure rules.

### Infrastructure Layer

Owns EF Core persistence, repository implementations, external providers, Unit of Work implementation, storage, and integration adapters.

## Example: POS Sale Completion

```text
Validate tenant/outlet/till/user
Validate feature access and permission
Validate active variants and stock rules
Create sale and sale lines
Create payment and allocation records
Create stock movements
Update balance projection
Create receipt payload
Write audit entries where needed
```

## Example: Offline Sync

```text
Accept sync batch
Validate idempotency
Process transactions in recorded order
Apply valid transactions atomically
Detect conflicts
Flag critical conflicts for manager review
Audit sync result
```

## What Backend Must Not Do

- Do not use CQRS command/query handlers.
- Do not place business workflow logic in controllers.
- Do not expose EF Core entities directly through API responses.
- Do not trust request-body `tenantId` as final tenant context.
- Do not update inventory balances without stock movement history.
- Do not hard-code default role permissions as final access.

## Related Files

- [clean-architecture-rules.md](clean-architecture-rules.md)
- [backend-folder-structure.md](backend-folder-structure.md)
- [authentication-authorization.md](authentication-authorization.md)
- [feature-access-handling.md](feature-access-handling.md)
- [offline-sync-backend-rules.md](offline-sync-backend-rules.md)
