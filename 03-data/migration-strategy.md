---
title: "Migration Strategy"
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
  - "migrations"
  - "ef-core"
  - "postgresql"
---

# Migration Strategy

## Purpose

This file guides how the logical schema should be converted into EF Core migrations.
It is focused on implementation safety for a multi-tenant commerce database.

## Migration principles

- Migrations must preserve tenant isolation.
- Add tenant-scoped unique constraints where the schema requires tenant uniqueness.
- Add indexes for tenant-scoped lookup patterns.
- Add check constraints for stable status and type values where practical.
- Avoid destructive migrations without backup and rollout planning.
- Do not invent tables outside the source schema without an approved documentation update.

## Recommended migration order

1. Platform administration
2. Core tenant and outlet tables
3. Identity and access tables
4. Catalog and pricing tables
5. Inventory tables
6. Customer tables
7. POS sales tables
8. E-Commerce cart/order tables
9. Discounts and coupons
10. Payments and refunds
11. Returns and exchanges
12. Logistics
13. Tax, receipts, audit, feature flags, themes, and settings

## Why this order matters

Many later tables depend on earlier tenant, user, customer, product, variant, outlet, and reference tables.
Creating migrations in dependency order reduces temporary nullable workarounds and broken foreign keys.

## EF Core migration checklist

- [ ] Table has correct primary key type.
- [ ] Tenant-owned table has `tenant_id` where required.
- [ ] Foreign keys match schema relationships.
- [ ] Same-tenant relationships are validated in service layer and constrained where practical.
- [ ] Unique constraints match tenant/outlet/channel scope.
- [ ] Decimal precision matches money and quantity fields.
- [ ] JSONB fields use PostgreSQL `jsonb`.
- [ ] `citext` is enabled before using case-insensitive email columns.
- [ ] Timestamps use timezone-aware PostgreSQL type where required.
- [ ] Seed data is separated from environment-specific tenant demo data.

## Special migration notes

| Area | Note |
|---|---|
| `citext` | Enable PostgreSQL extension before using `citext` columns. |
| Money | Use `numeric(12,2)` for money columns from schema. |
| Quantities | Use `numeric(14,3)` for stock and sale quantities. |
| Audit | `audit_logs.id` uses `bigserial` in the schema. |
| JSONB | Use `jsonb` for snapshots, settings, payloads, and metadata. |
| Partial uniqueness | PostgreSQL partial indexes are needed for nullable unique rules. |

## Related files

- [ef-core-implementation-notes.md](ef-core-implementation-notes.md)
- [indexing-strategy.md](indexing-strategy.md)
- [schema-principles.md](schema-principles.md)
- [entities/](entities/)
