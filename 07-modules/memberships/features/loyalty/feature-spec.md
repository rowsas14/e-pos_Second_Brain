---
title: Loyalty Programs and Membership Feature Spec
module: memberships
feature: loyalty
owner: Backend / Customer
status: active
last_reviewed: 2026-04-30
tags:
  - loyalty
  - membership
  - points
  - feature-spec
source_documents:
  - Unified_Commerce_Scope_V1.docx (Module 3.15)
  - Unified_Commerce_Database_Design_final_V2.docx
---

# Loyalty Programs and Membership — Feature Spec

## Purpose

Enable tenant-specific loyalty programs with tier-based membership, point earning/redemption, and immutable transaction ledger.

## Features to Build

- Loyalty program creation with earn/redeem rules (JSON-defined)
- Membership tier configuration (Bronze, Silver, Gold, etc.)
- Customer membership enrollment
- Membership number generation (from `document_sequences` or auto-incremented)
- Point earning on POS sale and E-Commerce order
- Point redemption at checkout (POS and E-Commerce)
- Loyalty transaction ledger (immutable)
- Point balance display for cashier and customer
- Tier upgrade/downgrade based on point balance
- Manual point adjustment (manager permission, audit required)
- Reversal support for point transactions
- Loyalty program status management (active/inactive)
- Point expiry rule support (configurable)

## Key Business Rules

| Rule | Behavior |
|---|---|
| Loyalty programs are tenant-specific. | Each tenant owns its own programs. |
| One membership per customer per program. | UNIQUE (tenant_id, customer_id, loyalty_program_id). |
| Loyalty transactions are immutable. | No update/delete; reversal creates a new opposite transaction. |
| Points balance = sum of loyalty_transactions. | `points_balance` is a projection; recalculate if discrepancy found. |
| Point adjustment requires manager permission. | `loyalty.manual_adjust` permission required; audit log written. |
| Redemption must not exceed balance. | Application must check `points_balance` before allowing redemption. |
| Earn rules are program-defined. | JSON earn rules determine points per spend/item. |

## Data Model

Tables: `loyalty_programs`, `membership_tiers`, `customer_memberships`, `loyalty_transactions`

See: [../../03-data/entities/loyalty-membership-entities.md](../../03-data/entities/loyalty-membership-entities.md)

## Transaction Types

| Type | Direction | Trigger |
|---|---|---|
| `earn` | + points | POS sale, E-Commerce order |
| `redeem` | - points | Checkout redemption |
| `adjust` | +/- points | Manual manager adjustment |
| `expire` | - points | Expiry job |
| `reverse` | +/- points | Correction of prior transaction |

## Acceptance Criteria

- [ ] Loyalty program can be created with earn and redeem rules.
- [ ] Membership tiers can be defined with point thresholds.
- [ ] Customer can be enrolled in a loyalty program.
- [ ] Points are earned on POS sale completion.
- [ ] Points are earned on E-Commerce order payment.
- [ ] Customer can redeem points at checkout (POS and E-Commerce).
- [ ] Redemption is blocked when balance is insufficient.
- [ ] All point changes are recorded in loyalty_transactions.
- [ ] Points balance is correct projection from transactions.
- [ ] Manager can adjust points with reason (audited).
- [ ] Tier is updated when point balance crosses thresholds.

## Related Files

- [../../03-data/entities/loyalty-membership-entities.md](../../03-data/entities/loyalty-membership-entities.md)
- [../../03-data/entities/customer-entities.md](../../03-data/entities/customer-entities.md)
