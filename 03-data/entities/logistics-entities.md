---
title: "Logistics Entities"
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

# Logistics Entities

## Purpose

Documents delivery option references, delivery headers, delivery items, and tracking events for E-Commerce fulfillment.

## Entities

### `delivery_option_types`

- **Primary key:** `id` smallint
- **Foreign keys:** None
- **Important columns:** code, name
- **Key constraints/rules:** Reference codes delivery/takeaway.

### `deliveries`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, order_id, outlet_id, delivery_option_type_id
- **Important columns:** carrier_code, tracking_no, status, shipped_at, delivered_at
- **Key constraints/rules:** Status pending/packed/shipped/delivered/failed/returned.

### `delivery_items`

- **Primary key:** `id` uuid
- **Foreign keys:** delivery_id, order_item_id, variant_id
- **Important columns:** qty
- **Key constraints/rules:** Unique `(delivery_id, order_item_id)`; qty must be greater than zero.

### `delivery_tracking`

- **Primary key:** `id` uuid
- **Foreign keys:** delivery_id
- **Important columns:** status, location_text, event_time, payload
- **Key constraints/rules:** Event timeline with optional raw tracking payload.

## Module rules

- Deliveries are separate so one order can ship partially or across multiple deliveries.
- Delivery items track quantities per order item and variant.
- Delivery tracking is an event timeline, not the order status source of truth.

## Related files

- [ecommerce-entities.md](ecommerce-entities.md)
- [inventory-entities.md](inventory-entities.md)
