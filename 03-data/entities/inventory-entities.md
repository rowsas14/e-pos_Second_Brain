---
title: Inventory Entities
owner: Architecture / Data
status: active
last_reviewed: 2026-04-30
tags:
  - database
  - entities
  - inventory
  - stock
  - movements
  - reservations
source_documents:
  - Unified_Commerce_Database_Design_final_V2.docx
---

# Inventory Entities

## Module
5. Inventory and Stock Control

## Tables
`inventory_balances`, `inventory_channel_allocations`, `stock_movement_types`, `stock_movements`, `stock_reservations`, `purchase_receipts`, `purchase_receipt_lines`, `stock_adjustments`, `stock_adjustment_lines`, `stock_transfers`, `stock_transfer_lines`, `stocktakes`, `stocktake_lines`

---

## inventory_balances

**Purpose:** Current stock balance per outlet per variant. This is a projection, not the source of truth.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NOT NULL FK | References `outlets(id)`. |
| variant_id | uuid | NOT NULL FK | References `product_variants(id)`. |
| on_hand | numeric(18,4) | NOT NULL DEFAULT 0 | Physical on-hand quantity. |
| reserved | numeric(18,4) | NOT NULL DEFAULT 0 | Quantity reserved by pending orders. |
| available | numeric(18,4) | NOT NULL | on_hand - reserved (computed). |
| damaged | numeric(18,4) | NOT NULL DEFAULT 0 | Non-sellable damaged stock. |
| updated_at | timestamptz | NOT NULL | Last balance update time. |

**Rules:**
- UNIQUE (tenant_id, outlet_id, variant_id).
- `available` = `on_hand` - `reserved`. This is a computed value.
- Balance is a projection; `stock_movements` is authoritative history.
- Do not manually update without a corresponding movement record.
- Negative stock may be allowed by tenant setting; check configuration before blocking.

---

## inventory_channel_allocations

**Purpose:** Tracks stock allocated to specific sales channels (e.g., E-Commerce reservation quota).

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NOT NULL FK | References `outlets(id)`. |
| variant_id | uuid | NOT NULL FK | References `product_variants(id)`. |
| channel | varchar(30) | NOT NULL CHECK | `pos`, `ecommerce`. |
| allocated_quantity | numeric(18,4) | NOT NULL DEFAULT 0 | Quantity allocated to this channel. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, outlet_id, variant_id, channel).
- Channel allocations help prevent overselling between POS and E-Commerce.

---

## stock_movement_types

**Purpose:** Reference values for stock movement reasons.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| code | varchar(60) | NOT NULL UNIQUE | e.g., `sale_out`, `return_in`, `purchase_in`, `adjustment_in`, `adjustment_out`, `transfer_in`, `transfer_out`, `stocktake_gain`, `stocktake_loss`, `damage_out`. |
| label | varchar(200) | NOT NULL | Display label. |
| direction | varchar(10) | NOT NULL CHECK | `in`, `out`. |
| is_system | boolean | NOT NULL DEFAULT false | System-managed vs user-created. |

---

## stock_movements

**Purpose:** Immutable ledger of every stock change. Source of truth for inventory.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NOT NULL FK | References `outlets(id)`. |
| variant_id | uuid | NOT NULL FK | References `product_variants(id)`. |
| movement_type_id | uuid | NOT NULL FK | References `stock_movement_types(id)`. |
| quantity | numeric(18,4) | NOT NULL | Movement quantity (always positive; direction from type). |
| reference_type | varchar(40) | NULL | `sale`, `order`, `return`, `exchange`, `transfer`, `adjustment`, `stocktake`, `purchase_receipt`. |
| reference_id | uuid | NULL | ID of the source document. |
| note | text | NULL | Optional note. |
| occurred_at | timestamptz | NOT NULL | When movement occurred. |
| created_by_id | uuid | NULL FK | Actor reference. |
| created_at | timestamptz | NOT NULL | Record creation time. |

**Rules:**
- Stock movements are immutable. Do not update or delete.
- Every stock balance change must have a corresponding movement record.
- Reversal/correction requires a new opposite movement record.

---

## stock_reservations

**Purpose:** Reservation of stock for pending online orders.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NOT NULL FK | References `outlets(id)`. |
| variant_id | uuid | NOT NULL FK | References `product_variants(id)`. |
| order_id | uuid | NOT NULL FK | References `orders(id)`. |
| quantity | numeric(18,4) | NOT NULL | Reserved quantity. |
| status | varchar(30) | NOT NULL CHECK | `active`, `released`, `fulfilled`, `expired`. |
| expires_at | timestamptz | NOT NULL | Reservation expiry time. |
| released_at | timestamptz | NULL | When reservation was released. |
| created_at | timestamptz | NOT NULL | Reservation creation time. |

**Rules:**
- UNIQUE (tenant_id, variant_id, order_id).
- Expired reservations must be released by a background job or on-access check.
- Released reservation must update `inventory_balances.reserved` accordingly.

---

## purchase_receipts

**Purpose:** Stock receiving document (goods received from supplier).

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NOT NULL FK | References `outlets(id)`. |
| supplier_id | uuid | NULL FK | References `suppliers(id)`. |
| receipt_number | varchar(100) | NOT NULL | Tenant-unique from `document_sequences`. |
| status | varchar(30) | NOT NULL CHECK | `draft`, `received`, `cancelled`. |
| received_at | timestamptz | NULL | When goods were received. |
| received_by_id | uuid | NULL FK | References `users(id)`. |
| notes | text | NULL | Optional notes. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

---

## purchase_receipt_lines

**Purpose:** Line items in a purchase receipt.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| purchase_receipt_id | uuid | NOT NULL FK | References `purchase_receipts(id)`. |
| variant_id | uuid | NOT NULL FK | References `product_variants(id)`. |
| quantity_expected | numeric(18,4) | NOT NULL | Expected quantity from PO/delivery. |
| quantity_received | numeric(18,4) | NOT NULL DEFAULT 0 | Actually received quantity. |
| cost_price | numeric(18,2) | NULL | Cost price at receipt. |
| created_at | timestamptz | NOT NULL | Creation time. |

---

## stock_adjustments

**Purpose:** Manual stock adjustment header.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NOT NULL FK | References `outlets(id)`. |
| adjustment_number | varchar(100) | NOT NULL | Tenant-unique from `document_sequences`. |
| reason | text | NOT NULL | Adjustment reason. |
| status | varchar(30) | NOT NULL CHECK | `draft`, `posted`, `cancelled`. |
| posted_by_id | uuid | NULL FK | References `users(id)`. |
| posted_at | timestamptz | NULL | When posted. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

---

## Related Files

- [product-catalog-entities.md](product-catalog-entities.md)
- [pos-sales-entities.md](pos-sales-entities.md)
- [ecommerce-entities.md](ecommerce-entities.md)
- [../../07-modules/inventory/](../../07-modules/inventory/)
