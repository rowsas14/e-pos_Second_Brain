---
title: Platform Foundation Entities
owner: Architecture / Data
status: active
last_reviewed: 2026-04-30
tags:
  - database
  - entities
  - platform
  - tenant
  - outlets
  - document-sequences
source_documents:
  - Unified_Commerce_Database_Design_final_V2.docx
---

# Platform Foundation Entities

## Module
1. Platform and Tenant Foundation

## Tables
`platform_users`, `tenants`, `outlets`, `outlet_addresses`, `document_sequences`

---

## platform_users

**Purpose:** Platform-side administrators who create tenants, manage entitlements, and perform platform support.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| email | citext | NOT NULL UNIQUE | Platform login email. |
| password_hash | varchar(255) | NOT NULL | Hash only; never store plain password. |
| full_name | varchar(200) | NOT NULL | Display name. |
| phone | varchar(40) | NULL | Optional phone. |
| status | varchar(30) | NOT NULL CHECK | `active`, `inactive`, `suspended`. |
| last_login_at | timestamptz | NULL | Last successful login. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- Platform users are not tenant staff.
- Do not store platform admin flags in tenant users.
- Platform users must never be mixed with `users` (tenant staff) in queries.

---

## tenants

**Purpose:** Root business account for each customer tenant.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| code | varchar(60) | NOT NULL UNIQUE | Human-readable tenant code. |
| name | varchar(200) | NOT NULL | Tenant business name. |
| status | varchar(30) | NOT NULL CHECK | `active`, `suspended`, `inactive`. |
| base_currency | char(3) | NOT NULL | ISO currency code. |
| default_timezone | varchar(100) | NOT NULL | IANA timezone. |
| default_locale | varchar(20) | NOT NULL | Locale code. |
| operating_mode | varchar(30) | NOT NULL CHECK | `pos_only`, `ecommerce_only`, `hybrid`. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- Suspended tenants cannot create new sales/orders unless platform policy explicitly allows it.
- All tenant-owned records must include `tenant_id` foreign key.

---

## outlets

**Purpose:** Physical or logical stock/sales location under a tenant.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| code | varchar(60) | NOT NULL | Unique outlet code inside tenant. |
| name | varchar(200) | NOT NULL | Outlet display name. |
| outlet_type | varchar(40) | NOT NULL CHECK | `store`, `warehouse`, `dark_store`, `fulfillment_center`. |
| timezone | varchar(100) | NOT NULL | Outlet timezone (overrides tenant default). |
| status | varchar(30) | NOT NULL CHECK | `active`, `inactive`. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, code).
- Outlet rows must never be shared across tenants.

---

## outlet_addresses

**Purpose:** Single operational address per outlet.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NOT NULL FK | References `outlets(id)`. |
| line1 | varchar(250) | NOT NULL | Address line 1. |
| line2 | varchar(250) | NULL | Address line 2. |
| city | varchar(120) | NOT NULL | City. |
| state | varchar(120) | NULL | Province/state. |
| postal_code | varchar(30) | NULL | Postal/ZIP code. |
| country_code | char(2) | NOT NULL | ISO country code. |
| created_at | timestamptz | NOT NULL | Creation time. |

**Rules:**
- UNIQUE (tenant_id, outlet_id).
- `outlet_id` must belong to the same `tenant_id`.

---

## document_sequences

**Purpose:** Tenant/outlet-aware business document number generator.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NULL FK | References `outlets(id)`; null means tenant-level sequence. |
| document_type | varchar(40) | NOT NULL CHECK | `sale`, `order`, `return`, `exchange`, `receipt`, `transfer`, `purchase_receipt`, `stock_adjustment`, `delivery`. |
| prefix | varchar(40) | NOT NULL | Prefix used for generated document number. |
| current_value | bigint | NOT NULL | Last allocated number. |
| reset_policy | varchar(20) | NOT NULL CHECK | `none`, `daily`, `monthly`, `yearly`. |
| last_reset_at | timestamptz | NULL | Last reset timestamp. |
| created_at | timestamptz | NOT NULL | Sequence configuration creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- Use row-level locking when allocating numbers to prevent duplicates.
- Use partial unique index on `(tenant_id, outlet_id, document_type)` where `outlet_id IS NOT NULL`.
- All business document numbers (sale_number, order_number, return_number, exchange_number, delivery_number, etc.) must be generated via this table.
- Do not generate document numbers in application code without going through this table.

## Related Files

- [../database-overview.md](../database-overview.md)
- [identity-access-entities.md](identity-access-entities.md)
- [pos-sales-entities.md](pos-sales-entities.md)
- [../../07-modules/tenant-management/](../../07-modules/tenant-management/)
- [../../07-modules/platform-administration/](../../07-modules/platform-administration/)
