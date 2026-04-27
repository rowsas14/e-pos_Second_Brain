---
title: Return User Flow
owner: Product / UX / Engineering
status: draft
last_reviewed: 2026-04-26
tags:
  - unified-commerce
  - cashier
  - user-flow
  - pos
  - returns
  - refunds
---

# Return User Flow

## Purpose

This flow defines how a cashier processes an allowed return linked to an original POS sale or E-Commerce order. Returns are separate business documents and must not be modeled as negative sales rows.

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
| Flow name | Return |
| Module | Returns / POS |
| Primary actor | Cashier |
| Channel | POS |
| Trigger | Customer returns purchased item |
| Result | Return document, return lines, refund allocation, and inventory action are recorded |
| Offline support | Partial: sensitive refund/return policies may require online validation or manager review |

## Preconditions

- Return feature is enabled for tenant/outlet.
- Cashier has permission to start return or manager approval is available.
- Original sale or order can be identified under the same tenant.
- Product return policy allows return or requires exception approval.
- Refund method is compatible with payment/refund rules.


## Main Flow

```text
Find original sale/order → Select return lines → Validate policy/qty → Choose restock action → Create return → Process refund → Update inventory/audit
```

## Detailed Steps

| Step | Actor / System | Action | Validation / Rule | Result |
|---:|---|---|---|---|
| 1 | Cashier | Searches original sale/order/receipt | Source must belong to same tenant | Source found |
| 2 | Cashier | Selects item and quantity to return | Qty cannot exceed purchased/remaining returnable quantity | Return lines prepared |
| 3 | System | Checks return policy and reason code | Product policy and tenant rules applied | Allowed or approval needed |
| 4 | Cashier | Selects restock action | Restock/quarantine/discard required | Inventory handling known |
| 5 | Application | Creates return document | Exactly one source sale or order is linked | Return created |
| 6 | Application | Creates refund/payment allocation if approved | Refund cannot exceed original captured payment | Refund recorded |
| 7 | Application | Creates stock movement if restocked | `return_in` or other movement follows restock action | Inventory/audit updated |

## Alternate Flows

| Case | Trigger | System Behavior | User Outcome |
|---|---|---|---|
| No receipt | Customer cannot provide receipt | Search by sale/customer if allowed | Return may require manager approval |
| Non-returnable product | Product policy blocks return | Reject or manager exception if configured | Cashier sees clear reason |
| Online order return at POS | Source is order, not sale | Use `source_order_id` path | Return still tenant-scoped |
| Offline mode | Source/refund validation unavailable | Prepare only if cached and allowed; otherwise block or mark manager review | Prevent unsafe refund |

## Error and Recovery Behavior

| Error | Message / Handling | Recovery |
|---|---|---|
| Quantity too high | Returned qty exceeds eligible qty | Correct quantity |
| Refund over original payment | Refund amount exceeds captured amount | Block refund |
| Tenant mismatch | Source belongs to another tenant | Safe denial without exposing data |
| Payment/refund failure | Refund provider or cash rule fails | Keep return pending/approved as appropriate |


## Permissions and Feature Access

| Action | Permission / Feature | Scope |
|---|---|---|
| Start return | `return.create` | Tenant + outlet |
| Approve return exception | `return.approve` | Tenant + outlet/user |
| Process refund | `refund.create` / payment method permission | Tenant + outlet |
| Restock returned item | Inventory permission if required | Tenant + outlet |


## Data Impact

| Data Area / Entity | Read | Create | Update | Notes |
|---|---:|---:|---:|---|
| `returns` | Yes | Yes | Yes | Header with `source_sale_id` or `source_order_id` |
| `return_lines` | No | Yes | No | Source line/item, variant, qty, refund values |
| `return_reason_codes` | Yes | No | No | Tenant-owned reason |
| `refunds` | No | Yes | Yes | Refund header and status |
| `payments` | Yes | Yes | Yes | Outbound refund payment where applicable |
| `return_refund_allocations` | No | Yes | No | Links refund to return |
| `stock_movements` | No | Yes | No | Return-in or discard/quarantine-related movement |
| `audit_logs` | No | Yes | No | Sensitive return/refund trace |


## Frontend Behavior

| UI Area | Behavior |
|---|---|
| Page / shell | `ReturnPage`, `ReturnShell` |
| Primary action | Search receipt/source, then Create Return |
| State owner | TanStack Query for source lookup; Zustand for return draft |
| Error state | Show policy reason and required approval clearly |
| Success state | Return/refund status and receipt/update shown |


## Backend Behavior

| Layer | Responsibility |
|---|---|
| API | Return source lookup, create return, refund allocation, and receipt endpoints |
| Application | Validate source, tenant, eligible qty, policy, refund amount, and inventory action |
| Domain | Return cannot link both sale and order; returned qty cannot exceed eligible qty |
| Infrastructure | Persist return/refund/stock/audit through repositories and transaction |


## Offline / Sync Behavior

| Area | Expected Behavior |
|---|---|
| Offline availability | Partial |
| Local storage | Cached source sale/order only if available |
| Queue event | Return may be queued only under explicit offline policy; refunds need safe handling |
| Auto sync | Upload queued return with full source and cashier context |
| Conflict handling | Duplicate return, stock mismatch, or refund conflict requires manager review |

## Audit and Reporting

- Return and refund actions are sensitive and audit-required.
- Return totals affect return summaries, payment summaries, inventory, and tax reporting.
- Manager visibility is needed for exceptions and offline conflicts.


## Completion Criteria

- [ ] Return links to exactly one original sale or order.
- [ ] Return qty and refund amount are validated.
- [ ] Non-returnable policy is enforced.
- [ ] Refund/payment direction is correct.
- [ ] Inventory movement follows restock action.
- [ ] Audit trail exists for sensitive decisions.

