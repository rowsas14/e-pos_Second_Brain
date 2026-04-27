---
title: "Catalog Search Feature Specification"
folder: "07-modules/catalog/features/catalog-search/"
template_type: "feature-spec"
status: "draft"
owner: "product-engineering"
last_reviewed: "2026-04-26"
tags: [feature-spec, catalog, unified-commerce, e-pos, ecommerce, multi-tenant]
---
# Catalog Search Feature Specification

## 1. Purpose
Define how **Catalog Search** works inside the Catalog module of the Unified E-POS + E-Commerce platform.
This feature must support shared POS and E-Commerce catalog use while preserving tenant isolation, configurable feature access, and uploaded schema rules.

## 2. Related Documents
Read these before implementation or AI IDE code generation:
- [Product Scope](../../../../01-product/project-scope.md)
- [System Overview](../../../../02-architecture/system-overview.md)
- [Tenancy Model](../../../../02-architecture/tenancy-model.md)
- [Product Catalog Entities](../../../../03-data/entities/product-catalog-entities.md)
- [API Overview](../../../../04-api/api-overview.md)
- [Backend Overview](../../../../05-backend/backend-overview.md)
- [Frontend Overview](../../../../06-frontend/frontend-overview.md)
- [Feature History](./feature-history.md)

## 3. Problem Statement
- Cashiers need fast product lookup by barcode, SKU, or name.
- Online customers need product listing/search over active online catalog.
- Search must respect tenant isolation, channel availability, active status, variants, and feature access.

## 4. Scope
### 4.1 In Scope
- [ ] Support barcode, SKU, product name, and variant name lookup.
- [ ] Support POS channel search for active POS-sellable products/variants.
- [ ] Support E-Commerce product listing/search for active online-sellable products/variants.
- [ ] Support filtering by category, brand, status, and channel where applicable.
### 4.2 Out of Scope
- [ ] External marketplace search.
- [ ] AI visual product detection.
- [ ] Global search across tenants.
- [ ] Advanced recommendation engine.
Scope rule: do not add unrelated modules, unapproved Phase 2 AI vision features, or behaviour that bypasses tenant/permission/feature checks.

## 5. Actors and Permissions
- **Tenant Admin / Catalog Staff:** `catalog.product.read` — Searches catalog for management and maintenance.
- **Manager:** `catalog.product.read` — Finds products for review, pricing, or stock context.
- **Cashier:** `catalog.product.read-pos` — Uses barcode-first search and SKU/name fallback during POS billing.
- **E-Commerce Customer:** `catalog.product.read-public` — Searches online product listing where E-Commerce is enabled.
Access rules:
- Permission family: `catalog.*`
- Feature capability / flag: `catalog.catalog_search`
- Scope: tenant; outlet/channel only when required.
- Backend authorization required: **Yes**
- Frontend visibility is not authorization; backend checks are mandatory.

## 6. Business Rules
Shared rules:
- Tenant-scoped catalog records must belong to the active tenant.
- Platform admin identity must not mix with tenant staff identity.
- Staff users are tenant-bound.
- Default role permissions may exist, but role/feature access must be configurable per customer/tenant.
- Pricing, stock, cart, sale, and order flows use `variant_id` where applicable.
- Sensitive catalog changes must be audit-visible.
Feature-specific rules:
1. Search must be tenant-scoped.
2. POS scan should prioritize exact barcode and SKU match at variant level.
3. Search results must not expose inactive, archived, or channel-unavailable products to operational users unless admin filter allows it.
4. E-Commerce public search must show only online-eligible active products/variants.
5. POS search must remain fast and suitable for scan-add-pay flow.

## 7. User Workflow
### 7.1 Main Success Flow
1. User enters barcode, SKU, or search text.
2. Frontend calls catalog search with tenant/channel context.
3. Backend applies tenant, channel, status, and permission filters.
4. Exact barcode/SKU match can directly resolve a variant for POS add-to-cart.
5. Search results return product/variant summary for UI display.
### 7.2 Alternate / Error Flows
| Case / Error | Expected Behaviour |
|---|---|
| Missing permission | UI may hide action; backend rejects request. |
| Feature disabled | Show feature-not-enabled message. |
| Tenant mismatch | Reject request and log where security-relevant. |
| Duplicate value | Show validation error and request correction. |
```text
Actor -> Catalog action -> Tenant/permission validation -> Business validation -> Save/read result
```

## 8. Validation Rules
Common validations: required fields; tenant ownership; backend permission check; backend feature access check; Application-layer workflow consistency.
Feature-specific validations:
- [ ] Tenant context is required.
- [ ] Channel must be valid when supplied.
- [ ] Cashier POS search must return POS-eligible active variants.
- [ ] Public E-Commerce search must not expose tenant admin-only records.
- [ ] Barcode/SKU exact match must resolve to one tenant variant or return not found/duplicate handling error.

## 9. Data Model Impact
| Entity/Table | C | R | U | D | Notes |
|---|---|---|---|---|---|
| products | N | Y | N | N | Product master search fields and channel flags. |
| product_variants | N | Y | N | N | SKU/barcode/name variant lookup. |
| categories | N | Y | N | N | Category filtering. |
| brands | N | Y | N | N | Brand filtering. |
| price_list_items | N | Y | N | N | Optional resolved price display. |
| inventory_balances | N | Y | N | N | Optional stock availability display by outlet. |
Data rules: enforce same-tenant relationships, do not expose EF Core entities directly, use `variant_id` where required, and keep platform admin identity separate from tenant users.
Migration required: `No`, unless the uploaded schema changes.

## 10. API Impact
| API Area | Endpoint / Action | Notes |
|---|---|---|
| Search | GET /api/v1/catalog/search | Search product/variant by text, SKU, barcode. |
| POS Lookup | GET /api/v1/catalog/pos-lookup?barcode= | Fast POS exact barcode/SKU lookup. |
| List | GET /api/v1/catalog/products?channel= | Channel-aware product list. |
API rules: resolve tenant context safely, separate Platform Admin APIs from Tenant APIs, use JWT where required, enforce RBAC/feature access in backend, and use idempotency only for retried or sensitive writes.

## 11. Backend Impact
- **API / Presentation:** controller action, request model, response model, route.
- **Application:** service method, DTO, validator, interface, workflow validation.
- **Domain:** pure catalog entity rules where needed.
- **Infrastructure:** EF Core repository, configuration, persistence, and unit of work.
Rules: do not use CQRS; keep controllers thin; use Service Pattern and Repository Pattern.

## 12. Frontend Impact
- `features/catalog/api/`: API calls and TanStack Query hooks.
- `features/catalog/components/`: feature forms, tables, selectors, and review UI.
- `features/catalog/hooks/`: feature workflow hooks.
- `pages/`: admin/catalog page entry if needed.
- `shells/`: POS shell impact only when cashier lookup/display is affected.
- `state/`: Zustand only for local workflow state, not server state.
- `core/offline/`: read/cache impact only when offline POS depends on this data.
Rules: use TanStack Query for server state; backend remains final authority.

## 13. Offline / Sync Impact
Yes for POS read behaviour. Offline POS must search cached product, variant, price, and optionally stock data; queued sales must include resolved variant and pricing snapshot.
| Item | Rule |
|---|---|
| Offline action allowed? | Feature-specific; cashier writes must not bypass backend validation. |
| Queue required? | Only if creating POS offline transaction data. |
| Sync order important? | Yes where sales, pricing snapshot, or stock-facing data is involved. |
| Idempotency key required? | Yes for retried writes or synced transaction actions. |
| Conflict possible? | Yes where cached catalog data differs from server state. |
| Audit required? | Required for sensitive changes and conflict decisions. |

## 14. Audit and Reporting Impact
Audit needs:
- Search itself normally does not require audit.
- Failed security/tenant attempts should be logged.
- Catalog search results used in sale/order are later traceable through transaction lines.
Reporting impact is usually indirect through transaction lines, pricing snapshots, inventory visibility, or offline sync reports.

## 15. Acceptance Checklist
- [ ] Purpose, scope, and out-of-scope are clear.
- [ ] Related documents are linked.
- [ ] Actor permissions and feature access are defined.
- [ ] Tenant isolation impact is documented.
- [ ] Data model, API, backend, and frontend impacts are documented.
- [ ] Offline/sync and audit/reporting impacts are documented.
- [ ] Validation rules are testable.
- [ ] No unrelated modules or Phase 2 features are included.

## 16. Open Questions
| Question | Owner | Needed Before |
|---|---|---|
|  |  |  |
