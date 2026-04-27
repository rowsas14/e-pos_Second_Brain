---
title: Feature Access API Rules
folder: 04-api
status: draft
owner: solution-architecture
last_reviewed: 2026-04-25
tags: [api, features, rbac, permissions, tenant-configuration]
---

# Feature Access API Rules

## Purpose

This file defines how APIs must enforce feature access for each customer/tenant.
Default roles may start with predefined rights, but final role permissions and feature access must be configurable per tenant.

Read before this file:

- [auth-and-authorization.md](auth-and-authorization.md)
- [tenant-context-api-rules.md](tenant-context-api-rules.md)
- [../02-architecture/role-permission-capability-model.md](../02-architecture/role-permission-capability-model.md)

## Core Model

Feature access has two sides:

1. Platform Admin assigns feature capability availability to a tenant.
2. Tenant-side configuration decides how that approved capability works inside tenant, outlet, user, or channel scope.

RBAC permissions are still required.
Feature access does not replace permissions; it adds another gate.

## Authorization Gate Order

```text
JWT authenticated?
  -> tenant context valid?
  -> user/customer/platform identity valid?
  -> required role/permission present?
  -> feature assigned/enabled for tenant context?
  -> endpoint use case allowed?
```

## Feature Access Scopes

The schema supports feature flags by tenant and optional scope.

| Scope | API meaning |
|---|---|
| Tenant | Feature enabled for the tenant. |
| Outlet | Feature enabled or configured for one outlet. |
| User | Feature enabled or restricted for one user. |
| Channel | Tenant settings may apply differently for POS or E-Commerce. |

`tenant_settings` also supports tenant, outlet, and channel configuration.

## API Enforcement Examples

| Feature | Required API checks |
|---|---|
| Offline POS billing | Tenant has offline feature; outlet/till/session valid; offline-safe payment mode allowed. |
| Split payment | Tenant feature enabled; cashier has permission; payment allocation valid. |
| AI onboarding | Tenant has AI onboarding capability; user has import/review/commit permission. |
| Multi-outlet inventory transfer | Tenant has multi-store/branch feature; source and destination outlets belong to tenant. |
| Discount approval | Feature allowed; requester/approver permissions valid; audit required. |
| Custom invoice/receipt design | Settings/config feature enabled; tenant admin permission required. |

## Platform Admin APIs

Platform Admin may assign or remove feature capabilities for a tenant.

Example route style:

```text
PUT /api/v1/platform/tenants/{tenantId}/feature-capabilities
```

This operation must not directly bypass tenant configuration rules.
It changes what the tenant is allowed to configure.

## Tenant Admin APIs

Tenant Admin may configure features that are available to the tenant.

Example route style:

```text
PUT /api/v1/tenant/roles/{roleId}/permissions
PUT /api/v1/tenant/settings/{settingKey}
PUT /api/v1/tenant/feature-flags/{flagKey}
```

Tenant Admin must not enable a feature that Platform Admin has not assigned to the tenant.

## Default Role Rule

Default roles are starting templates only.
Do not hard-code final access as:

```text
Cashier always can X
Manager always can Y
Tenant Admin always can Z
```

Instead, API authorization must evaluate the tenant-specific role/permission mapping.

## API Response for Disabled Feature

Use [error-contract.md](error-contract.md):

```json
{
  "code": "FEATURE_NOT_ENABLED",
  "message": "This feature is not enabled for the current tenant context."
}
```

For cashier-facing POS screens, the frontend should display a simple operational message instead of technical details.

## Frontend Alignment

The frontend should request effective permissions/features after login or tenant/outlet selection.
Zustand can hold current session/UI state, while TanStack Query can fetch server-authoritative feature configuration.

Do not let frontend-only checks replace backend API enforcement.

## Audit Requirements

Audit these feature-related actions:

- platform assignment/removal of tenant feature capability
- tenant role permission changes
- feature flag changes
- tenant settings changes
- offline conflict policy changes
- receipt/theme/workflow configuration changes

## Checklist

- [ ] Does the endpoint require both permission and feature access?
- [ ] Is feature access evaluated inside tenant context?
- [ ] Can Platform Admin assign capability without becoming tenant staff?
- [ ] Can Tenant Admin configure only assigned features?
- [ ] Are default roles treated as templates, not fixed behavior?
- [ ] Are feature configuration changes audited?
