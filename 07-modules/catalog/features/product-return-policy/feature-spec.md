---
title: "Product Return Policy Feature Specification"
folder: "07-modules/catalog/features/product-return-policy/"
template_type: "feature-spec"
status: "draft"
owner: "product-engineering"
last_reviewed: "2026-04-26"
tags: [feature-spec, catalog, unified-commerce, e-pos, ecommerce, multi-tenant]
---
# Product Return Policy Feature Specification

## 1. Purpose
Define how **Product Return Policy** works inside the Catalog module of the Unified E-POS + E-Commerce platform.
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
- POS and E-Commerce returns/exchanges need a product-level returnability rule.
- Return exceptions must not be handled as ordinary sales logic.
- Cashiers need clear return policy feedback before refund or exchange actions.

## 4. Scope
### 4.1 In Scope
- [ ] Assign return policy type to product.
- [ ] Use return policy during return and exchange validation.
- [ ] Support reference types: returnable, non_returnable, exchange_only, final_sale.
- [ ] Make policy visible to POS/admin workflows where needed.
### 4.2 Out of Scope
- [ ] Full return transaction processing.
- [ ] Refund payment allocation.
- [ ] Exchange line creation.
- [ ] Custom legal policy text pages.
Scope rule: do not add unrelated modules, unapproved Phase 2 AI vision features, or behaviour that bypasses tenant/permission/feature checks.

## 5. Actors and Permissions
- **Tenant Admin / Catalog Staff:** `catalog.return-policy.update, catalog.return-policy.read` — Assigns product returnability classification.
- **Manager:** `catalog.return-policy.read/update where allowed` — Reviews return policy for products and exceptions.
- **Cashier:** `catalog.return-policy.read` — Uses returnability during return/exchange flow.
- **E-Commerce Customer:** `catalog.return-policy.read-public` — May see returnability label where storefront exposes it.
Access rules:
- Permission family: `catalog.*`
- Feature capability / flag: `catalog.product_return_policy`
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
1. Each product has a required return_policy_type_id.
2. Return policy types are reference values.
3. Returns and exchanges are separate business documents, not negative sale rows.
4. Policy checks must happen in backend during return/exchange workflows.
5. Sensitive overrides must be permission-controlled and audit-visible.

## 7. User Workflow
### 7.1 Main Success Flow
1. Authorized user sets product return policy.
2. System validates selected return policy reference.
3. During return/exchange, cashier scans or selects source transaction line.
4. Backend reads product return policy through variant/product relationship.
5. System allows, blocks, or requires manager approval depending on policy and tenant configuration.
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
- [ ] Return policy type is required on product.
- [ ] Return policy type must be one of approved reference values.
- [ ] Return/exchange source line must reference a variant connected to a product.
- [ ] Non-returnable/final sale items must not be refunded without authorized exception.
- [ ] Exchange-only items must follow exchange workflow instead of ordinary refund where applicable.

## 9. Data Model Impact
| Entity/Table | C | R | U | D | Notes |
|---|---|---|---|---|---|
| products | N | Y | Y | N | return_policy_type_id assignment. |
| return_policy_types | N | Y | N | N | Reference values. |
| returns | N | Y | N | N | Consumer of return policy validation. |
| return_lines | N | Y | N | N | Returned variant lines. |
| exchanges | N | Y | N | N | Exchange workflow consumer. |
Data rules: enforce same-tenant relationships, do not expose EF Core entities directly, use `variant_id` where required, and keep platform admin identity separate from tenant users.
Migration required: `No`, unless the uploaded schema changes.

## 10. API Impact
| API Area | Endpoint / Action | Notes |
|---|---|---|
| Update | PATCH /api/v1/catalog/products/{id}/return-policy | Assign product return policy. |
| Read | GET /api/v1/catalog/products/{id} | Read return policy. |
| Validation | POST /api/v1/returns/validate-line | Return flow validates product policy before accepting line. |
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
Read/sync impact. Offline return/exchange behaviour should use cached policy only if offline returns/exchanges are enabled; backend must revalidate on sync.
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
- Return policy changes.
- Manager-approved return/exchange exceptions.
- Rejected return/exchange caused by return policy.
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
