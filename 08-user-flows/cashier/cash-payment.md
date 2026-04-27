---
title: Cash Payment User Flow
owner: Product / UX / Engineering
status: draft
last_reviewed: 2026-04-26
tags:
  - unified-commerce
  - cashier
  - user-flow
  - pos
  - payments
  - cash
---

# Cash Payment User Flow

## Purpose

This flow defines how a cashier completes a POS sale using cash. Cash is the primary offline-safe payment mode and must calculate paid amount, change, payment allocation, sale completion, stock movement, and receipt generation.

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
| Flow name | Cash payment |
| Module | POS Payments |
| Primary actor | Cashier |
| Channel | POS |
| Trigger | Customer pays by cash |
| Result | Sale completed with inbound cash payment and receipt |
| Offline support | Yes |

## Preconditions

- Open till session exists.
- Cart has valid sale lines and visible grand total.
- Cash payment method is enabled for tenant/outlet.
- Cashier can complete sale and accept cash.
- If offline, product/price/session data is available locally.


## Main Flow

```text
Cart ready → Select Cash → Enter/quick-tap amount → Calculate change → Complete sale → Record payment/allocation/stock/receipt
```

## Detailed Steps

| Step | Actor / System | Action | Validation / Rule | Result |
|---:|---|---|---|---|
| 1 | Cashier | Taps Cash payment | Cash method must be enabled | Cash screen opens |
| 2 | Cashier | Enters received amount or quick amount | Amount must cover payable total | Change calculated |
| 3 | System | Validates cart, totals, and till session | Sale must be unpaid and session open | Ready to complete |
| 4 | Application | Creates inbound sale payment | Purpose `sale`, direction `inbound`, method `cash` | Payment captured |
| 5 | Application | Allocates payment to sale | Allocation cannot exceed captured amount | Sale paid |
| 6 | Application | Completes sale and stock movement | `sale_out` movement uses positive quantity | Inventory projection updates |
| 7 | System | Creates receipt payload | Receipt references completed sale | Receipt printed/shown |

## Alternate Flows

| Case | Trigger | System Behavior | User Outcome |
|---|---|---|---|
| Exact cash | Received equals total | Change is zero | Complete normally |
| Overpaid cash | Received greater than total | Calculate `change_total` | Cashier gives change |
| Offline sale | Network unavailable | Queue completed sale/payment/receipt | Cashier can continue |

## Error and Recovery Behavior

| Error | Message / Handling | Recovery |
|---|---|---|
| Insufficient cash | Received amount below payable amount | Ask for remaining amount or choose split payment |
| Till session closed | Cannot collect payment | Reopen/select active session before payment |
| Queue save failed | Offline queue cannot persist sale | Do not clear cart; show blocking error |


## Permissions and Feature Access

| Action | Permission / Feature | Scope |
|---|---|---|
| Accept cash payment | `payment.cash.accept` | Tenant + outlet + till |
| Complete POS sale | `pos.sale.complete` | Tenant + outlet + till |
| Print/generate receipt | Receipt feature enabled | Tenant + outlet |


## Data Impact

| Data Area / Entity | Read | Create | Update | Notes |
|---|---:|---:|---:|---|
| `sales` | Yes | Yes | Yes | Paid totals and status completed |
| `payments` | No | Yes | Yes | Inbound cash payment with captured amount |
| `sale_payment_allocations` | No | Yes | No | Allocation links cash to sale |
| `stock_movements` | No | Yes | No | Sale-out movements per line |
| `inventory_balances` | Yes | No | Yes | Projection reduced |
| `receipts` | No | Yes | No | Thermal/email/PDF payload depending config |
| `till_sessions` | Yes | No | No | Cash reconciliation context |


## Frontend Behavior

| UI Area | Behavior |
|---|---|
| Page / shell | `PaymentPage`, `PaymentShell`, `CartShell`, `ReceiptShell` |
| Primary action | Large Complete Cash Payment button |
| State owner | Zustand cart/payment workflow; TanStack Query mutation for completion |
| Offline state | Cash remains available when configured as offline-safe |
| Success state | Sale completed, receipt shown, cart cleared |


## Backend Behavior

| Layer | Responsibility |
|---|---|
| API | Complete cash sale or submit offline sale batch |
| Application | Validate totals, create payment, allocate, stock movement, receipt |
| Domain | Sale cannot complete unless paid total covers grand total |
| Infrastructure | Persist sale/payment/allocation/stock/receipt transaction or sync batch |


## Offline / Sync Behavior

| Area | Expected Behavior |
|---|---|
| Offline availability | Available |
| Local storage | Completed cash sale, payment, receipt payload, and queue metadata |
| Queue event | Cash sale completion event |
| Auto sync | Upload in recorded order when online returns |
| Conflict handling | Stock/server conflict goes to sync policy and manager review when critical |

## Audit and Reporting

- Cash payment affects till expected cash and daily closing.
- Cash sale contributes to sales, tax, inventory, and payment reports.
- Offline cash sale sync result must be visible in sync reporting.


## Completion Criteria

- [ ] Cashier can enter received cash quickly.
- [ ] Change is calculated clearly.
- [ ] Sale/payment/allocation/stock/receipt are consistent.
- [ ] Cash sale works offline if local queue persists.
- [ ] Cart clears only after local or server success.

