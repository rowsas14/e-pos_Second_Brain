---
title: Cross-Channel Returns and Exchanges Feature Spec
module: returns-exchanges
feature: cross-channel-returns
owner: Backend / Returns
status: active
last_reviewed: 2026-04-30
tags:
  - returns
  - exchanges
  - cross-channel
  - feature-spec
source_documents:
  - Unified_Commerce_Scope_V1.docx (Section 6 — Cross-channel return conflict, Module 3.12)
  - Unified_Commerce_Database_Design_final_V2.docx
---

# Cross-Channel Returns and Exchanges — Feature Spec

## Purpose

Define explicit rules for returns and exchanges across channels (POS return of online order, outlet A return of outlet B sale) and document the required business rules before implementation.

## Cross-Channel Return Rules

| Scenario | Allowed | Rule |
|---|---|---|
| Online order returned in POS store | Configurable | Tenant setting `allow_cross_channel_return` must be enabled. Manager override if policy blocks. |
| POS sale returned at different outlet | Configurable | Tenant setting `allow_cross_outlet_return` must be enabled. Return stock goes to receiving outlet. |
| Online order returned with in-store refund | Allowed with rule | Cash refund for online payment requires manager override. Gateway refund preferred. |
| POS sale returned online (future) | Phase 2 | Not implemented in Phase 1. |

## Features to Build

- Cross-channel return configuration per tenant
- Cross-outlet return configuration per tenant
- Return lookup by receipt barcode or transaction reference
- Return policy validation (window, non-returnable items)
- Partial return support (quantity less than sold)
- Manager override for policy exceptions
- Return stock routing (sellable vs damaged)
- Refund allocation to original payment
- Exchange document with exchange difference handling

## Key Business Rules

| Rule | Behavior |
|---|---|
| Return must reference original sale or order where required. | `returns.sale_id` or `returns.order_id` must be valid. |
| Returned quantity ≤ eligible sold quantity. | Application validates against original line quantities. |
| Non-returnable items require manager override or are blocked. | Return policy must be checked before allowing. |
| Accepted sellable return restores stock with movement record. | `stock_movements` with type `return_in`. |
| Damaged return goes to damaged stock. | `stock_movements` with type `return_in_damaged`. Not added to sellable balance. |
| Refund follows original payment method. | Manager can override with permission. |
| Cross-channel/outlet return requires tenant configuration. | Block if not configured; allow with audit if manager overrides. |

## Data Model

Tables: `returns`, `return_lines`, `return_refund_allocations`, `exchanges`, `exchange_lines`, `exchange_payment_allocations`, `exchange_refund_allocations`

See: [../../03-data/entities/returns-exchanges-entities.md](../../03-data/entities/returns-exchanges-entities.md)

## Acceptance Criteria

- [ ] Return can be created by looking up original sale or order by number/barcode.
- [ ] Return window is validated against return policy.
- [ ] Non-returnable products are blocked unless manager override.
- [ ] Partial return is allowed.
- [ ] Sellable return restores stock via movement record.
- [ ] Damaged return moves to damaged stock.
- [ ] Refund is linked to original payment.
- [ ] Exchange document can be created from a return.
- [ ] Exchange difference payment or refund is correctly handled.
- [ ] Cross-channel return is blocked when tenant setting is disabled.
- [ ] Cross-outlet return is blocked when tenant setting is disabled.
- [ ] Manager override is audited.

## Related Files

- [../../03-data/entities/returns-exchanges-entities.md](../../03-data/entities/returns-exchanges-entities.md)
- [../../03-data/entities/payments-entities.md](../../03-data/entities/payments-entities.md)
