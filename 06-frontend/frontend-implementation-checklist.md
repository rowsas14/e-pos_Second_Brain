---
title: "Frontend Implementation Checklist"
folder: "06-frontend/"
document_type: "frontend-checklist"
status: "active"
owner: "frontend-team"
last_reviewed: "2026-04-27"
tags:
  - frontend
  - checklist
  - implementation
  - caching
  - offline-pos
---

# Frontend Implementation Checklist

## Purpose

Use this checklist before marking any frontend feature implementation as complete.

---

## Related Documents

| Document | Why to Read |
|---|---|
| [Frontend Overview](./frontend-overview.md) | Understand frontend boundaries. |
| [Frontend Folder Structure](./frontend-folder-structure.md) | Place files correctly. |
| [Frontend Caching Rules](./frontend-caching-rules.md) | Use correct cache mechanism. |
| [API Client and Query Rules](./api-client-and-query-rules.md) | Use TanStack Query correctly. |
| [State Management Rules](./state-management-rules.md) | Use Zustand correctly. |
| [Offline Frontend Rules](./offline-frontend-rules.md) | Support offline POS correctly. |

---

## Architecture Checklist

- [ ] Feature code is placed under the correct feature folder.
- [ ] Page files are route-level only.
- [ ] POS screen composition uses shells.
- [ ] Shared helpers belong in `shared-kernel`.
- [ ] Scanner/printer/cash drawer logic stays in `core/peripherals`.

---

## API and Query Checklist

- [ ] API calls are not written directly inside UI components.
- [ ] TanStack Query is used for server state.
- [ ] Query keys include tenant context where needed.
- [ ] Query keys include outlet/channel/user context where result depends on it.
- [ ] Mutations invalidate affected queries.
- [ ] Backend error contract is handled safely.

---

## Caching Checklist

- [ ] Server state uses TanStack Query.
- [ ] Offline POS persistent data uses IndexedDB/offline layer.
- [ ] Zustand is not used as server data cache.
- [ ] Offline local cache is not confused with backend PostgreSQL cache.
- [ ] Cached stock/price/display data does not bypass backend validation.
- [ ] Feature access UI visibility does not replace backend authorization.

---

## Zustand Checklist

- [ ] Zustand stores only local UI/workflow state.
- [ ] Cart/payment/till UI state is local and clear.
- [ ] Server-owned products/categories/prices are not stored as final source in Zustand.
- [ ] Offline queue is persisted outside Zustand if it must survive reload.

---

## POS Checklist

- [ ] POS UI is touchscreen-first.
- [ ] Barcode/search input is fast and accessible.
- [ ] Cart total and payable amount stay visible.
- [ ] Payment action is clear.
- [ ] Offline status is visible.
- [ ] Network-dependent payments are disabled or marked offline.
- [ ] Sync status/queue is visible where needed.

---

## Access and Validation Checklist

- [ ] Auth guard is applied where needed.
- [ ] Role guard is applied where needed.
- [ ] Feature visibility is applied where useful.
- [ ] Backend remains final authority.
- [ ] Frontend validation helps users but does not replace backend validation.
- [ ] Tenant theme/config is applied where required.

---

## Final Checklist

- [ ] Related feature spec was followed.
- [ ] Related user flow was checked if workflow is affected.
- [ ] Required frontend docs were followed.
- [ ] No unrelated module was changed.
- [ ] No custom global cache system was added.
- [ ] Implementation remains readable for AI IDE and humans.
