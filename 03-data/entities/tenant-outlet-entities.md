---
title: "Tenant and Outlet Entities"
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

# Tenant and Outlet Entities

## Purpose

Documents tenant identity, tenant operating mode, outlet classification, outlet records, and outlet addresses.

## Entities

### `tenants`

- **Primary key:** `id` uuid
- **Foreign keys:** None
- **Important columns:** code, name, status, base_currency, default_timezone, default_locale, mode, created_at, updated_at
- **Key constraints/rules:** `code` unique; status active/suspended/inactive; mode pos_only/ecommerce_only/hybrid.

### `outlet_types`

- **Primary key:** `id` smallint
- **Foreign keys:** None
- **Important columns:** code, name
- **Key constraints/rules:** Reference codes: store, warehouse, dark_store, fulfillment_center.

### `outlets`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, outlet_type_id
- **Important columns:** code, name, timezone, status, created_at, updated_at
- **Key constraints/rules:** Unique `(tenant_id, code)`; status active/inactive.

### `outlet_addresses`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, outlet_id
- **Important columns:** line1, line2, city, state, postal_code, country_code, created_at
- **Key constraints/rules:** Unique `(outlet_id)`; address must belong to same tenant as outlet.

## Module rules

- Every outlet belongs to exactly one tenant.
- Outlet data is used by POS, inventory, fulfillment, reporting, and staff outlet roles.
- Tenant mode controls whether POS, E-Commerce, or hybrid operation is enabled.

## Related files

- [identity-access-entities.md](identity-access-entities.md)
- [inventory-entities.md](inventory-entities.md)
- [pos-sales-entities.md](pos-sales-entities.md)
