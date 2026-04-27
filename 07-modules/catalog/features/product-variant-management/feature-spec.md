---
title: "Product Variant Management Feature Specification"
folder: "07-modules/catalog/features/product-variant-management/"
template_type: "feature-spec"
status: "draft"
owner: "product-engineering"
last_reviewed: "2026-04-26"
tags: [feature-spec, catalog, unified-commerce, e-pos, ecommerce, multi-tenant]
---
# Product Variant Management Feature Specification

## 1. Purpose
Define how **Product Variant Management** works inside the Catalog module of the Unified E-POS + E-Commerce platform.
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
- POS, stock, cart, sale, and order flows cannot operate correctly if sellable units are stored only at product level.
- Incorrect SKU or barcode handling causes failed scan billing and stock mismatch.
- Variant-level rules are required to support product options, limits, pricing, inventory, and transaction lines.

## 4. Scope
### 4.1 In Scope
- [ ] Create and edit tenant-scoped product variants under a product.
- [ ] Maintain SKU, optional barcode, variant name, status, weight, purchase limits, and variant signature.
- [ ] Attach selected variant-defining attributes where applicable.
- [ ] Support active, inactive, and archived variant statuses.
### 4.2 Out of Scope
- [ ] Inventory quantity posting.
- [ ] Price-list item management.
- [ ] Product image upload except variant image reference usage.
- [ ] AI duplicate detection workflow.
Scope rule: do not add unrelated modules, unapproved Phase 2 AI vision features, or behaviour that bypasses tenant/permission/feature checks.

## 5. Actors and Permissions
- **Tenant Admin / Catalog Staff:** `catalog.variant.create, catalog.variant.update, catalog.variant.read` — Maintains sellable SKU/barcode units.
- **Manager:** `catalog.variant.read/update where allowed` — Reviews SKU/barcode and sellability details.
- **Cashier:** `catalog.variant.read` — Scans barcode or searches SKU/name during billing.
- **E-Commerce Customer:** `catalog.variant.read-public` — Views online sellable variants only.
Access rules:
- Permission family: `catalog.*`
- Feature capability / flag: `catalog.product_variant_management`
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
1. Every sellable product must have at least one active variant.
2. SKU is required and unique per tenant.
3. Barcode is optional but must be unique per tenant when present.
4. Variant belongs to one product and must share the same tenant as that product.
5. Variant signature must be unique per product when used.
6. Pricing, stock, cart, sale lines, and order items must use variant_id.

## 7. User Workflow
### 7.1 Main Success Flow
1. Authorized user opens a product and chooses variant management.
2. User creates or edits SKU, barcode, name, status, limits, and attribute selections.
3. System validates product ownership, SKU/barcode uniqueness, status, and selected attribute rules.
4. User saves variant.
5. System updates read/search availability for POS and E-Commerce usage based on product and variant status.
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
- [ ] Product must belong to active tenant.
- [ ] SKU is required and unique per tenant.
- [ ] Barcode must be unique per tenant when not null.
- [ ] Selected attribute value must belong to the selected attribute.
- [ ] One attribute can appear only once per variant.
- [ ] Inactive or archived variants must not be sold in new POS/cart/order lines.

## 9. Data Model Impact
| Entity/Table | C | R | U | D | Notes |
|---|---|---|---|---|---|
| product_variants | Y | Y | Y | N | Sellable SKU/barcode unit. |
| products | N | Y | N | N | Parent product and tenant ownership. |
| variant_attribute_values | Y | Y | Y | Y | Selected attribute values per variant. |
| product_attributes | N | Y | N | N | Allowed attribute definitions. |
| attribute_values | N | Y | N | N | Allowed selectable values. |
Data rules: enforce same-tenant relationships, do not expose EF Core entities directly, use `variant_id` where required, and keep platform admin identity separate from tenant users.
Migration required: `No`, unless the uploaded schema changes.

## 10. API Impact
| API Area | Endpoint / Action | Notes |
|---|---|---|
| Create | POST /api/v1/catalog/products/{productId}/variants | Create variant under product. |
| Read | GET /api/v1/catalog/variants/{id} | Read variant details. |
| Update | PUT/PATCH /api/v1/catalog/variants/{id} | Update variant fields. |
| List/Search | GET /api/v1/catalog/variants | Search by SKU, barcode, product, status. |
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
Read impact only. Offline POS depends on cached active variants for scan/search and billing; variant edits are not cashier-side offline actions.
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
- SKU or barcode changes.
- Variant activation, inactivation, or archive.
- Attribute selection changes that affect sellable identity.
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
