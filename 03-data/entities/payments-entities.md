---
title: Payments Entities
owner: Architecture / Data
status: active
last_reviewed: 2026-04-30
tags:
  - database
  - entities
  - payments
  - refunds
  - receipts
  - payment-methods
source_documents:
  - Unified_Commerce_Database_Design_final_V2.docx
---

# Payments Entities

## Module
9. Payments, Refunds and Receipts

## Tables
`payment_method_types`, `tenant_payment_methods`, `payment_provider_configs`, `payments`, `payment_transactions`, `sale_payment_allocations`, `order_payment_allocations`, `refunds`

---

## payment_method_types

**Purpose:** Global payment method reference values (system-defined).

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| code | varchar(40) | NOT NULL UNIQUE | e.g., `cash`, `card`, `qr`, `digital_wallet`, `bank_transfer`. |
| label | varchar(100) | NOT NULL | Display label. |
| requires_reference | boolean | NOT NULL DEFAULT false | Whether an external reference number is expected. |
| supports_split | boolean | NOT NULL DEFAULT true | Whether this method can be part of a split payment. |
| is_online_capable | boolean | NOT NULL DEFAULT false | Whether this method supports online/gateway payment. |
| is_active | boolean | NOT NULL DEFAULT true | Whether available in the platform. |

**Rules:**
- Global reference table managed by platform.
- Tenants enable specific methods via `tenant_payment_methods`.

---

## tenant_payment_methods

**Purpose:** Tenant-enabled payment methods and non-secret method configuration.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| payment_method_type_id | uuid | NOT NULL FK | References `payment_method_types(id)`. |
| is_enabled_pos | boolean | NOT NULL DEFAULT false | Available in POS channel. |
| is_enabled_ecommerce | boolean | NOT NULL DEFAULT false | Available in E-Commerce channel. |
| display_name | varchar(200) | NULL | Optional tenant-specific label. |
| sort_order | int | NOT NULL DEFAULT 0 | Display order. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, payment_method_type_id).
- Channel availability controlled per tenant.

---

## payment_provider_configs

**Purpose:** Provider configuration with secret references (for gateway payments).

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| tenant_payment_method_id | uuid | NOT NULL FK | References `tenant_payment_methods(id)`. |
| provider_code | varchar(60) | NOT NULL | Provider identifier (e.g., `stripe`, `payhere`). |
| config_json | jsonb | NOT NULL | Non-secret configuration (public keys, webhook URLs). |
| secret_ref | varchar(500) | NULL | Reference to secret manager key path (never store raw secrets). |
| is_live | boolean | NOT NULL DEFAULT false | Live mode vs test mode. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- Never store API secrets or private keys in `config_json` or any database column.
- `secret_ref` must point to a secret manager path.

---

## payments

**Purpose:** Unified payment and payout record for POS sales and E-Commerce orders.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NULL FK | References `outlets(id)`. POS outlet context. |
| pos_device_id | uuid | NULL FK | References `pos_devices(id)`. |
| tenant_payment_method_id | uuid | NOT NULL FK | References `tenant_payment_methods(id)`. |
| status | varchar(30) | NOT NULL CHECK | `pending`, `captured`, `failed`, `partially_refunded`, `refunded`, `cancelled`. |
| direction | varchar(10) | NOT NULL CHECK | `collection`, `payout`. |
| amount | numeric(18,2) | NOT NULL | Total payment amount. |
| currency | char(3) | NOT NULL | Currency code. |
| captured_amount | numeric(18,2) | NOT NULL DEFAULT 0 | Confirmed captured amount. |
| external_reference | varchar(500) | NULL | Gateway/manual reference number. |
| provider_transaction_id | varchar(500) | NULL | Provider-side transaction ID. |
| notes | text | NULL | Internal notes. |
| captured_at | timestamptz | NULL | Capture timestamp. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- `direction = 'collection'` for money received (payment).
- `direction = 'payout'` for refund money returned.
- Cash payments: `captured_amount` = `amount` immediately on record.
- Card/QR/online: `captured_amount` updated on gateway confirmation.
- Refund allocations reference `refunds`, not direct updates to `payments`.

### Payment Status Lifecycle

```
pending → captured (success) → partially_refunded → refunded
        → failed (payment failed)
        → cancelled (payment abandoned before capture)
```

---

## payment_transactions

**Purpose:** Gateway/provider event log per payment.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| payment_id | uuid | NOT NULL FK | References `payments(id)`. |
| event_type | varchar(60) | NOT NULL | `initiate`, `authorize`, `capture`, `fail`, `refund`, `chargeback`. |
| provider_event_id | varchar(200) | NULL | Provider-assigned event ID. |
| event_payload | jsonb | NULL | Raw event data snapshot. |
| amount | numeric(18,2) | NULL | Amount involved in this event. |
| occurred_at | timestamptz | NOT NULL | When the event occurred. |
| created_at | timestamptz | NOT NULL | Record creation time. |

**Rules:**
- Append-only log; do not update or delete transaction records.
- Used for payment reconciliation and dispute handling.

---

## sale_payment_allocations

**Purpose:** Allocates payments to POS sales.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| payment_id | uuid | NOT NULL FK | References `payments(id)`. |
| sale_id | uuid | NOT NULL FK | References `sales(id)`. |
| allocated_amount | numeric(18,2) | NOT NULL | Amount allocated from this payment to this sale. |
| created_at | timestamptz | NOT NULL | Creation time. |

**Rules:**
- UNIQUE (tenant_id, payment_id, sale_id).
- Total allocations must not exceed payment amount.
- Supports split payment: multiple payment records per sale.

---

## order_payment_allocations

**Purpose:** Allocates payments to E-Commerce orders.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| payment_id | uuid | NOT NULL FK | References `payments(id)`. |
| order_id | uuid | NOT NULL FK | References `orders(id)`. |
| allocated_amount | numeric(18,2) | NOT NULL | Amount allocated from this payment to this order. |
| created_at | timestamptz | NOT NULL | Creation time. |

**Rules:**
- UNIQUE (tenant_id, payment_id, order_id).
- Supports partial payment and installment readiness.

---

## refunds

**Purpose:** Business refund header linked to original captured payment and optional return/exchange document.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| original_payment_id | uuid | NOT NULL FK | References `payments(id)`. |
| return_id | uuid | NULL FK | References `returns(id)`. |
| exchange_id | uuid | NULL FK | References `exchanges(id)`. |
| status | varchar(30) | NOT NULL CHECK | `pending`, `completed`, `failed`, `cancelled`. |
| refund_method | varchar(40) | NOT NULL | `original_method`, `cash`, `store_credit`, `manual`. |
| amount | numeric(18,2) | NOT NULL | Refund amount. |
| currency | char(3) | NOT NULL | Currency code. |
| external_reference | varchar(500) | NULL | Gateway refund reference. |
| notes | text | NULL | Internal notes. |
| approved_by_id | uuid | NULL FK | References `users(id)`. Manager approval. |
| processed_at | timestamptz | NULL | Refund processing timestamp. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- Refund amount must not exceed original captured payment amount.
- Refund method defaults to original payment method unless manager override.
- Gateway refunds must store `external_reference` from provider.
- Refund must be linked to `return_id` or `exchange_id` for traceable justification.

## Related Files

- [pos-sales-entities.md](pos-sales-entities.md)
- [ecommerce-entities.md](ecommerce-entities.md)
- [returns-exchanges-entities.md](returns-exchanges-entities.md)
- [../../07-modules/payments/](../../07-modules/payments/)
