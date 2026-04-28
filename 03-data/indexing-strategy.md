---
title: "Indexing Strategy"
folder: "03-data/"
document_type: "data-guide"
status: "active"
owner: "backend-team"
last_reviewed: "2026-04-27"
tags:
  - data
  - indexing
  - postgresql
  - performance
  - caching
---

# Indexing Strategy

## Purpose

This file explains indexing priorities for the PostgreSQL data model.

Caching may improve repeated reads, but it does not replace correct indexes.

---

## Related Documents

| Document | Why to Read |
|---|---|
| [Database Overview](./database-overview.md) | Understand the schema direction. |
| [EF Core Implementation Notes](./ef-core-implementation-notes.md) | Understand EF Core mapping. |
| [Backend Caching Strategy](../05-backend/caching-strategy.md) | Understand cache limitations. |
| [Tenant Context API Rules](../04-api/tenant-context-api-rules.md) | Understand tenant-aware access. |

---

## Main Rule

Every frequently queried tenant-scoped table should support tenant-aware indexes.

Example:

```text
(tenant_id, code)
(tenant_id, slug)
(tenant_id, status)
(tenant_id, created_at)
```

Do not rely only on cache for performance.

---

## Why Cache Does Not Replace Indexes

Cache can:

- expire,
- miss,
- be invalidated,
- be disabled,
- be unavailable,
- be bypassed during writes or validation.

First request after a cache miss still depends on PostgreSQL performance.

---

## Catalog Index Priorities

Important indexes:

| Table | Index Purpose |
|---|---|
| `products` | Tenant product listing, slug lookup, status filtering. |
| `product_variants` | Tenant SKU lookup, barcode lookup, product variant listing. |
| `categories` | Tenant category slug and tree access. |
| `brands` | Tenant brand name/code uniqueness. |
| `price_lists` | Tenant/channel/active price resolution. |
| `price_list_items` | Variant and outlet price lookup. |
| `product_images` | Product and variant image lookup. |

---

## POS Index Priorities

Important indexes:

| Table | Index Purpose |
|---|---|
| `sales` | Tenant/outlet/till/date listing. |
| `sale_lines` | Sale detail lookup. |
| `till_sessions` | Open session lookup by till. |
| `cash_movements` | Till session cash movement lookup. |

POS scan and checkout paths must remain fast.

---

## Inventory Index Priorities

Important indexes:

| Table | Index Purpose |
|---|---|
| `inventory_balances` | Tenant/outlet/variant current stock lookup. |
| `stock_movements` | Tenant/outlet/variant/date movement history. |
| `stock_reservations` | Active reservation lookup by order/variant. |
| `stock_transfers` | Outlet transfer tracking. |
| `stocktakes` | Outlet stocktake session lookup. |

Do not use cache as final stock validation.

---

## Payment and Return Index Priorities

Important indexes:

| Table | Index Purpose |
|---|---|
| `payments` | Tenant, purpose, status, idempotency key. |
| `payment_transactions` | Provider event lookup. |
| `sale_payment_allocations` | Sale payment allocation lookup. |
| `order_payment_allocations` | Order payment allocation lookup. |
| `returns` | Tenant return number and source sale/order. |
| `exchanges` | Tenant exchange number and source return. |

---

## Configuration and Access Index Priorities

Important indexes:

| Table | Index Purpose |
|---|---|
| `feature_flags` | Tenant/scope/flag lookup. |
| `tenant_settings` | Tenant/scope/key lookup. |
| `ui_themes` | Tenant default theme lookup. |
| `roles` | Tenant role code lookup. |
| `role_permissions` | Role permission lookup. |
| `tenant_user_roles` | User tenant role lookup. |
| `outlet_user_roles` | User outlet role lookup. |

These are good cache candidates, but still need indexes.

---

## Checklist

- [ ] Tenant-scoped queries have tenant-aware indexes.
- [ ] Barcode/SKU lookup is indexed.
- [ ] Product/category/price lookup is indexed.
- [ ] POS sale/till/session lookup is indexed.
- [ ] Inventory balance and movement queries are indexed.
- [ ] Payment idempotency key is indexed.
- [ ] Feature flag and permission lookup are indexed.
- [ ] Cache is not used as replacement for indexing.
