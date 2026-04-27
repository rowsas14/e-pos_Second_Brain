---
title: "Supplier Management Feature Specification"
folder: "07-modules/catalog/features/supplier-management/"
template_type: "feature-spec"
status: "draft"
owner: "product-engineering"
last_reviewed: "2026-04-26"
tags: [feature-spec, catalog, unified-commerce, e-pos, ecommerce, multi-tenant]
---
# Supplier Management Feature Specification

## 1. Purpose
Define how **Supplier Management** works inside the Catalog module of the Unified E-POS + E-Commerce platform.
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
- Catalog needs supplier context for product setup and procurement relationships.
- Supplier details and product-supplier links must remain tenant-owned.
- Primary supplier rules prevent ambiguous purchasing context.

## 4. Scope
### 4.1 In Scope
- [ ] Create and edit supplier master records.
- [ ] Manage supplier addresses and primary address flag.
- [ ] Map products to suppliers with supplier SKU, purchase price, lead time, primary flag, and status.
### 4.2 Out of Scope
- [ ] Full purchase order, GRN, or ERP procurement workflow.
- [ ] Inventory receipt posting.
- [ ] Global supplier directory shared across tenants.
Scope rule: do not add unrelated modules, unapproved Phase 2 AI vision features, or behaviour that bypasses tenant/permission/feature checks.

## 5. Actors and Permissions
- **Tenant Admin / Catalog Staff:** `catalog.supplier.create, catalog.supplier.update, catalog.supplier.read` — Maintains supplier master and product supplier mapping.
- **Inventory Staff:** `catalog.supplier.read/update where allowed` — Uses supplier information for procurement-related product context.
- **Manager:** `catalog.supplier.read` — Reviews supplier/product relationship where permitted.
Access rules:
- Permission family: `catalog.*`
- Feature capability / flag: `catalog.supplier_management`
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
1. Suppliers and supplier addresses are tenant-scoped.
2. A supplier can have multiple addresses but at most one primary address.
3. A product can map to multiple suppliers through product_suppliers.
4. A product can have at most one primary supplier.
5. Product and supplier in product_suppliers must belong to the same tenant.

## 7. User Workflow
### 7.1 Main Success Flow
1. Authorized user opens supplier management.
2. User creates supplier details and optional addresses.
3. User links supplier to tenant product if needed.
4. System validates same-tenant relationships and primary supplier/address rules.
5. System saves supplier records for catalog and inventory staff use.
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
- [ ] Supplier name is required.
- [ ] Status must be active, inactive, or blocked.
- [ ] Supplier address line1, city, and country code are required where address is created.
- [ ] Only one primary address per supplier.
- [ ] Only one primary supplier per product.
- [ ] Product-supplier mapping must be unique per product and supplier.

## 9. Data Model Impact
| Entity/Table | C | R | U | D | Notes |
|---|---|---|---|---|---|
| suppliers | Y | Y | Y | N | Tenant supplier master. |
| supplier_addresses | Y | Y | Y | Y | Supplier address records. |
| product_suppliers | Y | Y | Y | Y | Product-to-supplier mapping. |
| products | N | Y | N | N | Product reference. |
Data rules: enforce same-tenant relationships, do not expose EF Core entities directly, use `variant_id` where required, and keep platform admin identity separate from tenant users.
Migration required: `No`, unless the uploaded schema changes.

## 10. API Impact
| API Area | Endpoint / Action | Notes |
|---|---|---|
| Create | POST /api/v1/catalog/suppliers | Create supplier. |
| Read | GET /api/v1/catalog/suppliers/{id} | Read supplier. |
| Update | PUT/PATCH /api/v1/catalog/suppliers/{id} | Update supplier. |
| List/Search | GET /api/v1/catalog/suppliers | Search supplier name/status. |
| Mapping | POST /api/v1/catalog/products/{productId}/suppliers | Attach supplier to product. |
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
No cashier offline workflow. Supplier data may be read by inventory/admin features but should not be edited offline.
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
- Supplier status changes.
- Primary supplier changes.
- Purchase price or supplier SKU changes if used for procurement decisions.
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
