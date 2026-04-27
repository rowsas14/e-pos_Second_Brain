---
title: Routing and Guards
owner: Frontend Team
status: draft
last_reviewed: 2026-04-26
tags:
  - frontend
  - routing
  - guards
  - access-control
---

# Routing and Guards

## Purpose

This file defines routing, layout, and guard rules for frontend pages.
It explains how authenticated pages, POS pages, tenant admin pages, and restricted feature pages should be protected.

## Read before this

- [frontend-overview.md](frontend-overview.md)
- [feature-access-ui-rules.md](feature-access-ui-rules.md)
- [../04-api/auth-and-authorization.md](../04-api/auth-and-authorization.md)

## Read after this

- [api-client-and-query-rules.md](api-client-and-query-rules.md)
- [theme-and-configuration-rules.md](theme-and-configuration-rules.md)

## Route structure source

The uploaded frontend architecture defines routing inside:

```text
bootstrap/router/
├── index.tsx
├── routes.tsx
└── guards/
    ├── AuthGuard.tsx
    ├── TillSessionGuard.tsx
    └── RoleGuard.tsx
```

Keep route definition and guard composition in this area.

## Layouts

| Layout | Use for |
|---|---|
| `AuthLayout` | Login and authentication screens. |
| `POSLayout` | Cashier operational screens: POS, payment, returns, till open/close. |
| `AdminLayout` | Tenant admin, manager, inventory, reporting, configuration screens. |

Do not use a heavy admin layout for the main cashier POS page.

## Guard responsibilities

| Guard | Responsibility |
|---|---|
| `AuthGuard` | Ensures the user has a valid authenticated session. |
| `RoleGuard` | Checks role/permission visibility rules for route access. |
| `TillSessionGuard` | Ensures POS routes requiring an open till session are not accessed before till opening. |
| Feature access check | Ensures the tenant has the feature enabled and the role/user is allowed to use it. |

## Guard execution flow

```text
Route request
  ↓
AuthGuard
  ↓
Tenant/session context loaded
  ↓
RoleGuard / feature access check
  ↓
TillSessionGuard if POS operation requires open till
  ↓
Render layout and page
```

## Route examples

| Page | Layout | Required checks |
|---|---|---|
| `LoginPage` | `AuthLayout` | no authenticated session required. |
| `OutletSelectPage` | `AdminLayout` or setup flow | authenticated tenant user. |
| `TillOpenPage` | `POSLayout` | authenticated, outlet access, POS feature. |
| `POSPage` | `POSLayout` | authenticated, POS feature, open till session. |
| `PaymentPage` | `POSLayout` | authenticated, payment permission, open till session. |
| `ReturnPage` | `POSLayout` | authenticated, return permission, feature enabled. |
| `StocktakePage` | `AdminLayout` | inventory permission, outlet scope. |
| `ManagerDashboardPage` | `AdminLayout` | manager/reporting permission. |

## Tenant context rule

Tenant-facing routes must be rendered only after tenant context is known.
The frontend should not allow a tenant user to manually switch into another tenant context.

Platform Admin routes must be separated from tenant routes because platform users are not tenant staff users.

## Feature access route rule

If a route belongs to a configurable feature, guard it with feature access.

Examples:

- POS billing
- split payment
- AI onboarding
- stock transfer
- advanced reporting
- E-Commerce advanced sync
- settings and invoice design

The route may be hidden in navigation, but direct URL access must also be guarded.

## Till session route rule

POS transaction routes should not be accessible before till opening when the workflow requires an active till session.

Routes usually requiring open till session:

- POS billing;
- payment collection;
- cash movements;
- receipt issuance from current sale;
- return/exchange if processed through till cash/payment workflow.

## Offline route behavior

Offline mode does not automatically block all POS pages.
The POS billing flow must remain available for offline-safe operations, but online-only payment actions should be disabled or routed to a clear unavailable state.

## Redirect rules

| Failed check | Redirect or screen |
|---|---|
| Not authenticated | `LoginPage` |
| No tenant/session context | session recovery or outlet selection screen |
| No open till | `TillOpenPage` |
| No role permission | access denied screen |
| Feature not enabled | feature unavailable message |
| Offline and action requires network | cashier-facing disabled action message |

## Do not

- Do not hide routes only by removing menu links.
- Do not skip backend authorization because a frontend guard exists.
- Do not put full permission mapping logic inside route components.
- Do not allow POS payment routes to bypass till session checks.
- Do not mix Platform Admin and Tenant Admin routes under the same assumptions.

## Implementation checklist

- [ ] Route has the correct layout.
- [ ] Route has authentication guard if needed.
- [ ] Tenant context is required for tenant pages.
- [ ] Role/permission guard is applied.
- [ ] Feature access check is applied where configurable.
- [ ] Till session guard is applied for POS operational routes.
- [ ] Offline behavior is defined for the route.
- [ ] Redirect state is clear and user-friendly.

## Related files

- [feature-access-ui-rules.md](feature-access-ui-rules.md)
- [offline-frontend-rules.md](offline-frontend-rules.md)
- [../05-backend/authentication-authorization.md](../05-backend/authentication-authorization.md)
