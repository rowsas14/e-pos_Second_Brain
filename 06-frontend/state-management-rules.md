---
title: "State Management Rules"
folder: "06-frontend/"
document_type: "frontend-guide"
status: "active"
owner: "frontend-team"
last_reviewed: "2026-04-27"
tags:
  - frontend
  - zustand
  - tanstack-query
  - state-management
  - caching
---

# State Management Rules

## Purpose

This file explains what belongs in Zustand, what belongs in TanStack Query, and what belongs in offline persistent storage.

Wrong state placement causes stale data, security mistakes, and POS workflow bugs.

---

## Related Documents

| Document | Why to Read |
|---|---|
| [Frontend Caching Rules](./frontend-caching-rules.md) | Understand frontend cache boundaries. |
| [API Client and Query Rules](./api-client-and-query-rules.md) | Understand server state caching. |
| [Offline Frontend Rules](./offline-frontend-rules.md) | Understand offline POS storage. |
| [POS UI Rules](./pos-ui-rules.md) | Understand POS workflow state. |

---

## Main Rule

```text
Server state → TanStack Query
Offline persistent POS data → IndexedDB / core offline layer
Temporary UI workflow → Zustand
Final validation → Backend
```

---

## Zustand Should Store

Allowed Zustand state:

- current cart UI state,
- payment step state,
- selected customer in active POS session,
- modal open/close state,
- till session UI state,
- active POS panel/tab,
- offline sync panel state,
- temporary form wizard state.

Zustand is good for local interaction flow.

---

## Zustand Should Not Store

Do not use Zustand as server cache for:

- product list,
- category list,
- brand list,
- price list,
- inventory balance source of truth,
- role permissions as final authority,
- feature flags as final authority,
- report data.

Use TanStack Query for these.

---

## TanStack Query Should Store

Use TanStack Query for backend-owned data:

- products,
- variants,
- categories,
- brands,
- prices,
- customers,
- orders,
- feature flags,
- tenant settings,
- reports,
- search results.

Mutations must invalidate affected queries.

---

## Offline Store Should Store

Use IndexedDB/offline layer for:

- offline product catalog snapshot,
- barcode lookup data,
- offline prices/tax/config,
- held sales,
- offline sales queue,
- sync status,
- failed sync records.

This data must be scoped by tenant/outlet/device where needed.

---

## POS State Example

| State | Tool |
|---|---|
| Current scanned cart | Zustand |
| Product lookup result online | TanStack Query |
| Offline product lookup data | IndexedDB/offline store |
| Payment step UI | Zustand |
| Saved transaction queue | IndexedDB/offline store |
| Sync status panel open/close | Zustand |

---

## Security Rule

Frontend state is not security.

Even if Zustand or TanStack Query says a user has access, backend must still check:

- JWT,
- tenant,
- role permission,
- feature access,
- business rule.

---

## Checklist

- [ ] Server-owned data uses TanStack Query.
- [ ] Offline persistent data uses offline store.
- [ ] Zustand contains only local workflow/UI state.
- [ ] Mutations invalidate queries.
- [ ] State is tenant/outlet scoped where needed.
- [ ] Backend remains final authority.
