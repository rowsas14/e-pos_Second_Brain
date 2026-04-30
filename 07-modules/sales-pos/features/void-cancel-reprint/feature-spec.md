---
title: Void, Cancel and Reprint Feature Spec
module: sales-pos
feature: void-cancel-reprint
owner: Backend / POS
status: active
last_reviewed: 2026-04-30
tags:
  - void
  - cancel
  - reprint
  - feature-spec
source_documents:
  - Unified_Commerce_Scope_V1.docx (Section 4 — Missing Features)
  - Unified_Commerce_Database_Design_final_V2.docx
---

# Void, Cancel and Reprint — Feature Spec

## Purpose

Allow cashiers and managers to correct mistakes through sale voiding, cart cancellation, and receipt reprinting with full audit control.

## Features to Build

- Void current in-progress cart (before payment)
- Cancel a completed sale (permission-controlled, with reason)
- Price override on cart line (permission-controlled)
- Receipt reprint with permission check
- Duplicate receipt label on reprinted receipt
- Receipt barcode for transaction lookup
- Reprint audit log

## Key Business Rules

| Rule | Behavior |
|---|---|
| Void = pre-payment cart clear. | Cart lines cleared; no sale record written. Audit log entry. |
| Cancel = post-completion sale reversal. | Requires permission. Triggers stock reversal and refund/credit note. |
| Price override requires explicit permission. | Cashier cannot override without the `pos.price_override` permission. |
| Reprint requires explicit permission. | `pos.reprint_receipt` permission checked before reprint. |
| Reprint is audited. | `receipt_print_logs` record written with actor and timestamp. |
| Reprinted receipt carries "Duplicate" label. | Frontend and receipt template must mark duplicates. |
| All void/cancel/override actions are audited. | `audit_logs` must record actor, timestamp, action type, and reference. |

## Data Model

Relevant tables: `sales`, `receipts`, `receipt_print_logs`, `audit_logs`

## Acceptance Criteria

- [ ] Cashier can void a cart before payment is taken.
- [ ] Void clears all cart lines and records audit entry.
- [ ] Sale cancellation after completion requires `pos.cancel_sale` permission.
- [ ] Cancelled sale triggers stock reversal via stock movement.
- [ ] Price override requires `pos.price_override` permission and audit.
- [ ] Receipt can be reprinted with `pos.reprint_receipt` permission.
- [ ] Reprinted receipt displays "Duplicate" label.
- [ ] Reprint is recorded in `receipt_print_logs`.
- [ ] All sensitive actions appear in audit log with actor and timestamp.

## Related Files

- [../../03-data/entities/pos-sales-entities.md](../../03-data/entities/pos-sales-entities.md)
- [../../03-data/entities/tax-receipt-audit-configuration-entities.md](../../03-data/entities/tax-receipt-audit-configuration-entities.md)
