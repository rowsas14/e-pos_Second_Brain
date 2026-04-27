---
title: Frontend Folder Structure
owner: Frontend Team
status: draft
last_reviewed: 2026-04-26
tags:
  - frontend
  - folder-structure
  - react
  - architecture
---

# Frontend Folder Structure

## Purpose

This file defines the recommended frontend folder structure for the React TypeScript application.
It follows the uploaded frontend architecture and keeps POS, admin, workflow state, API access, and shared engines separated.

## Read before this

- [frontend-overview.md](frontend-overview.md)
- [../02-architecture/frontend-architecture.md](../02-architecture/frontend-architecture.md)

## Read after this

- [react-architecture-rules.md](react-architecture-rules.md)
- [state-management-rules.md](state-management-rules.md)
- [component-design-rules.md](component-design-rules.md)

## Recommended structure

```text
src/
├── bootstrap/
│   ├── main.tsx
│   ├── App.tsx
│   ├── router/
│   │   ├── index.tsx
│   │   ├── routes.tsx
│   │   └── guards/
│   │       ├── AuthGuard.tsx
│   │       ├── TillSessionGuard.tsx
│   │       └── RoleGuard.tsx
│   ├── providers/
│   │   ├── QueryProvider.tsx
│   │   ├── ThemeProvider.tsx
│   │   └── SessionProvider.tsx
│   └── layouts/
│       ├── POSLayout.tsx
│       ├── AdminLayout.tsx
│       └── AuthLayout.tsx
│
├── core/
│   ├── api/
│   │   ├── http.ts
│   │   ├── endpoints.ts
│   │   └── queryClient.ts
│   ├── auth/
│   │   ├── tokenManager.ts
│   │   └── sessionManager.ts
│   ├── offline/
│   │   ├── syncQueue.ts
│   │   └── connectivityMonitor.ts
│   ├── peripherals/
│   │   ├── printerBridge.ts
│   │   ├── scannerListener.ts
│   │   └── cashDrawer.ts
│   ├── config/
│   │   └── env.ts
│   └── utils/
│       ├── logger.ts
│       ├── date.ts
│       └── id.ts
│
├── features/
│   ├── auth/
│   ├── till-session/
│   ├── products/
│   │   ├── api/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── types/
│   │   └── index.ts
│   ├── cart/
│   ├── sales/
│   ├── payments/
│   ├── customers/
│   ├── discounts/
│   ├── returns/
│   ├── inventory/
│   ├── receipts/
│   └── config/
│
├── shells/
│   ├── POSHeaderShell/
│   ├── ProductGridShell/
│   ├── CartShell/
│   ├── PaymentShell/
│   ├── CustomerShell/
│   ├── DiscountShell/
│   ├── ReturnShell/
│   ├── TillSessionShell/
│   ├── NotificationShell/
│   └── ReceiptShell/
│
├── pages/
│   ├── LoginPage.tsx
│   ├── OutletSelectPage.tsx
│   ├── TillOpenPage.tsx
│   ├── POSPage.tsx
│   ├── PaymentPage.tsx
│   ├── ReturnPage.tsx
│   ├── TillClosePage.tsx
│   ├── CashManagementPage.tsx
│   ├── StocktakePage.tsx
│   ├── TransferPage.tsx
│   ├── EndOfDayPage.tsx
│   └── ManagerDashboardPage.tsx
│
├── state/
│   ├── app.store.ts
│   ├── session.store.ts
│   ├── till.store.ts
│   ├── cart.store.ts
│   ├── ui.store.ts
│   ├── offline.store.ts
│   └── cart.orchestrator.ts
│
└── shared-kernel/
    ├── money/
    ├── tax/
    ├── pricing-engine/
    ├── receipt-engine/
    └── invoice-engine/
```

## Folder responsibilities

| Folder | Responsibility |
|---|---|
| `bootstrap/` | App startup, providers, routing, guards, layouts. |
| `core/` | Cross-feature infrastructure such as API client, auth, offline monitor, peripherals, config, utilities. |
| `features/` | Feature-level UI, hooks, services, types, and API wrappers. |
| `shells/` | POS screen regions and operational layout composition. |
| `pages/` | Route-level screens connected to layouts and features. |
| `state/` | Zustand stores and local workflow orchestration. |
| `shared-kernel/` | Reusable business helpers for money, tax, pricing, receipts, invoices. |

## Feature folder pattern

Use this pattern for feature folders where the feature requires UI and API work:

```text
features/products/
├── api/
│   ├── productsApi.ts
│   ├── productQueries.ts
│   └── productKeys.ts
├── components/
├── hooks/
├── services/
├── types/
└── index.ts
```


## Rules for new files

1. Do not add a file directly under `src/` except app-level entry files already defined.
2. Do not place API calls inside components.
3. Do not place persistent server data in Zustand.
4. Do not place POS hardware bridge code inside feature components.
5. Do not place tenant access decisions inside generic shared UI components.

## Related files

- [react-architecture-rules.md](react-architecture-rules.md)
- [api-client-and-query-rules.md](api-client-and-query-rules.md)
