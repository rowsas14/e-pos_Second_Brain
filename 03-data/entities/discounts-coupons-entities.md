---
title: "Discounts and Coupons Entities"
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

# Discounts and Coupons Entities

## Purpose

Documents manual discount approval, applied discounts, coupon masters, and coupon redemption records.

## Entities

### `discount_types`

- **Primary key:** `id` smallint
- **Foreign keys:** None
- **Important columns:** code, name
- **Key constraints/rules:** Reference codes percentage/fixed_amount/price_override.

### `discount_scopes`

- **Primary key:** `id` smallint
- **Foreign keys:** None
- **Important columns:** code, name
- **Key constraints/rules:** Reference codes line/sale/order.

### `discount_requests`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, discount_type_id, discount_scope_id, requested_by, approved_by
- **Important columns:** source_domain, source_id, source_line_id, requested_value, reason, status, created_at, resolved_at
- **Key constraints/rules:** Status pending/approved/rejected/expired; source_domain sale/order.

### `discount_applications`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, discount_request_id, coupon_id, discount_type_id, discount_scope_id, created_by, approved_by
- **Important columns:** source_domain, source_id, source_line_id, name, reason, value, amount_applied, created_at
- **Key constraints/rules:** Actual discount record applied to sale or order.

### `coupons`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, discount_type_id
- **Important columns:** code, name, value, rule_payload, max uses, used_count, status, starts_at, ends_at
- **Key constraints/rules:** Unique `(tenant_id, code)`; status draft/active/inactive/expired.

### `coupon_redemptions`

- **Primary key:** `id` uuid
- **Foreign keys:** coupon_id, customer_id
- **Important columns:** source_domain, source_id, redeemed_at
- **Key constraints/rules:** Records actual coupon usage against sale or order.

## Module rules

- Discount approvals are sensitive actions and must be audit-visible.
- Discount applications must preserve computed amount and source document context.
- Coupons are tenant-owned and cannot be shared globally across tenants.

## Related files

- [pos-sales-entities.md](pos-sales-entities.md)
- [ecommerce-entities.md](ecommerce-entities.md)
- [tax-receipt-audit-configuration-entities.md](tax-receipt-audit-configuration-entities.md)
