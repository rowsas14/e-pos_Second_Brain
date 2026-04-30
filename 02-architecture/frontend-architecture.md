---
title: Frontend Architecture
folder: 02-architecture
status: draft
owner: frontend-team
last_reviewed: 2026-04-25
tags: [frontend, react, typescript, tailwind, tanstack-query, zustand]
source_documents: [frontend-architecture, updated-brd]
---

# Frontend Architecture

## Purpose

This file explains how the React frontend should be structured.
It is based on the uploaded frontend architecture and the BRD requirement for fast, touchscreen-first POS operation.

## Frontend Stack

| Area         | Technology                                                       |
| ------------ | ---------------------------------------------------------------- |
| UI framework | React with TypeScript                                            |
| Styling      | Tailwind CSS                                                     |
| Server state | TanStack Query                                                   |
| Client state | Zustand                                                          |
| POS concerns | Offline queue, scanner listener, printer bridge, till/cart state |

## Top-Level Structure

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

Each folder has a distinct responsibility.
Do not place all logic in pages or visual components.

## Bootstrap Layer

```text
bootstrap/
├── main.tsx
├── App.tsx
├── router/
│   ├── index.tsx
│   ├── routes.tsx
│   └── guards/
├── providers/
└── layouts/
```

Responsibilities: app startup, route registration, auth/till/role guards, providers, and POS/Admin/Auth layouts.

## Core Layer

`core` contains cross-feature technical services.

| Folder | Responsibility |
|---|---|
| `api` | HTTP client, endpoint map, query client setup. |
| `auth` | Token and session management. |
| `offline` | Sync queue and connectivity monitoring. |
| `peripherals` | Printer bridge, scanner listener, cash drawer. |
| `config` | Environment config. |
| `utils` | Logger, date, ID helpers. |

Core should not contain product-specific screens.

## Features Layer

`features` contains module-specific UI logic.

```text
features/
├── auth/
├── till-session/
├── products/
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

Expected feature pattern:

```text
features/products/
├── api/
├── components/
├── hooks/
├── services/
├── types/
└── index.ts
```

Use TanStack Query for server data.
Use Zustand for local operational state such as cart, till, offline status, and UI state.

## Shells Layer

`shells` compose POS operational areas such as header, product grid, cart, payment, customer, discount, return, till session, notification, and receipt areas.
Shells should compose feature components and should not call backend services directly.

## Pages Layer

`pages` are route-level screens such as login, outlet select, till open, POS, payment, return, till close, cash management, stocktake, transfer, end of day, and manager dashboard.
Pages coordinate layouts and shells, not full domain workflows.

## State Layer

`state` contains Zustand stores and orchestration.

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

Use client state for current session, till, active cart, offline indicators, UI panels, and rapid POS operations.

## Shared Kernel

`shared-kernel` contains reusable deterministic business calculations:

- money
- tax
- pricing engine
- discount engine
- receipt engine
- invoice engine

Do not mix this logic with React component state.

## POS UX Architecture Rules

The POS must be touchscreen-first, barcode-first, fast for non-technical cashiers, low typing, total-visible, and clear about offline state.

Implementation impact:

- Scanner input must be easy to access.
- Cart and total should remain visible.
- Payment action should be prominent.
- Disabled network payment methods must be clear while offline.
- Permission/feature restrictions should appear as unavailable actions.

## Tenant, Feature, and Permission UI

Frontend should reflect backend access decisions:

- Use `RoleGuard` for route-level protection.
- Use feature flags/settings to show or hide feature UI.
- Disable unavailable POS actions clearly.
- Never treat UI restriction as the only security layer.

Read: [role-permission-capability-model.md](role-permission-capability-model.md).

## Related Files

- [offline-first-architecture.md](offline-first-architecture.md)
- [../06-frontend/README.md](../06-frontend/README.md)
- [../06-frontend/pos-ui-principles.md](../06-frontend/pos-ui-principles.md)
- [../06-frontend/zustand-state-rules.md](../06-frontend/zustand-state-rules.md)
- [../06-frontend/tanstack-query-rules.md](../06-frontend/tanstack-query-rules.md)
