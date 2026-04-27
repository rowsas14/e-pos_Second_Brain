---
title: Frontend Naming Conventions
owner: Frontend Team
status: draft
last_reviewed: 2026-04-26
tags:
  - frontend
  - naming
  - conventions
  - typescript
---

# Frontend Naming Conventions

## Purpose

This file defines naming conventions for React, TypeScript, TanStack Query, Zustand, feature APIs, pages, components, hooks, services, and utilities.
Use it to keep the frontend searchable and AI-assistant-friendly.

## Read before this

- [frontend-folder-structure.md](frontend-folder-structure.md)
- [component-design-rules.md](component-design-rules.md)

## Read after this

- [frontend-implementation-checklist.md](frontend-implementation-checklist.md)

## General naming rules

| Item | Convention | Example |
|---|---|---|
| React component | PascalCase | `CartShell.tsx` |
| Page component | PascalCase + `Page` | `POSPage.tsx` |
| Hook | camelCase with `use` prefix | `useProductSearch.ts` |
| Zustand store | camelCase + `.store.ts` | `cart.store.ts` |
| API file | camelCase + `Api.ts` | `productsApi.ts` |
| Query file | camelCase + `Queries.ts` | `productQueries.ts` |
| Query key file | camelCase + `Keys.ts` | `productKeys.ts` |
| Type file | camelCase or feature name | `productTypes.ts` |
| Service file | camelCase + `Service.ts` | `cartPricingService.ts` |
| Utility file | camelCase | `date.ts` |

## Page names

Use names aligned with the uploaded frontend architecture:

- `LoginPage.tsx`
- `OutletSelectPage.tsx`
- `TillOpenPage.tsx`
- `POSPage.tsx`
- `PaymentPage.tsx`
- `ReturnPage.tsx`
- `TillClosePage.tsx`
- `CashManagementPage.tsx`
- `StocktakePage.tsx`
- `TransferPage.tsx`
- `EndOfDayPage.tsx`
- `ManagerDashboardPage.tsx`

New pages should follow the same pattern.

## Shell names

Shell folder and component names should end with `Shell`.

Examples:

```text
shells/CartShell/CartShell.tsx
shells/PaymentShell/PaymentShell.tsx
shells/NotificationShell/NotificationShell.tsx
```

## Feature folder names

Use lowercase kebab-case for multi-word feature folders.

Examples:

```text
features/till-session/
features/products/
features/payments/
features/returns/
features/inventory/
```

## Feature API names

Inside `features/<feature>/api/` use:

```text
<feature>Api.ts
<feature>Queries.ts
<feature>Keys.ts
```

Examples:

```text
productsApi.ts
productQueries.ts
productKeys.ts
```

For singular/plural, prefer the term already used by the feature folder. Keep consistency over style debates.

## Hook names

Use action or state-specific names:

- `useProductSearch`
- `useBarcodeScanHandler`
- `useCartTotals`
- `usePaymentMethods`
- `useReturnableLines`
- `useFeatureAccess`
- `useTenantTheme`

Do not use vague names such as `useData`, `useCommon`, or `useManager`.

## Store names

Use the uploaded store names:

- `app.store.ts`
- `session.store.ts`
- `till.store.ts`
- `cart.store.ts`
- `ui.store.ts`
- `offline.store.ts`
- `cart.orchestrator.ts`

Store hooks should be named clearly:

```ts
useCartStore
useSessionStore
useOfflineStore
```

## Type names

Use explicit domain language from schema and API docs.

Examples:

- `ProductResponse`
- `ProductVariantResponse`
- `CartLineViewModel`
- `SalePaymentRequest`
- `ReturnLineInput`
- `ExchangeDifferenceViewModel`
- `TenantThemeTokens`
- `FeatureAccessSummary`

Avoid exposing backend EF entity names as if they are frontend persistence models.


## Do not

- Do not name files `helper.ts` when the purpose is specific.
- Do not use role names in component names for configurable access.
- Do not mix plural and singular API file names randomly.
- Do not use generic `common` folders as a dumping ground.
- Do not name POS components like E-Commerce catalogue components when their behavior differs.

## Related files

- [frontend-folder-structure.md](frontend-folder-structure.md)
- [component-design-rules.md](component-design-rules.md)
- [api-client-and-query-rules.md](api-client-and-query-rules.md)
