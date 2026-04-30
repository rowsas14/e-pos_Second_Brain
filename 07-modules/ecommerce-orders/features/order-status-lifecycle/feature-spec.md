---
title: Order Status Lifecycle Feature Spec
module: ecommerce-orders
feature: order-status-lifecycle
owner: Backend / E-Commerce
status: active
last_reviewed: 2026-04-30
tags:
  - order-status
  - lifecycle
  - ecommerce
  - feature-spec
source_documents:
  - Unified_Commerce_Scope_V1.docx (Section 3 — Problems: Order Lifecycle Incomplete)
  - Unified_Commerce_Database_Design_final_V2.docx
---

# Order Status Lifecycle — Feature Spec

## Purpose

Define explicit order, payment, and fulfillment status transitions for E-Commerce orders to prevent invalid state changes.

## Features to Build

- Order status definitions and allowed transitions
- Payment status definitions and allowed transitions
- Fulfillment status definitions and allowed transitions
- Status transition validation at application layer
- Status change history recording (`order_status_history`)
- Cancellation with reason (permission-controlled)
- Refund status after cancellation

## Order Status Definitions

| Status | Meaning |
|---|---|
| `pending_payment` | Order placed; awaiting payment confirmation. |
| `paid` | Payment confirmed; awaiting processing. |
| `processing` | Order being prepared. |
| `ready_for_pickup` | Available for customer pickup. |
| `dispatched` | Order dispatched to customer. |
| `delivered` | Order delivered or picked up by customer. |
| `cancelled` | Order cancelled (before or after fulfillment start). |
| `refunded` | Payment refunded after cancellation or return. |

## Payment Status Definitions

| Status | Meaning |
|---|---|
| `unpaid` | No payment received. |
| `partially_paid` | Partial payment received. |
| `paid` | Full payment confirmed. |
| `partially_refunded` | Partial refund issued. |
| `refunded` | Full refund issued. |
| `failed` | Payment failed; no capture. |

## Fulfillment Status Definitions

| Status | Meaning |
|---|---|
| `unfulfilled` | No items dispatched. |
| `partially_fulfilled` | Some items dispatched. |
| `fulfilled` | All items dispatched or picked up. |
| `cancelled` | Fulfillment cancelled. |

## Key Business Rules

| Rule | Behavior |
|---|---|
| Transition must exist in `order_status_transitions`. | Application must reject transitions not in the allowed list. |
| Every transition writes to `order_status_history`. | History is append-only and immutable. |
| Cancellation requires `order.cancel` permission. | Actor and reason must be recorded. |
| Refund status follows payment reversal. | Payment status updates to `partially_refunded` or `refunded` after refund. |

## Data Model

Tables: `orders`, `order_status_transitions`, `order_status_history`

See: [../../03-data/entities/ecommerce-entities.md](../../03-data/entities/ecommerce-entities.md)

## Acceptance Criteria

- [ ] All valid order status transitions are defined in `order_status_transitions`.
- [ ] Application rejects status changes not in allowed transition list.
- [ ] Every status change is recorded in `order_status_history`.
- [ ] Order timeline is displayable from history records.
- [ ] Cancellation requires permission and reason.
- [ ] Payment status reflects correct lifecycle.
- [ ] Fulfillment status reflects partial and full fulfillment correctly.

## Related Files

- [../../03-data/entities/ecommerce-entities.md](../../03-data/entities/ecommerce-entities.md)
- [../../03-data/entities/fulfillment-delivery-entities.md](../../03-data/entities/fulfillment-delivery-entities.md)
