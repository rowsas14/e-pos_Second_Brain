---
title: Architecture Principles
folder: 02-architecture
status: draft
owner: architecture-team
last_reviewed: 2026-04-25
tags: [principles, architecture, rules, implementation]
source_documents: [updated-brd, schema-design, backend-architecture, frontend-architecture]
---

# Architecture Principles

## Purpose

This file defines the practical rules that guide implementation.
Use it before deciding where code belongs, how data is scoped, or how POS and E-Commerce behavior should be separated.

## Principle 1: Tenant Isolation Is Mandatory

Every tenant-scoped entity, query, command, report, setting, role assignment, and configuration record must remain inside one tenant boundary.
Frontend filtering is not tenant isolation.

Implementation checklist:

- Resolve tenant context before tenant-scoped use cases run.
- Validate that referenced records belong to the same tenant.
- Filter EF Core queries by tenant where data is tenant-owned.
- Apply tenant filters before report aggregation.
- Audit sensitive tenant-scoped actions.

Read: [tenancy-architecture.md](tenancy-architecture.md).

## Principle 2: Platform Admin Is Separate From Tenant Users

The schema separates `platform_users` from tenant `users`.
Do not add platform administrator behavior to tenant staff records.

| Identity | Scope | Responsibility |
|---|---|---|
| Platform user | Platform-side | Tenant creation, activation, support, subscription, feature assignment. |
| Tenant staff | One tenant | Tenant/admin/store/e-commerce/inventory operations. |
| Customer | One tenant | Tenant-specific account, purchase, and membership use. |

## Principle 3: Roles Are Configurable

Default roles can start with predefined rights, but final access must be configurable per customer/tenant.

Implementation checklist:

- Store permissions separately from roles.
- Map roles through `role_permissions`.
- Support tenant-level and outlet-level role assignments.
- Support platform-admin assigned feature capabilities.
- Enforce access in backend and reflect it in frontend.

Read: [role-permission-capability-model.md](role-permission-capability-model.md).

## Principle 4: POS Must Be Operational First

The POS is a retail terminal workflow, not a marketing catalog page.

Architecture impact:

- Barcode/scan/search is a primary interaction.
- Cart total remains visible.
- Payment action is clear and fast.
- Offline mode does not break billing.
- Local state supports rapid cart updates.

Read: [frontend-architecture.md](frontend-architecture.md) and [offline-first-architecture.md](offline-first-architecture.md).

## Principle 5: Shared Foundation, Separate Transaction Documents

POS and E-Commerce share catalog, pricing, inventory, customers, payments, discounts, receipts, and reporting foundations.
They should not share one generic transaction table when business rules differ.

| Shared | POS-specific | E-Commerce-specific |
|---|---|---|
| products, variants | sales, sale_lines | carts, cart_items |
| price_lists | tills, till_sessions | orders, order_items |
| inventory | cash_movements | deliveries, tracking |
| customers | POS source records | order fulfillment records |

## Principle 6: Sellable Operations Use Variants

The product master describes the product.
The variant is the sellable unit.

Use `variant_id` for:

- prices
- inventory balances
- stock movements
- cart items
- sale lines
- order items
- return lines
- exchange lines
- delivery items

Do not create sale, order, cart, stock, or price logic against only `product_id`.

## Principle 7: Inventory Uses Ledger + Projection

`stock_movements` is the authoritative history.
`inventory_balances` is the current projection for fast reads.

Implementation rules:

- Write movement records for stock-changing actions.
- Store movement quantity as positive.
- Let movement type determine direction.
- Update balance projection consistently.
- Audit adjustments, damage, returns, transfers, and stocktakes.

Read: [../03-data/entities/inventory-entities.md](../03-data/entities/inventory-entities.md).

## Principle 8: Returns and Exchanges Are Separate Documents

Returns and exchanges must not be modeled as ordinary negative sales.

Reason:

- Policies, approvals, refunds, and restock actions need audit.
- POS and E-Commerce may both be original sources.
- Exchange differences require payment or refund allocation.

Read: [../03-data/entities/returns-exchanges-entities.md](../03-data/entities/returns-exchanges-entities.md).

## Principle 9: Keep Clean Architecture Boundaries

```text
API → Application → Domain
             ↓
      Infrastructure
```

Rules:

- Controllers stay thin.
- Application owns use-case orchestration.
- Domain contains pure business rules.
- Infrastructure owns EF Core, repositories, integrations, and unit of work.

Read: [backend-architecture.md](backend-architecture.md).

## Principle 10: Keep Frontend Feature-Based

Frontend code follows the uploaded React structure:

- `bootstrap` for startup, routing, providers, layouts
- `core` for API, auth, offline, peripherals, config, utilities
- `features` for module logic
- `shells` for POS screen composition
- `state` for Zustand stores and orchestration
- `shared-kernel` for reusable calculations

Read: [frontend-architecture.md](frontend-architecture.md).

## Sensitive Actions Must Be Auditable

Audit actions affecting money, stock, access, configuration, import decisions, or offline conflict resolution.

Examples: discount approval, refund creation, stock adjustment, return exception, feature configuration change, AI deduplication decision, and offline sync conflict resolution.

## Final Implementation Check

Before implementing any feature, ask:

- Does it need tenant scope?
- Does it touch platform or tenant identity?
- Does it require feature/permission checks?
- Does it affect inventory ledger or projection?
- Does it affect payment/refund allocation?
- Does it need offline behavior?
- Does it require audit logging?
