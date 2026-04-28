---
title: "Frontend Coding Standards"
folder: "06-frontend/"
document_type: "frontend-standard"
status: "active"
owner: "frontend-team"
last_reviewed: "2026-04-28"
tags: [frontend, coding-standards, react, typescript, tailwind-css, tanstack-query, zustand, offline-pos]
---

# Frontend Coding Standards

## Purpose

This file defines frontend coding standards for the Unified E-POS + E-Commerce frontend.

Use this before writing or refactoring React, TypeScript, Tailwind CSS, TanStack Query, Zustand, or POS UI code.

## Related Documents

| Document | Why to Read |
|---|---|
| [Frontend Overview](./frontend-overview.md) | Understand frontend boundaries. |
| [Frontend Folder Structure](./frontend-folder-structure.md) | Place files correctly. |
| [React Architecture Rules](./react-architecture-rules.md) | Follow React architecture. |
| [API Client and Query Rules](./api-client-and-query-rules.md) | Use TanStack Query correctly. |
| [State Management Rules](./state-management-rules.md) | Use Zustand correctly. |
| [Frontend Caching Rules](./frontend-caching-rules.md) | Understand frontend cache boundaries. |
| [POS UI Rules](./pos-ui-rules.md) | Required for POS pages. |
| [Frontend Page UI UX Gate Rule](../16-ai-ide/frontend-page-ui-ux-gate-rule.md) | Read before page implementation. |

## Core Rules

- Use React with TypeScript.
- Use Tailwind CSS for styling.
- Use TanStack Query for server state.
- Use Zustand only for local UI/workflow state.
- Use IndexedDB/offline layer for persistent offline POS data.
- Do not put API calls directly inside UI components.
- Do not store server-owned data in Zustand.
- Backend authorization remains final authority.
- POS pages must be touchscreen-first, barcode-first, and fast.
- Every page must handle loading, empty, error, and disabled states.

## Folder Placement Standard

| Concern | Location |
|---|---|
| App startup | `src/bootstrap/` |
| Router and guards | `src/bootstrap/router/` |
| Layouts | `src/bootstrap/layouts/` |
| API client | `src/core/api/` |
| Auth/session helpers | `src/core/auth/` |
| Offline persistent data | `src/core/offline/` |
| Scanner/printer/cash drawer | `src/core/peripherals/` |
| Feature API calls | `src/features/[feature]/api/` |
| Feature components | `src/features/[feature]/components/` |
| Feature hooks | `src/features/[feature]/hooks/` |
| Feature services | `src/features/[feature]/services/` |
| Feature types | `src/features/[feature]/types/` |
| Route pages | `src/pages/` |
| POS shells | `src/shells/` |
| Zustand stores | `src/state/` |
| Shared business helpers | `src/shared-kernel/` |

## React Component Standard

Components should be:

- small,
- readable,
- typed,
- feature-scoped where possible,
- reusable only when genuinely shared,
- free from direct API calls,
- free from hidden business rules.

Use clear component names like `ProductForm`, `CartSummary`, `PaymentMethodSelector`, and `OfflineSyncStatusBanner`.

Avoid vague names like `DataBox`, `MainThing`, or `HandlerComponent`.

## TypeScript Standard

Rules:

- Type props explicitly.
- Avoid `any` unless unavoidable and documented.
- Keep API response types close to feature API files.
- Keep UI-only types in feature `types/`.
- Use explicit status unions where useful.
- Do not duplicate backend entity models as frontend truth.

## TanStack Query Standard

Use TanStack Query for:

- server reads,
- mutations,
- cache invalidation,
- pagination,
- search/filter state tied to server results,
- feature access data,
- tenant settings/theme reads.

Query keys must include scope:

```text
["tenant", tenantId, "catalog", "products", filters]
["tenant", tenantId, "catalog", "variant", variantId]
["tenant", tenantId, "feature-flags", userId]
```

Mutations must invalidate affected queries.

Do not use Zustand for server-owned data.

## Zustand Standard

Use Zustand only for temporary workflow/UI state:

- cart UI state,
- payment step,
- modal state,
- active POS panel,
- till session UI state,
- offline sync panel state,
- temporary wizard state.

Do not store product lists, prices, categories, permissions, feature flags, reports, or final inventory availability as source of truth in Zustand.

## API Call Standard

API calls must:

- live in `features/[feature]/api/` or `core/api/`,
- use the shared HTTP client,
- follow backend response/error contract,
- include tenant/outlet/channel context only from safe session/config,
- not be written directly inside components.

Components call hooks. Hooks call API/query layer.

## Tailwind CSS Standard

Rules:

- Use consistent spacing and layout patterns.
- Avoid random one-off values unless necessary.
- Avoid excessive shadows and decorative gradients.
- Keep POS UI operational, not decorative.
- Use readable text sizes.
- Use accessible contrast.
- Use consistent button/input/table styles.

Do not make POS screens look like marketing pages.

## Page Standard

Every page must include:

- clear title,
- clear primary action,
- readable layout,
- loading state,
- empty state,
- error state,
- disabled state,
- permission/feature access handling where needed,
- tenant theme/config where applicable.

Before implementing a page, read [Frontend Page UI UX Gate Rule](../16-ai-ide/frontend-page-ui-ux-gate-rule.md).

## POS UI Coding Standard

POS pages must preserve speed.

Rules:

- barcode/search input easy to access,
- cart total visible,
- payable amount visible,
- large touch targets,
- minimal typing,
- clear offline status,
- network-dependent payments disabled or marked offline,
- sync queue visible when needed.

Do not add unnecessary steps between scan and pay.

## Offline Frontend Standard

Persistent offline POS data belongs in `src/core/offline/`.

Use offline layer for:

- offline catalog snapshot,
- barcode lookup data,
- offline price/tax/config,
- held sales,
- offline sales queue,
- sync status,
- failed sync records.

Do not use TanStack Query cache as offline transaction queue.

Do not use localStorage for large catalog or transaction queue data.

## Feature Access UI Standard

Frontend can hide or disable unavailable actions.

But:

```text
Frontend hiding is not authorization.
Backend authorization remains final authority.
```

If user lacks access:

- hide irrelevant actions,
- disable expected actions with explanation,
- never trust UI-only checks for security.

## Error and State Standard

| State | Required Behaviour |
|---|---|
| Loading | Skeleton or clear loading indicator. |
| Empty | Explain what is missing and next action if allowed. |
| Error | Friendly error and retry where useful. |
| Disabled | Explain why if not obvious. |
| Offline | Clear offline warning. |
| Sync pending | Pending count/status for POS offline flows. |

## Frontend Code Review Checklist

- [ ] Feature spec was followed.
- [ ] UI/UX gate rule was read for page work.
- [ ] API calls are not inside components.
- [ ] TanStack Query handles server state.
- [ ] Zustand handles only local workflow state.
- [ ] Offline persistent data uses `core/offline`.
- [ ] Query keys include tenant/outlet/channel/user context where needed.
- [ ] Mutations invalidate related queries.
- [ ] Backend remains final authority.
- [ ] Loading/empty/error/disabled states exist.
- [ ] POS rules are followed if POS is affected.
- [ ] No unrelated UI redesign was added.
