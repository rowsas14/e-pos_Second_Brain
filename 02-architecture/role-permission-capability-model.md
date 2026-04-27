---
title: Role, Permission, and Feature Capability Model
folder: 02-architecture
status: draft
owner: architecture-team
last_reviewed: 2026-04-25
tags: [rbac, permissions, feature-flags, tenant-configuration]
source_documents: [updated-brd, schema-design]
---

# Role, Permission, and Feature Capability Model

## Purpose

This file explains how user rights, role permissions, and feature access should work in the Unified E-POS + E-Commerce system.
Read this before implementing RBAC, feature flags, tenant settings, route guards, or backend authorization.

## Core Rule

Default roles may have predefined rights, but final access must be configurable per customer/tenant.
Do not hard-code cashier, manager, tenant admin, or e-commerce staff permissions as permanent global behavior.

## Access Model Layers

```text
Platform Feature Capability Assignment
      ↓
Tenant Feature Configuration
      ↓
Tenant / Outlet Role Definition
      ↓
Role Permission Mapping
      ↓
User Role Assignment
      ↓
Backend Authorization + Frontend Guards
```

## Responsibility Split

| Actor | Can do |
|---|---|
| Platform Admin | Assign available feature capabilities to customer/tenant; manage tenant lifecycle and subscription scope. |
| Tenant Admin | Configure approved features inside tenant, outlet, channel, or user scope. |
| Manager | Operate within assigned tenant/outlet permissions. |
| Cashier | Run POS flows allowed by assigned permissions. |
| E-Commerce Staff | Manage online orders and fulfillment flows when assigned. |

The platform controls capability availability.
The tenant controls business usage inside its allowed boundary.

## Data Model Anchors

| Schema area | Purpose |
|---|---|
| `roles` | Tenant-owned role definitions with `tenant` or `outlet` scope. |
| `permissions` | System-defined permission catalog by module. |
| `role_permissions` | Which permissions are attached to a role. |
| `tenant_user_roles` | Tenant-level role assignment. |
| `outlet_user_roles` | Outlet-level staff role assignment. |
| `feature_flags` | Tenant/outlet/user scoped feature enablement and configuration. |
| `tenant_settings` | Tenant/outlet/channel scoped behavior settings. |

Read: [../03-data/entities/identity-access-entities.md](../03-data/entities/identity-access-entities.md) and [../03-data/entities/tax-receipt-audit-configuration-entities.md](../03-data/entities/tax-receipt-audit-configuration-entities.md).

## Role Scopes

| Scope | Meaning | Example use |
|---|---|---|
| `tenant` | Applies across the tenant. | Tenant Admin, Catalog Admin, Reporting Viewer. |
| `outlet` | Applies only inside a specific outlet. | Cashier, Store Manager, Inventory Staff. |

Tenant-side roles must not use platform scope.
Platform administration uses separate `platform_users`.

## Permission Examples

Permission codes should be granular enough to protect sensitive operations.

| Area | Example permission intent |
|---|---|
| Catalog | create product, update product, manage product images. |
| POS | open till, complete sale, hold sale, recall sale. |
| Discounts | request discount, approve discount, apply coupon. |
| Returns | initiate return, approve exception, process refund. |
| Inventory | adjust stock, transfer stock, post stocktake. |
| Settings | manage theme, manage feature flag, manage tenant setting. |
| Reporting | view sales report, view payment report, view stock report. |

Use the final permission code style defined in the API/backend documentation when those folders are built.

## Feature Access vs Permission

Feature access and permission are related but not identical.

| Concept | Question answered |
|---|---|
| Feature capability | Is this tenant allowed to use this feature at all? |
| Feature flag/config | Is this feature enabled for this tenant/outlet/user/channel? |
| Permission | Is this user allowed to perform this action? |

Example:

```text
Split Payment feature assigned to Tenant A by Platform Admin
      ↓
Tenant Admin enables split payment for Outlet 01
      ↓
Cashier role has permission to accept split payment
      ↓
Cashier can use split payment in POS
```

If any layer fails, the action should be blocked.

## Backend Enforcement

Backend must enforce access before changing data.

Use-case check order:

1. Authenticate user.
2. Resolve tenant and outlet context.
3. Confirm feature capability/configuration is available.
4. Confirm user has required permission.
5. Validate same-tenant references.
6. Execute use case.
7. Audit sensitive action.

Do not rely on frontend route guards as the only protection.

## Frontend Enforcement

Frontend should reflect the backend access model:

- `RoleGuard` protects pages/routes.
- Feature flags hide unavailable modules/actions.
- POS action buttons should be disabled or hidden when permission is missing.
- Dangerous operations should show clear states, not silent failures.
- Offline POS must not allow unavailable network-dependent features.

Read: [frontend-architecture.md](frontend-architecture.md).

## POS-Specific Access Notes

POS must be fast, but sensitive actions still need access control.

Actions likely requiring explicit permission:

- open/close till session
- apply manual discount
- approve discount
- void/suspend sale
- process return
- process exchange
- issue refund
- perform cash movement
- resolve offline conflict

## Implementation Checklist

- [ ] Do not hard-code final role behavior globally.
- [ ] Store roles per tenant.
- [ ] Keep platform users separate from tenant users.
- [ ] Validate role assignment scope: tenant role vs outlet role.
- [ ] Enforce feature + permission on backend.
- [ ] Reflect feature + permission in frontend UI.
- [ ] Audit role, permission, feature, and sensitive workflow changes.

## Related Files

- [tenancy-model.md](tenancy-model.md)
- [tenancy-architecture.md](tenancy-architecture.md)
- [../03-data/entities/identity-access-entities.md](../03-data/entities/identity-access-entities.md)
- [../07-modules/settings-configuration/features/feature-flags/feature-spec.md](../07-modules/settings-configuration/features/feature-flags/feature-spec.md)
