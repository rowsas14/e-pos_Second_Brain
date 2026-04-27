---
title: "Tenant Consistency Rules"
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
  - "tenant"
  - "security"
  - "data"
---

# Tenant Consistency Rules

## Purpose

This file defines the data consistency rules required to protect tenant boundaries.
Use it before implementing repositories, EF Core queries, services, authorization checks, or background sync jobs.

## Non-negotiable rule

Every tenant-owned business operation must resolve to exactly one tenant.
No tenant operation may read, write, assign, price, sell, refund, report, or configure data from another tenant.

## Identity separation

| Identity type | Table | Rule |
|---|---|---|
| Platform admin | `platform_users` | Used for tenant creation, setup, internal support, and emergency overrides. |
| Tenant staff | `users` | Belongs to exactly one tenant through `tenant_id`. |
| Customer | `customers` | Belongs to one tenant; same email can exist in another tenant. |

Do not add `is_platform_admin` to tenant staff users.
Do not let a tenant staff user operate under multiple tenants.

## Role and permission consistency

| Area | Rule |
|---|---|
| Roles | Roles are tenant-owned and scoped to `tenant` or `outlet`. |
| Permissions | Permission definitions are system-level permission codes. |
| Role permissions | Role-to-permission mapping must be tenant-safe through the owning role. |
| Tenant role assignment | Assigned role must have `scope = tenant`. |
| Outlet role assignment | Assigned role must have `scope = outlet`. |
| Feature access | Platform admin assigns capability; tenant configures allowed behavior in tenant scope. |

## Write-flow checks

Before saving any record with foreign keys, validate tenant consistency.

```text
request tenant_id
    ↓
load parent / referenced entities
    ↓
check all tenant_id values match request tenant_id
    ↓
check permission and feature access
    ↓
commit transaction
```

## Required examples

| Action | Must check |
|---|---|
| Create product | category, brand, tax class, return policy are valid for tenant or reference data. |
| Create variant | product belongs to same tenant. |
| Add inventory balance | outlet and variant belong to same tenant. |
| Create POS sale | outlet, till session, customer, variants, payments belong to same tenant. |
| Create E-Commerce order | customer, cart, items, payment, fulfillment outlet belong to same tenant. |
| Process return | source sale/order, return outlet, reason code, refund belong to same tenant. |
| Apply feature flag | target outlet/user belongs to same tenant. |

## Query filtering rule

All tenant-owned repository queries must include tenant scope unless the query is platform-only and intentionally cross-tenant.

Bad:

```csharp
_products.FirstAsync(p => p.Id == productId)
```

Required pattern:

```csharp
_products.FirstAsync(p => p.Id == productId && p.TenantId == tenantId)
```

## Reporting rule

Reports must be tenant-scoped first, then optionally filtered by outlet, channel, staff user, date range, payment method, or document type.
Never build reports that aggregate tenant-owned data across tenants for tenant-facing users.

## Related files

- [entities/identity-access-entities.md](entities/identity-access-entities.md)
- [entities/tenant-outlet-entities.md](entities/tenant-outlet-entities.md)
- [entities/tax-receipt-audit-configuration-entities.md](entities/tax-receipt-audit-configuration-entities.md)
- [../02-architecture/tenancy-model.md](../02-architecture/tenancy-model.md)
- [../02-architecture/role-permission-capability-model.md](../02-architecture/role-permission-capability-model.md)
