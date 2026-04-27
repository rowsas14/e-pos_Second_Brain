---
title: "Product Channel Availability Feature Specification"
folder: "07-modules/catalog/features/product-channel-availability/"
template_type: "feature-spec"
status: "draft"
owner: "product-engineering"
last_reviewed: "2026-04-26"
tags: [feature-spec, catalog, unified-commerce, e-pos, ecommerce, multi-tenant]
---
# Product Channel Availability Feature Specification

## 1. Purpose
Define how **Product Channel Availability** works inside the Catalog module of the Unified E-POS + E-Commerce platform.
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
- The same catalog supports POS and E-Commerce, but not every product should be available in every channel.
- Uncontrolled channel availability can cause online orders for products not intended for sale online or POS lookup clutter.
- Feature behavior must stay tenant-configurable.

## 4. Scope
### 4.1 In Scope
- [ ] Control product sellability for POS and online channels.
- [ ] Use active product and active variant rules when exposing products to each channel.
- [ ] Support tenant mode: pos_only, ecommerce_only, or hybrid.
- [ ] Ensure channel availability affects listing/search, cart, POS sale, and order eligibility.
### 4.2 Out of Scope
- [ ] Subscription billing rules beyond feature access.
- [ ] E-Commerce storefront theme customization.
- [ ] Inventory reservation rules.
Scope rule: do not add unrelated modules, unapproved Phase 2 AI vision features, or behaviour that bypasses tenant/permission/feature checks.

## 5. Actors and Permissions
- **Tenant Admin / Catalog Staff:** `catalog.availability.update, catalog.availability.read` — Controls whether products are sellable in POS and/or online.
- **Manager:** `catalog.availability.read/update where allowed` — Can enable or disable channel availability if permitted.
- **Cashier:** `catalog.product.read` — Sees only POS-sellable active products/variants in POS flows.
- **E-Commerce Customer:** `catalog.product.read-public` — Sees only online-sellable active products/variants.
Access rules:
- Permission family: `catalog.*`
- Feature capability / flag: `catalog.product_channel_availability`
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
1. Product has is_sellable_pos and is_sellable_online flags.
2. Tenant mode controls whether POS, E-Commerce, or both are active for the tenant.
3. Products must be active and have at least one active variant before becoming sellable.
4. POS sale lines and cart/order items still operate at variant level.
5. Frontend may hide unavailable products, but backend must enforce channel eligibility.

## 7. User Workflow
### 7.1 Main Success Flow
1. Authorized user opens product availability settings.
2. User enables or disables POS and/or online sellability.
3. System validates tenant mode, product status, and active variant availability.
4. System saves availability settings.
5. POS and E-Commerce search/listing/resolution respect the updated availability.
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
- [ ] Product must belong to tenant.
- [ ] Tenant mode must allow the selected channel.
- [ ] Product must not be exposed as sellable without active variant.
- [ ] Archived products must not be sold in POS or E-Commerce.
- [ ] Backend must reject cart/sale/order creation for unavailable channel.

## 9. Data Model Impact
| Entity/Table | C | R | U | D | Notes |
|---|---|---|---|---|---|
| products | N | Y | Y | N | is_sellable_pos and is_sellable_online flags. |
| product_variants | N | Y | N | N | Active variant requirement. |
| tenants | N | Y | N | N | Tenant mode: pos_only, ecommerce_only, hybrid. |
| feature_flags | N | Y | N | N | Feature availability where channel modules are enabled per tenant. |
Data rules: enforce same-tenant relationships, do not expose EF Core entities directly, use `variant_id` where required, and keep platform admin identity separate from tenant users.
Migration required: `No`, unless the uploaded schema changes.

## 10. API Impact
| API Area | Endpoint / Action | Notes |
|---|---|---|
| Update | PATCH /api/v1/catalog/products/{id}/channel-availability | Update POS/online availability. |
| Read | GET /api/v1/catalog/products/{id} | Read current channel flags. |
| List/Search | GET /api/v1/catalog/products?channel=pos|ecommerce | List channel-eligible products. |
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
Read/sync impact. Offline POS must use cached POS-available products and reject products no longer eligible when synced if a critical conflict policy requires review.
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
- Channel availability changes.
- Feature flag/configuration changes affecting channel access.
- Rejected sale/order attempts caused by unavailable channel.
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
