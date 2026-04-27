---
project: Unified E-POS + E-Commerce
folder: 05-backend
stack: .NET Web API, Clean Architecture, PostgreSQL, EF Core
status: draft
source: Uploaded BRD, schema design, backend architecture, frontend architecture
last_reviewed: 2026-04-26
---
title: Feature Access Handling
tags: [backend, feature-access, rbac, permissions, tenant-configuration]

# Feature Access Handling

## Purpose

This file defines how backend services enforce feature access and tenant-specific permissions.

Read with [authentication-authorization.md](authentication-authorization.md), [../02-architecture/role-permission-capability-model.md](../02-architecture/role-permission-capability-model.md), and [../04-api/feature-access-api-rules.md](../04-api/feature-access-api-rules.md).

## Core Rule

Feature access is not fixed by default role names.

Default roles may have initial rights, but Platform Admin must be able to configure rights and feature permissions per tenant/customer.

## Access Model

```text
Platform Admin assigns feature capability
        +
Tenant configures feature behavior/scope
        +
Role permission allows user action
        +
Backend enforces final access
```

## Access Data Concepts

| Concept | Purpose |
|---|---|
| Permission | Granular action such as `sales.complete` |
| Role | Tenant/outlet scoped permission group |
| Role permission | Links role to permission |
| User role | Assigns user to role in tenant/outlet scope |
| Feature flag | Enables/configures feature by tenant/outlet/user |
| Tenant setting | Controls workflow behavior |

## Backend Access Decision

Protected workflows must check:

1. Authenticated actor.
2. Tenant status.
3. User status.
4. Role assignment.
5. Required permission.
6. Feature capability assigned to tenant.
7. Feature flag enabled for target scope.
8. Tenant setting/workflow rule.
9. Outlet/channel/user scope.

## Example: POS Billing

Required checks:

| Check | Example |
|---|---|
| Permission | `sales.create`, `sales.complete` |
| Feature | POS billing enabled |
| Outlet | User assigned to outlet |
| Till | Till session open |
| Setting | Offline-safe payment mode allowed if offline |

## Example: Split Payment

Backend must check:

- Tenant has split payment capability.
- Feature flag/config enables split payment.
- User has payment permission.
- Payment allocations do not exceed captured amount.

## Example: Return Processing

Backend must check:

- Return feature assigned to tenant.
- User has return permission.
- Return policy allows action.
- Source sale/order is valid.
- Refund permission exists if refund is processed.

## Example: AI Product Onboarding

Backend must check:

- AI onboarding feature assigned.
- User has import/review/confirm permission.
- Imported data is tenant-scoped.
- Deduplication decision is audit-visible.

## Feature Flag Scope

| Scope | Target |
|---|---|
| tenant | Tenant-wide |
| outlet | Outlet-specific |
| user | User-specific |

A feature flag must populate the correct target for its scope.

## Implementation Contract

Create an Application-level abstraction similar to:

```csharp
public interface IFeatureAccessChecker
{
    Task EnsureAllowedAsync(
        Guid tenantId,
        Guid userId,
        string permissionCode,
        string featureKey,
        FeatureAccessContext context,
        CancellationToken cancellationToken);
}
```

## Do Not Hard-Code Role Names

Avoid:

```text
if user.Role == "Manager" allow refund
```

Use:

```text
permission: refunds.create
feature: refunds
scope/config: enabled
```

## Audit Requirements

Audit changes to:

- Role permissions.
- User role assignments.
- Feature flags.
- Tenant settings.
- Feature capability assignment.
- Sensitive rejected access attempts.

## Cache Rules

Permission/feature checks may be cached carefully.

Invalidate when role permissions, user roles, feature flags, tenant settings, or tenant status changes.

## Related Files

- [authentication-authorization.md](authentication-authorization.md)
- [validation-rules.md](validation-rules.md)
- [../03-data/entities/identity-access-entities.md](../03-data/entities/identity-access-entities.md)
