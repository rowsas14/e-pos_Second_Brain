---
title: Cash Drawer Open and Close — User Flow
module: sales-pos
flow-type: cashier
owner: POS / UX
status: active
last_reviewed: 2026-04-30
tags:
  - user-flow
  - cashier
  - cash-drawer
  - session
---

# Cash Drawer Open and Close — Cashier User Flow

## Purpose

Define the step-by-step cashier experience for opening a shift session, recording cash movements, and closing the shift with a denomination count and variance review.

## Actors

- **Cashier** — primary actor opening/closing session
- **Manager** — approves variance when above threshold

---

## Flow 1: Open Session (Shift Start)

```
Cashier opens POS terminal
  ↓
System shows: "No active session on this till"
  ↓
[Open Session] button displayed
  ↓
Cashier taps [Open Session]
  ↓
System shows: Opening Cash input screen
  ↓
Cashier enters opening cash amount
  (optionally counts by denomination)
  ↓
Cashier taps [Confirm and Open]
  ↓
System creates till_sessions record
  (status=open, opening_cash=entered amount, cashier_user_id, till_id, outlet_id)
  ↓
POS unlocks: Cashier can now create sales
```

**States displayed:**
- Session open confirmation toast
- Header shows: Cashier name | Outlet | Till | Session time

---

## Flow 2: Record Cash Movement (During Shift)

```
Cashier taps [Cash Movement] quick action
  ↓
System shows: Cash In / Cash Out selection
  ↓
Cashier selects type (e.g., Cash In: petty cash return)
  ↓
Cashier enters amount and optional reason
  ↓
[Confirm] button
  ↓
System writes cash_movements record
  (session_id, movement_type_id, amount, actor_user_id)
  ↓
Cash movement appears in shift log
```

**For large movements:**
```
System checks: amount > configured approval threshold
  ↓
If exceeded: Show [Request Manager Approval]
  ↓
Manager enters PIN or approves from manager device
  ↓
System records approved_by_id on cash_movements
```

---

## Flow 3: Close Session (Shift End)

```
Cashier taps [Close Session]
  ↓
System shows: Cash Count screen (denomination entry)
  ↓
Cashier enters count for each denomination
  (e.g., 5000 × 3, 1000 × 5, 500 × 2...)
  ↓
System shows:
  Expected Cash: [calculated total]
  Counted Cash: [sum of denominations]
  Variance: [counted - expected]
  ↓
If variance within threshold:
  → Cashier taps [Close Session]
  → System closes till_sessions record
  → Shift report generated

If variance exceeds threshold:
  → System shows: "Variance requires manager approval"
  → Manager approves or records reason
  → System closes session
```

**Session close record updates:**
- `status = closed`
- `expected_cash = calculated`
- `counted_cash = entered`
- `cash_variance = counted - expected`
- `closed_at = now()`

---

## UI Requirements

| Element | Requirement |
|---|---|
| Opening cash input | Number keypad; clear digits; confirm button |
| Cash movement screen | Large type buttons for Cash In / Cash Out |
| Denomination count screen | One row per denomination; auto-calculates total |
| Expected vs counted display | Side-by-side with color variance indicator |
| Variance in green | Within threshold |
| Variance in red | Exceeds threshold; manager required |
| Session locked state | Clear "Session Closed" screen before open |

## Related Files

- [../../07-modules/sales-pos/features/cash-drawer-session/feature-spec.md](../../07-modules/sales-pos/features/cash-drawer-session/feature-spec.md)
- [../../03-data/entities/pos-sales-entities.md](../../03-data/entities/pos-sales-entities.md)
