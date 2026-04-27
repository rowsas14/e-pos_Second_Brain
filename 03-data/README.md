---
title: "03 Data README"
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
  - "data"
  - "readme"
  - "schema"
---

# 03 Data

## Purpose

This folder documents the data model used by the Unified E-POS + E-Commerce multi-tenant SaaS platform.
It converts the uploaded schema design into searchable implementation notes for developers, architects, QA, and AI coding assistants.

## Source of truth

Use these uploaded documents as the authority for this folder:

1. Updated BRD / Scope Document
2. Schema Design Document
3. Backend Architecture Document
4. Frontend Architecture Document

Do not add new tables, modules, or persistence rules here unless the source documents are updated.

## What this folder covers

| Area | File |
|---|---|
| System data model overview | [database-overview.md](database-overview.md) |
| Schema rules | [schema-principles.md](schema-principles.md) |
| Tenant consistency | [tenant-consistency-rules.md](tenant-consistency-rules.md) |
| Entity relationships | [entity-relationship-map.md](entity-relationship-map.md) |
| EF Core implementation | [ef-core-implementation-notes.md](ef-core-implementation-notes.md) |
| Indexing | [indexing-strategy.md](indexing-strategy.md) |
| Offline POS data | [offline-sync-data-model.md](offline-sync-data-model.md) |
| Enum/reference data | [enum-and-reference-data-policy.md](enum-and-reference-data-policy.md) |
| Migrations | [migration-strategy.md](migration-strategy.md) |
| Seed data | [seed-data-strategy.md](seed-data-strategy.md) |
| Entity references | [entities/](entities/) |

## Entity reference files

The old generic entity reference style is intentionally removed.
Use module-wise entity files instead:

- [platform-admin-entities.md](entities/platform-admin-entities.md)
- [tenant-outlet-entities.md](entities/tenant-outlet-entities.md)
- [identity-access-entities.md](entities/identity-access-entities.md)
- [product-catalog-entities.md](entities/product-catalog-entities.md)
- [inventory-entities.md](entities/inventory-entities.md)
- [customer-entities.md](entities/customer-entities.md)
- [pos-sales-entities.md](entities/pos-sales-entities.md)
- [ecommerce-entities.md](entities/ecommerce-entities.md)
- [discounts-coupons-entities.md](entities/discounts-coupons-entities.md)
- [payments-entities.md](entities/payments-entities.md)
- [returns-exchanges-entities.md](entities/returns-exchanges-entities.md)
- [logistics-entities.md](entities/logistics-entities.md)
- [tax-receipt-audit-configuration-entities.md](entities/tax-receipt-audit-configuration-entities.md)

## Mandatory project data rules

- Tenant isolation is mandatory.
- Platform admin users and tenant staff users must be stored separately.
- Tenant staff users belong to exactly one tenant.
- Customer records are tenant-specific.
- Feature access is platform-admin assigned and tenant-configurable.
- Default roles may have default rights, but final role permissions and feature access are configurable per tenant.
- Product selling, stock, cart, sale, and order flows operate at `variant_id` level.
- Inventory movements are the authoritative ledger.
- Inventory balances are projection data.
- POS sales are sale-only documents; returns and exchanges are separate business documents.
- Payments support sale, order, refund, and exchange-difference flows.
- Sensitive actions require audit visibility.

## How to use this folder before implementation

1. Read [database-overview.md](database-overview.md).
2. Read [tenant-consistency-rules.md](tenant-consistency-rules.md) before designing queries or APIs.
3. Read the related file under [entities/](entities/) for the module being implemented.
4. Read [ef-core-implementation-notes.md](ef-core-implementation-notes.md) before creating EF Core mappings.
5. Read [indexing-strategy.md](indexing-strategy.md) before adding migration indexes.
6. For POS offline work, read [offline-sync-data-model.md](offline-sync-data-model.md).

## Do not do

- Do not create one huge `entity-reference.md` file.
- Do not merge platform users with tenant staff users.
- Do not model returns or exchanges as negative sales.
- Do not store stock movement quantities as negative values.
- Do not implement feature permissions as fixed global role behavior.
