---
title: Non Cash Payment User Flow
owner: Product / UX / Engineering
status: draft
last_reviewed: 2026-04-26
tags:
  - unified-commerce
  - cashier
  - user-flow
  - pos
  - payments
  - non-cash
---

# Non Cash Payment User Flow

## Purpose

This flow defines how a cashier completes a POS sale with card, QR, wallet, bank transfer, or other non-cash methods. Network-dependent methods must be disabled or clearly unavailable during offline POS operation.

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
| Flow name | Non-cash payment |
| Module | POS Payments |
| Primary actor | Cashier |
| Channel | POS |
| Trigger | Customer selects card, QR, wallet, or another non-cash method |
| Result | Sale completed with provider/payment reference and receipt |
| Offline support | Partial: only preconfigured offline-safe methods are allowed |

## Preconditions

- Open till session exists.
- Cart has valid payable total.
- Selected payment method is enabled for tenant/outlet.
- Cashier has permission for the method.
- Network is available for gateway-dependent methods.


## Main Flow

```text
Cart ready → Select non-cash method → Authorize/capture → Record payment transaction → Allocate to sale → Complete receipt
```

## Detailed Steps

| Step | Actor / System | Action | Validation / Rule | Result |
|---:|---|---|---|---|
| 1 | Cashier | Selects card/QR/wallet/bank method | Method must be enabled and visible | Payment method selected |
| 2 | System | Checks online/offline state | Network-dependent methods blocked offline | Valid method continues |
| 3 | Infrastructure | Calls provider/terminal bridge if needed | Provider response must be captured | Payment status received |
| 4 | Application | Creates payment and transaction event | Direction/purpose/status must be compatible | Payment recorded |
| 5 | Application | Allocates payment to sale | Allocation cannot exceed captured amount | Sale paid |
| 6 | Application | Completes sale and stock movements | Sale and inventory remain consistent | Sale completed |
| 7 | System | Generates receipt | Reference number shown if available | Receipt issued |

## Alternate Flows

| Case | Trigger | System Behavior | User Outcome |
|---|---|---|---|
| Provider pending | Gateway/terminal does not return final result | Keep sale unpaid/pending | Cashier waits, retries, or uses another method |
| Offline | Network unavailable | Disable gateway-dependent methods | Cashier uses cash/offline-safe method |
| Reference required | Method needs reference number | Require reference before completion | Payment traceability preserved |

## Error and Recovery Behavior

| Error | Message / Handling | Recovery |
|---|---|---|
| Payment failed | Provider returns failed status | Do not complete sale; allow retry or method change |
| Duplicate submission | Retry after timeout | Use idempotency where backend supports payment creation |
| Provider mismatch | Amount/status does not match sale | Block completion and show manager-safe message |


## Permissions and Feature Access

| Action | Permission / Feature | Scope |
|---|---|---|
| Accept non-cash payment | `payment.non_cash.accept` | Tenant + outlet + till |
| Complete sale | `pos.sale.complete` | Tenant + outlet + till |
| Use provider method | Payment method feature enabled | Tenant + outlet + channel |


## Data Impact

| Data Area / Entity | Read | Create | Update | Notes |
|---|---:|---:|---:|---|
| `payments` | No | Yes | Yes | Inbound sale payment with provider/reference data |
| `payment_transactions` | No | Yes | No | Auth/capture/failure event payload |
| `sale_payment_allocations` | No | Yes | No | Payment allocated to sale |
| `sales` | Yes | Yes | Yes | Status completed after successful capture |
| `stock_movements` | No | Yes | No | Sale-out movements after completion |
| `receipts` | No | Yes | No | Receipt includes non-cash reference where available |


## Frontend Behavior

| UI Area | Behavior |
|---|---|
| Page / shell | `PaymentPage`, `PaymentShell` |
| Primary action | Method-specific Pay button |
| State owner | TanStack Query mutation for payment; Zustand workflow state while awaiting result |
| Offline state | Network-dependent methods disabled or marked unavailable |
| Error state | Do not clear cart on payment failure |
| Success state | Receipt shows method/reference and sale completes |


## Backend Behavior

| Layer | Responsibility |
|---|---|
| API | Validate payment request and complete sale only after compatible payment status |
| Application | Manage payment purpose/direction/status/allocation and sale completion |
| Domain | Sale payment total must cover payable amount before completion |
| Infrastructure | Payment gateway/terminal integration and EF Core persistence |


## Offline / Sync Behavior

| Area | Expected Behavior |
|---|---|
| Offline availability | Partial |
| Local storage | Payment attempt state only for offline-safe methods |
| Queue event | Do not queue network-required capture as successful without confirmation |
| Auto sync | Offline-safe non-cash payments sync with sale if configured |
| Conflict handling | Provider ambiguity requires manager/provider reconciliation |

## Audit and Reporting

- Payment method, provider reference, status, and failure events support reconciliation.
- Gateway failures and duplicate attempts should be logged safely.
- Completed non-cash sale affects payment summary, tax, sales, and inventory reports.


## Completion Criteria

- [ ] Network-dependent methods are unavailable offline.
- [ ] Payment status is captured before sale completion.
- [ ] Payment allocation cannot exceed captured amount.
- [ ] Cart remains recoverable on failure.
- [ ] Receipt includes payment method/reference where applicable.

