---
title: React Architecture Rules
owner: Frontend Team
status: draft
last_reviewed: 2026-04-26
tags:
  - frontend
  - react
  - typescript
  - architecture-rules
---

# React Architecture Rules

## Purpose

This file defines React implementation rules for the Unified E-POS + E-Commerce frontend.
Use it before creating pages, feature components, hooks, stores, API wrappers, or POS workflow screens.

## Read before this

- [frontend-overview.md](frontend-overview.md)
- [frontend-folder-structure.md](frontend-folder-structure.md)

## Read after this

- [component-design-rules.md](component-design-rules.md)
- [state-management-rules.md](state-management-rules.md)
- [api-client-and-query-rules.md](api-client-and-query-rules.md)

## Core rule

React components should compose the user experience. They must not become API clients, permission engines, pricing engines, or offline sync engines.

## Component categories

| Category | Location | Responsibility |
|---|---|---|
| Page components | `pages/` | Route-level screen composition. |
| Feature components | `features/<feature>/components/` | Feature-specific UI. |
| POS shells | `shells/` | Main POS layout regions. |
| Shared small UI | feature or shared UI location if later introduced | Reusable buttons, inputs, status badges. |
| Providers | `bootstrap/providers/` | Query, theme, session setup. |

## Feature boundary rule

A feature can use shared `core/`, `state/`, and `shared-kernel/` utilities, but it should not directly depend on another feature's internal components unless that dependency is intentionally exported through that feature's `index.ts`.

Example:

```text
features/products/index.ts        allowed export boundary
features/products/components/*    internal unless exported
```

## Hooks rules

Use hooks for reusable view logic, not for hiding large business workflows.

Allowed hook responsibilities:

- read a TanStack Query result;
- combine feature state for rendering;
- adapt scanner result into a feature action;
- expose form-specific validation state;
- expose permitted action flags for UI visibility.

Avoid hooks that:

- perform multi-step payment allocation alone;
- decide final backend authorization;
- mutate inventory projection locally as truth;
- resolve offline sync conflicts without backend result.

## Services inside features

Feature services may prepare frontend-only workflow operations.

Examples:

| Feature | Valid service use |
|---|---|
| `cart` | calculate display-ready cart totals from returned pricing data. |
| `payments` | prepare split-payment UI state before API submission. |
| `returns` | group returnable lines for screen display. |
| `products` | normalize product import preview fields before rendering. |

Do not use frontend services to replace backend rules for payments, stock, tenant access, or audit-sensitive actions.

## TypeScript rules

1. Use explicit types for API responses, form payloads, store slices, and component props.
2. Do not use `any` for transaction, payment, return, stock, or tenant access models.
3. Keep API response types aligned with `../04-api/request-response-standard.md`.
4. Keep DTO-like frontend types separate from UI-only view models.
5. Use discriminated status values where the schema defines lifecycle states.

## Data ownership rule

| Data | Frontend treatment |
|---|---|
| Tenant id/context | Read from authenticated/session context; do not let normal users manually override it. |
| Product and variant records | Server state via TanStack Query. |
| Cart draft | Workflow state in Zustand, validated by backend at checkout/sync. |
| Inventory balances | Server state; local display cache is not authority. |
| Payment status | Server state after mutation response. |
| Offline queue display | Local/offline state plus sync result from backend. |
| Role/feature access | Session/access state for UI visibility; backend remains final authority. |

## POS React rules

POS screens must be composed for speed:

1. Keep scan/search input always easy to focus.
2. Keep cart panel mounted during product selection and payment.
3. Avoid deep modal stacks for common cashier actions.
4. Use large tap targets and clear labels.
5. Use shells for stable POS regions.
6. Avoid re-rendering the full POS page for every quantity tap when localized state is enough.

## Admin React rules

Admin screens can use standard form/list/detail flows, but they must still respect tenant and feature boundaries.

Admin workflows include:

- products and variants;
- customers;
- outlets;
- roles and permissions;
- themes and settings;
- feature configuration;
- inventory operations;
- reports.

## E-Commerce React rules

E-Commerce screens should consume the same product, pricing, customer, payment, and order API foundations as POS where backend endpoints support that flow.
Do not duplicate product models only for online screens unless the API returns an online-specific projection.

## Error boundary rule

Use local error display for recoverable form/API errors and a higher-level boundary for unexpected UI failures.
POS errors must be cashier-readable and must not expose technical stack details.

## Checklist before adding a component

- [ ] Is this page, feature component, shell, or shared UI?
- [ ] Does it call API directly? If yes, move API call to feature API file.
- [ ] Does it store server data in Zustand? If yes, use TanStack Query.
- [ ] Does it hide a button based on feature access but still rely on backend authorization?
- [ ] Does it preserve POS speed and touch usability if used on POS?
- [ ] Does it follow tenant theme tokens where relevant?

## Related files

- [component-design-rules.md](component-design-rules.md)
- [frontend-naming-conventions.md](frontend-naming-conventions.md)
- [../04-api/auth-and-authorization.md](../04-api/auth-and-authorization.md)
