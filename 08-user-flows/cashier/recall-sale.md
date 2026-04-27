---
title: Recall Sale User Flow
owner: Product / UX / Engineering
status: draft
last_reviewed: 2026-04-26
tags:
  - unified-commerce
  - cashier
  - user-flow
  - pos
  - sales
  - recall
---

# Recall Sale User Flow

## Purpose

This flow defines how a cashier retrieves a previously held sale and continues billing. It ensures the recalled cart is revalidated against tenant, outlet, session, pricing, stock, and permissions before payment.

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
| Flow name | Recall held sale |
| Module | POS Sales |
| Primary actor | Cashier |
| Channel | POS |
| Trigger | Customer returns to complete held checkout |
| Result | Held sale becomes active cart and can continue to payment |
| Offline support | Yes for locally held sales; server-held sales need sync or online access |

## Preconditions

- Cashier has an open till session.
- Held sale belongs to the same tenant and allowed outlet context.
- Held sale status is suspended/held, not completed or voided.
- Recall feature is enabled for tenant/outlet.
- Active cart is empty or cashier confirms replacement.


## Main Flow

```text
Open held list → Select held sale → Validate tenant/outlet/session → Rehydrate cart → Recalculate/confirm totals → Continue billing
```

## Detailed Steps

| Step | Actor / System | Action | Validation / Rule | Result |
|---:|---|---|---|---|
| 1 | Cashier | Opens Recall list | Must have recall permission | Held sales list shown |
| 2 | System | Filters held sales by tenant/outlet/session policy | No cross-tenant data displayed | Allowed sales shown |
| 3 | Cashier | Selects held sale | Sale must be suspended | Recall requested |
| 4 | Application | Revalidates lines, variant status, and pricing context | Invalid items are flagged | Cart restored or blocked |
| 5 | Frontend | Loads recalled sale into cart | Existing cart conflict handled | Cashier continues checkout |
| 6 | System | Updates held state as active if required | Prevent duplicate recall | Sale ready for payment |

## Alternate Flows

| Case | Trigger | System Behavior | User Outcome |
|---|---|---|---|
| Active cart exists | Cashier already has items | Ask clear/hold current cart before recall | Prevent accidental overwrite |
| Held sale not found | Sale synced/removed/completed elsewhere | Refresh recall list | Cashier selects another sale |
| Price changed | Server price differs from held snapshot | Show revalidation warning based on policy | Manager may be needed |

## Error and Recovery Behavior

| Error | Message / Handling | Recovery |
|---|---|---|
| Access denied | Cannot view or recall held sale | Keep sale hidden or show safe denial |
| Invalid item | Variant inactive or not sellable | Block payment until item removed/resolved |
| Offline missing data | Held sale not available locally | Ask cashier to reconnect or use synced list later |


## Permissions and Feature Access

| Action | Permission / Feature | Scope |
|---|---|---|
| View held sales | `pos.sale.recall` | Tenant + outlet |
| Restore sale | `pos.sale.update` | Tenant + outlet + till |
| Continue payment | `pos.sale.complete` | Tenant + outlet + till |


## Data Impact

| Data Area / Entity | Read | Create | Update | Notes |
|---|---:|---:|---:|---|
| `sales` | Yes | No | Yes | Suspended sale becomes active/open context |
| `sale_lines` | Yes | No | Yes | Lines restored into cart |
| `product_variants` | Yes | No | No | Variant status rechecked |
| `price_list_items` | Yes | No | No | Pricing may be revalidated |
| `inventory_balances` | Yes | No | No | Stock availability may be checked |


## Frontend Behavior

| UI Area | Behavior |
|---|---|
| Page / shell | `POSPage`, `CartShell`, recall panel/modal |
| Primary action | Recall from quick actions, not from product grid |
| State owner | TanStack Query for held list; Zustand `cart.store.ts` after recall |
| Error state | Existing cart preserved until user confirms replacement |
| Success state | Recalled sale appears as active cart with totals visible |


## Backend Behavior

| Layer | Responsibility |
|---|---|
| API | Fetch and recall held sale under tenant/outlet/session context |
| Application | Revalidate status, lines, pricing, and permission |
| Domain | Completed/voided sale cannot be recalled |
| Infrastructure | Load sale aggregate and line snapshots through repositories |


## Offline / Sync Behavior

| Area | Expected Behavior |
|---|---|
| Offline availability | Available for held sales stored locally |
| Local storage | Held sale header, lines, customer, totals, and session context |
| Queue event | Recalled sale completion queues later if payment happens offline |
| Auto sync | Held state and final sale status sync when online |
| Conflict handling | If server already completed/voided held sale, manager review is needed |

## Audit and Reporting

- Recall events help trace cashier workflow and held-sale usage.
- No stock movement occurs only because of recall; stock changes happen on sale completion.
- Reports should avoid counting held sales as completed revenue.


## Completion Criteria

- [ ] Only same-tenant held sales are visible.
- [ ] Held sale can be restored without losing current cart unexpectedly.
- [ ] Recalled lines are revalidated.
- [ ] Payable amount remains visible after recall.
- [ ] Duplicate completion is prevented.

