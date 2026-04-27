---
title: Discount Request User Flow
owner: Product / UX / Engineering
status: draft
last_reviewed: 2026-04-26
tags:
  - unified-commerce
  - cashier
  - user-flow
  - pos
  - discounts
  - approval
---

# Discount Request User Flow

## Purpose

This flow defines how a cashier requests an item-level or sale-level discount that requires approval or configured permission. It supports tenant-configurable discount rights, manager approval, auditability, and clear cashier feedback.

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
| Flow name | Discount request |
| Module | Discounts / POS Sales |
| Primary actor | Cashier |
| Channel | POS |
| Trigger | Customer needs allowed discount or price override |
| Result | Discount request is approved/rejected, and approved discount is applied to sale or line |
| Offline support | Partial: only preconfigured offline-allowed discounts should be usable offline |

## Preconditions

- Open till session exists.
- Cart has a sale or sale line eligible for discount.
- Discount feature is enabled for tenant/outlet.
- Cashier has permission to request discount or direct discount if configured.
- Manager/approver permission exists for approval cases.


## Main Flow

```text
Select line/sale → Enter discount reason/value → Submit request → Manager approves/rejects → Apply approved discount → Recalculate cart
```

## Detailed Steps

| Step | Actor / System | Action | Validation / Rule | Result |
|---:|---|---|---|---|
| 1 | Cashier | Opens discount action from cart/line | Discount feature must be available | Discount form opens |
| 2 | Cashier | Selects scope and type | Scope can be line or sale; type follows configured discount types | Request prepared |
| 3 | Cashier | Enters value and reason | Value must be valid; reason may be required | Request submitted |
| 4 | Application | Creates discount request | Tenant, source sale/line, requester, and status recorded | Pending request saved |
| 5 | Manager/System | Approves or rejects based on permission | Approver must be authorized in same tenant | Decision stored |
| 6 | Application | Applies approved discount | Amount applied recalculates totals | Cart reflects discount |
| 7 | Frontend | Shows approval result | Cashier sees clear status | Checkout can continue |

## Alternate Flows

| Case | Trigger | System Behavior | User Outcome |
|---|---|---|---|
| Cashier has direct right | Tenant config allows cashier direct discount | Create discount application without manager request | Discount applies immediately |
| Rejected request | Manager rejects | Keep original price/totals | Cashier informs customer |
| Offline mode | Approval cannot be verified online | Allow only configured offline-safe discounts or block approval-required discount | Cashier gets clear warning |

## Error and Recovery Behavior

| Error | Message / Handling | Recovery |
|---|---|---|
| Invalid value | Percentage/fixed amount outside allowed rules | Correct value |
| Missing approver | No authorized approver available | Keep request pending or cancel |
| Permission denied | Cashier cannot request/apply discount | Hide action and backend denies call |


## Permissions and Feature Access

| Action | Permission / Feature | Scope |
|---|---|---|
| Request discount | `discount.request.create` | Tenant + outlet |
| Approve discount | `discount.request.approve` | Tenant + outlet/user |
| Apply discount | `discount.application.create` | Tenant + sale/order scope |
| Use discount feature | Discount feature enabled | Tenant + outlet/channel |


## Data Impact

| Data Area / Entity | Read | Create | Update | Notes |
|---|---:|---:|---:|---|
| `discount_requests` | Yes | Yes | Yes | Pending/approved/rejected request |
| `discount_applications` | Yes | Yes | No | Actual applied discount record |
| `sales` | Yes | No | Yes | Sale totals recalculated |
| `sale_lines` | Yes | No | Yes | Line discount and line total updated |
| `audit_logs` | No | Yes | No | Approval/rejection/direct override trace |


## Frontend Behavior

| UI Area | Behavior |
|---|---|
| Page / shell | `DiscountShell` from `CartShell` |
| Primary action | Request Discount or Apply Discount based on permission |
| State owner | Zustand cart state for draft; TanStack Query mutation for request/application |
| Loading state | Disable duplicate submit while pending |
| Error state | Keep cart unchanged if request/apply fails |
| Success state | Totals recalculate and approval result shown |


## Backend Behavior

| Layer | Responsibility |
|---|---|
| API | Create/approve/reject request and apply discount |
| Application | Validate source, scope, value, permission, and approver |
| Domain | Sale totals must remain consistent after discount |
| Infrastructure | Persist requests/applications and audit through EF Core |


## Offline / Sync Behavior

| Area | Expected Behavior |
|---|---|
| Offline availability | Partial |
| Local storage | Current cart and configured offline discount rules if any |
| Queue event | Approval-required request should not be treated as approved without authority |
| Auto sync | Pending/offline-safe discount events sync with sale |
| Conflict handling | Unauthorized or conflicting discount requires manager review |

## Audit and Reporting

- Discount requests and approvals are sensitive and must be audit-visible.
- Discount totals affect daily sales, discount, tax, and cashier reports.
- Rejected/expired requests should be visible for operational review if stored.


## Completion Criteria

- [ ] Cashier can request configured discounts.
- [ ] Manager approval is enforced for sensitive discounts.
- [ ] Approved discount recalculates sale/line totals.
- [ ] Unauthorized discounts are blocked by backend.
- [ ] Offline behavior does not silently approve restricted discounts.

