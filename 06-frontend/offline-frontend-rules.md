---
title: "Offline Frontend Rules"
folder: "06-frontend/"
document_type: "frontend-guide"
status: "active"
owner: "frontend-team"
last_reviewed: "2026-04-27"
tags:
  - frontend
  - offline-first
  - indexeddb
  - pos
  - sync
  - caching
---

# Offline Frontend Rules

## Purpose

This file defines how the frontend supports offline-first POS behaviour.

Offline frontend data is not the same as backend PostgreSQL cache. Offline POS data must be stored locally and synced safely when connectivity returns.

---

## Related Documents

| Document | Why to Read |
|---|---|
| [Frontend Caching Rules](./frontend-caching-rules.md) | Understand frontend cache boundaries. |
| [State Management Rules](./state-management-rules.md) | Understand Zustand boundaries. |
| [POS UI Rules](./pos-ui-rules.md) | Understand cashier UI expectations. |
| [Offline Sync Backend Rules](../05-backend/offline-sync-backend-rules.md) | Understand backend sync expectations. |
| [Offline Sync Data Model](../03-data/offline-sync-data-model.md) | Understand sync data rules. |

---

## Offline Storage Placement

```text
src/core/offline/
├── syncQueue.ts
├── connectivityMonitor.ts
├── offlineCatalogStore.ts
├── offlinePriceStore.ts
├── offlineTransactionStore.ts
└── offlineSyncStatus.ts
```

Use IndexedDB or an IndexedDB wrapper for persistent offline POS data.

Do not use localStorage for large product catalogs or queued transactions.

---

## Offline Data Allowed

| Data | Offline Storage? | Notes |
|---|---:|---|
| Active product catalog snapshot | Yes | Tenant/outlet/channel scoped. |
| Barcode/SKU lookup data | Yes | Required for fast POS scan. |
| Price/tax/config needed for billing | Yes | Must be refreshed during sync. |
| Held sales | Yes | Local until synced or cleared. |
| Offline sales queue | Yes | Must be replay-safe. |
| Sync status | Yes | Visible to cashier/manager. |
| Payment gateway state | No | Network-dependent payments disabled offline. |

---

## Offline Transaction Rule

Offline POS may create local queued transactions.

Rules:

- Queue must include tenant, outlet, till, cashier, device, and timestamp.
- Queue order must be preserved where required.
- Each queued transaction must have idempotency key.
- Backend must validate again during sync.
- Conflicts must be shown for manager review where needed.
- Sensitive conflict decisions must be audit-visible after sync.

---

## Connectivity Rule

`connectivityMonitor.ts` should track:

- online,
- offline,
- reconnecting,
- syncing,
- sync failed.

Cashier UI must show clear offline/sync status.

Do not silently fail or hide pending queued sales.

---

## Payment Rule

When offline:

- cash can be allowed if configured,
- pre-configured offline-safe methods can be allowed,
- card/QR/wallet methods requiring network must be disabled or clearly marked.

Frontend must not fake successful online payment while offline.

---

## Sync UI Rule

Cashier/manager should be able to see:

- pending queue count,
- last sync status,
- failed sync count,
- conflict indicator,
- retry status.

Do not show technical JSON payloads to cashiers.

---

## TanStack Query vs Offline Store

| Concern | Use |
|---|---|
| Online server reads | TanStack Query |
| Offline POS catalog snapshot | IndexedDB offline store |
| Offline transaction queue | IndexedDB offline store |
| Temporary UI panel state | Zustand |

Do not use TanStack Query cache as the offline queue.

---

## Checklist

- [ ] Offline catalog store is tenant/outlet/channel scoped.
- [ ] Offline transaction queue has idempotency keys.
- [ ] Network-dependent payment methods are disabled offline.
- [ ] Sync status is visible.
- [ ] Backend validates synced records again.
- [ ] Offline local cache is not confused with backend PostgreSQL cache.
