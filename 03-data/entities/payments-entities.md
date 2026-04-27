---
title: "Payments Entities"
owner: "Architecture / Data"
status: "draft"
last_reviewed: "2026-04-25"
project: "Unified E-POS + E-Commerce"
stack: ".NET Web API, Clean Architecture, React TypeScript, Tailwind CSS, TanStack Query, Zustand, PostgreSQL, EF Core"
source_documents:
  - "Updated BRD / Scope Document"
  - "Schema Design Document"
  - "Backend Architecture Document"
  - "Frontend Architecture Document"
tags:
  - "entities"
  - "schema"
  - "data"
---

# Payments Entities

## Purpose

Documents unified payment records, provider transactions, allocations to sales/orders, and refunds.

## Entities

### `payment_method_types`

- **Primary key:** `id` smallint
- **Foreign keys:** None
- **Important columns:** code, name
- **Key constraints/rules:** Reference codes cash/card/qr/wallet/bank_transfer/gift_card.

### `payment_statuses`

- **Primary key:** `id` smallint
- **Foreign keys:** None
- **Important columns:** code, name
- **Key constraints/rules:** Reference codes pending/authorized/captured/failed/refunded.

### `payments`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, customer_id, outlet_id, till_session_id, payment_status_id, payment_method_type_id
- **Important columns:** payment_direction, payment_purpose, provider_code, currency, amount, captured_amount, reference_no, idempotency_key, created_at, completed_at
- **Key constraints/rules:** Unique idempotency_key where present; direction inbound/outbound; purpose sale/order/refund/exchange_difference.

### `payment_transactions`

- **Primary key:** `id` uuid
- **Foreign keys:** payment_id, payment_status_id
- **Important columns:** event_type, provider_transaction_id, amount, raw_payload, created_at
- **Key constraints/rules:** Gateway/provider event log; event type auth/capture/void/refund/webhook/failure.

### `sale_payment_allocations`

- **Primary key:** `id` uuid
- **Foreign keys:** sale_id, payment_id
- **Important columns:** amount, created_at
- **Key constraints/rules:** Unique `(sale_id, payment_id)`; only compatible inbound sale-purpose payments.

### `order_payment_allocations`

- **Primary key:** `id` uuid
- **Foreign keys:** order_id, payment_id
- **Important columns:** amount, created_at
- **Key constraints/rules:** Unique `(order_id, payment_id)`; allocation cannot exceed captured amount.

### `refunds`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, original_payment_id, refund_payment_id, payment_status_id, created_by
- **Important columns:** reason, amount, created_at, completed_at
- **Key constraints/rules:** Refund payout references outbound refund payment when present; total refund cannot exceed captured amount.

## Module rules

- Payments are unified but must be allocated to compatible documents.
- Refund payouts are separate outbound payment rows.
- Over-allocation and payment direction mismatches must be prevented.
- POS payment rows may include outlet and till session context for reconciliation.

## Related files

- [pos-sales-entities.md](pos-sales-entities.md)
- [ecommerce-entities.md](ecommerce-entities.md)
- [returns-exchanges-entities.md](returns-exchanges-entities.md)
- [../offline-sync-data-model.md](../offline-sync-data-model.md)
