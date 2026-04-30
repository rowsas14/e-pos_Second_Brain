---
title: Role, Permission, and Feature Capability Model
folder: 02-architecture
status: active
owner: architecture-team
last_reviewed: 2026-04-30
tags: [rbac, permissions, feature-flags, tenant-configuration, permission-matrix]
source_documents:
  - Unified_Commerce_Scope_V1.docx
  - Unified_Commerce_Database_Design_final_V2.docx
---

# Role, Permission, and Feature Capability Model

## Purpose

This file explains how user rights, role permissions, and feature access work in the Unified E-POS + E-Commerce system.
Read this before implementing RBAC, feature flags, tenant settings, route guards, or backend authorization.

## Core Rule

Default roles may have predefined rights, but final access must be configurable per customer/tenant.
Do not hard-code cashier, manager, tenant admin, or e-commerce staff permissions as permanent global behavior.

## Access Model Layers

```text
Platform Feature Capability Assignment (platform_features + tenant_feature_entitlements)
      ↓
Tenant Feature Configuration (feature_flags)
      ↓
Tenant / Outlet Role Definition (roles)
      ↓
Role Permission Mapping (role_permissions)
      ↓
Role Feature Assignment (role_feature_assignments)
      ↓
User Role Assignment (tenant_user_roles / outlet_user_roles)
      ↓
Backend Authorization + Frontend Guards
```

## Responsibility Split

| Actor | Can Do |
|---|---|
| Platform Admin | Assign available feature capabilities to tenant via `tenant_feature_entitlements`; manage tenant lifecycle and subscription scope. |
| Tenant Admin | Configure approved features inside tenant, outlet, channel, or user scope. |
| Store Manager | Operate within assigned tenant/outlet permissions. Approve discounts, cash movements, voids, stock adjustments. |
| Cashier | Run POS flows allowed by assigned permissions. Cash drawer operations. |
| Inventory Staff | Manage stock adjustments, transfers, stocktakes, purchase receipts. |
| E-Commerce Staff | Manage online orders, fulfillment, product listing readiness. |

## Data Model Anchors

| Schema Area | Purpose |
|---|---|
| `roles` | Tenant-owned role definitions with `tenant` or `outlet` scope. |
| `permissions` | System-defined permission catalog by module. |
| `role_permissions` | Which permissions are attached to a role. |
| `tenant_user_roles` | Tenant-level role assignment. |
| `outlet_user_roles` | Outlet-level staff role assignment. |
| `platform_features` | System-defined feature capability catalog. |
| `tenant_feature_entitlements` | Which platform features a tenant has been granted. |
| `role_feature_assignments` | Which roles can access a specific platform feature within a tenant. |
| `feature_flags` | Tenant/outlet/user-scoped feature enablement and configuration. |
| `tenant_settings` | Tenant/outlet/channel-scoped behavior settings. |

## Default Permission Matrix

This matrix defines Phase 1 default role permissions. Tenants can modify these defaults.

| Permission | Platform Admin | Tenant Admin | Manager | Cashier | Inventory Staff | E-Commerce Staff |
|---|---|---|---|---|---|---|
| Catalog: create/edit product | — | ✓ | — | — | — | — |
| Catalog: manage images | — | ✓ | — | — | — | — |
| POS: open till session | — | ✓ | ✓ | ✓ | — | — |
| POS: complete sale | — | ✓ | ✓ | ✓ | — | — |
| POS: hold/recall sale | — | ✓ | ✓ | ✓ | — | — |
| POS: void/cancel sale | — | ✓ | ✓ | — | — | — |
| POS: price override | — | ✓ | ✓ | — | — | — |
| POS: reprint receipt | — | ✓ | ✓ | ✓ (own) | — | — |
| POS: cash movement | — | ✓ | ✓ | ✓ | — | — |
| Discount: request | — | ✓ | ✓ | ✓ | — | — |
| Discount: approve | — | ✓ | ✓ | — | — | — |
| Returns: initiate | — | ✓ | ✓ | ✓ | — | — |
| Returns: approve exception | — | ✓ | ✓ | — | — | — |
| Returns: process refund | — | ✓ | ✓ | — | — | — |
| Inventory: adjust stock | — | ✓ | ✓ | — | ✓ | — |
| Inventory: transfer stock | — | ✓ | ✓ | — | ✓ | — |
| Inventory: post stocktake | — | ✓ | ✓ | — | ✓ | — |
| Loyalty: manual adjust | — | ✓ | ✓ | — | — | — |
| Orders: cancel order | — | ✓ | ✓ | — | — | ✓ |
| Orders: process fulfillment | — | ✓ | ✓ | — | — | ✓ |
| Reporting: view sales | — | ✓ | ✓ | — | — | — |
| Reporting: view stock | — | ✓ | ✓ | — | ✓ | — |
| Settings: manage feature flags | — | ✓ | — | — | — | — |
| Settings: manage theme | — | ✓ | — | — | — | — |
| Platform: onboard tenant | ✓ | — | — | — | — | — |

## Role Scopes

| Scope | Meaning | Example |
|---|---|---|
| `tenant` | Applies across the tenant. | Tenant Admin, Catalog Admin, Reporting Viewer. |
| `outlet` | Applies only inside a specific outlet. | Cashier, Store Manager, Inventory Staff. |

Tenant-side roles must not use platform scope.
Platform administration uses separate `platform_users`.

## Feature Access vs Permission vs Setting

| Concept | Question Answered |
|---|---|
| Platform feature entitlement | Is this tenant allowed to use this feature at all? |
| Feature flag/config | Is this feature enabled for this tenant/outlet/user/channel? |
| Permission | Is this user allowed to perform this action? |
| Tenant setting | How does an enabled feature behave? |

All four layers may affect the frontend, but backend must still enforce sensitive actions.

## Backend Enforcement

Use-case check order for every request:

1. Authenticate user.
2. Resolve tenant and outlet context.
3. Confirm platform feature entitlement.
4. Confirm feature flag/configuration is enabled.
5. Confirm user has required permission.
6. Validate same-tenant references.
7. Execute use case.
8. Audit sensitive action.

Do not rely on frontend route guards as the only protection.

## Frontend Enforcement

- `RoleGuard` protects pages/routes.
- Feature flags hide unavailable modules/actions.
- POS action buttons are disabled or hidden when permission is missing.
- Dangerous operations show clear states, not silent failures.
- Offline POS must not allow unavailable network-dependent features.

## POS-Specific Access Notes

Actions requiring explicit permission in POS:

- open/close till session
- apply manual discount / approve discount
- void/cancel sale
- price override
- process return / approve exception / process refund
- perform cash movement
- reprint receipt
- resolve offline sync conflict
- manual loyalty point adjustment

## Implementation Checklist

- [ ] Do not hard-code final role behavior globally.
- [ ] Store roles per tenant.
- [ ] Keep platform users separate from tenant users.
- [ ] Validate role assignment scope: tenant role vs outlet role.
- [ ] Enforce platform feature entitlement before feature flag check.
- [ ] Enforce feature + permission on backend.
- [ ] Reflect feature + permission in frontend UI.
- [ ] Audit role, permission, feature, and sensitive workflow changes.

## Related Files

- [tenancy-model.md](tenancy-model.md)
- [../03-data/entities/identity-access-entities.md](../03-data/entities/identity-access-entities.md)
- [../07-modules/settings-configuration/features/feature-flags/feature-spec.md](../07-modules/settings-configuration/features/feature-flags/feature-spec.md)
- [../07-modules/identity-access/features/otp-verification/feature-spec.md](../07-modules/identity-access/features/otp-verification/feature-spec.md)
