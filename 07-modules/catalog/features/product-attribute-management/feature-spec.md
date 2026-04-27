---
title: "Product Attribute Management Feature Specification"
folder: "07-modules/catalog/features/product-attribute-management/"
template_type: "feature-spec"
status: "draft"
owner: "product-engineering"
last_reviewed: "2026-04-26"
tags: [feature-spec, catalog, unified-commerce, e-pos, ecommerce, multi-tenant]
---
# Product Attribute Management Feature Specification

## 1. Purpose
Define how **Product Attribute Management** works inside the Catalog module of the Unified E-POS + E-Commerce platform.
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
- Tenants need configurable product attributes such as size, color, storage, or volume.
- Variant-defining attributes must be controlled so variants can be uniquely identified.
- Product setup should show only relevant attributes for a category.

## 4. Scope
### 4.1 In Scope
- [ ] Create and edit tenant-owned product attributes.
- [ ] Maintain data type, variant-defining flag, and status.
- [ ] Create selectable attribute values.
- [ ] Map attributes to categories with required and display-order settings.
### 4.2 Out of Scope
- [ ] Hard-coded global attribute templates.
- [ ] Variant creation itself.
- [ ] AI field extraction synonym learning.
Scope rule: do not add unrelated modules, unapproved Phase 2 AI vision features, or behaviour that bypasses tenant/permission/feature checks.

## 5. Actors and Permissions
- **Tenant Admin / Catalog Staff:** `catalog.attribute.create, catalog.attribute.update, catalog.attribute.read` — Maintains tenant product attributes and selectable values.
- **Manager:** `catalog.attribute.read/update where allowed` — Reviews category attribute setup.
Access rules:
- Permission family: `catalog.*`
- Feature capability / flag: `catalog.product_attribute_management`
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
1. Product attributes are tenant-owned.
2. Attribute code must be unique per tenant.
3. Selectable values belong to one attribute and use unique value_code per attribute.
4. Category attributes must map same-tenant category and attribute records.
5. Variant attribute values must use values from the same attribute.

## 7. User Workflow
### 7.1 Main Success Flow
1. Authorized user opens attribute management.
2. User creates attribute with code, name, data type, variant-defining flag, and status.
3. User adds selectable values where data type requires value options.
4. User maps attribute to relevant categories.
5. System validates uniqueness, tenant ownership, and category mapping rules.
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
- [ ] Attribute code and name are required.
- [ ] Data type must be text, number, boolean, or select.
- [ ] Attribute code must be unique per tenant.
- [ ] Value code must be unique per attribute.
- [ ] Category and attribute in category_attributes must belong to same tenant.

## 9. Data Model Impact
| Entity/Table | C | R | U | D | Notes |
|---|---|---|---|---|---|
| product_attributes | Y | Y | Y | N | Tenant attribute definitions. |
| attribute_values | Y | Y | Y | Y | Selectable values for attributes. |
| category_attributes | Y | Y | Y | Y | Category-to-attribute mapping. |
| variant_attribute_values | N | Y | N | N | Read impact for variant usage. |
Data rules: enforce same-tenant relationships, do not expose EF Core entities directly, use `variant_id` where required, and keep platform admin identity separate from tenant users.
Migration required: `No`, unless the uploaded schema changes.

## 10. API Impact
| API Area | Endpoint / Action | Notes |
|---|---|---|
| Create | POST /api/v1/catalog/attributes | Create attribute. |
| Read | GET /api/v1/catalog/attributes/{id} | Read attribute. |
| Update | PUT/PATCH /api/v1/catalog/attributes/{id} | Update attribute. |
| Values | POST /api/v1/catalog/attributes/{id}/values | Create selectable value. |
| Category Map | POST /api/v1/catalog/categories/{categoryId}/attributes | Map attribute to category. |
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
No direct offline cashier action. Cached attribute data may support POS/product display, but attribute setup is online tenant configuration.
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
- Variant-defining flag changes.
- Attribute value changes used by existing variants.
- Category attribute requirement changes.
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
