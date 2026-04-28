---
title: "EF Core Implementation Notes"
folder: "03-data/"
document_type: "data-guide"
status: "active"
owner: "backend-team"
last_reviewed: "2026-04-27"
tags:
  - data
  - ef-core
  - postgresql
  - schema
  - caching
---

# EF Core Implementation Notes

## Purpose

This file explains how EF Core should support the PostgreSQL schema for the Unified E-POS + E-Commerce platform.

It also explains how PostgreSQL-backed distributed cache storage should be treated when caching is added.

---

## Related Documents

| Document | Why to Read |
|---|---|
| [Database Overview](./database-overview.md) | Understand the full data model direction. |
| [Schema Principles](./schema-principles.md) | Understand schema rules. |
| [Tenant Consistency Rules](./tenant-consistency-rules.md) | Understand tenant validation. |
| [Indexing Strategy](./indexing-strategy.md) | Understand important indexes. |
| [Backend Caching Strategy](../05-backend/caching-strategy.md) | Understand cache storage rules. |

---

## EF Core Role

EF Core maps the application domain and persistence model to PostgreSQL.

EF Core must support:

- tenant-scoped records,
- same-tenant relationship validation,
- normalized catalog/product/inventory/payment/return schema,
- migrations,
- indexes,
- constraints,
- technical cache table only when required.

---

## Tenant-Scoped Entity Rules

Tenant-owned entities must include tenant context where required by schema.

Examples:

- `products`
- `product_variants`
- `categories`
- `inventory_balances`
- `sales`
- `orders`
- `payments`
- `returns`
- `feature_flags`
- `tenant_settings`

Rules:

- Do not query tenant-scoped entities without tenant filter.
- Do not allow cross-tenant FK references.
- Enforce same-tenant validation in Application layer and database where practical.

---

## Variant-Level Rule

Feature implementation must respect the schema rule that sellable flows operate on `variant_id`.

This affects:

- pricing,
- stock,
- cart items,
- POS sale lines,
- E-Commerce order items,
- returns and exchange lines.

Do not attach sale/order/cart lines directly to product master when schema requires variant.

---

## Inventory Rule

Inventory uses:

```text
stock_movements = authoritative ledger
inventory_balances = projection/current view
```

Rules:

- Do not store negative stock movement quantities.
- Movement type determines direction.
- Do not use cache as final source for stock-affecting decisions.
- Use transaction boundaries for stock-affecting writes.

---

## PostgreSQL Cache Table Rule

If PostgreSQL distributed cache requires a physical table, treat it as technical infrastructure storage.

Allowed:

```text
distributed_cache
```

Not allowed:

```text
product_cache
price_cache
inventory_cache
permission_cache
tenant_settings_cache
```

Rules:

- The cache table is not a business entity.
- Do not add cache tables per module.
- Do not model cache records as domain entities.
- Do not connect business FKs to the cache table.
- Cache keys must include tenant context for tenant-scoped data.
- Cache can expire, be invalidated, or be unavailable; business logic must still work.

---

## Migration Rules

Create EF Core migrations only when schema changes are required.

Migration may be needed for:

- new business entity,
- new required column,
- new FK/index/constraint,
- provider-required distributed cache table.

Migration should not be used to hide business logic bugs.

---

## Configuration Rules

EF Core configurations should define:

- table names,
- primary keys,
- foreign keys,
- indexes,
- uniqueness rules,
- decimal precision,
- enum/reference constraints where applicable.

Keep configurations in Infrastructure persistence.

---

## Checklist

- [ ] Tenant-scoped entity has tenant handling.
- [ ] Same-tenant references are protected.
- [ ] Variant-level references are used where required.
- [ ] Inventory ledger/projection rules are respected.
- [ ] Payment/return/exchange relationships follow schema.
- [ ] Cache table is technical only if added.
- [ ] Business cache tables are not created.
- [ ] Migrations are intentional and reviewable.
