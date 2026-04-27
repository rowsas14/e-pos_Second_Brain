---
title: "Indexing Strategy"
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
  - "indexing"
  - "postgresql"
  - "performance"
---

# Indexing Strategy

## Purpose

This file defines the first-pass indexing direction for PostgreSQL based on the uploaded schema.
Indexes must support tenant isolation, POS speed, E-Commerce lookup, inventory correctness, and reporting basics.

## Indexing principles

- Start every tenant-owned high-volume lookup with `tenant_id` when possible.
- Index business numbers per tenant.
- Index barcode/SKU lookup for fast POS scanning.
- Index foreign keys used in joins.
- Use partial unique indexes where the schema defines conditional uniqueness.
- Add reporting indexes only for confirmed report filters.

## Must-have unique indexes

| Table | Index intent |
|---|---|
| `tenants` | unique `code` |
| `outlets` | unique `(tenant_id, code)` |
| `users` | unique `(tenant_id, normalized_email)` where not null |
| `roles` | unique `(tenant_id, code)` |
| `products` | unique `(tenant_id, slug)` |
| `product_variants` | unique `(tenant_id, sku)` and barcode where not null |
| `inventory_balances` | unique `(tenant_id, outlet_id, variant_id)` |
| `sales` | unique `(tenant_id, sale_number)` |
| `orders` | unique `(tenant_id, order_number)` |
| `returns` | unique `(tenant_id, return_number)` |
| `exchanges` | unique `(tenant_id, exchange_number)` |
| `receipts` | unique `(tenant_id, receipt_number)` |

## POS-speed indexes

| Flow | Suggested index direction |
|---|---|
| Barcode scan | `product_variants(tenant_id, barcode)` filtered where barcode is not null. |
| SKU search | `product_variants(tenant_id, sku)`. |
| Product search | `products(tenant_id, status, name)` or PostgreSQL search index after confirmed search design. |
| Active price lookup | `price_list_items(price_list_id, variant_id, outlet_id)`. |
| Till open check | partial unique index on `till_sessions(till_id)` where status = `open`. |

## Inventory indexes

| Table | Index direction |
|---|---|
| `inventory_balances` | `(tenant_id, outlet_id, variant_id)` unique. |
| `stock_movements` | `(tenant_id, outlet_id, variant_id, occurred_at)`. |
| `stock_reservations` | `(tenant_id, order_id)`, `(tenant_id, variant_id, status)`. |
| `stock_transfer_lines` | `(transfer_id, variant_id)`. |
| `stocktake_lines` | unique `(stocktake_id, variant_id)`. |

## Payment and transaction indexes

- `payments(tenant_id, payment_purpose, payment_direction, created_at)`
- `payment_transactions(payment_id, created_at)`
- `sale_payment_allocations(sale_id, payment_id)` unique
- `order_payment_allocations(order_id, payment_id)` unique
- `refunds(tenant_id, original_payment_id)`

## Reporting caution

Do not add many reporting indexes blindly.
Start with indexes supporting daily sales, payment summary, return summary, stock movement history, and offline sync review.
Add more after real query plans are known.

## Related files

- [database-overview.md](database-overview.md)
- [ef-core-implementation-notes.md](ef-core-implementation-notes.md)
- [entities/](entities/)
