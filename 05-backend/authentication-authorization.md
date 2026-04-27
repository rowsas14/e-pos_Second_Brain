---
project: Unified E-POS + E-Commerce
folder: 05-backend
stack: .NET Web API, Clean Architecture, PostgreSQL, EF Core
status: draft
source: Uploaded BRD, schema design, backend architecture, frontend architecture
last_reviewed: 2026-04-26
---
title: Authentication and Authorization
tags: [backend, jwt, rbac, authorization, tenant-access]

# Authentication and Authorization

## Purpose

This file explains backend JWT authentication and RBAC authorization rules.

Read with [feature-access-handling.md](feature-access-handling.md) and [../04-api/auth-and-authorization.md](../04-api/auth-and-authorization.md).

## Authentication Model

The backend uses JWT authentication.

JWT or server-resolved context must identify:

| Context | Required value |
|---|---|
| Actor type | platform admin, tenant staff, customer, system/device |
| Subject ID | user/customer/platform user |
| Tenant ID | for tenant staff/customer flows |
| Outlet ID | where POS/outlet session requires it |
| Session/device | where POS/offline sync requires it |

Do not rely only on token claims for final access when permissions and feature access are configurable.

## Identity Separation

```text
platform_users != users != customers
```

Platform admin:

- Creates tenants.
- Activates/suspends tenants.
- Assigns feature capabilities.
- Performs controlled support actions.

Tenant staff user:

- Belongs to exactly one tenant.
- Uses tenant/outlet roles.
- Cannot work across tenants.

Customer:

- Belongs to tenant-specific customer record.
- Same email may exist in different tenants.
- Membership is tenant-specific.

## Authorization Model

Authorization combines:

```text
Authenticated actor
+ tenant context
+ role assignment
+ permission
+ feature capability
+ tenant-side feature config
+ outlet/channel/user scope
```

Role name alone is not enough.

## RBAC Components

| Component | Purpose |
|---|---|
| `roles` | Tenant/outlet role definitions |
| `permissions` | System permission definitions |
| `role_permissions` | Role-to-permission mapping |
| `tenant_user_roles` | Tenant-level role assignment |
| `outlet_user_roles` | Outlet-level role assignment |
| `feature_flags` | Tenant/outlet/user feature enablement |

## Default Role Rule

Default roles are starting templates only.

The Platform Admin must be able to change default rights, add/remove permissions, and configure feature access per tenant/customer.

## Authorization Flow

```text
1. Authenticate JWT
2. Resolve actor type
3. Resolve tenant context
4. Resolve outlet/channel context
5. Load active roles and permissions
6. Check required permission
7. Check feature capability assigned to tenant
8. Check tenant-side feature flag/config
9. Allow or reject
```

## API Boundary Examples

| API area | Actor |
|---|---|
| Create tenant | Platform admin |
| Configure tenant theme | Tenant admin if allowed |
| Open till session | Tenant staff with outlet access |
| Complete sale | Cashier/manager with permission |
| Approve discount | Configured authorized role |
| Configure feature capability | Platform admin |
| Update own cart | Tenant-specific customer |

## Tenant Context Rules

Tenant-scoped APIs must not trust arbitrary request-body tenant IDs.

Trusted sources:

- Authenticated tenant claim.
- Server-resolved tenant context.
- Platform-admin route tenant only for platform admin APIs.
- Device/session binding for offline sync.

## Sensitive Actions

Always enforce authorization for:

- Discounts and approvals.
- Refunds.
- Returns and exchanges.
- Stock adjustments.
- Offline conflict resolution.
- Feature configuration.
- Tenant settings/theme changes.
- Payment allocation.
- AI onboarding import confirmation.

## Failure Responses

| Case | Status |
|---|---:|
| Missing/invalid token | 401 |
| Missing permission | 403 |
| Feature not assigned/enabled | 403 |
| Record outside tenant | 404 or 403 |
| Tenant suspended | 403 |

## Related Files

- [feature-access-handling.md](feature-access-handling.md)
- [validation-rules.md](validation-rules.md)
- [../04-api/tenant-context-api-rules.md](../04-api/tenant-context-api-rules.md)
