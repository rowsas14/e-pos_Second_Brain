---
title: "Returns and Exchanges Entities"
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
  - "entities"
  - "schema"
  - "data"
---

# Returns and Exchanges Entities

## Purpose

Documents return reason codes, return headers/lines, refund allocation, exchange headers/lines, and exchange payment/refund allocation.

## Entities

### `return_reason_codes`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id
- **Important columns:** code, name, is_active
- **Key constraints/rules:** Unique `(tenant_id, code)`.

### `returns`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, customer_id, source_sale_id, source_order_id, original_outlet_id, return_outlet_id, reason_code_id, created_by
- **Important columns:** return_number, status, refund_total, created_at
- **Key constraints/rules:** Unique `(tenant_id, return_number)`; exactly one source sale or source order.

### `return_lines`

- **Primary key:** `id` uuid
- **Foreign keys:** return_id, source_sale_line_id, source_order_item_id, variant_id
- **Important columns:** qty, unit_refund, tax_refund, line_refund_total, restock_action
- **Key constraints/rules:** Exactly one source sale line or source order item; restock/quarantine/discard action.

### `return_refund_allocations`

- **Primary key:** `id` uuid
- **Foreign keys:** return_id, refund_id
- **Important columns:** amount
- **Key constraints/rules:** Allocates refunds to return documents.

### `exchanges`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, source_return_id, original_outlet_id, exchange_outlet_id
- **Important columns:** exchange_number, status, old_value_total, new_value_total, difference_total, difference_direction, created_at
- **Key constraints/rules:** Unique `(tenant_id, exchange_number)` and unique `source_return_id`; direction collect/refund/none.

### `exchange_lines`

- **Primary key:** `id` uuid
- **Foreign keys:** exchange_id, variant_id
- **Important columns:** qty, unit_price, tax_total, line_total
- **Key constraints/rules:** New items issued during exchange.

### `exchange_payment_allocations`

- **Primary key:** `id` uuid
- **Foreign keys:** exchange_id, payment_id
- **Important columns:** amount
- **Key constraints/rules:** Allocates extra collection payment for exchange difference.

### `exchange_refund_allocations`

- **Primary key:** `id` uuid
- **Foreign keys:** exchange_id, refund_id
- **Important columns:** amount
- **Key constraints/rules:** Allocates refund when exchange difference is owed to customer.

## Module rules

- Returns and exchanges are separate business documents, not ordinary sale rows.
- Return source must be either sale or order, not both.
- Exchange is created from a return and can collect or refund difference.
- Return/exchange exceptions and approvals must be audit-visible.

## Related files

- [pos-sales-entities.md](pos-sales-entities.md)
- [ecommerce-entities.md](ecommerce-entities.md)
- [payments-entities.md](payments-entities.md)
- [inventory-entities.md](inventory-entities.md)
