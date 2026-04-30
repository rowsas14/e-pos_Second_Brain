---
title: Discount Approval and Price Override — Manager Flow
module: discounts-promotions
flow-type: manager
owner: POS / UX
status: active
last_reviewed: 2026-04-30
tags:
  - user-flow
  - manager
  - discount-approval
  - price-override
---

# Discount Approval and Price Override — Manager User Flow

## Purpose

Define the step-by-step manager experience for approving cashier discount requests and authorizing price overrides.

## Actors

- **Cashier** — initiates discount request or price override
- **Manager** — approves or rejects with PIN or manager login

---

## Flow 1: Cashier Requests Discount

```
Cashier is at cart view
  ↓
Cashier taps [Apply Discount] on a cart line or cart total
  ↓
Discount input screen appears
  (type: percentage or fixed, scope: line or sale)
  ↓
Cashier enters discount amount/percentage
  ↓
System checks: discount amount vs configured threshold
  ↓
  Case A: Within threshold (no approval needed)
    → Discount applied immediately
    → Cart recalculates with discount
    → Discount application recorded

  Case B: Exceeds threshold (requires manager approval)
    → System shows: "This discount requires manager approval"
    → [Request Approval] button
    → Cashier taps [Request Approval]
    → Manager approval prompt appears
```

---

## Flow 2: Manager Approves Discount

```
Manager sees approval prompt on cashier screen OR
Manager receives notification on manager device
  ↓
Manager views:
  - Cart items
  - Requested discount amount / percentage
  - Cashier requesting
  - Justification (optional reason field)
  ↓
Manager enters manager PIN or credentials
  ↓
  Case A: Approve
    → System records approved_by_id on discount_requests
    → Discount applied to cart
    → Cart recalculates
    → Audit log written

  Case B: Reject
    → System records rejection reason
    → Cashier notified: "Discount rejected"
    → Cart unchanged
    → Audit log written
```

---

## Flow 3: Cashier Requests Price Override

```
Cashier is at cart line for a specific item
  ↓
Cashier taps [Price Override] (requires permission)
  ↓
  If cashier has pos.price_override permission:
    → Override price input appears
    → Cashier enters new price
    → [Confirm Override]
    → System records original price + new price in audit_log
    → Cart line updates with override price

  If cashier lacks permission:
    → System shows: "Manager authorization required"
    → Manager approval prompt appears
    → Manager enters PIN
    → Override applied with manager actor recorded
```

---

## UI Requirements

| Element | Requirement |
|---|---|
| Discount input | Clear keypad with % / fixed amount toggle |
| Threshold exceeded indicator | Visible warning before requesting |
| Manager approval prompt | Full-screen modal; not dismissible by cashier |
| Manager PIN input | Numeric; masked entry |
| Approval confirmation | Clear success message on approval |
| Rejection message | Reason shown to cashier |
| Override audit trail | Original price vs override price visible in audit log |

## Business Rules Enforced

| Rule | How Enforced |
|---|---|
| Discount above threshold needs manager. | Application checks `discount_policies.approval_threshold`. |
| Manager approval recorded with actor. | `discount_requests.approved_by_id` set on approval. |
| Price override audited. | `audit_logs` entry written with old/new price. |
| Both discount and price override are audited. | `audit_logs` entries for all sensitive actions. |
| Rejected discount clears the request. | `discount_requests.status = rejected`; no discount applied. |

## Related Files

- [../../07-modules/discounts-promotions/](../../07-modules/discounts-promotions/)
- [../../03-data/entities/discounts-coupons-entities.md](../../03-data/entities/discounts-coupons-entities.md)
- [../../02-architecture/role-permission-capability-model.md](../../02-architecture/role-permission-capability-model.md)
