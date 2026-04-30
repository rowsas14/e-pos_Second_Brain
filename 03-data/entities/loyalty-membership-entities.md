---
title: Loyalty and Membership Entities
owner: Architecture / Data
status: active
last_reviewed: 2026-04-30
tags:
  - database
  - entities
  - loyalty
  - membership
  - points
source_documents:
  - Unified_Commerce_Database_Design_final_V2.docx
---

# Loyalty and Membership Entities

## Module
7. Customer, Cart and E-Commerce Orders (Loyalty sub-section)

## Tables
`loyalty_programs`, `membership_tiers`, `customer_memberships`, `loyalty_transactions`

---

## loyalty_programs

**Purpose:** Tenant-owned loyalty program configuration.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| code | varchar(60) | NOT NULL | Unique program code inside tenant. |
| name | varchar(200) | NOT NULL | Display name. |
| description | text | NULL | Optional description. |
| status | varchar(30) | NOT NULL CHECK | `active`, `inactive`. |
| point_currency_label | varchar(60) | NOT NULL | Label for the point unit e.g., `Points`, `Stars`. |
| earn_rules | jsonb | NOT NULL | JSON rules for point earning (e.g., per spend, per item). |
| redeem_rules | jsonb | NOT NULL | JSON rules for point redemption. |
| expiry_policy | jsonb | NULL | JSON policy for point expiry (e.g., months inactive, fixed date). |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, code).
- JSON rules are allowed for flexibility, but financial point changes must be stored in `loyalty_transactions`.
- Multiple loyalty programs per tenant are allowed (e.g., one for POS, one for E-Commerce).

---

## membership_tiers

**Purpose:** Tier definitions inside a loyalty program.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| loyalty_program_id | uuid | NOT NULL FK | References `loyalty_programs(id)`. |
| code | varchar(60) | NOT NULL | Tier code (e.g., `bronze`, `silver`, `gold`). |
| name | varchar(100) | NOT NULL | Display name. |
| min_points | numeric(18,2) | NOT NULL | Minimum points required for this tier. |
| max_points | numeric(18,2) | NULL | Maximum points for this tier; null = no upper limit. |
| benefits | jsonb | NULL | JSON-defined tier benefits. |
| sort_order | int | NOT NULL DEFAULT 0 | Display/progression order. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, loyalty_program_id, code).
- Tier boundaries must not overlap within the same loyalty program.

---

## customer_memberships

**Purpose:** Customer membership record and current points projection.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| customer_id | uuid | NOT NULL FK | References `customers(id)`. |
| loyalty_program_id | uuid | NOT NULL FK | References `loyalty_programs(id)`. |
| membership_no | varchar(100) | NOT NULL | Tenant-unique membership number. |
| current_tier_id | uuid | NULL FK | References `membership_tiers(id)`. |
| points_balance | numeric(18,2) | NOT NULL DEFAULT 0 | Current projected balance; updated by loyalty_transactions. |
| lifetime_points | numeric(18,2) | NOT NULL DEFAULT 0 | Total earned lifetime points. |
| status | varchar(30) | NOT NULL CHECK | `active`, `suspended`, `expired`. |
| joined_at | timestamptz | NOT NULL | Date customer joined the program. |
| expires_at | timestamptz | NULL | Membership expiry; null = no expiry. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, membership_no).
- UNIQUE (tenant_id, customer_id, loyalty_program_id). One membership per customer per program.
- `points_balance` must be recalculated from `loyalty_transactions` if discrepancy is suspected.

---

## loyalty_transactions

**Purpose:** Immutable loyalty points ledger.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| customer_membership_id | uuid | NOT NULL FK | References `customer_memberships(id)`. |
| transaction_type | varchar(40) | NOT NULL CHECK | `earn`, `redeem`, `adjust`, `expire`, `reverse`. |
| points | numeric(18,2) | NOT NULL | Points value (positive = earn/adjust, negative = redeem/expire). |
| balance_after | numeric(18,2) | NOT NULL | Balance after this transaction (snapshot). |
| source_type | varchar(40) | NULL | `pos_sale`, `ecommerce_order`, `manual_adjust`, `expiry_job`. |
| source_id | uuid | NULL | Reference to the source record (sale_id, order_id, etc.). |
| reversed_by_id | uuid | NULL FK | References `loyalty_transactions(id)` when reversing a prior transaction. |
| note | text | NULL | Optional explanation for adjustments. |
| actor_type | varchar(40) | NULL | `cashier`, `system`, `platform_admin`. |
| actor_id | uuid | NULL | User or system actor who created this entry. |
| created_at | timestamptz | NOT NULL | Transaction time. |

**Rules:**
- Loyalty transactions are immutable. Do not update or delete records.
- Reversals must create a new `reverse` transaction referencing the original via `reversed_by_id`.
- `points` for earn/adjust must be positive; for redeem/expire/reverse must be negative.
- `balance_after` is a snapshot; recalculate the running total from transactions if needed.
- Sensitive point adjustments must create an audit log entry.

## Related Files

- [customer-entities.md](customer-entities.md)
- [../../07-modules/memberships/](../../07-modules/memberships/)
