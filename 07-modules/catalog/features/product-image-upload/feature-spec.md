---
title: "Product Image Upload Feature Specification"
folder: "07-modules/catalog/features/product-image-upload/"
template_type: "feature-spec"
status: "draft"
owner: "product-engineering"
last_reviewed: "2026-04-26"
tags: [feature-spec, catalog, unified-commerce, e-pos, ecommerce, multi-tenant]
---
# Product Image Upload Feature Specification

## 1. Purpose
Define how **Product Image Upload** works inside the Catalog module of the Unified E-POS + E-Commerce platform.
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
- E-Commerce storefront and product management need product media while POS may use compact thumbnails.
- Image records must stay tenant-scoped and linked to the correct product or variant.
- Primary image rules prevent inconsistent storefront display.

## 4. Scope
### 4.1 In Scope
- [ ] Create image records for product and optional variant-specific images.
- [ ] Maintain storage key, alt text, sort order, and primary image flag.
- [ ] Support one primary product-level image and one primary variant-level image per related object.
- [ ] Preserve image URL/image data during AI onboarding import or merge where applicable.
### 4.2 Out of Scope
- [ ] Full digital asset management system.
- [ ] AI image recognition or Vision POS.
- [ ] Image editing, cropping, or CDN operations beyond storing asset reference.
Scope rule: do not add unrelated modules, unapproved Phase 2 AI vision features, or behaviour that bypasses tenant/permission/feature checks.

## 5. Actors and Permissions
- **Tenant Admin / Catalog Staff:** `catalog.image.create, catalog.image.update, catalog.image.read` — Uploads and manages product or variant images.
- **Manager:** `catalog.image.read/update where allowed` — Reviews image display order or primary image if permitted.
- **Cashier:** `catalog.image.read` — May see small product image in POS search/grid if UI uses it.
- **E-Commerce Customer:** `catalog.image.read-public` — Views product images in online storefront.
Access rules:
- Permission family: `catalog.*`
- Feature capability / flag: `catalog.product_image_upload`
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
1. Product images are tenant-scoped.
2. Each image belongs to a product and may optionally belong to a variant.
3. Variant image must belong to the same product when variant_id is present.
4. Only one primary product-level image and one primary variant-level image should exist for a related object.
5. Images support storefront and product management use; POS should avoid heavy image-first UI.

## 7. User Workflow
### 7.1 Main Success Flow
1. Authorized user opens product image section.
2. User uploads or selects an image asset and enters optional alt text.
3. System stores object storage key through approved infrastructure boundary.
4. User sets sort order and primary image where needed.
5. System saves image record and updates product/variant display.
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
- [ ] Variant, when present, must belong to same tenant and product.
- [ ] Storage key is required.
- [ ] Only one primary image per product-level or variant-level target.
- [ ] Alt text is optional but should be supported for storefront accessibility.

## 9. Data Model Impact
| Entity/Table | C | R | U | D | Notes |
|---|---|---|---|---|---|
| product_images | Y | Y | Y | Y | Product and variant image records. |
| products | N | Y | N | N | Required product owner. |
| product_variants | N | Y | N | N | Optional variant-specific image target. |
| audit_logs | Y | N | N | N | Audit sensitive changes where needed. |
Data rules: enforce same-tenant relationships, do not expose EF Core entities directly, use `variant_id` where required, and keep platform admin identity separate from tenant users.
Migration required: `No`, unless the uploaded schema changes.

## 10. API Impact
| API Area | Endpoint / Action | Notes |
|---|---|---|
| Create | POST /api/v1/catalog/products/{productId}/images | Create image record after upload. |
| Read | GET /api/v1/catalog/products/{productId}/images | List product images. |
| Update | PUT/PATCH /api/v1/catalog/images/{id} | Update alt text, sort order, primary flag. |
| Delete | DELETE /api/v1/catalog/images/{id} | Remove image record if allowed. |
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
Read impact only. Offline POS may use cached image references if required, but image upload requires online storage access.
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
- Primary image changes.
- Image deletion.
- Image changes imported or merged during AI onboarding review.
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
