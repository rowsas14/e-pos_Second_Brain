---
title: "Product Pricing Feature Specification"
folder: "07-modules/catalog/features/product-pricing/"
template_type: "feature-spec"
status: "draft"
owner: "product-engineering"
last_reviewed: "2026-04-26"
tags: [feature-spec, catalog, unified-commerce, e-pos, ecommerce, multi-tenant]
---
# Product Pricing Feature Specification

## 1. Purpose
Define how **Product Pricing** works inside the Catalog module of the Unified E-POS + E-Commerce platform.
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
- POS and E-Commerce need controlled pricing by channel, date range, currency, priority, and optional outlet override.
- Incorrect pricing causes cashier errors, order mismatch, refund disputes, and reporting issues.
- Pricing must resolve at variant level, not product master level.

## 4. Scope
### 4.1 In Scope
- [ ] Create and edit tenant price lists.
- [ ] Maintain price list channel, currency, active state, priority, and date range.
- [ ] Create variant-level price list items.
- [ ] Support optional outlet-specific price override.
### 4.2 Out of Scope
- [ ] Discount approval and coupon logic.
- [ ] Tax rate management.
- [ ] Payment collection.
Scope rule: do not add unrelated modules, unapproved Phase 2 AI vision features, or behaviour that bypasses tenant/permission/feature checks.

## 5. Actors and Permissions
- **Tenant Admin / Catalog Staff:** `catalog.price.create, catalog.price.update, catalog.price.read` — Maintains tenant price lists and price list items.
- **Manager:** `catalog.price.read/update where allowed` — Reviews or changes outlet/channel prices where permitted.
- **Cashier:** `catalog.price.read` — Uses resolved POS price during billing.
- **E-Commerce Customer:** `catalog.price.read-public` — Views resolved online price.
Access rules:
- Permission family: `catalog.*`
- Feature capability / flag: `catalog.product_pricing`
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
1. Price lists are tenant-scoped.
2. Price list channel is pos, ecommerce, or both.
3. Price list items reference variant_id.
4. A price list item may have a tenant-wide variant price or an outlet-specific override.
5. Base list_price is required; sale_price is optional.
6. Resolved prices must be frozen into sale/cart/order line pricing snapshots.

## 7. User Workflow
### 7.1 Main Success Flow
1. Authorized user opens pricing management.
2. User creates or edits price list configuration.
3. User adds variant prices and optional outlet overrides.
4. System validates tenant ownership, variant reference, date range, currency, and uniqueness rules.
5. System makes active prices available to POS and E-Commerce price resolution.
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
- [ ] Currency is required and should match supported tenant currency behaviour.
- [ ] Channel must be pos, ecommerce, or both.
- [ ] Variant must belong to same tenant as price list.
- [ ] Tenant-wide price item must be unique by price_list_id and variant_id when outlet_id is null.
- [ ] Outlet override must be unique by price_list_id, variant_id, and outlet_id.
- [ ] Sale price should not be treated as final discount history; use pricing snapshot in transactions.

## 9. Data Model Impact
| Entity/Table | C | R | U | D | Notes |
|---|---|---|---|---|---|
| price_lists | Y | Y | Y | N | Named price sets by channel/date/priority. |
| price_list_items | Y | Y | Y | Y | Variant-level pricing rows. |
| product_variants | N | Y | N | N | Variant being priced. |
| outlets | N | Y | N | N | Optional outlet override reference. |
| sale_lines | N | Y | N | N | Frozen pricing snapshot consumer. |
| order_items | N | Y | N | N | Frozen pricing snapshot consumer. |
Data rules: enforce same-tenant relationships, do not expose EF Core entities directly, use `variant_id` where required, and keep platform admin identity separate from tenant users.
Migration required: `No`, unless the uploaded schema changes.

## 10. API Impact
| API Area | Endpoint / Action | Notes |
|---|---|---|
| Create | POST /api/v1/catalog/price-lists | Create price list. |
| Read | GET /api/v1/catalog/price-lists/{id} | Read price list. |
| Update | PUT/PATCH /api/v1/catalog/price-lists/{id} | Update price list. |
| Price Item | POST /api/v1/catalog/price-lists/{id}/items | Add/update variant price. |
| Resolve | GET /api/v1/catalog/prices/resolve | Resolve price by variant/channel/outlet. |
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
Read/sync impact. Offline POS must use cached active POS/both price data and store pricing snapshot in queued transactions. Pricing edits are not offline cashier actions.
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
- Price list activation/inactivation.
- List price and sale price changes.
- Outlet-specific override changes.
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
