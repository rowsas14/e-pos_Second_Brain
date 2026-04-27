---
title: "Data Naming Conventions"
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
  - "naming"
  - "database"
  - "schema"
---

# Data Naming Conventions

## Purpose

This file records naming conventions for PostgreSQL tables, columns, keys, and entity documentation.
Use it when converting schema entities into EF Core models and migrations.

## Table naming

Use plural snake_case table names as shown in the schema.

Examples:

- `platform_users`
- `tenant_user_roles`
- `product_variants`
- `inventory_balances`
- `stock_movements`
- `sale_payment_allocations`
- `order_payment_allocations`
- `return_refund_allocations`

## Column naming

Use snake_case column names in the database.
Use PascalCase properties in C# EF Core models.

| Database | C# property |
|---|---|
| `tenant_id` | `TenantId` |
| `created_at` | `CreatedAt` |
| `updated_at` | `UpdatedAt` |
| `payment_status_id` | `PaymentStatusId` |
| `pricing_snapshot` | `PricingSnapshot` |

## Key names

Primary keys use `id` unless the schema explicitly states otherwise.
Foreign keys should use the referenced concept name plus `_id`.

Examples:

- `tenant_id`
- `outlet_id`
- `product_id`
- `variant_id`
- `sale_id`
- `order_id`
- `payment_id`

## Business numbers

Use explicit business-number columns for human-facing transaction numbers:

- `sale_number`
- `order_number`
- `return_number`
- `exchange_number`
- `receipt_number`

These are not replacements for UUID primary keys.

## JSONB columns

Use meaningful names for stored snapshots and flexible configuration:

- `pricing_snapshot`
- `rule_payload`
- `raw_payload`
- `payload`
- `metadata`
- `config`
- `setting_value`
- `theme_tokens`

## Documentation file naming

Entity reference files must be module-based and searchable.
Use the pattern:

```text
03-data/entities/<module>-entities.md
```

Do not create a single large `entity-reference.md` file.

## Related files

- [entities/](entities/)
- [ef-core-implementation-notes.md](ef-core-implementation-notes.md)
