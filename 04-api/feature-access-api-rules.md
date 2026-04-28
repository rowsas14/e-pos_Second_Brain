---
title: "Feature Access API Rules"
folder: "04-api/"
document_type: "api-guide"
status: "active"
owner: "backend-team"
last_reviewed: "2026-04-27"
tags:
  - api
  - feature-access
  - rbac
  - tenant-configuration
  - caching
---

# Feature Access API Rules

## Purpose

This file explains how backend APIs must enforce feature access for the Unified E-POS + E-Commerce platform.

Frontend may hide unavailable actions, but backend authorization and feature checks are the final authority.

---

## Related Documents

| Document | Why to Read |
|---|---|
| [Auth and Authorization](./auth-and-authorization.md) | Understand JWT and RBAC. |
| [Tenant Context API Rules](./tenant-context-api-rules.md) | Understand tenant context. |
| [Role Permission Capability Model](../02-architecture/role-permission-capability-model.md) | Understand configurable access. |
| [Backend Caching Strategy](../05-backend/caching-strategy.md) | Understand permission/feature cache rules. |

---

## Access Model

Feature access combines:

```text
Authenticated user
  ↓
Tenant context
  ↓
Role permissions
  ↓
Platform-assigned feature capability
  ↓
Tenant-side feature configuration
  ↓
API action allowed or rejected
```

Default roles may exist, but they are not fixed forever.

Platform Admin can configure role rights and feature permissions per customer/tenant.

---

## Backend Enforcement Rule

Every protected API action must check:

- JWT authentication,
- tenant context,
- role permission,
- feature access,
- outlet/channel/user scope where applicable,
- business rule validation.

Frontend hiding is not enough.

---

## Permission Examples

Use permission codes that match module/action style.

Examples:

```text
catalog.product.create
catalog.product.update
catalog.variant.manage
pos.sale.create
pos.discount.request
payments.refund.create
returns.approve
settings.theme.update
```

Permission names must be stable and searchable.

---

## Feature Flag / Capability Examples

Feature keys should represent tenant-configurable capability.

Examples:

```text
catalog.product_image_upload
pos.offline_billing
pos.split_payment
returns.exchange_processing
settings.tenant_theme
ai.product_onboarding
```

---

## Scope Rules

Feature access may depend on:

| Scope | Example |
|---|---|
| Tenant | Feature enabled for whole tenant. |
| Outlet | Feature enabled for selected store/outlet. |
| User | Feature enabled for selected staff user. |
| Channel | Feature enabled for POS or E-Commerce channel. |

Scope must match the feature behavior.

---

## Caching Feature Access

Feature access and role permission lookup may be cached because they are read-heavy.

Good cache keys:

```text
tenant:{tenantId}:feature-flags:user:{userId}
tenant:{tenantId}:permissions:user:{userId}
tenant:{tenantId}:features:outlet:{outletId}
tenant:{tenantId}:features:channel:{channel}
```

Rules:

- Cache key must include tenant id.
- User-specific permission cache must include user id.
- Outlet/channel-specific access must include outlet/channel.
- Invalidate cache when role permissions change.
- Invalidate cache when feature flags change.
- Backend checks must still run before protected action.

---

## Error Behaviour

| Case | API Response |
|---|---|
| Not authenticated | Unauthorized |
| Authenticated but missing permission | Forbidden |
| Feature disabled for tenant | Feature not enabled |
| Feature disabled for outlet/channel/user | Feature not enabled for scope |
| Tenant mismatch | Forbidden or not found |

Do not expose other tenant data in error messages.

---

## Checklist

- [ ] API checks JWT.
- [ ] API checks tenant context.
- [ ] API checks role permission.
- [ ] API checks feature capability/configuration.
- [ ] Scope is respected.
- [ ] Frontend hiding is not treated as authorization.
- [ ] Permission/feature cache uses tenant-safe key if caching is used.
- [ ] Cache invalidation exists after permission/feature changes.
