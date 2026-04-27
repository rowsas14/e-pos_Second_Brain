---
title: API Overview
folder: 04-api
status: draft
owner: backend-architecture
last_reviewed: 2026-04-25
tags: [api, unified-commerce, pos, ecommerce, platform-admin]
---

# API Overview

## Purpose

This file explains how the API surface is structured for the Unified E-POS + E-Commerce SaaS platform.
It connects the BRD scope, schema model, backend Clean Architecture, and frontend feature architecture into a practical API direction.

Read before this file:

- [../02-architecture/system-overview.md](../02-architecture/system-overview.md)
- [../02-architecture/tenancy-architecture.md](../02-architecture/tenancy-architecture.md)
- [../03-data/database-overview.md](../03-data/database-overview.md)

Read after this file:

- [endpoint-design.md](endpoint-design.md)
- [tenant-context-api-rules.md](tenant-context-api-rules.md)
- [feature-access-api-rules.md](feature-access-api-rules.md)

## API Areas

| API area | Primary users | Scope |
|---|---|---|
| Platform Administration | Platform Admin | Tenant onboarding, activation/suspension, feature capability assignment, support controls. |
| Tenant Administration | Tenant Admin, Manager | Outlets, staff, roles, permissions, settings, themes, catalog, pricing, reporting. |
| POS Operations | Cashier, Manager | Till sessions, scan billing, sale completion, payment, receipt, return, exchange, offline sync. |
| E-Commerce | Customer, E-Commerce Staff | Storefront products, account, cart, checkout, order handling, payment, delivery readiness. |
| Inventory | Manager, Inventory Staff | Balances, movements, reservations, transfers, stocktake, adjustments, damage handling. |
| AI Onboarding | Tenant Admin, Inventory Staff | Product extraction, validation, deduplication, user review, approved product creation. |
| Reporting and Audit | Tenant Admin, Manager, Platform Support | Sales, stock, payments, returns, offline sync, import errors, sensitive actions. |

## Shared Commerce Foundation

POS and E-Commerce must not maintain separate product, pricing, inventory, customer, payment, or reporting foundations.
They use shared backend concepts with channel-specific workflows.

```text
Catalog + Variants
      |
      +--> POS Sale Lines
      +--> Cart Items
      +--> Order Items

Price Lists + Tax
      |
      +--> POS Pricing Snapshot
      +--> E-Commerce Pricing Snapshot

Inventory Ledger
      |
      +--> POS sale_out
      +--> Online reservation / fulfillment
      +--> return_in / exchange_out / exchange_in
```

## API Boundary Principles

1. Platform-level APIs must not be usable by tenant staff identities.
2. Tenant-level APIs must always resolve exactly one tenant context.
3. POS APIs must include outlet, till, and session context where required.
4. E-Commerce customer APIs must resolve tenant context and customer context separately.
5. Public storefront APIs may expose product listing data, but must still be tenant-scoped.
6. Sensitive operations must pass authorization and feature access checks before Application use cases execute.

## Example API Grouping

| Group | Responsibility |
|---|---|
| `/platform/*` | Platform admin actions such as tenant setup and feature assignment. |
| `/tenant/*` | Tenant admin actions such as users, outlets, settings, roles, and catalog setup. |
| `/pos/*` | Cashier terminal actions such as till session, scan item, complete sale, sync offline queue. |
| `/ecommerce/*` | Customer storefront and online order actions. |
| `/backoffice/*` | Shared admin operations such as inventory, reporting, product onboarding, and configuration. |

The exact route names must follow [endpoint-design.md](endpoint-design.md).

## What the API Must Enforce

| Rule | Enforced where |
|---|---|
| Tenant isolation | Tenant context middleware/service, Application validation, EF Core query filters or explicit predicates. |
| Platform/tenant separation | Authentication scheme, claims, controller grouping, authorization policy. |
| Staff tenant binding | JWT/context and database validation against `users.tenant_id`. |
| Customer tenant-specific records | Customer APIs and customer auth account validation. |
| Feature access | RBAC + feature capability/flag evaluation. |
| Variant-level commerce | Application use cases for cart, sale, order, stock, price. |
| Ledger-based stock | Inventory Application services and EF Core transaction boundaries. |
| Audit visibility | Application service writes to audit/logging path for sensitive actions. |

## API Must Not Do

- Do not let client-provided `tenant_id` override authenticated tenant context.
- Do not mix platform admin accounts with tenant staff accounts.
- Do not create product sale/order lines using `product_id` when the schema requires `variant_id`.
- Do not model returns as ordinary negative sale rows.
- Do not allocate payments without checking direction, purpose, status, and captured amount.
- Do not allow offline sync to silently overwrite conflicts.

## Implementation Notes

Controllers should be organized by feature/module in the API layer, matching the backend architecture.
Each controller should call Application services or use cases rather than accessing EF Core directly.

For frontend integration, each feature should have a matching API client area under the React feature folder, for example `features/products/api`, `features/sales/api`, or `features/payments/api`.
