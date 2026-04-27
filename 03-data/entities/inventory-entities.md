---
title: "Inventory Entities"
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

# Inventory Entities

## Purpose

Documents outlet-wise inventory projection, stock ledger, reservations, transfers, and stocktake entities.

## Entities

### `inventory_balances`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, outlet_id, variant_id
- **Important columns:** on_hand_qty, reserved_qty, available_qty, reorder_level, updated_at
- **Key constraints/rules:** Unique `(tenant_id, outlet_id, variant_id)`; available is projection from on-hand minus reserved.

### `stock_movement_types`

- **Primary key:** `id` smallint
- **Foreign keys:** None
- **Important columns:** code, name
- **Key constraints/rules:** Reference codes include opening_balance, sale_out, return_in, transfer_out, transfer_in, stocktake_gain, stocktake_loss.

### `stock_movements`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, outlet_id, variant_id, movement_type_id, created_by
- **Important columns:** quantity, reference_type, reference_id, source_channel, occurred_at, metadata
- **Key constraints/rules:** Quantity is positive; movement type determines direction; source_channel pos/ecommerce/backoffice.

### `stock_reservations`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, outlet_id, variant_id, order_id
- **Important columns:** reserved_qty, status, expires_at, created_at
- **Key constraints/rules:** Status active/released/committed/expired; used for E-Commerce reservation.

### `stock_transfers`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, from_outlet_id, to_outlet_id, requested_by, approved_by
- **Important columns:** status, created_at
- **Key constraints/rules:** Status draft/approved/in_transit/received/cancelled.

### `stock_transfer_lines`

- **Primary key:** `id` uuid
- **Foreign keys:** transfer_id, variant_id
- **Important columns:** requested_qty, shipped_qty, received_qty
- **Key constraints/rules:** Transfer line quantity tracking by variant.

### `stocktakes`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, outlet_id, created_by
- **Important columns:** status, counted_at, posted_at, created_at
- **Key constraints/rules:** Status draft/counting/posted/cancelled.

### `stocktake_lines`

- **Primary key:** `id` uuid
- **Foreign keys:** stocktake_id, variant_id
- **Important columns:** expected_qty, counted_qty, delta_qty
- **Key constraints/rules:** Unique `(stocktake_id, variant_id)`.

## Module rules

- `stock_movements` is the authoritative stock history.
- `inventory_balances` is projection state and must be maintained from movements/reservations.
- Do not store negative stock movement quantities.
- Inventory writes must validate tenant, outlet, and variant consistency.

## Related files

- [product-catalog-entities.md](product-catalog-entities.md)
- [ecommerce-entities.md](ecommerce-entities.md)
- [pos-sales-entities.md](pos-sales-entities.md)
- [../offline-sync-data-model.md](../offline-sync-data-model.md)
