---
title: "Entity Relationship Map"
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
  - "erd"
  - "relationships"
  - "schema"
---

# Entity Relationship Map

## Purpose

This file gives a practical map of how the main schema areas connect.
Use it to choose the correct entity reference file before implementing a feature.

## Platform and tenancy

```text
platform_users

tenants
  ├── outlets ── outlet_addresses
  ├── users
  ├── roles ── role_permissions ── permissions
  ├── tenant_user_roles
  └── outlet_user_roles
```

Read:

- [entities/platform-admin-entities.md](entities/platform-admin-entities.md)
- [entities/tenant-outlet-entities.md](entities/tenant-outlet-entities.md)
- [entities/identity-access-entities.md](entities/identity-access-entities.md)

## Catalog, pricing, and inventory

```text
products
  ├── product_variants
  │     ├── variant_attribute_values
  │     ├── price_list_items
  │     ├── inventory_balances
  │     ├── stock_movements
  │     ├── sale_lines
  │     ├── cart_items
  │     └── order_items
  ├── product_images
  ├── product_suppliers
  └── categories / brands / tax_classes / return_policy_types
```

Read:

- [entities/product-catalog-entities.md](entities/product-catalog-entities.md)
- [entities/inventory-entities.md](entities/inventory-entities.md)

## POS sales

```text
outlets ── tills ── till_sessions
                       ├── sales ── sale_lines
                       └── cash_movements

sales ── sale_payment_allocations ── payments
```

Read:

- [entities/pos-sales-entities.md](entities/pos-sales-entities.md)
- [entities/payments-entities.md](entities/payments-entities.md)

## E-Commerce orders

```text
customers ── carts ── cart_items
customers ── orders ── order_items
orders ── order_addresses
orders ── order_status_history
orders ── deliveries ── delivery_items ── delivery_tracking
orders ── order_payment_allocations ── payments
```

Read:

- [entities/customer-entities.md](entities/customer-entities.md)
- [entities/ecommerce-entities.md](entities/ecommerce-entities.md)
- [entities/logistics-entities.md](entities/logistics-entities.md)

## Payments, refunds, returns, and exchanges

```text
payments ── payment_transactions
payments ── sale_payment_allocations / order_payment_allocations
payments ── refunds

returns ── return_lines
returns ── return_refund_allocations ── refunds
returns ── exchanges ── exchange_lines
exchanges ── exchange_payment_allocations ── payments
exchanges ── exchange_refund_allocations ── refunds
```

Read:

- [entities/payments-entities.md](entities/payments-entities.md)
- [entities/returns-exchanges-entities.md](entities/returns-exchanges-entities.md)

## Configuration and audit

```text
tenants
  ├── feature_flags
  ├── ui_themes
  ├── tenant_settings
  ├── tax_rates
  ├── receipts
  └── audit_logs
```

Read:

- [entities/tax-receipt-audit-configuration-entities.md](entities/tax-receipt-audit-configuration-entities.md)

## Implementation warning

Relationship diagrams do not replace tenant validation.
Always read [tenant-consistency-rules.md](tenant-consistency-rules.md) before implementing writes across relationships.
