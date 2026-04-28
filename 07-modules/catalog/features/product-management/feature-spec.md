---
title: "Product Management Feature Specification"
folder: "07-modules/catalog/features/product-management/"
template_type: "feature-spec"
status: "draft"
owner: "product-engineering"
last_reviewed: "2026-04-27"
tags: [feature-spec, catalog, postgresql-cache, unified-commerce, e-pos, ecommerce, multi-tenant]
---
# Product Management Feature Specification
## 1. Purpose
Create/edit/archive tenant product master records shared by POS and E-Commerce.

This feature must follow tenant isolation, configurable feature access, Catalog schema rules, and backend PostgreSQL caching rules where applicable.
## 2. Related Documents
- [Product Scope](../../../../01-product/project-scope.md)
- [System Overview](../../../../02-architecture/system-overview.md)
- [Tenancy Model](../../../../02-architecture/tenancy-model.md)
- [Role Permission Capability Model](../../../../02-architecture/role-permission-capability-model.md)
- [Product Catalog Entities](../../../../03-data/entities/product-catalog-entities.md)
- [API Overview](../../../../04-api/api-overview.md)
- [Backend Overview](../../../../05-backend/backend-overview.md)
- [Backend Caching Strategy](../../../../05-backend/caching-strategy.md)
- [Frontend Overview](../../../../06-frontend/frontend-overview.md)
- [Feature History](./feature-history.md)
## 3. Problem Statement
Catalog staff need one tenant product master. Product reads are frequent in admin, POS lookup, and online listing.
## 4. Scope
### In Scope
- Document and implement only this Catalog feature behaviour.
- Enforce tenant, permission, feature access, and schema rules.
- Apply PostgreSQL cache rules only where the feature uses read caching.
### Out of Scope
- Unapproved Phase 2 AI vision features.
- Cross-tenant/global catalog behaviour.
- Unrelated modules or implementation code inside documentation.
## 5. Actors and Permissions
Required permissions:
- `catalog.product.create`
- `catalog.product.update`
- `catalog.product.read`

Rules:
- Permission family: `catalog.*`
- Tenant role permissions are configurable per customer/tenant.
- Feature access is Platform Admin assigned and tenant-configured.
- Backend authorization is mandatory; frontend visibility is not authorization.
## 6. Business Rules
Product slug is unique per tenant; every sellable product needs at least one active variant; product master does not replace variant-level pricing/stock/cart/sale/order logic.

Caching:
- Yes. Cache product detail/list/search with tenant-safe keys.
- Invalidate product detail, list, search, channel, and image metadata cache after writes.
## 7. User Workflow
1. User opens the feature from Catalog UI, POS, E-Commerce, or API.
2. Frontend sends tenant-aware request.
3. Backend validates JWT, tenant, permission, and feature access.
4. Application service applies business rules.
5. Repository reads/writes PostgreSQL.
6. If cache is used, backend reads or invalidates tenant-safe cache.
7. API returns DTO response, not EF Core entity.
## 8. Validation Rules
- [ ] Tenant context is required.
- [ ] Same-tenant relationships are enforced.
- [ ] Permission and feature access are checked in backend.
- [ ] Feature-specific identifiers, codes, slugs, SKU, barcode, or references are validated where applicable.
- [ ] Cache keys include `tenant_id` when cache is used.
- [ ] Cache invalidation is defined for write operations.
## 9. Data Model Impact
| Entity / Table | Touched? | Notes |
|---|---:|---|
| `products` | Yes | Follow schema and tenant rules. |
| `product_variants` | Yes | Follow schema and tenant rules. |
| `categories` | Yes | Follow schema and tenant rules. |
| `brands` | Yes | Follow schema and tenant rules. |
| `tax_classes` | Yes | Follow schema and tenant rules. |
| `return_policy_types` | Yes | Follow schema and tenant rules. |
| `product_images` | Yes | Follow schema and tenant rules. |

Rules:
- Do not create business cache tables such as `product-management_cache`.
- Use only the technical PostgreSQL distributed cache table if the cache provider requires it.
- Use `variant_id` where product, stock, cart, sale, or order flows require it.
- Migration required: `No`, unless schema changes are separately approved.
## 10. API Impact
API actions must resolve tenant context before cache key creation.

| API Concern | Rule |
|---|---|
| Auth | JWT/RBAC required where protected. |
| Feature access | Backend checks before returning data. |
| Cache | Cached responses must not bypass tenant or permission checks. |
| Error | Use standard error contract. |
## 11. Backend Impact
- API layer owns controller/request/response only.
- Application owns workflow, validation, DTOs, and cache interface usage.
- Domain stays pure and has no cache dependency.
- Infrastructure owns EF Core repositories and PostgreSQL cache implementation.
- Do not use CQRS; use Service Pattern and Repository Pattern.
## 12. Frontend Impact
- Use `features/catalog/api/` for API functions and TanStack Query hooks.
- Use `features/catalog/components/` for feature UI.
- Use Zustand only for local workflow state.
- Backend remains final authority.
- POS-related UI must remain fast, barcode-first, and touchscreen-friendly.
## 13. Offline / Sync Impact
| Item | Rule |
|---|---|
| Offline impact | Read support only unless POS offline flow exists. |
| Queue required | No for normal catalog management. |
| Conflict | Backend validates synced POS data again. |
| Cache relation | Offline local cache and backend PostgreSQL cache are different concerns. |
## 14. Audit and Reporting Impact
| Area | Required? | Notes |
|---|---:|---|
| Audit log | Yes | Required for create/update/archive or sensitive catalog changes. |
| Reporting | Feature-specific | Only where visibility, pricing, or sales behaviour is affected. |
| Cache trace | Optional | Useful for debugging invalidation. |
## 15. Acceptance Checklist
- [ ] Related docs are linked.
- [ ] Tenant isolation is documented.
- [ ] Permission and feature access rules are documented.
- [ ] Data/API/backend/frontend impact is clear.
- [ ] Cache key includes tenant context if caching is used.
- [ ] Cache invalidation is defined where writes affect cached data.
- [ ] No business cache table is introduced.
- [ ] No unrelated module is added.
## 16. Open Questions
| Question | Owner | Needed Before |
|---|---|---|
| Does this feature require outlet/channel-specific cache key? | Backend | Implementation |
