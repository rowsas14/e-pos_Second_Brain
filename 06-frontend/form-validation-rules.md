---
title: Form Validation Rules
owner: Frontend Team
status: draft
last_reviewed: 2026-04-26
tags:
  - frontend
  - forms
  - validation
  - ux
---

# Form Validation Rules

## Purpose

This file defines frontend validation rules for user input screens.
Frontend validation improves user experience, but backend validation remains required for all business and tenant-sensitive rules.

## Read before this

- [api-client-and-query-rules.md](api-client-and-query-rules.md)
- [../05-backend/validation-rules.md](../05-backend/validation-rules.md)

## Read after this

- [component-design-rules.md](component-design-rules.md)
- [frontend-implementation-checklist.md](frontend-implementation-checklist.md)

## Validation responsibility split

| Layer | Responsibility |
|---|---|
| Frontend | required fields, format checks, immediate user feedback, disabled invalid submit. |
| Backend API/Application | tenant validation, permission validation, business rules, concurrency, stock/payment/return rules. |
| Database | final constraints and referential integrity. |

## Frontend validation principles

1. Validate early for clear user feedback.
2. Do not duplicate all backend business rules in the browser.
3. Show field-level messages where possible.
4. Show workflow-level messages for POS/payment/offline conflicts.
5. Preserve user input after validation failure.
6. Use backend error contract for final messages.

## Product and catalog forms

Validate:

- product name required;
- SKU required for variant where applicable;
- barcode format if provided;
- price numeric and non-negative;
- product status selection;
- POS/online sellable flags;
- return policy selection;
- required category attributes when shown.

Backend still validates tenant ownership, uniqueness, tax class, category, brand, supplier, and variant rules.

## Customer forms

Validate:

- customer name where required by workflow;
- phone format;
- email format if provided;
- required fields for bulk import preview;
- duplicate warnings returned from backend.

Customer records are tenant-specific. Do not search or merge customers across tenants in frontend logic.

## Inventory forms

Validate:

- quantity numeric;
- quantity greater than zero for stock movement where required;
- outlet selected;
- variant selected;
- reason provided for adjustment/damage where required.

Backend remains authoritative for stock movement type, ledger creation, projection update, same-tenant checks, and stocktake posting.

## Payment forms

Validate:

- payment method selected;
- amount entered;
- split payment totals match amount due before submit;
- cash tendered is enough to calculate change;
- network-dependent methods disabled offline.

Backend remains authoritative for capture, allocation, refund limits, idempotency, and payment status.

## Return and exchange forms

Validate:

- original sale/order selected;
- return line selected;
- return quantity greater than zero;
- return quantity does not exceed displayed allowed quantity;
- reason code selected if required;
- exchange replacement item selected where applicable.

Backend remains authoritative for return eligibility, source line validation, refund amount, exchange difference, stock movement, and audit logging.

## Configuration forms

Validate:

- setting key/value shape according to UI form;
- theme token values are usable;
- feature scope selection matches tenant/outlet/user form;
- required outlet/user selected for scoped feature settings.

Backend validates exact scope consistency and tenant ownership.

## AI onboarding review forms

Validate:

- user confirms imported records before commit;
- low-confidence records are highlighted;
- required product fields are not empty after correction;
- duplicate decision is selected where prompted.

Backend remains authoritative for import commit, deduplication decision logging, and final product/variant creation.

## Error display rules

| Error source | UI behavior |
|---|---|
| frontend field error | show near field. |
| backend validation error | map to field or form message. |
| forbidden/access error | show access denied or hide action next time. |
| tenant/context error | stop action and reload/session recovery. |
| offline/network error | show queue/retry/offline message. |

## Do not

- Do not allow invalid form submit when required fields are visibly missing.
- Do not expose raw backend exception text.
- Do not perform final payment/stock/tenant validation only in frontend.
- Do not clear form data after failed validation unless user confirms.
- Do not silently import low-confidence AI records.

## Related files

- [../05-backend/validation-rules.md](../05-backend/validation-rules.md)
- [../04-api/error-contract.md](../04-api/error-contract.md)
- [feature-access-ui-rules.md](feature-access-ui-rules.md)
