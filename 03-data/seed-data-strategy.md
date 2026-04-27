---
title: "Seed Data Strategy"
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
  - "seed-data"
  - "reference-data"
  - "setup"
---

# Seed Data Strategy

## Purpose

This file defines what should be seeded as system reference data and what must remain tenant-configured.
It supports safe initial setup for PostgreSQL + EF Core migrations.

## Seed as system reference data

Seed stable reference tables that the schema treats as shared system values.

| Table | Example codes |
|---|---|
| `outlet_types` | `store`, `warehouse`, `dark_store`, `fulfillment_center` |
| `return_policy_types` | `returnable`, `non_returnable`, `exchange_only`, `final_sale` |
| `stock_movement_types` | `sale_out`, `return_in`, `transfer_out`, `transfer_in` |
| `otp_channels` | `email`, `sms`, `whatsapp` |
| `otp_purposes` | `login`, `signup`, `reset_password`, `verify_phone`, `verify_email` |
| `cash_movement_types` | `cash_in`, `cash_out`, `safe_drop`, `float_add` |
| `discount_types` | `percentage`, `fixed_amount`, `price_override` |
| `discount_scopes` | `line`, `sale`, `order` |
| `payment_method_types` | `cash`, `card`, `qr`, `wallet`, `bank_transfer`, `gift_card` |
| `payment_statuses` | `pending`, `authorized`, `captured`, `failed`, `refunded` |
| `delivery_option_types` | `delivery`, `takeaway` |

## Tenant-specific setup data

Do not globally seed tenant-owned business data.
These must be created per tenant:

- outlets
- users
- roles
- role permissions
- categories
- brands
- suppliers
- tax classes
- tax rates
- products and variants
- price lists
- return reason codes
- feature flags
- UI themes
- tenant settings

## Default roles are templates only

Default roles may be seeded as starting templates, but final rights must be customer/tenant configurable.
Do not treat seeded role permissions as fixed global behavior.

## Recommended tenant bootstrap order

1. Create tenant.
2. Create outlet(s).
3. Create tenant roles from defaults.
4. Assign configurable permissions and feature capabilities.
5. Create tenant admin user.
6. Configure tax, theme, and settings.
7. Import catalog and customer data.
8. Configure tills and POS operation.

## Related files

- [enum-and-reference-data-policy.md](enum-and-reference-data-policy.md)
- [tenant-consistency-rules.md](tenant-consistency-rules.md)
- [entities/identity-access-entities.md](entities/identity-access-entities.md)
