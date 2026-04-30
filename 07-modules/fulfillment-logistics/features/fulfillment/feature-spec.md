---
title: E-Commerce Fulfillment, Pickup and Delivery Feature Spec
module: fulfillment-logistics
feature: fulfillment
owner: Backend / E-Commerce
status: active
last_reviewed: 2026-04-30
tags:
  - fulfillment
  - delivery
  - pickup
  - feature-spec
source_documents:
  - Unified_Commerce_Scope_V1.docx (Module 3.14)
  - Unified_Commerce_Database_Design_final_V2.docx
---

# E-Commerce Fulfillment, Pickup and Delivery — Feature Spec

## Purpose

Handle the post-order fulfillment workflow for E-Commerce orders including home delivery, store pickup, and delivery tracking.

## Features to Build

- Delivery method management (home delivery, store pickup, courier)
- Delivery zone configuration
- Delivery zone rate rules (flat fee, free above threshold)
- Delivery fee calculation at checkout
- Delivery document creation on order confirmation
- Delivery number from `document_sequences`
- Delivery status lifecycle tracking
- Delivery item recording (fulfilled quantities per variant)
- Delivery tracking event timeline
- Partial fulfillment support
- Pickup outlet assignment for store pickup

## Key Business Rules

| Rule | Behavior |
|---|---|
| Order cannot be fulfilled without payment. | Fulfillment only proceeds when payment status is `paid`. |
| Delivery number is tenant-unique. | Use `document_sequences` with `document_type = 'delivery'`. |
| Home delivery requires zone and address. | `delivery_zone_id` and `delivery_address` are mandatory. |
| Store pickup requires pickup outlet. | `pickup_outlet_id` is mandatory for pickup method. |
| Partial fulfillment is allowed. | `delivery_items.quantity_fulfilled` <= `order_items.quantity`. |
| Status transitions must follow rules. | Use `order_status_transitions` to validate state changes. |
| All status changes are recorded. | Write to `order_status_history` for every transition. |

## Data Model

Tables: `delivery_methods`, `delivery_zones`, `delivery_zone_rates`, `deliveries`, `delivery_items`, `delivery_tracking`

See: [../../03-data/entities/fulfillment-delivery-entities.md](../../03-data/entities/fulfillment-delivery-entities.md)

## Delivery Status Lifecycle

```
pending → processing → dispatched → delivered
       → picked_up (store pickup)
       → failed (delivery failed)
       → cancelled
```

## Step-by-Step Flow

1. Admin configures delivery methods, zones, and rates.
2. Customer selects delivery method at checkout.
3. System calculates applicable delivery fee from zone rates.
4. On order confirmation + payment, system creates delivery document.
5. Staff/system updates delivery status as it progresses.
6. Delivery tracking events are appended at each milestone.
7. On delivery/pickup confirmation, fulfillment status is updated.

## Acceptance Criteria

- [ ] Delivery methods can be created with type (home/pickup/courier).
- [ ] Zones can be defined per delivery method.
- [ ] Zone rate rules apply based on order amount.
- [ ] Delivery fee is calculated and shown at checkout.
- [ ] Delivery document created on order confirmation.
- [ ] Delivery number is tenant-unique via document sequences.
- [ ] Delivery status can be updated by authorized staff.
- [ ] Tracking events can be appended as delivery progresses.
- [ ] Partial fulfillment allows delivery with fewer items than ordered.
- [ ] Store pickup assigns pickup outlet correctly.

## Related Files

- [../../03-data/entities/fulfillment-delivery-entities.md](../../03-data/entities/fulfillment-delivery-entities.md)
- [../../03-data/entities/ecommerce-entities.md](../../03-data/entities/ecommerce-entities.md)
