---
title: "E-Commerce Entities"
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

# E-Commerce Entities

## Purpose

Documents carts, cart items, wishlist entries, orders, order items, address snapshots, status history, and reviews.

## Entities

### `carts`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, customer_id
- **Important columns:** guest_token, channel, status, currency, subtotal, discount_total, tax_total, grand_total, expires_at, created_at, updated_at
- **Key constraints/rules:** Channel web/mobile/kiosk; guest_token should exist for guest carts.

### `cart_items`

- **Primary key:** `id` uuid
- **Foreign keys:** cart_id, variant_id
- **Important columns:** qty, unit_price, discount_total, tax_total, line_total, pricing_snapshot
- **Key constraints/rules:** Unique `(cart_id, variant_id)`.

### `wishlist_items`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, customer_id, variant_id
- **Important columns:** created_at
- **Key constraints/rules:** Unique `(customer_id, variant_id)`.

### `order_statuses`

- **Primary key:** `id` smallint
- **Foreign keys:** None
- **Important columns:** code, name
- **Key constraints/rules:** Reference order lifecycle status table.

### `fulfillment_statuses`

- **Primary key:** `id` smallint
- **Foreign keys:** None
- **Important columns:** code, name
- **Key constraints/rules:** Reference fulfillment lifecycle status table.

### `orders`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, customer_id, fulfillment_outlet_id, order_status_id, payment_status_id, fulfillment_status_id
- **Important columns:** order_number, currency, subtotal, discount_total, tax_total, shipping_total, grand_total, placed_at, created_at
- **Key constraints/rules:** Unique `(tenant_id, order_number)`.

### `order_addresses`

- **Primary key:** `id` uuid
- **Foreign keys:** order_id
- **Important columns:** address_type, full_name, phone, line1, line2, city, state, postal_code, country_code
- **Key constraints/rules:** Unique `(order_id, address_type)`; immutable order snapshot.

### `order_items`

- **Primary key:** `id` uuid
- **Foreign keys:** order_id, variant_id, vat_rate_id
- **Important columns:** line_no, description, qty, reserved_qty, fulfilled_qty, returned_qty, unit_price, discount_total, tax_total, line_total, pricing_snapshot
- **Key constraints/rules:** Unique `(order_id, line_no)`; item details and pricing are frozen.

### `order_status_history`

- **Primary key:** `id` uuid
- **Foreign keys:** order_id, from_status_id, to_status_id, changed_by
- **Important columns:** changed_at, reason
- **Key constraints/rules:** Tracks order status transitions.

### `reviews`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, customer_id, product_id
- **Important columns:** rating, title, body, status, created_at
- **Key constraints/rules:** Rating 1 to 5; status pending/approved/rejected.

## Module rules

- E-Commerce shares catalog, pricing, tax, customer, inventory, payments, and returns foundations.
- Guest carts are supported through `guest_token`.
- Order addresses are snapshots and should not depend on later customer address edits.

## Related files

- [customer-entities.md](customer-entities.md)
- [payments-entities.md](payments-entities.md)
- [logistics-entities.md](logistics-entities.md)
- [inventory-entities.md](inventory-entities.md)
