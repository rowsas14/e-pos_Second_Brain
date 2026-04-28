---
title: "Frontend Folder Structure"
folder: "06-frontend/"
document_type: "frontend-guide"
status: "active"
owner: "frontend-team"
last_reviewed: "2026-04-27"
tags:
  - frontend
  - folder-structure
  - react
  - tanstack-query
  - zustand
  - offline
  - caching
---

# Frontend Folder Structure

## Purpose

This file defines the frontend folder structure for the Unified E-POS + E-Commerce system.

The frontend uses React, TypeScript, Tailwind CSS, TanStack Query, Zustand, and offline POS boundaries.

---

## Related Documents

| Document | Why to Read |
|---|---|
| [Frontend Overview](./frontend-overview.md) | Understand frontend purpose. |
| [Frontend Caching Rules](./frontend-caching-rules.md) | Understand cache placement. |
| [API Client and Query Rules](./api-client-and-query-rules.md) | Understand query placement. |
| [Offline Frontend Rules](./offline-frontend-rules.md) | Understand offline folder. |
| [State Management Rules](./state-management-rules.md) | Understand Zustand stores. |

---

## Recommended Structure

```text
src/
├── bootstrap/
├── core/
├── features/
├── shells/
├── pages/
├── state/
└── shared-kernel/
```

---

## `bootstrap/`

Application startup area.

```text
bootstrap/
├── main.tsx
├── App.tsx
├── router/
├── providers/
└── layouts/
```

Use for app initialization, layouts, route guards, and providers.

---

## `core/`

Shared technical infrastructure.

```text
core/
├── api/
│   ├── http.ts
│   ├── endpoints.ts
│   └── queryClient.ts
├── auth/
├── offline/
│   ├── syncQueue.ts
│   ├── connectivityMonitor.ts
│   ├── offlineCatalogStore.ts
│   ├── offlinePriceStore.ts
│   ├── offlineTransactionStore.ts
│   └── offlineSyncStatus.ts
├── peripherals/
├── config/
└── utils/
```

Rules:

- API client and query client live in `core/api`.
- Offline POS persistent stores live in `core/offline`.
- Scanner/printer/cash drawer boundaries live in `core/peripherals`.

---

## `features/`

Feature implementation area.

```text
features/
├── auth/
├── products/
│   ├── api/
│   ├── components/
│   ├── hooks/
│   ├── services/
│   ├── types/
│   └── index.ts
├── cart/
├── sales/
├── payments/
├── customers/
├── discounts/
├── returns/
├── inventory/
├── receipts/
└── config/
```

Rules:

- Feature API calls and TanStack Query hooks stay inside `features/[feature]/api`.
- Feature-specific UI stays inside `features/[feature]/components`.
- Do not put feature server data into Zustand.

---

## `shells/`

POS screen composition area.

```text
shells/
├── POSHeaderShell/
├── ProductGridShell/
├── CartShell/
├── PaymentShell/
├── CustomerShell/
├── DiscountShell/
├── ReturnShell/
├── TillSessionShell/
├── NotificationShell/
└── ReceiptShell/
```

Use for POS layout sections and high-level screen composition.

---

## `pages/`

Route-level pages.

```text
pages/
├── LoginPage.tsx
├── OutletSelectPage.tsx
├── TillOpenPage.tsx
├── POSPage.tsx
├── PaymentPage.tsx
├── ReturnPage.tsx
├── TillClosePage.tsx
└── ManagerDashboardPage.tsx
```

Pages should compose features and shells. Avoid business logic-heavy pages.

---

## `state/`

Zustand stores for local workflow/UI state.

```text
state/
├── app.store.ts
├── session.store.ts
├── till.store.ts
├── cart.store.ts
├── ui.store.ts
├── offline.store.ts
└── cart.orchestrator.ts
```

Rules:

- Use Zustand for local workflow state.
- Do not store server-owned lists here.
- Do not store offline transaction queue here if it must persist; use `core/offline`.

---

## `shared-kernel/`

Reusable business calculation helpers.

```text
shared-kernel/
├── money/
├── tax/
├── pricing-engine/
├── receipt-engine/
└── invoice-engine/
```

Use only for reusable deterministic logic.

Backend remains final authority for business validation.

---

## Checklist

- [ ] Server state is in TanStack Query.
- [ ] Offline POS persistent data is in `core/offline`.
- [ ] Zustand stores only local workflow state.
- [ ] POS shell remains fast and touchscreen-friendly.
- [ ] Peripherals stay behind `core/peripherals`.
