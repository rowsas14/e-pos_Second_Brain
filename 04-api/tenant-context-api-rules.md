---
title: "Tenant Context API Rules"
folder: "04-api/"
document_type: "api-guide"
status: "active"
owner: "backend-team"
last_reviewed: "2026-04-27"
tags:
  - api
  - tenant-context
  - multi-tenant
  - caching
---

# Tenant Context API Rules

## Purpose

This file explains how APIs must handle tenant context in the Unified E-POS + E-Commerce platform.

Tenant isolation is mandatory. Every tenant-scoped API must resolve and enforce tenant context safely.

---

## Related Documents

| Document | Why to Read |
|---|---|
| [API Overview](./api-overview.md) | Understand API structure. |
| [Auth and Authorization](./auth-and-authorization.md) | Understand JWT and RBAC. |
| [Feature Access API Rules](./feature-access-api-rules.md) | Understand feature checks. |
| [Tenancy Model](../02-architecture/tenancy-model.md) | Understand tenant rules. |
| [Backend Caching Strategy](../05-backend/caching-strategy.md) | Understand tenant-safe cache keys. |

---

## Tenant Context Sources

Tenant context may come from:

- authenticated tenant staff user,
- customer session tied to a tenant storefront,
- selected tenant outlet/session,
- platform admin action targeting a tenant.

Do not accept arbitrary `tenant_id` from request body for normal tenant user actions.

---

## Platform Admin Boundary

Platform Admin APIs may target tenants for setup, support, activation, feature assignment, or subscription control.

Tenant user APIs must not behave like platform admin APIs.

Rules:

- Platform admin identity is separate from tenant users.
- Platform admin action must explicitly target a tenant when needed.
- Tenant user action must use tenant from authenticated context.

---

## Tenant User Boundary

Tenant staff users are tenant-bound.

Rules:

- A staff user belongs to exactly one tenant.
- Staff user must not access another tenant's data.
- Outlet role must belong to the same tenant.
- Tenant and outlet context must match.

---

## Customer Boundary

Customer records are tenant-specific.

Rules:

- Same email may exist under different tenants.
- Customer auth and membership must remain tenant-scoped.
- Customer APIs must not return cross-tenant customer records.

---

## Tenant Context Validation

For tenant-scoped APIs, validate:

- authenticated user tenant,
- target record tenant,
- outlet tenant where applicable,
- customer tenant where applicable,
- feature flag tenant,
- role/permission tenant,
- cache key tenant when caching is used.

---

## Cache Key Rule

Any tenant-scoped API response cached by backend must use a tenant-safe cache key.

Good:

```text
tenant:{tenantId}:catalog:variant:{variantId}
tenant:{tenantId}:settings:{scope}:{settingKey}
tenant:{tenantId}:pricing:variant:{variantId}:outlet:{outletId}
```

Bad:

```text
variant:{variantId}
settings:{settingKey}
price:{variantId}
```

Rules:

- Resolve tenant context before cache key creation.
- Include outlet/channel/user context where response depends on them.
- Never use global cache keys for tenant-owned data.
- Cache must not bypass tenant validation.

---

## API Error Behaviour

If tenant context fails:

| Case | Response |
|---|---|
| Missing authentication | Unauthorized |
| User belongs to another tenant | Forbidden |
| Record belongs to another tenant | Not found or forbidden based on API policy |
| Feature disabled for tenant | Feature not enabled |
| Outlet does not belong to tenant | Validation error or forbidden |

Do not leak existence of another tenant's data.

---

## Checklist

- [ ] Tenant context is resolved before query.
- [ ] Request body tenant id is not trusted for tenant users.
- [ ] Platform Admin and tenant API boundaries are separated.
- [ ] Same-tenant validation is applied.
- [ ] Cache key includes tenant context if caching is used.
- [ ] Error message does not leak cross-tenant data.
