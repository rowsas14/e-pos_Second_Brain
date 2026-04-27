---
title: Tenancy Model
folder: 02-architecture
status: draft
owner: architecture-team
last_reviewed: 2026-04-25
tags: [tenancy, tenant-isolation, users, customers, outlets]
source_documents: [updated-brd, schema-design]
---

# Tenancy Model

## Purpose

This file explains the business and data model for tenants, outlets, staff users, platform users, and customers.
Read this before implementing authentication, authorization, configuration, reports, or any tenant-scoped module.

## Core Tenancy Rule

Every operational transaction belongs to exactly one tenant.
Tenant isolation is mandatory across backend, database, frontend, reporting, audit, configuration, and offline sync.

## Tenant Structure

```text
Tenant
├── Outlets
│   ├── store
│   ├── warehouse
│   ├── dark_store
│   └── fulfillment_center
├── Staff Users
│   ├── tenant-level roles
│   └── outlet-level roles
├── Customers
│   └── tenant-specific customer profile and membership
├── Configuration
│   ├── tenant settings
│   ├── feature flags
│   └── UI themes
└── Operations
    ├── POS sales
    ├── E-Commerce orders
    ├── inventory
    ├── payments
    ├── returns / exchanges
    └── reports
```

## Tenant Modes

The tenant record supports operating modes:

| Mode | Meaning |
|---|---|
| `pos_only` | Tenant uses in-store POS operation only. |
| `ecommerce_only` | Tenant uses online selling operation only. |
| `hybrid` | Tenant uses both POS and E-Commerce. |

The architecture must allow a tenant to activate POS, E-Commerce, or both without duplicating catalog and inventory foundations.

## Platform User vs Tenant User

The schema separates platform-side administration from tenant staff.

| User type | Table | Tenant-bound? | Responsibility |
|---|---|---:|---|
| Platform admin | `platform_users` | No | Tenant creation, initial setup, support, subscriptions, feature capability assignment. |
| Tenant staff | `users` | Yes | Tenant operations such as catalog, POS, inventory, reporting, configuration. |
| Customer | `customers` and customer auth tables | Yes | Tenant-specific purchasing and account use. |

Do not merge these identity models.
Do not add platform administrator behavior to tenant staff rows.

## Staff User Model

A staff user belongs to exactly one tenant.
A staff user cannot work across tenants.

Staff access is assigned using:

- `tenant_user_roles` for tenant-level access
- `outlet_user_roles` for outlet-level access
- `roles` scoped as `tenant` or `outlet`
- `role_permissions` for permission mapping

Implementation rule:

```text
user.tenant_id == role.tenant_id == assignment.tenant_id
outlet.tenant_id == assignment.tenant_id
```

If this consistency cannot be proven, reject the operation.

## Customer Model

Customers are tenant-specific records.
The same email, phone, or external provider identity may exist in multiple tenants as separate customer records.

Customer-related entities include:

- `customers`
- `customer_auth_accounts`
- `customer_auth_identities`
- `customer_memberships`
- `customer_addresses`
- OTP verification records

Do not build a global shared customer identity unless a future approved requirement changes this model.

## Outlet Model

Outlets are tenant-owned operating locations.
They may represent stores, warehouses, dark stores, or fulfillment centers.

Important outlet usage:

| Area | Outlet role |
|---|---|
| POS | Selling outlet and till context. |
| Inventory | Stock balance and movement location. |
| E-Commerce | Fulfillment outlet or pickup point. |
| Returns | Original and processing outlet context. |
| Exchanges | Original and exchange outlet context. |
| Reporting | Outlet-level sales, stock, payment, and return summaries. |

## Tenant Configuration Model

Tenant-specific configuration is handled through:

| Data area | Purpose |
|---|---|
| `feature_flags` | Enable/disable tenant, outlet, or user-scoped capabilities. |
| `tenant_settings` | Store scoped setting payloads for tenant, outlet, or channel. |
| `ui_themes` | Tenant-specific UI colors, spacing, typography, and default theme. |

Platform admin assigns feature capability availability.
Tenant admin configures allowed behavior inside the tenant boundary.

## Tenant-Specific Role Configuration

Default roles may exist, but final access must be tenant-configurable.
A customer tenant may need different permissions for cashier, manager, inventory staff, or e-commerce operator based on its operating model.

Read next: [role-permission-capability-model.md](role-permission-capability-model.md).

## Implementation Checklist

Before creating or updating tenant-scoped data:

- [ ] Resolve current tenant context.
- [ ] Verify actor belongs to the tenant or is an authorized platform user for platform actions.
- [ ] Verify all referenced IDs belong to the same tenant.
- [ ] Apply role/permission checks.
- [ ] Apply feature flag or tenant setting checks where required.
- [ ] Write audit logs for sensitive changes.

## Related Files

- [tenancy-architecture.md](tenancy-architecture.md)
- [../03-data/entities/tenant-outlet-entities.md](../03-data/entities/tenant-outlet-entities.md)
- [../03-data/entities/identity-access-entities.md](../03-data/entities/identity-access-entities.md)
- [../03-data/entities/customer-entities.md](../03-data/entities/customer-entities.md)
