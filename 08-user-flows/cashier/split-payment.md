---
title: Split Payment User Flow
owner: Product / UX / Engineering
status: draft
last_reviewed: 2026-04-26
tags:
  - unified-commerce
  - cashier
  - user-flow
  - pos
  - payments
  - split
---

# Split Payment User Flow

## Purpose

This flow defines how a cashier collects a single POS sale total using more than one payment method. It must prevent over-allocation, show remaining payable amount clearly, and support cash plus configured non-cash methods.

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
| Flow name | Split payment |
| Module | POS Payments |
| Primary actor | Cashier |
| Channel | POS |
| Trigger | Customer pays using multiple payment methods |
| Result | Sale completed after compatible payment allocations cover grand total |
| Offline support | Partial: only offline-safe methods are allowed when disconnected |

## Preconditions

- Split payment feature is enabled for the tenant/outlet.
- Cashier has an open till session.
- Cart total is known and visible.
- Each selected payment method is enabled and compatible with current connectivity.
- Sale is not already completed.


## Main Flow

```text
Open payment → Choose split → Add payment part(s) → Track remaining amount → Capture/record each part → Complete when fully allocated
```

## Detailed Steps

| Step | Actor / System | Action | Validation / Rule | Result |
|---:|---|---|---|---|
| 1 | Cashier | Chooses Split Payment | Feature and permission required | Split UI opens |
| 2 | Cashier | Enters first payment method and amount | Amount must be positive and <= remaining payable | Payment part added |
| 3 | System | Captures/records payment part | Method rules applied | Captured/recorded amount shown |
| 4 | Cashier | Adds additional payment methods | Remaining amount recalculates after each part | Payment list grows |
| 5 | Application | Validates total allocated amount | Allocations must equal sale payable total | Ready to complete |
| 6 | Application | Completes sale | All payments compatible with sale purpose/direction | Sale completed |
| 7 | System | Generates receipt | Receipt shows payment breakdown | Receipt issued |

## Alternate Flows

| Case | Trigger | System Behavior | User Outcome |
|---|---|---|---|
| Cash + card | Common split case | Cash captured locally, card through provider | Breakdown shown |
| Customer changes mind | Remove/edit payment part before completion | Recalculate remaining payable | Continue split |
| Offline mode | Network unavailable | Disable network methods | Use cash/offline-safe parts only |

## Error and Recovery Behavior

| Error | Message / Handling | Recovery |
|---|---|---|
| Over-allocation | Payment parts exceed total | Block excess amount or adjust change for cash policy |
| Part payment failed | Non-cash provider failure | Keep remaining amount unpaid and allow alternate method |
| Incomplete split | Allocations below total | Disable complete button until fully paid |


## Permissions and Feature Access

| Action | Permission / Feature | Scope |
|---|---|---|
| Use split payment | Split payment feature enabled | Tenant + outlet |
| Accept cash part | `payment.cash.accept` | Tenant + outlet + till |
| Accept non-cash part | `payment.non_cash.accept` | Tenant + outlet + till |
| Complete sale | `pos.sale.complete` | Tenant + outlet + till |


## Data Impact

| Data Area / Entity | Read | Create | Update | Notes |
|---|---:|---:|---:|---|
| `payments` | No | Yes | Yes | One row per payment part |
| `sale_payment_allocations` | No | Yes | No | One allocation per sale/payment |
| `sales` | Yes | Yes | Yes | `paid_total` equals `grand_total` before complete |
| `payment_transactions` | No | Yes | No | Provider event for non-cash parts |
| `receipts` | No | Yes | No | Shows split breakdown |


## Frontend Behavior

| UI Area | Behavior |
|---|---|
| Page / shell | `PaymentShell` split mode |
| Primary action | Add Payment Part, then Complete Sale |
| State owner | Zustand payment workflow for in-progress parts; server confirms final mutation |
| Visible total | Remaining payable must stay prominent |
| Error state | Failed part does not erase successful parts |
| Success state | Receipt shows all methods and amounts |


## Backend Behavior

| Layer | Responsibility |
|---|---|
| API | Create payment parts and complete sale after allocation validation |
| Application | Prevent over-allocation and incompatible payment direction/purpose |
| Domain | Sale cannot complete while remaining payable is greater than zero |
| Infrastructure | Persist payments, transactions, allocations, sale status, and receipt |


## Offline / Sync Behavior

| Area | Expected Behavior |
|---|---|
| Offline availability | Partial |
| Local storage | Offline-safe payment parts and sale payload |
| Queue event | Completed split sale only if all parts are offline-safe or already confirmed |
| Auto sync | Upload split sale and payment parts together |
| Conflict handling | Provider ambiguity or allocation mismatch requires manager reconciliation |

## Audit and Reporting

- Split payment affects payment breakdown reporting.
- Each part must be traceable for reconciliation.
- Failed or retried provider parts need safe logs without exposing sensitive details.


## Completion Criteria

- [ ] Remaining payable is always visible.
- [ ] Over-allocation is prevented.
- [ ] Network methods are blocked offline.
- [ ] Sale completes only when allocations cover total.
- [ ] Receipt shows split payment breakdown.

