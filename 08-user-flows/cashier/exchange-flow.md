---
title: Exchange User Flow
owner: Product / UX / Engineering
status: draft
last_reviewed: 2026-04-26
tags:
  - unified-commerce
  - cashier
  - user-flow
  - pos
  - exchanges
  - returns
---

# Exchange User Flow

## Purpose

This flow defines how a cashier exchanges returned items for replacement items. Exchange is modeled as a return plus a separate exchange document, with difference collection or refund handled through payment/refund allocation.

## Related Documents

Read before editing this flow:

- Start guide: `../../00-start-here/README.md`
- Product scope: `../../01-product/project-scope.md`
- Architecture overview: `../../02-architecture/system-overview.md`
- Tenancy model: `../../02-architecture/tenancy-model.md`
- API rules: `../../04-api/api-overview.md`
- Backend rules: `../../05-backend/backend-overview.md`
- Frontend rules: `../../06-frontend/frontend-overview.md`
- User-flow template: `../../12-templates/user-flow-template.md`

Read next when implementing:

- POS UI rules: `../../06-frontend/pos-ui-rules.md`
- Feature access API rules: `../../04-api/feature-access-api-rules.md`
- Tenant context API rules: `../../04-api/tenant-context-api-rules.md`
- Data model: `../../03-data/database-overview.md`


## Flow Summary

| Field | Value |
|---|---|
| Flow name | Exchange |
| Module | Returns / Exchanges |
| Primary actor | Cashier |
| Channel | POS |
| Trigger | Customer wants replacement item instead of simple refund |
| Result | Return and exchange documents completed with inventory and difference settlement |
| Offline support | Partial: sensitive difference/refund handling may require online validation |

## Preconditions

- Exchange feature is enabled for tenant/outlet.
- Cashier has return/exchange permission or manager approval is available.
- Original sale/order source can be identified under same tenant.
- Returned item is eligible for exchange or approved exception.
- Replacement variant is active and sellable in POS.


## Main Flow

```text
Find original source → Create/confirm return lines → Select new item(s) → Calculate difference → Collect/refund difference → Complete exchange
```

## Detailed Steps

| Step | Actor / System | Action | Validation / Rule | Result |
|---:|---|---|---|---|
| 1 | Cashier | Finds original sale/order | Source must be same tenant | Source selected |
| 2 | Cashier | Selects old item(s) to return | Return policy/qty checked | Return part prepared |
| 3 | Cashier | Scans/selects replacement variant | Variant must be active and sellable | Exchange lines prepared |
| 4 | System | Calculates old value, new value, and difference | Difference direction is collect/refund/none | Settlement shown |
| 5 | Application | Creates return and exchange records | Exchange links to one source return | Documents created |
| 6 | Application | Handles difference payment or refund | Payment/refund direction must match difference | Settlement recorded |
| 7 | Application | Creates inventory movements | Return-in/exchange-out follows variant qty | Inventory updated |

## Alternate Flows

| Case | Trigger | System Behavior | User Outcome |
|---|---|---|---|
| Equal exchange | Old value equals new value | Difference direction `none` | Complete without extra payment/refund |
| New item costs more | Difference direction `collect` | Collect inbound payment | Exchange completes after payment |
| New item costs less | Difference direction `refund` | Create refund allocation | Exchange completes after refund flow |
| Offline mode | Network/source validation unavailable | Allow only policy-supported offline exchange or require manager review | Prevent unsafe settlement |

## Error and Recovery Behavior

| Error | Message / Handling | Recovery |
|---|---|---|
| Replacement not sellable | Variant inactive/not POS sellable | Select another item |
| Difference payment failed | Inbound payment rejected | Keep exchange pending/draft |
| Refund invalid | Refund exceeds allowed amount | Block refund and manager resolves |
| Duplicate exchange | Same return already exchanged | Reject due to unique source return rule |


## Permissions and Feature Access

| Action | Permission / Feature | Scope |
|---|---|---|
| Start exchange | `exchange.create` | Tenant + outlet |
| Create return part | `return.create` | Tenant + outlet |
| Collect difference | `payment.exchange_difference.collect` | Tenant + outlet + till |
| Refund difference | `refund.exchange_difference.create` | Tenant + outlet |


## Data Impact

| Data Area / Entity | Read | Create | Update | Notes |
|---|---:|---:|---:|---|
| `returns` | Yes | Yes | Yes | Underlying return document |
| `return_lines` | No | Yes | No | Old item(s) returned |
| `exchanges` | Yes | Yes | Yes | Header with old/new/difference totals |
| `exchange_lines` | No | Yes | No | New issued variants |
| `exchange_payment_allocations` | No | Yes | No | Difference collection |
| `exchange_refund_allocations` | No | Yes | No | Difference refund |
| `stock_movements` | No | Yes | No | Exchange-in/out or return-in movements |
| `receipts` | No | Yes | No | Exchange receipt payload |


## Frontend Behavior

| UI Area | Behavior |
|---|---|
| Page / shell | `ReturnPage` / `ReturnShell` with exchange mode |
| Primary action | Add Replacement Item and Complete Exchange |
| State owner | Zustand exchange draft; TanStack Query for source/variant lookup and submit |
| Visible total | Difference amount and direction must be obvious |
| Error state | Keep draft until settlement succeeds or is cancelled |
| Success state | Exchange receipt/status shown |


## Backend Behavior

| Layer | Responsibility |
|---|---|
| API | Source lookup, create return, create exchange, settle difference, issue receipt |
| Application | Validate eligibility, old/new totals, payment/refund, and inventory movements |
| Domain | Exchange must link to one return and cannot duplicate same return |
| Infrastructure | Persist return/exchange/payment/refund/stock/receipt/audit transaction |


## Offline / Sync Behavior

| Area | Expected Behavior |
|---|---|
| Offline availability | Partial |
| Local storage | Cached source and replacement catalogue data if allowed |
| Queue event | Exchange document and settlement only when safe under tenant policy |
| Auto sync | Sync exchange after queued return/payment/refund data |
| Conflict handling | Duplicate exchange, stock conflict, or settlement mismatch needs manager review |

## Audit and Reporting

- Exchange actions affect return, sales replacement, payment/refund, stock, and receipt reporting.
- Difference collection/refund is sensitive and audit-required.
- Manager visibility is needed for exceptions and conflicts.


## Completion Criteria

- [ ] Exchange is separate from sale rows.
- [ ] Underlying return is created/linked.
- [ ] Replacement item uses active `variant_id`.
- [ ] Difference direction is correct.
- [ ] Payment/refund allocation matches direction.
- [ ] Inventory movements are traceable.

