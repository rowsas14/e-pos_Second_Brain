---
title: Feature Access UI Rules
owner: Frontend Team
status: draft
last_reviewed: 2026-04-26
tags:
  - frontend
  - feature-access
  - rbac
  - tenant-configuration
---

# Feature Access UI Rules

## Purpose

This file explains how the frontend should show, hide, disable, and guard features based on role permissions and tenant-configured feature access.
It supports the platform rule that default roles are templates, not fixed access forever.

## Read before this

- [theme-and-configuration-rules.md](theme-and-configuration-rules.md)
- [routing-and-guards.md](routing-and-guards.md)
- [../02-architecture/role-permission-capability-model.md](../02-architecture/role-permission-capability-model.md)

## Read after this

- [pos-ui-rules.md](pos-ui-rules.md)
- [component-design-rules.md](component-design-rules.md)

## Core rule

The frontend may improve UX by hiding or disabling actions, but backend authorization remains the final authority.

## Access inputs

The frontend access decision may use:

| Input | Source |
|---|---|
| authenticated session | backend auth/session API. |
| tenant context | session/tenant context. |
| role permissions | RBAC access summary from backend. |
| feature flags | tenant/outlet/user-scoped feature configuration. |
| tenant settings | behavior configuration for enabled features. |
| till/session state | frontend session and backend current state. |

## Default roles rule

Default roles may start with predefined rights, but the Platform Admin must be able to change role permissions per customer/tenant.
Therefore frontend code must not hard-code behavior like:

```ts
if (role === "Cashier") allowDiscount = false;
```

Use permission and feature keys returned by backend instead.

## UI access decision flow

```text
User session loaded
  ↓
Tenant/outlet context loaded
  ↓
Permissions and feature flags loaded
  ↓
Route guard checks access
  ↓
Page renders allowed actions
  ↓
Backend re-checks authorization on mutation
```

## Visibility patterns

| Situation | UI behavior |
|---|---|
| user lacks permission | hide action or show disabled with reason. |
| feature disabled for tenant | hide route/menu/action or show feature unavailable. |
| feature enabled but not configured | show setup-required state to authorized admin. |
| user has permission but till closed | redirect to till open or disable POS action. |
| offline mode blocks network feature | disable action with offline message. |

## POS action examples

| Action | Required frontend check |
|---|---|
| apply discount | discount feature enabled + user permission. |
| approve discount | approval permission, likely manager role permission. |
| process return | return feature enabled + return permission. |
| complete exchange | exchange feature enabled + exchange permission. |
| split payment | split payment feature enabled. |
| open cash drawer | till/cash permission + valid workflow state. |
| view reports | reporting feature/permission. |

## Admin action examples

| Action | Required frontend check |
|---|---|
| configure tenant theme | settings/config permission. |
| edit role permissions | tenant admin or platform-authorized role management permission. |
| manage feature settings | feature configuration permission. |
| import products by AI onboarding | AI onboarding feature enabled + product import permission. |
| bulk customer import | customer import permission. |

## Component-level rule

Components should receive access results as props or use a small access hook.
They should not contain large permission-mapping tables.

Example:

```tsx
<DiscountButton disabled={!canApplyDiscount} />
```

The calculation of `canApplyDiscount` should come from access/session state and feature config, not hard-coded role names.

## Route-level rule

Restricted pages need guards, not only hidden menus.
Direct URL access must still show access denied or unavailable state.

## Backend authority warning

Every sensitive mutation must still call backend endpoints that enforce:

- JWT authentication;
- tenant context;
- RBAC permission;
- feature access;
- business validation;
- audit logging where required.

## Do not

- Do not hard-code access by role name.
- Do not assume all tenants use the same Cashier/Manager permissions.
- Do not treat hidden buttons as security.
- Do not show enabled action when feature is disabled for tenant.
- Do not bypass till-session guard for POS workflow actions.

## Checklist

- [ ] Access uses permission/feature keys, not fixed role names.
- [ ] Route guard exists for restricted pages.
- [ ] UI action is hidden or disabled appropriately.
- [ ] Backend mutation still enforces access.
- [ ] Offline/till/session state is considered for POS actions.
- [ ] Tenant-specific configuration is respected.

## Related files

- [routing-and-guards.md](routing-and-guards.md)
- [theme-and-configuration-rules.md](theme-and-configuration-rules.md)
- [../05-backend/feature-access-handling.md](../05-backend/feature-access-handling.md)
