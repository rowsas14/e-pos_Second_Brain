---
title: "API Client and TanStack Query Rules"
folder: "06-frontend/"
document_type: "frontend-guide"
status: "active"
owner: "frontend-team"
last_reviewed: "2026-04-27"
tags:
  - frontend
  - api-client
  - tanstack-query
  - caching
  - tenant-context
---

# API Client and TanStack Query Rules

## Purpose

This file defines how frontend API calls and TanStack Query server-state caching must work.

TanStack Query is the frontend cache for server-owned data. Zustand must not be used as a replacement for TanStack Query.

---

## Related Documents

| Document | Why to Read |
|---|---|
| [Frontend Overview](./frontend-overview.md) | Understand frontend boundaries. |
| [Frontend Caching Rules](./frontend-caching-rules.md) | Understand cache responsibilities. |
| [State Management Rules](./state-management-rules.md) | Understand Zustand boundaries. |
| [Tenant Context API Rules](../04-api/tenant-context-api-rules.md) | Understand tenant-safe requests. |
| [Feature Access API Rules](../04-api/feature-access-api-rules.md) | Understand feature access checks. |

---

## API File Placement

Feature APIs should live inside feature folders.

```text
src/features/[feature]/api/
├── [feature]Api.ts
├── [feature]Queries.ts
└── [feature]Keys.ts
```

Core HTTP client belongs in:

```text
src/core/api/
├── http.ts
├── endpoints.ts
└── queryClient.ts
```

---

## Server State Rule

Use TanStack Query for backend-owned data.

Examples:

| Data | Use TanStack Query? |
|---|---:|
| Product list/detail | Yes |
| Barcode/SKU lookup | Yes |
| Category/brand list | Yes |
| Price lookup | Yes |
| Tenant settings/theme | Yes |
| Feature flags | Yes |
| Role/permission visibility data | Yes |
| Customer search | Yes |
| Cart local workflow | No, use Zustand |
| Offline sales queue | No, use offline store/IndexedDB |

---

## Query Key Rule

Query keys must include scope that changes the result.

Good examples:

```text
["tenant", tenantId, "catalog", "products", filters]
["tenant", tenantId, "catalog", "variant", variantId]
["tenant", tenantId, "pricing", variantId, outletId, channel]
["tenant", tenantId, "feature-flags", userId]
```

Bad examples:

```text
["products"]
["prices"]
["permissions"]
```

---

## Mutation Rule

Every mutation must decide what to invalidate.

Examples:

| Mutation | Invalidate |
|---|---|
| Product create/update | product detail, product list, catalog search, POS lookup |
| Variant update | variant detail, barcode/SKU lookup, product detail |
| Price update | price lookup and cart pricing |
| Category update | category tree/list and catalog filters |
| Theme update | tenant theme query |
| Feature flag update | feature access query |

Do not leave stale UI after write operations.

---

## Error Handling Rule

API errors must use backend error contract.

Frontend should handle:

- unauthorized,
- forbidden,
- feature not enabled,
- validation error,
- conflict,
- offline/network error.

Do not expose raw technical errors to cashiers or customers.

---

## Tenant Context Rule

Frontend must not invent tenant context.

Tenant context should come from:

- authenticated session,
- selected outlet/session,
- configured storefront context,
- backend response where appropriate.

Frontend query keys may include tenant id only after tenant context is safely known.

---

## Feature Access Rule

Frontend can hide unavailable UI actions after reading feature access data.

But:

```text
Frontend hiding is not authorization.
Backend authorization remains final authority.
```

---

## POS Query Rules

POS queries must support speed.

Use TanStack Query for online reads:

- barcode lookup,
- product search,
- price lookup,
- tax/config lookup.

Use offline layer for disconnected operation.

Do not use normal query cache as the offline transaction queue.

---

## Checklist

- [ ] API call is in `features/[feature]/api/`.
- [ ] Query key includes tenant context where needed.
- [ ] Query key includes outlet/channel/user context where result depends on it.
- [ ] Mutation invalidates affected queries.
- [ ] Server state is not stored in Zustand.
- [ ] Errors follow backend error contract.
- [ ] Feature access UI does not replace backend authorization.
