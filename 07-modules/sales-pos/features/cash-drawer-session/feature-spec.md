---
title: Cash Drawer, Shift and Session Management Feature Spec
module: sales-pos
feature: cash-drawer-session
owner: Backend / POS
status: active
last_reviewed: 2026-04-30
tags:
  - cash-drawer
  - till-session
  - shift
  - feature-spec
source_documents:
  - Unified_Commerce_Scope_V1.docx (Module 3.8)
  - Unified_Commerce_Database_Design_final_V2.docx
---

# Cash Drawer, Shift and Session Management — Feature Spec

## Purpose

Control cashier session lifecycle, record cash movements during the shift, and reconcile cash at session close.

## Phase 1 Scope

Phase 1 mandatory. POS goes live requires session management and cash reconciliation.

## Features to Build

- Session open with opening cash declaration
- Cashier linked to session + till + outlet
- Cash movement recording (cash-in, cash-out, petty cash)
- Cash movement type reference management
- Denomination-level cash count at session close
- Expected cash calculation from opening + movements - payments out + cash received
- Cash variance calculation (counted - expected)
- Manager approval required when variance exceeds configured threshold
- Session lock screen when till is inactive
- Session close with shift report generation
- Audit trail for all cash events

## Key Business Rules

| Rule | Behavior |
|---|---|
| One active session per till at a time. | Attempting to open a second session must fail. |
| Cashier must open session before billing. | Sale creation without open session must be blocked where session control is enabled. |
| Opening cash declared at session start. | `till_sessions.opening_cash` is set at open. |
| Cash movements reference session and actor. | All cash-in/out records must link to `till_sessions` and the actor `user_id`. |
| Denomination count is required at close. | `cash_count_denominations` records per denomination entered at close. |
| Variance beyond threshold requires manager. | Application must check variance threshold before allowing session close without approval. |
| Void/cancel sales within session are audited. | Audit log entry required. |

## Data Model

Relevant tables: `till_sessions`, `cash_movement_types`, `cash_movements`, `cash_count_denominations`

See: [../../03-data/entities/pos-sales-entities.md](../../03-data/entities/pos-sales-entities.md)

## Cash Variance Calculation

```
expected_cash = opening_cash
              + sum(cash_movements WHERE direction = 'in')
              - sum(cash_movements WHERE direction = 'out')
              + sum(sale_payment_allocations WHERE method = 'cash')
              - sum(refunds WHERE refund_method = 'cash')

cash_variance = counted_cash - expected_cash
```

## Step-by-Step Flow

1. Cashier logs in and opens session on assigned till.
2. Cashier enters opening cash amount.
3. System records session open timestamp and links cashier.
4. Cashier processes sales, payments, and cash movements.
5. At close, cashier enters denomination count.
6. System calculates expected cash and variance.
7. If variance exceeds threshold, manager approval is required.
8. Session closes; shift report is generated.

## Acceptance Criteria

- [ ] Session can be opened with opening cash declared.
- [ ] Only one active session per till is allowed.
- [ ] Cash-in and cash-out movements can be recorded with reason and actor.
- [ ] Denomination count can be entered at session close.
- [ ] System correctly calculates expected cash and variance.
- [ ] Variance above threshold triggers manager approval flow.
- [ ] Session close generates shift/cash report.
- [ ] Session history is viewable by manager.
- [ ] Cash movements are audited.

## Related Files

- [pos-devices/feature-spec.md](../pos-devices/feature-spec.md)
- [../../03-data/entities/pos-sales-entities.md](../../03-data/entities/pos-sales-entities.md)
- [../../../08-user-flows/cashier/cash-drawer-open-close.md](../../../08-user-flows/cashier/cash-drawer-open-close.md)
