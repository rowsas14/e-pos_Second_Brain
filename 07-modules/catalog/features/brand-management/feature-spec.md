---
title: "Brand Management Feature Specification"
folder: "07-modules/catalog/features/brand-management/"
template_type: "feature-spec"
status: "draft"
owner: "product-engineering"
last_reviewed: "2026-04-26"
tags: [feature-spec, catalog, unified-commerce, e-pos, ecommerce, multi-tenant]
---
# Brand Management Feature Specification

## 1. Purpose
Define how **Brand Management** works inside the Catalog module of the Unified E-POS + E-Commerce platform.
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
- Without brand management, tenants cannot maintain consistent product classification and reporting by brand.
- Uncontrolled brand names create duplicate records and poor product search/filtering.
- Brand references must remain tenant-specific.

## 4. Scope
### 4.1 In Scope
- [ ] Create and edit tenant-scoped brand records.
- [ ] Maintain brand name, optional code, and status.
- [ ] Allow products to reference brands where applicable.
### 4.2 Out of Scope
- [ ] Global platform brand master.
- [ ] Supplier management.
- [ ] Product creation beyond brand assignment.
Scope rule: do not add unrelated modules, unapproved Phase 2 AI vision features, or behaviour that bypasses tenant/permission/feature checks.

## 5. Actors and Permissions
- **Tenant Admin / Catalog Staff:** `catalog.brand.create, catalog.brand.update, catalog.brand.read` — Maintains tenant-owned brand master.
- **Manager:** `catalog.brand.read/update where allowed` — Reviews brand status or naming where permitted.
- **Cashier:** `catalog.brand.read` — May indirectly see brand through product lookup if shown.
- **E-Commerce Customer:** `catalog.brand.read-public` — May filter or view products by active brand if exposed online.
Access rules:
- Permission family: `catalog.*`
- Feature capability / flag: `catalog.brand_management`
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
1. Brands are tenant-owned.
2. Brand name must be unique per tenant.
3. Brand code must be unique per tenant when present.
4. Inactive brands should not be assigned to new products unless admin policy allows review-only use.
5. Product-brand relationship must not cross tenant.

## 7. User Workflow
### 7.1 Main Success Flow
1. Authorized user opens brand management.
2. User creates or edits brand name, optional code, and status.
3. System validates tenant ownership and uniqueness.
4. User saves brand.
5. Brand becomes available for product assignment and catalog filtering.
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
- [ ] Name is required.
- [ ] Name must be unique per tenant.
- [ ] Code must be unique per tenant when not null.
- [ ] Status must be active or inactive.
- [ ] Referenced brand must belong to the same tenant as the product.

## 9. Data Model Impact
| Entity/Table | C | R | U | D | Notes |
|---|---|---|---|---|---|
| brands | Y | Y | Y | N | Tenant brand master. |
| products | N | Y | Y | N | Products may reference brand_id. |
Data rules: enforce same-tenant relationships, do not expose EF Core entities directly, use `variant_id` where required, and keep platform admin identity separate from tenant users.
Migration required: `No`, unless the uploaded schema changes.

## 10. API Impact
| API Area | Endpoint / Action | Notes |
|---|---|---|
| Create | POST /api/v1/catalog/brands | Create brand. |
| Read | GET /api/v1/catalog/brands/{id} | Read brand. |
| Update | PUT/PATCH /api/v1/catalog/brands/{id} | Update brand. |
| List/Search | GET /api/v1/catalog/brands | List by name, code, status. |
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
Read impact only if brands are shown in offline POS product lookup. Brand editing is online only.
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
- Brand create/update where product classification is affected.
- Brand inactivation if it affects product setup or storefront filtering.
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
