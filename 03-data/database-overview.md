---
title: "Database Overview"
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
  - "database"
  - "overview"
  - "postgresql"
---

# Database Overview

## Purpose

This file explains the database direction for the Unified E-POS + E-Commerce platform.
It is an implementation guide for PostgreSQL + EF Core, not a replacement for the entity reference files.

## Database responsibility

The database must support one unified commerce platform with:

- tenant management
- outlet management
- tenant-bound staff access
- tenant-specific customers
- shared catalog for POS and E-Commerce
- variant-level stock, pricing, sale, cart, and order flows
- POS sales and E-Commerce orders as separate transaction models
- unified payments and refunds
- explicit returns and exchanges
- audit, tenant settings, feature flags, and UI themes

## High-level model

```text
platform_users
     │
     │ separate from tenant users
     ▼
tenants ── outlets ── tills ── till_sessions ── sales
   │          │                         │
   │          └── inventory_balances     └── cash_movements
   │          └── stock_movements
   │
   ├── users ── tenant_user_roles / outlet_user_roles ── roles ── permissions
   ├── customers ── customer_auth_accounts ── customer_auth_identities
   ├── products ── product_variants ── price_list_items
   ├── carts ── cart_items ── orders ── order_items ── deliveries
   ├── payments ── allocations / transactions / refunds
   ├── returns ── return_lines ── exchanges ── exchange_lines
   └── feature_flags / ui_themes / tenant_settings / audit_logs
```

## Main design decisions

| Decision | Implementation meaning |
|---|---|
| Platform users are separate | `platform_users` must not be mixed with tenant staff `users`. |
| Staff users are tenant-bound | `users.tenant_id` is required and cannot represent cross-tenant staff. |
| Customers are tenant-specific | Same customer email/phone can exist under different tenants. |
| Variants are sellable units | POS and E-Commerce transactions reference `variant_id`. |
| Inventory ledger is authoritative | `stock_movements` stores movement history; balances are projections. |
| Returns/exchanges are explicit | Use `returns` and `exchanges`, not negative sale rows. |
| Configuration is scoped | Settings, flags, and themes belong to tenants and optional scopes. |

## Module references

Read the module-wise entity files under [entities/](entities/) before creating migrations:

- Catalog: [product-catalog-entities.md](entities/product-catalog-entities.md)
- Inventory: [inventory-entities.md](entities/inventory-entities.md)
- POS Sales: [pos-sales-entities.md](entities/pos-sales-entities.md)
- E-Commerce: [ecommerce-entities.md](entities/ecommerce-entities.md)
- Payments: [payments-entities.md](entities/payments-entities.md)
- Returns/Exchanges: [returns-exchanges-entities.md](entities/returns-exchanges-entities.md)

## Implementation boundaries

- The schema design document is logical and should be converted into EF Core migrations carefully.
- Same-tenant validation must be enforced in application logic and database constraints where practical.
- Cross-module references must be checked for tenant consistency before writes.
- Business document numbers such as `sale_number`, `order_number`, `return_number`, and `exchange_number` must be tenant-unique.

## AI onboarding note

The BRD includes AI-powered product onboarding in Phase 1.
The uploaded schema does not define dedicated AI onboarding tables yet, so this folder does not invent them.
When AI onboarding persistence is finalized, add or update a dedicated entity reference through a documented decision.
