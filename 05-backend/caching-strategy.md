---
title: "Backend Caching Strategy"
folder: "05-backend/"
document_type: "backend-architecture"
status: "draft"
owner: "backend-team"
last_reviewed: "2026-04-27"
tags:
  - backend
  - caching
  - postgresql
  - distributed-cache
  - clean-architecture
  - multi-tenant
---

# Backend Caching Strategy

## Purpose

This file explains how PostgreSQL-backed caching should be added to the Unified E-POS + E-Commerce backend.

Caching must improve read performance without weakening tenant isolation, permission checks, feature access, inventory correctness, payment correctness, or offline sync safety.

---

## Related Documents

| Document | Why to Read |
|---|---|
| [Backend Overview](./backend-overview.md) | Understand backend boundaries. |
| [Clean Architecture Rules](./clean-architecture-rules.md) | Understand layer responsibilities. |
| [Backend Folder Structure](./backend-folder-structure.md) | Understand where cache files belong. |
| [Backend Implementation Checklist](./backend-implementation-checklist.md) | Use the final backend checklist. |
| [Database Overview](../03-data/database-overview.md) | Understand schema rules. |
| [EF Core Implementation Notes](../03-data/ef-core-implementation-notes.md) | Understand persistence and migration rules. |
| [Indexing Strategy](../03-data/indexing-strategy.md) | Understand that caching does not replace indexes. |
| [Tenant Context API Rules](../04-api/tenant-context-api-rules.md) | Understand tenant-safe API handling. |
| [Feature Access API Rules](../04-api/feature-access-api-rules.md) | Understand feature access enforcement. |

---

## Architecture Decision

Use Application-layer cache interfaces and Infrastructure-layer PostgreSQL cache implementation.

```text
Controller
  ↓
Application Service
  ↓
ICacheService / ICacheKeyService / ICacheInvalidationService
  ↓
Infrastructure PostgreSQL Cache Implementation
  ↓
PostgreSQL technical cache table
```

Rules:

- Controllers must not contain caching logic.
- Domain layer must not depend on caching.
- Application services may decide when to read, write, or invalidate cache.
- Infrastructure owns PostgreSQL cache implementation.
- Cache must never bypass tenant, permission, or feature-access checks.

---

## Backend Files to Add

```text
POS.Application/Common/Interfaces/Caching/
├── ICacheService.cs
├── ICacheKeyService.cs
└── ICacheInvalidationService.cs

POS.Infrastructure/Caching/
├── PostgresCacheService.cs
├── CacheKeyService.cs
├── CacheInvalidationService.cs
├── CacheSerializer.cs
└── CacheOptions.cs
```

| File | Purpose |
|---|---|
| `ICacheService.cs` | Application abstraction for get, set, remove, and refresh operations. |
| `ICacheKeyService.cs` | Builds tenant-safe cache keys. |
| `ICacheInvalidationService.cs` | Clears related cache after write operations. |
| `PostgresCacheService.cs` | PostgreSQL distributed cache implementation. |
| `CacheKeyService.cs` | Normalizes tenant/module/query cache keys. |
| `CacheInvalidationService.cs` | Clears product, price, setting, feature, and permission cache. |
| `CacheSerializer.cs` | Handles JSON serialization and deserialization. |
| `CacheOptions.cs` | Holds TTL, prefix, provider, and enable/disable options. |

---

## Dependency Registration

Register cache dependencies in:

```text
POS.API/Extensions/ServiceCollectionExtensions.cs
```

Register:

- Application cache interfaces
- Infrastructure cache implementations
- PostgreSQL distributed cache provider
- cache options from configuration

Do not place business caching rules in `Program.cs`.

---

## Cache Storage Rule

If the selected PostgreSQL distributed cache provider requires a table, create only one technical cache table.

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

Business data remains in the normalized schema. Cache is temporary performance storage.

---

## Tenant-Safe Cache Keys

Good examples:

```text
tenant:{tenantId}:catalog:variant:{variantId}
tenant:{tenantId}:catalog:barcode:{barcode}
tenant:{tenantId}:pricing:variant:{variantId}:outlet:{outletId}
tenant:{tenantId}:settings:{scope}:{settingKey}
tenant:{tenantId}:feature-flags:user:{userId}
tenant:{tenantId}:permissions:user:{userId}
```

Bad examples:

```text
product:{productId}
variant:{variantId}
settings:{settingKey}
permissions:{roleId}
```

A missing tenant key can become cross-tenant cache leakage.

---

## Good Cache Candidates

| Area | Cache Rule |
|---|---|
| Product detail by variant | Cache. Used by POS, E-Commerce, cart, and order flows. |
| Barcode/SKU lookup | Cache. Needed for fast POS scan. |
| Catalog search result | Cache with short TTL. |
| Category / brand list | Cache. Low-change reference data. |
| Tax class / tax rate lookup | Cache. Read-heavy calculation support. |
| Price resolution | Cache with short TTL. |
| Tenant settings / theme | Cache. Read-heavy configuration. |
| Feature flags | Cache with short TTL and invalidation. |
| Role permissions | Cache with short TTL and invalidation. |

---

## Do Not Cache Carelessly

| Area | Rule |
|---|---|
| Stock movement writes | Do not cache final decision. `stock_movements` is authoritative. |
| Final stock validation | Query database in transaction. |
| Payment capture state | Avoid or very short TTL only. |
| Offline sync processing | Do not rely on cache. Must be idempotent and auditable. |
| Return/exchange approval state | Avoid or short TTL only. |
| Till session state | Avoid or short TTL only. |

Inventory display may use a very short cache, but stock-affecting writes must validate against database state.

---

## Cache Invalidation Rules

| Write Operation | Invalidate |
|---|---|
| Product create/update/archive | Product detail, product list, search, barcode/SKU lookup. |
| Variant create/update | Variant detail, product detail, price, barcode/SKU lookup. |
| Price update | Price resolution cache. |
| Category/brand update | Catalog navigation and search cache. |
| Tax update | Tax and pricing calculation cache. |
| Tenant setting/theme update | Setting/theme cache. |
| Feature flag update | Feature access cache. |
| Role permission update | Permission cache. |

---

## TTL Recommendation

| Cache Type | TTL |
|---|---:|
| Product detail | 5–15 minutes |
| Barcode/SKU lookup | 1–5 minutes |
| Catalog search | 1–5 minutes |
| Category/brand/tax reference | 15–60 minutes |
| Price resolution | 1–5 minutes |
| Tenant settings/theme | 5–30 minutes |
| Feature flags/permissions | 1–5 minutes |
| Inventory display | 15–60 seconds maximum |
| Payment status | Avoid or very short TTL |

---

## Implementation Checklist

- [ ] Add cache interfaces in Application.
- [ ] Add PostgreSQL cache implementation in Infrastructure.
- [ ] Register cache services in API dependency injection.
- [ ] Add cache table only if provider requires it.
- [ ] Use tenant-safe cache keys.
- [ ] Define invalidation after writes.
- [ ] Avoid caching final stock/payment/offline sync decisions.
- [ ] Ensure application works correctly if cache is unavailable.
