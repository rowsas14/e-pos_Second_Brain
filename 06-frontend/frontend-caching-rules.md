---
title: "Frontend Caching Rules"
folder: "06-frontend/"
document_type: "frontend-guide"
status: "active"
owner: "frontend-team"
last_reviewed: "2026-04-27"
tags:
  - frontend
  - caching
  - tanstack-query
  - indexeddb
  - zustand
  - offline-pos
---

# Frontend Caching Rules

## Purpose

This file explains how frontend caching should work in the Unified E-POS + E-Commerce frontend.

Frontend caching is required for UI speed and offline POS support, but it must not replace backend validation, tenant isolation, permission checks, or feature access checks.

---

## Related Documents

| Document | Why to Read |
|---|---|
| [Frontend Overview](./frontend-overview.md) | Understand frontend responsibilities. |
| [Frontend Folder Structure](./frontend-folder-structure.md) | Understand where caching files belong. |
| [API Client and Query Rules](./api-client-and-query-rules.md) | Understand TanStack Query usage. |
| [State Management Rules](./state-management-rules.md) | Understand Zustand boundaries. |
| [Offline Frontend Rules](./offline-frontend-rules.md) | Understand offline POS behaviour. |
| [Feature Access UI Rules](./feature-access-ui-rules.md) | Understand UI access visibility. |
| [Backend Caching Strategy](../05-backend/caching-strategy.md) | Understand backend PostgreSQL caching. |

---

## Core Decision

Use three separate frontend state/caching mechanisms.

| Need | Tool |
|---|---|
| Server data cache | TanStack Query |
| Offline POS persistent data | IndexedDB through `core/offline/` |
| Temporary UI/workflow state | Zustand |

Do not mix these responsibilities.

---

## TanStack Query Cache

Use TanStack Query for backend-owned server state.

Good candidates:

- product list
- product detail
- barcode/SKU lookup
- category list
- brand list
- price lookup
- tenant settings
- feature flags
- role/permission UI visibility
- customer search
- order list
- report filters

Rules:

- Query keys must include tenant/channel/outlet/user context where data depends on them.
- Mutations must invalidate related queries.
- Do not store long-lived server records in Zustand.
- Backend remains final authority.

---

## IndexedDB / Offline POS Cache

Use IndexedDB through the offline layer for offline POS data.

Offline POS can store:

- active product catalog snapshot,
- barcode/SKU lookup data,
- price/tax/config values needed for billing,
- held sales,
- offline sales queue,
- sync status,
- failed sync records.

Rules:

- Offline data must be scoped by tenant, outlet, till, and device where needed.
- Offline transactions must be queued safely.
- Backend must validate synced transactions again.
- Network-dependent payment methods must be disabled or clearly marked while offline.
- Offline cache is not the same as backend PostgreSQL cache.

---

## Zustand State

Use Zustand only for temporary client/workflow state.

Allowed:

- cart UI state,
- till session UI state,
- payment step state,
- modal state,
- active POS screen state,
- offline sync panel state,
- temporary form wizard state.

Not allowed:

- full product list from backend,
- category list as source of truth,
- price list as source of truth,
- role permissions as final authority,
- inventory final availability decision.

---

## Cache Safety Rules

| Area | Frontend Rule |
|---|---|
| Tenant isolation | Query/offline keys must include tenant where needed. |
| Permissions | UI can hide actions, but backend authorizes. |
| Feature access | UI can hide disabled features, but backend checks again. |
| Inventory | Frontend can display cached stock, but backend validates final sale/sync. |
| Payments | Do not trust cached payment status as final. |
| Offline sales | Queue locally, then backend validates during sync. |

---

## Query Key Examples

Good:

```text
["tenant", tenantId, "catalog", "products", filters]
["tenant", tenantId, "catalog", "variant", variantId]
["tenant", tenantId, "pos", "barcode", barcode]
["tenant", tenantId, "settings", scope, key]
["tenant", tenantId, "feature-flags", userId]
```

Bad:

```text
["products"]
["variant", variantId]
["permissions"]
["settings"]
```

---

## Invalidation Examples

| Mutation | Invalidate |
|---|---|
| Product update | Product detail, product list, search, POS lookup. |
| Variant update | Variant detail, barcode/SKU lookup, product detail. |
| Price update | Price lookup and cart pricing queries. |
| Category update | Category tree/list and catalog search filters. |
| Theme update | Tenant theme/config query. |
| Feature flag update | Feature access query. |

---

## Do Not Do

- Do not build a custom global frontend cache system.
- Do not use Zustand as server data cache.
- Do not trust frontend cache for security.
- Do not allow POS payment through network-dependent methods while offline.
- Do not let cached stock bypass backend validation.
- Do not mix offline queue data with normal TanStack Query cache.

---

## Checklist

- [ ] Server data uses TanStack Query.
- [ ] Offline POS data uses IndexedDB/offline layer.
- [ ] Zustand is only for local workflow state.
- [ ] Query keys include tenant context where needed.
- [ ] Mutations invalidate affected queries.
- [ ] Offline queue is visible to cashier/manager where needed.
- [ ] Backend remains final authority.
