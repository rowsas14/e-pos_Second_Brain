---
title: State Management Rules
owner: Frontend Team
status: draft
last_reviewed: 2026-04-26
tags:
  - frontend
  - zustand
  - tanstack-query
  - state-management
---

# State Management Rules

## Purpose

This file defines how frontend state is split between TanStack Query and Zustand.
It prevents mixing server data, POS workflow state, UI state, offline state, and session state into one unclear store.

## Read before this

- [api-client-and-query-rules.md](api-client-and-query-rules.md)
- [frontend-folder-structure.md](frontend-folder-structure.md)

## Read after this

- [offline-frontend-rules.md](offline-frontend-rules.md)
- [pos-ui-rules.md](pos-ui-rules.md)

## Core rule

Use TanStack Query for server state. Use Zustand for local client workflow state.

## Server state examples

Use TanStack Query for:

- product list and product detail;
- variant lookup by barcode/SKU;
- customer search;
- inventory balances;
- sale/order lookup;
- payment status;
- return/exchange records;
- tenant settings and theme from backend;
- feature flags and permissions returned by session/access API;
- reports and dashboard summaries.

## Zustand store layout

The uploaded frontend architecture defines:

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

Keep these stores focused.

## Store responsibilities

| Store | Responsibility |
|---|---|
| `app.store.ts` | App-wide flags that are not server collections. |
| `session.store.ts` | Current frontend session view, selected outlet/till context, safe access snapshot. |
| `till.store.ts` | Open till workflow state and till-related UI state. |
| `cart.store.ts` | Current POS cart draft, selected customer, local quantity edits, held sale view state. |
| `ui.store.ts` | Modals, drawers, selected panels, notifications, non-persistent UI state. |
| `offline.store.ts` | Connectivity state, queued transaction visibility, sync progress display. |
| `cart.orchestrator.ts` | Coordinates cart actions that touch cart, pricing, scanner result, and checkout workflow. |

## What not to store in Zustand

Do not store these as primary state:

- full product catalogue;
- inventory balance as authority;
- completed sales history;
- reports;
- payment transaction history;
- tenant settings as manually edited global state;
- customer master data;
- backend permissions as hard-coded client truth.

## Cart state rule

The POS cart can exist in Zustand because it is an in-progress client workflow.
However:

- final pricing must be validated by backend;
- sale completion must be confirmed by backend or queued offline according to rules;
- inventory must not be treated as updated until sync/backend confirmation;
- cart state must include enough data for the cashier to continue work during offline-safe operation.

## Offline state rule

Offline state in the frontend is for visibility and workflow control.
It must not silently resolve backend conflicts.

Track:

- online/offline status;
- pending queue count;
- current sync status;
- failed sync items;
- cashier-facing warning text;
- disabled payment method state for network-required methods.

## Session and tenant state rule

Session state may hold a frontend-safe snapshot of:

- user id;
- tenant id or tenant context indicator;
- outlet selection;
- till selection;
- role/permission summary;
- enabled feature keys;
- theme/config version.

Do not allow tenant-bound staff users to switch tenant context from UI state.

## Orchestration rule

Use orchestrators when one user action coordinates multiple local stores or feature services.

Example: barcode scan to cart add flow

```text
scanner input
  ↓
cart.orchestrator
  ↓
variant lookup query/API
  ↓
cart.store add/update line
  ↓
ui.store show feedback
```

Do not put this full flow inside a visual button component.

## Payment state rule

Payment screen may hold local payment method selections and entered cash/card/QR split amounts.
Final payment capture and allocation are backend workflows.

## Return/exchange state rule

Return/exchange screens may hold selected original lines and replacement items.
Final return, refund, exchange, and stock movement results must come from backend responses.

## Checklist before adding Zustand state

- [ ] Is the state local to a workflow or UI interaction?
- [ ] Is it not a backend-owned collection?
- [ ] Can it be cleared safely after route/session end?
- [ ] Does it avoid bypassing backend validation?
- [ ] Does it support offline POS behavior where required?
- [ ] Is the store name aligned with `frontend-naming-conventions.md`?

## Related files

- [api-client-and-query-rules.md](api-client-and-query-rules.md)
- [offline-frontend-rules.md](offline-frontend-rules.md)
- [../05-backend/offline-sync-backend-rules.md](../05-backend/offline-sync-backend-rules.md)
