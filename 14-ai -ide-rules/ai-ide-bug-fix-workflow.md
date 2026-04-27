---
title: "AI IDE Bug Fix Workflow"
folder: "16-ai-ide/"
document_type: "ai-ide-bug-fix-guide"
status: "active"
owner: "product-engineering"
last_reviewed: "2026-04-26"
tags:
  - ai-ide
  - bug-fix
  - debugging
  - feature-history
  - overall-bugs
  - overall-changelog
  - unified-commerce
  - e-pos
  - ecommerce
  - multi-tenant
---

# AI IDE Bug Fix Workflow

## Purpose

Use this file when a bug is reported and the AI IDE must understand the bug, find the related feature, fix the issue, and update the correct history files.

This guide is for bug fixing after feature documentation already exists.

The AI IDE must not randomly search or edit unrelated files.

---

## Project Context

This project is a Unified E-POS + E-Commerce multi-tenant SaaS platform.

| Area | Stack |
|---|---|
| Backend | .NET Web API with Clean Architecture |
| Backend Pattern | Service Pattern + Repository Pattern |
| Frontend | React with TypeScript |
| Styling | Tailwind CSS |
| Server State | TanStack Query |
| Client State | Zustand |
| Database | PostgreSQL |
| ORM | Entity Framework Core |
| Documentation | Obsidian / GitHub Markdown 2nd Brain |

---

## Bug Fix Rule Summary

When a bug comes:

1. Understand the bug.
2. Identify the related module and feature.
3. Read the feature documentation.
4. Read the related backend/frontend/data/API docs only if needed.
5. Fix the bug in the correct layer.
6. Verify the fix.
7. Update the feature-level history.
8. Update the overall bug log.
9. Update the overall changelog.

Do not skip documentation updates after the fix.

---

## Non-Negotiable System Rules During Bug Fix

The AI IDE must not break these rules while fixing bugs:

- Tenant isolation is mandatory.
- Platform Admin and tenant users must stay separated.
- Staff users are tenant-bound.
- Customer records are tenant-specific.
- Feature access is Platform Admin assigned and tenant configurable.
- Backend authorization is the final authority.
- Frontend feature hiding is not security.
- POS must remain touchscreen-first, barcode-first, and fast.
- Offline POS must support local queueing, auto sync, and conflict handling.
- Stock movements are the authoritative inventory ledger.
- Inventory balances are projection data.
- Variant-level rules must be preserved where the schema requires `variant_id`.
- Returns and exchanges must not be converted into ordinary sale rows.
- Sensitive actions must remain audit-visible.

---

## Files to Read First for Every Bug

Read these files before starting the bug fix.

| File | Why to Read |
|---|---|
| [10-testing-quality/bug-handling-rules.md](../10-testing-quality/bug-handling-rules.md) | Understand project bug handling rules. |
| [13-project-history/overall-bugs.md](../13-project-history/overall-bugs.md) | Check if the bug is already known or related to an existing bug. |
| [13-project-history/overall-changelog.md](../13-project-history/overall-changelog.md) | Check recent changes that may have caused the bug. |

If these files were already read in the same debugging session, do not read them again unless the bug scope changes.

---

## Files to Read After Identifying the Feature

After the related feature is found, read:

| File | Required? | Why to Read |
|---|---:|---|
| `07-modules/[module-name]/features/[feature-name]/feature-spec.md` | Yes | Understand expected behaviour, rules, data impact, API impact, backend impact, frontend impact, and offline impact. |
| `07-modules/[module-name]/features/[feature-name]/feature-history.md` | Yes | Check previous bugs, fixes, and changes for this feature. |
| Related user flow | If workflow bug | Understand expected user action sequence. |
| Related entity file | If data bug | Understand affected tables, relationships, and constraints. |
| Backend implementation guide | If backend bug | Follow backend layer and architecture rules. |
| Frontend implementation guide | If frontend bug | Follow frontend architecture, state, query, and UI rules. |

---

## How to Identify the Related Feature

Use the bug description to find the feature.

| Bug Area | Likely Module / Feature |
|---|---|
| Product create/edit | `07-modules/catalog/features/product-management/` |
| Product variant, SKU, barcode | `07-modules/catalog/features/product-variant-management/` |
| Product image upload | `07-modules/catalog/features/product-image-upload/` |
| Category issue | `07-modules/catalog/features/category-management/` |
| Brand issue | `07-modules/catalog/features/brand-management/` |
| Supplier issue | `07-modules/catalog/features/supplier-management/` |
| Attribute or variant value issue | `07-modules/catalog/features/product-attribute-management/` |
| Price issue | `07-modules/catalog/features/product-pricing/` |
| POS product visibility | `07-modules/catalog/features/product-channel-availability/` |
| Product returnability | `07-modules/catalog/features/product-return-policy/` |
| Search issue | `07-modules/catalog/features/catalog-search/` |

For modules not yet documented, use the closest source documents and do not invent missing feature folders.

---

## Entity Files to Read by Bug Area

Read only the entity files affected by the bug.

| Bug Area | Entity File |
|---|---|
| Platform admin | [platform-admin-entities.md](../03-data/entities/platform-admin-entities.md) |
| Tenant / outlet | [tenant-outlet-entities.md](../03-data/entities/tenant-outlet-entities.md) |
| Identity / access | [identity-access-entities.md](../03-data/entities/identity-access-entities.md) |
| Catalog / product | [product-catalog-entities.md](../03-data/entities/product-catalog-entities.md) |
| Inventory / stock | [inventory-entities.md](../03-data/entities/inventory-entities.md) |
| Customer | [customer-entities.md](../03-data/entities/customer-entities.md) |
| POS sales | [pos-sales-entities.md](../03-data/entities/pos-sales-entities.md) |
| E-Commerce | [ecommerce-entities.md](../03-data/entities/ecommerce-entities.md) |
| Discounts / coupons | [discounts-coupons-entities.md](../03-data/entities/discounts-coupons-entities.md) |
| Payments / refunds | [payments-entities.md](../03-data/entities/payments-entities.md) |
| Returns / exchanges | [returns-exchanges-entities.md](../03-data/entities/returns-exchanges-entities.md) |
| Logistics / delivery | [logistics-entities.md](../03-data/entities/logistics-entities.md) |
| Tax / receipt / audit / config | [tax-receipt-audit-configuration-entities.md](../03-data/entities/tax-receipt-audit-configuration-entities.md) |

---

## User Flow Files to Read for Workflow Bugs

Read the related user flow only when the bug affects the user journey.

| Bug Type | User Flow |
|---|---|
| Cashier scan, add to cart, and pay | [scan-add-pay.md](../08-user-flows/cashier/scan-add-pay.md) |
| Cash payment | [cash-payment.md](../08-user-flows/cashier/cash-payment.md) |
| Card / QR / wallet payment | [non-cash-payment.md](../08-user-flows/cashier/non-cash-payment.md) |
| Split payment | [split-payment.md](../08-user-flows/cashier/split-payment.md) |
| Discount approval | [discount-request.md](../08-user-flows/cashier/discount-request.md) |
| Hold sale | [hold-sale.md](../08-user-flows/cashier/hold-sale.md) |
| Recall sale | [recall-sale.md](../08-user-flows/cashier/recall-sale.md) |
| Return | [return-flow.md](../08-user-flows/cashier/return-flow.md) |
| Exchange | [exchange-flow.md](../08-user-flows/cashier/exchange-flow.md) |
| Start till session | [start-session.md](../08-user-flows/cashier/start-session.md) |
| Close till session | [close-session.md](../08-user-flows/cashier/close-session.md) |

---

## Backend Bug Fix Reading

If the bug is backend-related, read:

| File | Why |
|---|---|
| [backend-implement.md](./backend-implement.md) | Backend implementation workflow for documented features. |
| [05-backend/backend-overview.md](../05-backend/backend-overview.md) | Backend purpose and boundaries. |
| [05-backend/clean-architecture-rules.md](../05-backend/clean-architecture-rules.md) | Layer rules and no-CQRS rule. |
| [05-backend/backend-folder-structure.md](../05-backend/backend-folder-structure.md) | Correct backend file placement. |
| [05-backend/validation-rules.md](../05-backend/validation-rules.md) | Backend validation responsibilities. |
| [05-backend/exception-handling.md](../05-backend/exception-handling.md) | Safe error handling. |
| [05-backend/authentication-authorization.md](../05-backend/authentication-authorization.md) | JWT, RBAC, and tenant user rules. |
| [05-backend/feature-access-handling.md](../05-backend/feature-access-handling.md) | Feature access enforcement. |
| [05-backend/dto-handling.md](../05-backend/dto-handling.md) | DTO request/response rules. |
| [05-backend/mapping-rules.md](../05-backend/mapping-rules.md) | Safe mapping rules. |

Read conditional backend docs only if needed:

| Condition | File |
|---|---|
| Offline sync bug | [offline-sync-backend-rules.md](../05-backend/offline-sync-backend-rules.md) |
| Idempotency bug | [idempotency-rules.md](../04-api/idempotency-rules.md) |
| Concurrency bug | [concurrency-rules.md](../04-api/concurrency-rules.md) |
| Pagination/search bug | [pagination-filtering-sorting.md](../04-api/pagination-filtering-sorting.md) |
| EF Core / migration bug | [ef-core-implementation-notes.md](../03-data/ef-core-implementation-notes.md) |
| Indexing/performance bug | [indexing-strategy.md](../03-data/indexing-strategy.md) |

---

## Frontend Bug Fix Reading

If the bug is frontend-related, read:

| File | Why |
|---|---|
| [frontend-implement.md](./frontend-implement.md) | Frontend implementation workflow for documented features. |
| [06-frontend/frontend-overview.md](../06-frontend/frontend-overview.md) | Frontend purpose and boundaries. |
| [06-frontend/frontend-folder-structure.md](../06-frontend/frontend-folder-structure.md) | Correct frontend file placement. |
| [06-frontend/react-architecture-rules.md](../06-frontend/react-architecture-rules.md) | React feature architecture rules. |
| [06-frontend/api-client-and-query-rules.md](../06-frontend/api-client-and-query-rules.md) | TanStack Query and API client rules. |
| [06-frontend/state-management-rules.md](../06-frontend/state-management-rules.md) | Zustand usage rules. |
| [06-frontend/component-design-rules.md](../06-frontend/component-design-rules.md) | Component structure rules. |
| [06-frontend/form-validation-rules.md](../06-frontend/form-validation-rules.md) | Frontend validation rules. |
| [06-frontend/feature-access-ui-rules.md](../06-frontend/feature-access-ui-rules.md) | Role/feature UI visibility rules. |

Read conditional frontend docs only if needed:

| Condition | File |
|---|---|
| POS UI bug | [pos-ui-rules.md](../06-frontend/pos-ui-rules.md) |
| Offline UI bug | [offline-frontend-rules.md](../06-frontend/offline-frontend-rules.md) |
| Scanner/printer bug | [scanner-printer-integration.md](../06-frontend/scanner-printer-integration.md) |
| Theme/config bug | [theme-and-configuration-rules.md](../06-frontend/theme-and-configuration-rules.md) |
| Route/guard bug | [routing-and-guards.md](../06-frontend/routing-and-guards.md) |

---

## Bug Investigation Flow

Follow this flow before editing code:

```text
Bug report
  ↓
Identify affected module and feature
  ↓
Read feature-spec.md
  ↓
Read feature-history.md
  ↓
Read related entity/user-flow/backend/frontend docs
  ↓
Reproduce or reason through expected vs actual behaviour
  ↓
Find root cause
  ↓
Fix in the correct layer
  ↓
Verify
  ↓
Update feature-history.md
  ↓
Update overall-bugs.md
  ↓
Update overall-changelog.md
```

---

## Root Cause Classification

Classify the bug before fixing.

| Type | Meaning |
|---|---|
| Requirement misunderstanding | Implementation does not match feature spec. |
| Validation gap | Invalid data or action was allowed. |
| Tenant isolation bug | Data or action crosses tenant boundary. |
| Permission bug | User can perform action without correct permission. |
| Feature access bug | Disabled feature is still accessible. |
| API contract bug | Request/response/error format does not match API docs. |
| Backend workflow bug | Application service logic is wrong. |
| Data model bug | Entity, relationship, FK, or constraint usage is wrong. |
| Frontend state bug | Zustand or local UI state behaves incorrectly. |
| Server state bug | TanStack Query cache, invalidation, or fetch logic is wrong. |
| Offline sync bug | Queueing, replay, conflict, or idempotency is wrong. |
| POS UX bug | Cashier workflow is slow, confusing, or not touch-friendly. |

---

## Fix Placement Rule

Fix the bug in the correct place.

| Bug Cause | Correct Fix Location |
|---|---|
| API route/request/response issue | API / Presentation |
| Workflow/business validation issue | Application service / validator |
| Entity rule issue | Domain layer |
| EF query or persistence issue | Infrastructure repository |
| External provider issue | Infrastructure service |
| Tenant context issue | API/Application tenant context handling |
| Permission issue | Authorization / feature access enforcement |
| API client issue | Frontend `core/api` or feature `api/` |
| Query cache issue | Feature query hooks / query keys |
| Local workflow state issue | Zustand store or orchestrator |
| POS screen issue | POS page/shell/components |
| Scanner/printer issue | `core/peripherals/` boundary |
| Theme/config issue | Theme/config provider or feature access UI rules |

---

## Update `feature-history.md`

After fixing the bug, update the related feature history file:

```text
07-modules/[module-name]/features/[feature-name]/feature-history.md
```

Update these sections:

1. Bug History
2. Bug Fix Log
3. Change Log
4. Notes, only if there is an important future reminder

### Bug History Entry Format

| Date | Bug ID | Summary | Severity | Status | Fixed In | Notes |
|---|---|---|---|---|---|---|
| YYYY-MM-DD | BUG-[module]-0001 | Short bug summary | High / Medium / Low | Fixed | commit/branch/version | Short note |

### Bug Fix Log Entry Format

| Date | Bug ID | Root Cause | Fix Summary | Files Changed | Verified By |
|---|---|---|---|---|---|
| YYYY-MM-DD | BUG-[module]-0001 | Short root cause | Short fix summary | File/path list | name/tool |

### Change Log Entry Format

| Date | Change Type | Summary | Reason | Impact |
|---|---|---|---|---|
| YYYY-MM-DD | Bug Fix | Short change summary | Fix BUG-[module]-0001 | Backend / Frontend / API / Data / UI |

---

## Update `overall-bugs.md`

After updating the feature history, also update:

[13-project-history/overall-bugs.md](../13-project-history/overall-bugs.md)

Use this for cross-project visibility.

### Overall Bug Entry Format

| Date | Bug ID | Module | Feature | Summary | Severity | Status | Related File |
|---|---|---|---|---|---|---|---|
| YYYY-MM-DD | BUG-[module]-0001 | [Module] | [Feature] | Short summary | High / Medium / Low | Fixed | `07-modules/[module]/features/[feature]/feature-history.md` |

Rules:

- Do not duplicate full technical details here.
- Keep detailed root cause and fix notes in the feature history.
- Use overall bugs only as the project-level index.

---

## Update `overall-changelog.md`

After the fix, update:

[13-project-history/overall-changelog.md](../13-project-history/overall-changelog.md)

Use this for project-level change visibility.

### Overall Changelog Entry Format

| Date | Change Type | Module | Feature | Summary | Impact |
|---|---|---|---|---|---|
| YYYY-MM-DD | Bug Fix | [Module] | [Feature] | Short fix summary | Backend / Frontend / API / Data / UI |

Rules:

- Do not write release notes here.
- Do not write long implementation details here.
- Link or reference the feature history if needed.

---

## When to Update Documentation Only

Sometimes the code is correct but the documentation is wrong or incomplete.

If the bug is caused by documentation mismatch:

1. Update the related `feature-spec.md`.
2. Update the related `feature-history.md`.
3. Update [overall-changelog.md](../13-project-history/overall-changelog.md).
4. Do not mark it as code bug unless code was changed.

---

## When to Update Tests

If test files exist, add or update tests when the bug affects:

- tenant isolation,
- permission enforcement,
- feature access,
- payments,
- stock movement,
- offline sync,
- returns/exchanges,
- API contracts,
- critical POS cashier workflows.

Use [backend-implement.md](./backend-implement.md) or [frontend-implement.md](./frontend-implement.md) to locate the correct implementation boundaries.

---

## Do Not Do This

The AI IDE must not:

- Fix a bug without reading the related feature spec.
- Fix a bug without checking feature history.
- Edit unrelated modules.
- Change schema to hide a logic bug.
- Skip tenant isolation checks.
- Trust frontend-only authorization.
- Add a new role/permission model without source support.
- Break POS offline behaviour.
- Convert returns/exchanges into sales rows.
- Create fake bug IDs or fake changelog entries.
- Add long implementation notes into `overall-bugs.md`.
- Add release notes into `feature-history.md`.

---

## Final Bug Fix Checklist

Before ending the bug fix task:

- [ ] Bug was understood.
- [ ] Related module and feature were identified.
- [ ] Related `feature-spec.md` was read.
- [ ] Related `feature-history.md` was read.
- [ ] Relevant entity/user-flow docs were read.
- [ ] Backend/frontend/API/data docs were read only as needed.
- [ ] Root cause was identified.
- [ ] Fix was made in the correct layer.
- [ ] Tenant isolation was preserved.
- [ ] Permission and feature access rules were preserved.
- [ ] Offline/sync impact was checked if POS was affected.
- [ ] Sensitive action audit impact was checked.
- [ ] Feature history was updated.
- [ ] Overall bugs file was updated.
- [ ] Overall changelog was updated.
- [ ] No unrelated files were changed.
