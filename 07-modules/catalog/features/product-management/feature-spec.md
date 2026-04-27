---
title: "Product Management Feature Specification"
folder: "07-modules/catalog/features/product-management/"
template_type: "feature-spec"
status: "draft"
owner: "product-engineering"
last_reviewed: "2026-04-26"
tags: [feature-spec, catalog, unified-commerce, e-pos, ecommerce, multi-tenant]
---
# Product Management Feature Specification

## 1. Purpose
Define how **Product Management** works inside the Catalog module of the Unified E-POS + E-Commerce platform.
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
- Without product management, POS and E-Commerce cannot share one controlled catalog foundation.
- Duplicate product setup creates pricing, stock, return-policy, and reporting inconsistencies.
- Manual catalog changes must stay tenant-scoped and must not expose platform admin or another tenant data.

## 4. Scope
### 4.1 In Scope
- [ ] Create and edit tenant-scoped product master records.
- [ ] Assign category, brand, tax class, return policy, descriptions, and POS/online sellability.
- [ ] Support product statuses such as draft, active, and archived.
- [ ] Require at least one active variant before a product becomes sellable.
### 4.2 Out of Scope
- [ ] AI product extraction workflow; document it under AI onboarding, not this feature.
- [ ] Inventory quantity updates; use inventory features and stock movement rules.
- [ ] Payment, sales, order, return, or exchange transaction processing.
Scope rule: do not add unrelated modules, unapproved Phase 2 AI vision features, or behaviour that bypasses tenant/permission/feature checks.

## 5. Actors and Permissions
- **Tenant Admin / Catalog Staff:** `catalog.product.create, catalog.product.update, catalog.product.read` — Creates and maintains tenant product master records.
- **Manager:** `catalog.product.read, catalog.product.update where allowed` — Can review or edit product data based on tenant permissions.
- **Cashier:** `catalog.product.read` — Reads sellable products during POS lookup; no master-data edit by default.
- **E-Commerce Customer:** `catalog.product.read-public` — Views active online products only.
Access rules:
- Permission family: `catalog.*`
- Feature capability / flag: `catalog.product_management`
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
1. Products are tenant-scoped and product slugs must be unique within the tenant.
2. Product master records are shared by POS and E-Commerce, but selling happens through product variants.
3. A sellable product must have at least one active variant before POS, cart, sale, or order usage.
4. Product tax class, return policy, channel sellability, and descriptions must be stored as approved product attributes from the schema.
5. Sensitive product changes should be audit-visible where they affect pricing, tax, returnability, or channel availability.

## 7. User Workflow
### 7.1 Main Success Flow
1. Authorized tenant user opens product management.
2. User creates or edits product master fields.
3. System validates tenant ownership, slug uniqueness, required fields, status, and linked references.
4. User saves product as draft or active based on variant readiness.
5. Backend persists through Application service, repository, EF Core, and audit rules where needed.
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
- [ ] Product name is required.
- [ ] Slug must be unique per tenant.
- [ ] Linked category, brand, tax class, and return policy must belong to the same tenant where tenant-scoped.
- [ ] Status must be draft, active, or archived.
- [ ] Activation must not allow a sellable product without at least one active variant.

## 9. Data Model Impact
| Entity/Table | C | R | U | D | Notes |
|---|---|---|---|---|---|
| products | Y | Y | Y | N | Product master; holds sellability, status, slug, descriptions, tax and return policy links. |
| product_variants | N | Y | N | N | Read to validate active sellable variant requirement. |
| categories | N | Y | N | N | Optional product category reference. |
| brands | N | Y | N | N | Optional brand reference. |
| tax_classes | N | Y | N | N | Optional tax class reference. |
| return_policy_types | N | Y | N | N | Required return-policy classification. |
Data rules: enforce same-tenant relationships, do not expose EF Core entities directly, use `variant_id` where required, and keep platform admin identity separate from tenant users.
Migration required: `No`, unless the uploaded schema changes.

## 10. API Impact
| API Area | Endpoint / Action | Notes |
|---|---|---|
| Create | POST /api/v1/catalog/products | Tenant-scoped product creation. |
| Read | GET /api/v1/catalog/products/{id} | Return product details with safe references. |
| Update | PUT/PATCH /api/v1/catalog/products/{id} | Update approved fields only. |
| List/Search | GET /api/v1/catalog/products | Filter by status, category, channel, search text. |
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
No. Product master maintenance is an online back-office/admin feature. POS may use cached product data, but product edits should sync from server to local POS cache through offline architecture.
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
- Product create/update/archive where business-critical fields change.
- Channel sellability, tax class, and return policy changes.
- Failed tenant ownership or authorization checks may be security logged.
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
