---
title: "Backend Implementation Checklist"
folder: "05-backend/"
document_type: "backend-checklist"
status: "active"
owner: "backend-team"
last_reviewed: "2026-04-27"
tags:
  - backend
  - checklist
  - implementation
  - clean-architecture
  - caching
---

# Backend Implementation Checklist

## Purpose

Use this checklist before marking any backend feature implementation as complete.

This checklist applies to .NET Web API, Clean Architecture, Service Pattern, Repository Pattern, PostgreSQL, and EF Core.

---

## Related Documents

| Document | Why to Read |
|---|---|
| [Backend Overview](./backend-overview.md) | Understand backend purpose. |
| [Clean Architecture Rules](./clean-architecture-rules.md) | Follow layer rules. |
| [Backend Folder Structure](./backend-folder-structure.md) | Place files correctly. |
| [Caching Strategy](./caching-strategy.md) | Read when feature uses cache. |
| [Validation Rules](./validation-rules.md) | Apply validation correctly. |
| [Exception Handling](./exception-handling.md) | Return safe errors. |
| [DTO Handling](./dto-handling.md) | Avoid exposing entities. |
| [Mapping Rules](./mapping-rules.md) | Map safely. |

---

## Architecture Checklist

- [ ] No CQRS pattern is used.
- [ ] Controller is thin.
- [ ] Application service owns the workflow.
- [ ] Domain entities hold domain rules where needed.
- [ ] Infrastructure owns EF Core, repositories, cache, and external integrations.
- [ ] Interfaces are used for services, repositories, and infrastructure contracts.
- [ ] Unit of Work is used where a transaction spans multiple writes.

---

## Tenant and Access Checklist

- [ ] Tenant context is resolved safely.
- [ ] Tenant-scoped records are filtered by tenant.
- [ ] Staff user belongs to the active tenant.
- [ ] Platform Admin and tenant users are not mixed.
- [ ] Customer records remain tenant-specific.
- [ ] RBAC permission is checked.
- [ ] Feature access is checked.
- [ ] Tenant-specific role/permission configuration is respected.

---

## Data and EF Core Checklist

- [ ] Entity relationships match the schema docs.
- [ ] Same-tenant relationships are validated.
- [ ] `variant_id` is used where product/stock/sale/order flows require it.
- [ ] Inventory writes use stock movements as the ledger.
- [ ] Inventory balances are treated as projection data.
- [ ] Returns and exchanges are separate documents.
- [ ] EF Core entities are not returned directly from APIs.
- [ ] Migrations are added only when schema changes are required.

---

## API Checklist

- [ ] Endpoint follows API naming rules.
- [ ] API versioning follows `endpoint-design.md`.
- [ ] Request model is separate from Application DTO where needed.
- [ ] Response model does not expose EF entity directly.
- [ ] Error responses follow the error contract.
- [ ] Idempotency is handled for payments, offline sync, imports, returns, and exchanges where needed.
- [ ] Pagination/filtering/sorting rules are followed for list APIs.

---

## Validation Checklist

- [ ] Required fields are validated.
- [ ] Tenant ownership is validated.
- [ ] Permission and feature access are validated.
- [ ] Business workflow rules are validated.
- [ ] Payment allocation does not exceed captured amount.
- [ ] Stock movement quantity rules are respected.
- [ ] Return/exchange source documents are valid.
- [ ] Offline sync payloads are safe to replay where applicable.

---

## Caching Checklist

Use this section only when the feature uses backend caching.

- [ ] Read [Caching Strategy](./caching-strategy.md).
- [ ] Cache key includes tenant id for tenant-scoped data.
- [ ] Cache key includes outlet/channel/user context where needed.
- [ ] Cache access does not bypass authorization.
- [ ] Feature access is checked before protected cached data is returned.
- [ ] Cache invalidation is defined after write operations.
- [ ] TTL is safe for checkout and access decisions.
- [ ] Final stock movement decisions do not rely on stale cache.
- [ ] Payment capture state is not cached carelessly.
- [ ] Offline sync processing does not rely on cache.
- [ ] Application still works correctly if cache is unavailable.

---

## Audit Checklist

- [ ] Sensitive actions write audit records.
- [ ] Discount approval/override is audit-visible.
- [ ] Refund is audit-visible.
- [ ] Stock adjustment is audit-visible.
- [ ] Offline sync conflict resolution is audit-visible.
- [ ] Feature configuration change is audit-visible.
- [ ] AI onboarding correction/deduplication is audit-visible where applicable.

---

## Final Checklist

- [ ] Feature spec was followed.
- [ ] Feature history was checked.
- [ ] Related entity docs were checked.
- [ ] Backend docs were followed.
- [ ] Tests or verification steps cover critical rules.
- [ ] No unrelated module was changed.
- [ ] Documentation history is updated if behavior changed.
