---
title: POS Sales Entities
owner: Architecture / Data
status: active
last_reviewed: 2026-04-30
tags:
  - database
  - entities
  - pos
  - sales
  - sessions
  - cash-drawer
  - devices
source_documents:
  - Unified_Commerce_Database_Design_final_V2.docx
---

# POS Sales Entities

## Module
6. POS Devices, Sessions and Sales

## Tables
`tills`, `pos_devices`, `till_sessions`, `cash_movement_types`, `cash_movements`, `cash_count_denominations`, `sales`, `sale_lines`

---

## pos_devices

**Purpose:** Registered POS hardware devices (terminals) assigned to outlets.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NOT NULL FK | References `outlets(id)`. |
| device_code | varchar(60) | NOT NULL | Unique device code inside tenant. |
| device_name | varchar(200) | NOT NULL | Display name. |
| device_type | varchar(40) | NOT NULL CHECK | `pos_terminal`, `tablet`, `desktop`. |
| status | varchar(30) | NOT NULL CHECK | `active`, `inactive`, `maintenance`. |
| default_receipt_printer | varchar(200) | NULL | Configured receipt printer identifier. |
| scanner_mode | varchar(30) | NULL | Scanner configuration mode. |
| registered_at | timestamptz | NOT NULL | Device registration time. |
| last_seen_at | timestamptz | NULL | Last activity timestamp. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, device_code).
- `pos_devices` must be registered before `tills` can be assigned.
- Device must belong to same tenant/outlet as till.

---

## tills

**Purpose:** Named billing station assigned to an outlet. A till can be linked to a registered POS device.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NOT NULL FK | References `outlets(id)`. |
| pos_device_id | uuid | NULL FK | References `pos_devices(id)`. Optional device assignment. |
| code | varchar(60) | NOT NULL | Unique till code inside outlet. |
| name | varchar(200) | NOT NULL | Display name. |
| status | varchar(30) | NOT NULL CHECK | `active`, `inactive`. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, outlet_id, code).
- `pos_device_id` is optional but recommended for hardware-assigned setups.

---

## till_sessions

**Purpose:** Cashier session opened on a till.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NOT NULL FK | References `outlets(id)`. |
| till_id | uuid | NOT NULL FK | References `tills(id)`. |
| pos_device_id | uuid | NULL FK | References `pos_devices(id)`. |
| cashier_user_id | uuid | NOT NULL FK | References `users(id)`. |
| status | varchar(30) | NOT NULL CHECK | `open`, `closed`, `suspended`. |
| opening_cash | numeric(18,2) | NOT NULL DEFAULT 0 | Cash balance at session open. |
| expected_cash | numeric(18,2) | NULL | Calculated expected cash at close. |
| counted_cash | numeric(18,2) | NULL | Cashier entered cash count at close. |
| cash_variance | numeric(18,2) | NULL | Counted minus expected. |
| opened_at | timestamptz | NOT NULL | Session open timestamp. |
| closed_at | timestamptz | NULL | Session close timestamp. |
| closing_note | text | NULL | Optional closing note. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- Only one active session per till at a time.
- Session must be open before cashier can create sales.
- `cash_variance` = `counted_cash` - `expected_cash`.
- Variance beyond threshold may require manager approval.

---

## cash_movement_types

**Purpose:** Reference values for cash movement reason categories.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| code | varchar(40) | NOT NULL UNIQUE | e.g., `cash_in`, `cash_out`, `opening`, `petty_cash`. |
| label | varchar(100) | NOT NULL | Display label. |
| direction | varchar(10) | NOT NULL CHECK | `in`, `out`. |
| is_active | boolean | NOT NULL DEFAULT true | Whether this type is currently active. |

**Rules:**
- Lookup/reference table. Used in `cash_movements.movement_type_id`.

---

## cash_movements

**Purpose:** Cash drawer movements (in/out) during a till session.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NOT NULL FK | References `outlets(id)`. |
| till_session_id | uuid | NOT NULL FK | References `till_sessions(id)`. |
| movement_type_id | uuid | NOT NULL FK | References `cash_movement_types(id)`. |
| amount | numeric(18,2) | NOT NULL | Movement amount (always positive). |
| reason | text | NULL | Optional reason description. |
| actor_user_id | uuid | NOT NULL FK | References `users(id)`. |
| approved_by_id | uuid | NULL FK | References `users(id)`. Manager approval for large movements. |
| occurred_at | timestamptz | NOT NULL | Movement timestamp. |
| created_at | timestamptz | NOT NULL | Record creation time. |

**Rules:**
- Direction is determined by `movement_type_id.direction`.
- Large cash movements above configured threshold should require manager approval.
- Audit log must be written for every cash movement.

---

## cash_count_denominations

**Purpose:** Denomination-level cash count recorded at session close.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| till_session_id | uuid | NOT NULL FK | References `till_sessions(id)`. |
| denomination_value | numeric(18,4) | NOT NULL | Denomination face value (e.g., 1000, 500, 100, 0.25). |
| denomination_label | varchar(60) | NOT NULL | Label (e.g., `1000 Note`, `25c Coin`). |
| count | int | NOT NULL DEFAULT 0 | Number of pieces counted. |
| total_value | numeric(18,2) | NOT NULL | denomination_value × count. |
| created_at | timestamptz | NOT NULL | Record creation time. |

**Rules:**
- Multiple denomination rows per `till_session_id`.
- Sum of all `total_value` rows = `till_sessions.counted_cash`.

---

## sales

**Purpose:** POS sale header record.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NOT NULL FK | References `outlets(id)`. |
| till_id | uuid | NOT NULL FK | References `tills(id)`. |
| till_session_id | uuid | NULL FK | References `till_sessions(id)`. |
| pos_device_id | uuid | NULL FK | References `pos_devices(id)`. |
| sale_number | varchar(100) | NOT NULL | Tenant-unique sale number from `document_sequences`. |
| cashier_user_id | uuid | NOT NULL FK | References `users(id)`. |
| customer_id | uuid | NULL FK | References `customers(id)`. |
| status | varchar(30) | NOT NULL CHECK | `pending`, `completed`, `voided`, `cancelled`, `held`. |
| subtotal | numeric(18,2) | NOT NULL | Sum of line totals before discounts and tax. |
| total_discount | numeric(18,2) | NOT NULL DEFAULT 0 | Total discount applied. |
| total_tax | numeric(18,2) | NOT NULL DEFAULT 0 | Total tax on the sale. |
| grand_total | numeric(18,2) | NOT NULL | Final payable amount. |
| is_offline | boolean | NOT NULL DEFAULT false | True if created during offline mode. |
| synced_at | timestamptz | NULL | When offline sale was synced. |
| notes | text | NULL | Optional sale notes. |
| voided_at | timestamptz | NULL | Void timestamp. |
| voided_by_id | uuid | NULL FK | References `users(id)`. |
| created_at | timestamptz | NOT NULL | Sale creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- `sale_number` generated from `document_sequences` with `document_type = 'sale'`.
- Completed sale must create stock movements for each sale line.
- Voided/cancelled sales must be audited with actor and reason.
- Held sales belong to tenant/outlet/cashier context unless manager-recall is configured.

---

## sale_lines

**Purpose:** POS sale line items.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| sale_id | uuid | NOT NULL FK | References `sales(id)`. |
| variant_id | uuid | NOT NULL FK | References `product_variants(id)`. |
| quantity | numeric(18,4) | NOT NULL | Sold quantity. |
| unit_price | numeric(18,2) | NOT NULL | Price per unit at time of sale (snapshot). |
| tax_amount | numeric(18,2) | NOT NULL DEFAULT 0 | Tax amount for this line. |
| discount_amount | numeric(18,2) | NOT NULL DEFAULT 0 | Discount applied to this line. |
| line_total | numeric(18,2) | NOT NULL | (unit_price × quantity) - discount + tax. |
| tax_class_id | uuid | NULL FK | Tax class snapshot reference. |
| created_at | timestamptz | NOT NULL | Creation time. |

**Rules:**
- Always reference `variant_id`, not just `product_id`.
- Unit price, tax, and discount must be snapshots at time of sale.
- Line total must match (unit_price × quantity) - discount + tax.

## Related Files

- [platform-foundation-entities.md](platform-foundation-entities.md)
- [inventory-entities.md](inventory-entities.md)
- [payments-entities.md](payments-entities.md)
- [../../07-modules/sales-pos/](../../07-modules/sales-pos/)
