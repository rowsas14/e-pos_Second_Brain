---
title: "Enum and Reference Data Policy"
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
  - "reference-data"
  - "enums"
  - "seed-data"
---

# Enum and Reference Data Policy

## Purpose

This file explains how stable reference values from the schema should be handled.
It keeps enum-like values consistent across PostgreSQL, EF Core, backend services, frontend UI, and seed data.

## Reference tables in the schema

| Area | Reference table |
|---|---|
| Outlets | `outlet_types` |
| Catalog | `return_policy_types` |
| Inventory | `stock_movement_types` |
| Customer OTP | `otp_channels`, `otp_purposes` |
| POS cash | `cash_movement_types` |
| E-Commerce | `order_statuses`, `fulfillment_statuses` |
| Discounts | `discount_types`, `discount_scopes` |
| Payments | `payment_method_types`, `payment_statuses` |
| Logistics | `delivery_option_types` |

## String status fields

Several entities use string status fields with allowed values.
These should be enforced with check constraints or equivalent validation.

Examples:

| Entity | Status values |
|---|---|
| `tenants` | `active`, `suspended`, `inactive` |
| `users` | `active`, `inactive`, `suspended` |
| `products` | `draft`, `active`, `archived` |
| `till_sessions` | `open`, `closed` |
| `sales` | `open`, `completed`, `voided`, `suspended` |
| `returns` | `initiated`, `approved`, `received`, `refunded`, `rejected`, `cancelled` |
| `exchanges` | `draft`, `completed`, `cancelled` |

## Reference data rules

- Stable system reference values should be seeded.
- Tenant-owned reference values should include `tenant_id` and tenant-scoped uniqueness.
- Do not hard-code labels in UI when a reference table exists.
- Backend code may use constants/enums for validation, but database values remain the source of stored truth.
- Reference IDs should not be guessed by frontend code.

## Tenant-owned masters

These are not global enums:

- `tax_classes`
- `tax_rates`
- `return_reason_codes`
- `membership_tiers`
- `brands`
- `suppliers`
- `categories`
- `product_attributes`
- `coupons`

They must be created, updated, and queried inside tenant scope.

## Seed order reminder

Seed reference tables before dependent data.
For example, seed `payment_method_types` before creating payment records, and seed `stock_movement_types` before posting inventory movements.

## Related files

- [seed-data-strategy.md](seed-data-strategy.md)
- [migration-strategy.md](migration-strategy.md)
- [entities/](entities/)
