---
title: "Schema Principles"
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
  - "schema"
  - "rules"
  - "data"
---

# Schema Principles

## Purpose

This file records the practical schema rules that must guide PostgreSQL and EF Core implementation.
Use it before creating migrations, entity mappings, repository queries, or API write flows.

## Core principles

| Principle | Rule |
|---|---|
| Tenant isolation | Operational data must be scoped to one tenant. |
| Separate platform identity | Platform admins live in `platform_users`, not tenant `users`. |
| Tenant-bound staff | Staff users belong to exactly one tenant. |
| Tenant-specific customer | Customer identity and membership are not global. |
| Variant-level commerce | Selling, cart, sale, order, price, and stock flows use `variant_id`. |
| Ledger-based inventory | `stock_movements` is the operational stock history. |
| Projection balances | `inventory_balances` is derived current state. |
| Explicit reverse flows | Returns and exchanges are separate documents. |
| Unified payments | Payments are shared but allocated to sales, orders, refunds, or exchanges. |
| Auditable sensitive actions | Discounts, refunds, stock adjustments, sync conflicts, and configuration changes require audit visibility. |

## Tenant ID usage

Use `tenant_id` on tenant-owned operational records.
Do not put tenant staff or customer records into global identity tables.

Examples of tenant-owned tables:

- `users`
- `roles`
- `outlets`
- `products`
- `product_variants`
- `inventory_balances`
- `sales`
- `orders`
- `payments`
- `returns`
- `exchanges`
- `audit_logs`
- `feature_flags`
- `tenant_settings`

## Same-tenant validation

Before saving cross-table records, verify that related rows belong to the same tenant.

Examples:

| Write action | Required check |
|---|---|
| Assign user to outlet role | user, outlet, role, and assignment tenant match. |
| Add product to category | product and category tenant match. |
| Create stock movement | outlet and variant tenant match. |
| Create sale line | sale tenant and variant tenant match. |
| Allocate payment | payment and sale/order tenant match. |
| Create audit log | actor user, when present, belongs to same tenant. |

## Constraint style

Prefer explicit constraints for stable rules:

- unique tenant-scoped codes
- valid status values
- positive quantities
- one active/open record where required
- unique business numbers per tenant
- exactly one source reference where the schema requires one

Examples from the schema:

- `UNIQUE (tenant_id, code)` for tenant-owned code masters.
- `UNIQUE (tenant_id, sale_number)` for POS sales.
- `UNIQUE (tenant_id, order_number)` for E-Commerce orders.
- `CHECK num_nonnulls(source_sale_id, source_order_id) = 1` for returns.
- `quantity` in `stock_movements` must be positive; movement type determines direction.

## Do not model these incorrectly

| Wrong model | Correct model |
|---|---|
| Platform admin inside `users` | Use `platform_users`. |
| Global customer identity | Use tenant-scoped `customers` and customer auth. |
| Sale rows for returns | Use `returns` and `return_lines`. |
| Negative stock movement qty | Use positive qty and movement type. |
| Fixed role permissions only | Use tenant-configurable role/feature permissions. |
| Product-level selling only | Use sellable `product_variants`. |

## Related files

- [tenant-consistency-rules.md](tenant-consistency-rules.md)
- [entity-relationship-map.md](entity-relationship-map.md)
- [ef-core-implementation-notes.md](ef-core-implementation-notes.md)
- [entities/](entities/)
