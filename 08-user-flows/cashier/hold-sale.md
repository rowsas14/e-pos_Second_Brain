---
title: Hold Sale User Flow
owner: Product / UX / Engineering
status: draft
last_reviewed: 2026-04-26
tags:
  - unified-commerce
  - cashier
  - user-flow
  - pos
  - sales
  - hold
---

# Hold Sale User Flow

## Purpose

This flow defines how a cashier parks an in-progress POS sale without completing payment. It supports real retail interruptions while preserving cart lines, totals, customer context where present, and tenant/outlet/session boundaries.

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
| Flow name | Hold sale |
| Module | POS Sales |
| Primary actor | Cashier |
| Channel | POS |
| Trigger | Customer pauses checkout before payment |
| Result | Sale is saved with suspended/held status for later recall |
| Offline support | Yes if current POS session and cart state are available locally |

## Preconditions

- Cashier has an open till session.
- Cart has at least one valid item.
- Sale is not already paid or completed.
- Hold/recall feature is enabled for the tenant/outlet.
- Cashier has permission to hold sales.


## Main Flow

```text
Cart active → Cashier taps Hold → Validate cart/session → Save sale as suspended → Clear active cart → Show hold reference
```

## Detailed Steps

| Step | Actor / System | Action | Validation / Rule | Result |
|---:|---|---|---|---|
| 1 | Cashier | Taps Hold from cart quick actions | Cart must not be empty | Hold confirmation opens |
| 2 | System | Validates tenant, till session, and feature access | Current sale belongs to same tenant/outlet/session | Hold allowed |
| 3 | Application | Stores sale header and lines | Status becomes `suspended` or equivalent held state | Held sale saved |
| 4 | Frontend | Clears active cart after save | Held sale reference retained | Cashier can serve next customer |
| 5 | System | Shows held sale summary | Must not expose other tenant/outlet sales | Recall list updated |

## Alternate Flows

| Case | Trigger | System Behavior | User Outcome |
|---|---|---|---|
| Empty cart | Cashier taps Hold with no lines | Block action | No sale created |
| Discount pending | Sale has unresolved discount request | Block or require resolution before hold | Cashier resolves approval first |
| Offline mode | Network unavailable | Save hold locally under active session if supported by offline POS state | Held sale syncs later |

## Error and Recovery Behavior

| Error | Message / Handling | Recovery |
|---|---|---|
| Hold save failed | Could not persist hold | Keep active cart and show retry |
| Access denied | Cashier cannot hold sales | Hide or disable Hold; backend denies if called |
| Cart changed during hold | Item/price became invalid online | Revalidate at recall/payment |


## Permissions and Feature Access

| Action | Permission / Feature | Scope |
|---|---|---|
| Hold sale | `pos.sale.hold` | Tenant + outlet + till |
| View held sales | `pos.sale.recall` | Tenant + outlet |
| Modify held cart | `pos.sale.update` | Tenant + outlet + till |


## Data Impact

| Data Area / Entity | Read | Create | Update | Notes |
|---|---:|---:|---:|---|
| `sales` | Yes | Yes | Yes | Held sale header status `suspended` |
| `sale_lines` | No | Yes | Yes | Current cart lines frozen for recall |
| `customers` | Yes | No | No | Optional customer context |
| `audit_logs` | No | Yes | No | Hold action can be logged |


## Frontend Behavior

| UI Area | Behavior |
|---|---|
| Page / shell | `POSPage`, `CartShell` |
| Primary action | Hold button near cart quick actions, not equal to Pay |
| State owner | Zustand `cart.store.ts` until saved; TanStack Query for held sale list |
| Error state | Active cart must not be lost if hold fails |
| Success state | Cart clears and hold badge/list updates |


## Backend Behavior

| Layer | Responsibility |
|---|---|
| API | Endpoint saves or updates suspended sale |
| Application | Validate session, tenant, cart lines, totals, and permission |
| Domain | Sale cannot be held after completion/payment |
| Infrastructure | Persist sale and sale lines through repository/unit of work |


## Offline / Sync Behavior

| Area | Expected Behavior |
|---|---|
| Offline availability | Available when local POS session/cart persistence is available |
| Local storage | Held sale lines, totals, customer reference, and session context |
| Queue event | Held sale creation/update may be queued for sync |
| Auto sync | Held sale status and lines sync when online |
| Conflict handling | Revalidate held sale before payment completion |

## Audit and Reporting

- Held sales should be visible in cashier/manager operational view.
- Holding a sale does not create stock movement until sale completion.
- Held sale changes can be audit-visible for troubleshooting.


## Completion Criteria

- [ ] Cashier can hold a valid unpaid sale.
- [ ] Active cart is not lost on failure.
- [ ] Held sale remains tenant/outlet scoped.
- [ ] Held sale can be recalled later.
- [ ] No inventory/payment finalization happens during hold.

