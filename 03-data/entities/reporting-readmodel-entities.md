---
title: Reporting Read Model Entities
owner: Architecture / Data
status: active
last_reviewed: 2026-04-30
tags:
  - database
  - entities
  - reporting
  - read-models
  - daily-summaries
source_documents:
  - Unified_Commerce_Database_Design_final_V2.docx
---

# Reporting Read Model Entities

## Module
13. Reporting Read Models

## Tables
`daily_sales_summaries`, `daily_payment_summaries`, `daily_inventory_summaries`, `daily_discount_return_summaries`

## Purpose

These tables are pre-aggregated read models for fast operational dashboard access.
They must be populated from real transaction events (triggers, background jobs, or event handlers).
They must NOT be populated with manually entered totals.
They must NOT be used as the source of truth for financial reconciliation — use raw transaction tables for that.

---

## daily_sales_summaries

**Purpose:** Daily sales dashboard summary by tenant/outlet/channel.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NULL FK | References `outlets(id)`. Null = tenant-level summary. |
| channel | varchar(30) | NOT NULL CHECK | `pos`, `ecommerce`, `all`. |
| summary_date | date | NOT NULL | The calendar date this summary covers. |
| transaction_count | int | NOT NULL DEFAULT 0 | Number of completed sale/order transactions. |
| gross_sales | numeric(18,2) | NOT NULL DEFAULT 0 | Total gross sales before discounts and tax. |
| total_discounts | numeric(18,2) | NOT NULL DEFAULT 0 | Total discount amount applied. |
| total_tax | numeric(18,2) | NOT NULL DEFAULT 0 | Total tax collected. |
| net_sales | numeric(18,2) | NOT NULL DEFAULT 0 | Net sales after discounts. |
| total_refunds | numeric(18,2) | NOT NULL DEFAULT 0 | Total refund amount issued. |
| created_at | timestamptz | NOT NULL | When this row was created/last rebuilt. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, outlet_id, channel, summary_date).
- Rebuild on each relevant transaction event for the date.
- Do not use for financial reconciliation; use raw `sales`, `orders`, `payments` tables.

---

## daily_payment_summaries

**Purpose:** Daily payment totals by method.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NULL FK | References `outlets(id)`. |
| channel | varchar(30) | NOT NULL CHECK | `pos`, `ecommerce`, `all`. |
| payment_method_code | varchar(60) | NOT NULL | Payment method type code (e.g., `cash`, `card`, `qr`). |
| summary_date | date | NOT NULL | The calendar date this summary covers. |
| transaction_count | int | NOT NULL DEFAULT 0 | Number of payment transactions. |
| total_collected | numeric(18,2) | NOT NULL DEFAULT 0 | Total amount collected by this method. |
| total_refunded | numeric(18,2) | NOT NULL DEFAULT 0 | Total amount refunded by this method. |
| created_at | timestamptz | NOT NULL | When this row was created/last rebuilt. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, outlet_id, channel, payment_method_code, summary_date).
- Used for payment method breakdown in daily payment reports and cash drawer reconciliation support.

---

## daily_inventory_summaries

**Purpose:** Daily inventory movement summary by outlet and variant.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NOT NULL FK | References `outlets(id)`. |
| variant_id | uuid | NOT NULL FK | References `product_variants(id)`. |
| summary_date | date | NOT NULL | The calendar date this summary covers. |
| opening_balance | numeric(18,4) | NOT NULL DEFAULT 0 | Balance at start of day. |
| total_in | numeric(18,4) | NOT NULL DEFAULT 0 | Total stock received (purchase, return, transfer in). |
| total_out | numeric(18,4) | NOT NULL DEFAULT 0 | Total stock consumed (sale, transfer out, damage, adjustment out). |
| closing_balance | numeric(18,4) | NOT NULL DEFAULT 0 | Balance at end of day. |
| created_at | timestamptz | NOT NULL | When this row was created/last rebuilt. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, outlet_id, variant_id, summary_date).
- `closing_balance` = `opening_balance` + `total_in` - `total_out`.
- Use for low-stock visibility and daily stock movement reports.

---

## daily_discount_return_summaries

**Purpose:** Daily discount, return and exchange summary.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NULL FK | References `outlets(id)`. |
| channel | varchar(30) | NOT NULL CHECK | `pos`, `ecommerce`, `all`. |
| summary_date | date | NOT NULL | The calendar date this summary covers. |
| total_discounts_applied | numeric(18,2) | NOT NULL DEFAULT 0 | Total discount amount applied. |
| discount_application_count | int | NOT NULL DEFAULT 0 | Number of discount applications. |
| coupon_redemption_count | int | NOT NULL DEFAULT 0 | Number of coupon redemptions. |
| total_returns | numeric(18,2) | NOT NULL DEFAULT 0 | Total return value. |
| return_count | int | NOT NULL DEFAULT 0 | Number of return documents. |
| total_exchanges | numeric(18,2) | NOT NULL DEFAULT 0 | Total exchange value. |
| exchange_count | int | NOT NULL DEFAULT 0 | Number of exchange documents. |
| created_at | timestamptz | NOT NULL | When this row was created/last rebuilt. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, outlet_id, channel, summary_date).
- Used for discount visibility, return trend tracking, and daily manager review dashboards.

## Important: Source of Truth

These read models must be populated from:
- `sales`, `orders` — for sales summaries.
- `payments` — for payment summaries.
- `stock_movements` — for inventory summaries.
- `discount_applications`, `returns`, `exchanges` — for discount/return summaries.

Never manually adjust these values. If discrepancy found, rebuild the affected date row.

## Related Files

- [pos-sales-entities.md](pos-sales-entities.md)
- [ecommerce-entities.md](ecommerce-entities.md)
- [payments-entities.md](payments-entities.md)
- [inventory-entities.md](inventory-entities.md)
- [returns-exchanges-entities.md](returns-exchanges-entities.md)
- [../../07-modules/reporting/](../../07-modules/reporting/)
