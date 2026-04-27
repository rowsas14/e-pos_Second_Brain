---
title: Frontend Overview
owner: Frontend Team
status: draft
last_reviewed: 2026-04-26
tags:
  - frontend
  - react
  - pos
  - ecommerce
  - offline
---

# Frontend Overview

## Purpose

This file explains the frontend direction for the Unified E-POS + E-Commerce multi-tenant SaaS platform.
It should be read before changing frontend routes, stores, pages, POS screens, offline behavior, or tenant-driven UI configuration.

## Read before this

- [../01-product/project-scope.md](../01-product/project-scope.md)
- [../02-architecture/system-overview.md](../02-architecture/system-overview.md)
- [../02-architecture/frontend-architecture.md](../02-architecture/frontend-architecture.md)

## Read after this

- [frontend-folder-structure.md](frontend-folder-structure.md)
- [pos-ui-rules.md](pos-ui-rules.md)
- [offline-frontend-rules.md](offline-frontend-rules.md)
- [feature-access-ui-rules.md](feature-access-ui-rules.md)

## Frontend responsibility

The frontend provides browser-based screens for POS, admin, tenant operations, inventory work, returns, payments, receipts, and reporting support.
It must turn the backend capabilities into fast operational workflows without moving backend-only authorization, tenant isolation, payment trust, or stock authority into the browser.

The frontend must support these platform areas:

| Area | Frontend responsibility |
|---|---|
| POS | Fast barcode-first billing, cart, payment, receipt, returns, exchanges, till session, offline status. |
| E-Commerce | Product listing, cart, checkout, customer account, order visibility where included in scope. |
| Admin | Tenant settings, outlets, users, roles, themes, feature configuration, catalog setup. |
| Inventory | Stock views, stocktake, transfer, low-stock visibility, movement-related workflows. |
| Payments | Payment screen, split-payment UI, status display, safe retry handling. |
| AI Product Onboarding | Upload/review/correction/confirm workflow for extracted product data. |
| Reporting | Sales, stock, payment, return, discount, offline sync, and import error visibility. |

## Technology stack

| Layer | Choice |
|---|---|
| App framework | React with TypeScript |
| Styling | Tailwind CSS |
| Server state | TanStack Query |
| Client workflow state | Zustand |
| Backend API | .NET Web API |
| Database behind API | PostgreSQL with EF Core |

## Architecture shape

The uploaded frontend architecture uses this structure:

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

Use this split consistently. Do not collapse business workflows, API access, hardware bridges, routes, and UI components into one folder.

## Main frontend boundaries

| Boundary | Rule |
|---|---|
| API calls | Go through `core/api` and feature API files. |
| Server state | Use TanStack Query, not Zustand. |
| UI/workflow state | Use Zustand stores in `state/`. |
| POS shell composition | Use `shells/` for POS screen regions. |
| Page routing | Use `pages/` and route definitions under `bootstrap/router`. |
| Peripheral bridge | Keep scanner, printer, and cash drawer logic inside `core/peripherals`. |
| Shared calculations | Use `shared-kernel` for money, tax, pricing, receipt, and invoice helpers. |

## POS frontend principles

The POS frontend is not a normal product catalogue page. It must behave like a retail terminal.

Core rules:

1. Barcode/search input must be central to the workflow.
2. Cart and payable total must stay visible during checkout.
3. Payment action must be obvious and fast.
4. Cashier must not need technical knowledge.
5. Offline status must be visible when disconnected.
6. Network-dependent payment options must be clearly disabled offline.
7. Held sales, returns, discounts, customer lookup, and receipt actions must be quick-access actions.

## Multi-tenant frontend rules

The frontend must always render inside a tenant context for tenant-facing users.

Required behavior:

- tenant-scoped users must not see cross-tenant data;
- customer records must be treated as tenant-specific;
- Platform Admin screens must not be mixed with Tenant Admin screens;
- role and feature visibility may hide UI actions, but backend authorization remains final;
- tenant theme tokens and settings must influence UI only inside the approved tenant scope.

## Offline-first frontend role

The frontend must support offline-first POS behavior at the experience level.

It must show:

- current connectivity state;
- queued offline transactions;
- sync progress;
- sync failure state;
- disabled online-only payment methods;
- cashier-facing conflict or manager-review messages when backend reports them.

The backend remains the authority for final sync acceptance, stock updates, idempotency, and audit logging.

## What not to do

Do not:

- expose EF Core entities directly as frontend types;
- put backend authorization logic only in the UI;
- use Zustand for normal server collections;
- put scanner/printer code inside random POS components;
- make POS checkout depend on deep page navigation;
- create generic SaaS navigation that slows the cashier screen;
- hard-code default role behavior as permanent access.

## Implementation order for frontend work

1. Confirm route and layout requirement.
2. Confirm tenant and user context requirement.
3. Confirm feature flag and role visibility requirement.
4. Add API client and TanStack Query integration.
5. Add page and feature components.
6. Add Zustand only for local workflow state.
7. Add validation and error handling.
8. Add POS/offline/peripheral handling if the screen is operational.
9. Test online, offline, restricted-access, and tenant-bound scenarios.

## Related files

- [frontend-folder-structure.md](frontend-folder-structure.md)
- [react-architecture-rules.md](react-architecture-rules.md)
- [api-client-and-query-rules.md](api-client-and-query-rules.md)
- [state-management-rules.md](state-management-rules.md)
- [../04-api/tenant-context-api-rules.md](../04-api/tenant-context-api-rules.md)
