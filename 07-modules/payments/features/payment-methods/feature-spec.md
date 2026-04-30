---
title: Payment Methods and Provider Config Feature Spec
module: payments
feature: payment-methods
owner: Backend / Payments
status: active
last_reviewed: 2026-04-30
tags:
  - payments
  - payment-methods
  - provider
  - feature-spec
source_documents:
  - Unified_Commerce_Database_Design_final_V2.docx (Module 9)
  - Unified_Commerce_Scope_V1.docx (Module 3.10)
---

# Payment Methods and Provider Configuration — Feature Spec

## Purpose

Allow platform to define global payment method types, tenants to enable specific methods per channel, and configure gateway payment providers securely.

## Features to Build

- Global payment method type reference management (`payment_method_types`)
- Tenant payment method enablement per channel (POS / E-Commerce)
- Payment provider configuration with secure secret references
- Payment status lifecycle enforcement
- Payment transaction event logging
- Refund method rules (follow original or manager override)

## Payment Status Lifecycle

```
pending → captured (success)
        → failed (gateway failure)
        → cancelled (abandoned)
captured → partially_refunded → refunded
```

## Key Business Rules

| Rule | Behavior |
|---|---|
| Never store gateway secrets in database. | `payment_provider_configs.secret_ref` points to secret manager path only. |
| Cash payment captured immediately. | `captured_amount = amount` on cash payment creation. |
| Card/QR/online: captured on gateway confirmation. | `captured_amount` updated via transaction event. |
| Refund follows original method by default. | Manager can override with permission. |
| Split payment allowed when feature is enabled. | Multiple payment records per sale/order. |
| Payment transactions are immutable event log. | Append-only; never delete. |

## Data Model

Tables: `payment_method_types`, `tenant_payment_methods`, `payment_provider_configs`, `payments`, `payment_transactions`, `sale_payment_allocations`, `order_payment_allocations`, `refunds`

See: [../../03-data/entities/payments-entities.md](../../03-data/entities/payments-entities.md)

## Acceptance Criteria

- [ ] Global payment method types are defined (cash, card, QR, digital wallet, bank transfer).
- [ ] Tenant can enable payment methods per channel (POS/E-Commerce).
- [ ] Provider config stores non-secret config only; secret_ref used for secrets.
- [ ] Cash payment is captured immediately on record.
- [ ] Card/QR/online payment is pending until gateway confirmation.
- [ ] Payment status lifecycle transitions are validated.
- [ ] Payment transactions are logged as immutable events.
- [ ] Refund defaults to original payment method.
- [ ] Manager can override refund method with permission.
- [ ] Split payment records each payment line separately.

## Related Files

- [../../03-data/entities/payments-entities.md](../../03-data/entities/payments-entities.md)
- [../../07-modules/returns-exchanges/](../../07-modules/returns-exchanges/)
