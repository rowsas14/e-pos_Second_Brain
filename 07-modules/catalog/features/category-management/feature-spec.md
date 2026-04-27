---
title: "Category Management Feature Specification"
folder: "07-modules/catalog/features/category-management/"
template_type: "feature-spec"
status: "draft"
owner: "product-engineering"
last_reviewed: "2026-04-26"
tags: [feature-spec, catalog, unified-commerce, e-pos, ecommerce, multi-tenant]
---
# Category Management Feature Specification

## 1. Purpose
Define how **Category Management** works inside the Catalog module of the Unified E-POS + E-Commerce platform.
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
- Without tenant-scoped categories, product organization becomes inconsistent between POS and E-Commerce.
- Duplicate or cross-tenant category slugs can break storefront URLs and admin filtering.
- Product setup needs category attributes so only relevant attributes appear.

## 4. Scope
### 4.1 In Scope
- [ ] Create and edit tenant-scoped category records.
- [ ] Support parent-child category hierarchy.
- [ ] Maintain slug, sort order, and active flag.
- [ ] Map category attributes for product setup relevance.
### 4.2 Out of Scope
- [ ] Product creation itself.
- [ ] Storefront page design.
- [ ] Global platform category marketplace.
Scope rule: do not add unrelated modules, unapproved Phase 2 AI vision features, or behaviour that bypasses tenant/permission/feature checks.

## 5. Actors and Permissions
- **Tenant Admin / Catalog Staff:** `catalog.category.create, catalog.category.update, catalog.category.read` — Maintains tenant category tree.
- **Manager:** `catalog.category.read/update where allowed` — Can manage display order or category status if permitted.
- **Cashier:** `catalog.category.read` — Uses category shortcuts in POS product browsing.
- **E-Commerce Customer:** `catalog.category.read-public` — Browses online product categories where active.
Access rules:
- Permission family: `catalog.*`
- Feature capability / flag: `catalog.category_management`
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
1. Categories are tenant-scoped.
2. Category slug must be unique within tenant.
3. Parent category must belong to the same tenant.
4. Category attributes must map same-tenant category and attribute records.
5. Inactive categories should not appear for new product assignment or public storefront browsing unless intentionally supported for admin review.

## 7. User Workflow
### 7.1 Main Success Flow
1. Authorized user opens category management.
2. User creates or edits category name, parent, slug, sort order, and active state.
3. System validates tenant ownership, slug uniqueness, and parent relationship.
4. User optionally maps attributes required for this category.
5. System saves category and updates POS/E-Commerce filtering options.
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
- [ ] Name and slug are required.
- [ ] Slug must be unique per tenant.
- [ ] Parent category must not cross tenant.
- [ ] Category hierarchy must not create cycles.
- [ ] Category-attribute mapping must not duplicate the same attribute for the category.

## 9. Data Model Impact
| Entity/Table | C | R | U | D | Notes |
|---|---|---|---|---|---|
| categories | Y | Y | Y | N | Tenant category tree. |
| category_attributes | Y | Y | Y | Y | Maps categories to product attributes. |
| product_attributes | N | Y | N | N | Attribute definitions mapped to category. |
| products | N | Y | N | N | Products may reference category. |
Data rules: enforce same-tenant relationships, do not expose EF Core entities directly, use `variant_id` where required, and keep platform admin identity separate from tenant users.
Migration required: `No`, unless the uploaded schema changes.

## 10. API Impact
| API Area | Endpoint / Action | Notes |
|---|---|---|
| Create | POST /api/v1/catalog/categories | Create category. |
| Read | GET /api/v1/catalog/categories/{id} | Read category. |
| Update | PUT/PATCH /api/v1/catalog/categories/{id} | Update category fields. |
| List/Search | GET /api/v1/catalog/categories | List tree or filter active categories. |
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
Read impact only. Offline POS can use cached categories for browsing, but category management is online tenant administration.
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
- Category hierarchy changes.
- Slug changes.
- Category attribute mapping changes.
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
