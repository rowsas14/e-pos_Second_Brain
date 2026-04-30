---
title: Fulfillment and Delivery Entities
owner: Architecture / Data
status: active
last_reviewed: 2026-04-30
tags:
  - database
  - entities
  - fulfillment
  - delivery
  - logistics
source_documents:
  - Unified_Commerce_Database_Design_final_V2.docx
---

# Fulfillment and Delivery Entities

## Module
8. Fulfillment, Pickup and Delivery

## Tables
`delivery_methods`, `delivery_zones`, `delivery_zone_rates`, `deliveries`, `delivery_items`, `delivery_tracking`

---

## delivery_methods

**Purpose:** Tenant delivery/pickup methods (e.g., home delivery, store pickup, third-party courier).

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| code | varchar(60) | NOT NULL | Unique method code inside tenant. |
| name | varchar(200) | NOT NULL | Display name. |
| method_type | varchar(40) | NOT NULL CHECK | `home_delivery`, `store_pickup`, `courier`. |
| is_active | boolean | NOT NULL DEFAULT true | Whether this method is available. |
| estimated_days_min | int | NULL | Minimum estimated delivery days. |
| estimated_days_max | int | NULL | Maximum estimated delivery days. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, code).
- Inactive methods must not appear in checkout.

---

## delivery_zones

**Purpose:** Tenant delivery zones for geographic fee assignment.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| delivery_method_id | uuid | NOT NULL FK | References `delivery_methods(id)`. |
| code | varchar(60) | NOT NULL | Zone code inside tenant. |
| name | varchar(200) | NOT NULL | Zone display name. |
| coverage_definition | jsonb | NULL | JSON geographic rule (postal codes, cities, etc.). |
| is_active | boolean | NOT NULL DEFAULT true | Whether this zone is available. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, delivery_method_id, code).
- Zone must belong to same tenant as delivery method.

---

## delivery_zone_rates

**Purpose:** Delivery fee rules per zone/method combination.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| delivery_zone_id | uuid | NOT NULL FK | References `delivery_zones(id)`. |
| min_order_amount | numeric(18,2) | NULL | Minimum order amount for this rate to apply. |
| max_order_amount | numeric(18,2) | NULL | Maximum order amount; null = no upper limit. |
| flat_fee | numeric(18,2) | NOT NULL DEFAULT 0 | Flat delivery fee. |
| fee_per_km | numeric(18,4) | NULL | Distance-based fee component. |
| is_free_above | numeric(18,2) | NULL | Free delivery when order total exceeds this amount. |
| is_active | boolean | NOT NULL DEFAULT true | Whether this rate rule is active. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- Rate ranges for the same zone must not overlap.
- At checkout, system selects the applicable rate based on order amount.

---

## deliveries

**Purpose:** Delivery or pickup fulfillment header for an order.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| order_id | uuid | NOT NULL FK | References `orders(id)`. |
| outlet_id | uuid | NULL FK | References `outlets(id)` when fulfilling from a specific outlet. |
| delivery_method_id | uuid | NOT NULL FK | References `delivery_methods(id)`. |
| delivery_zone_id | uuid | NULL FK | References `delivery_zones(id)` for home delivery. |
| delivery_number | varchar(100) | NOT NULL | Tenant-unique delivery document number from `document_sequences`. |
| status | varchar(40) | NOT NULL CHECK | `pending`, `processing`, `dispatched`, `delivered`, `picked_up`, `failed`, `cancelled`. |
| delivery_fee | numeric(18,2) | NOT NULL DEFAULT 0 | Fee charged. |
| recipient_name | varchar(200) | NULL | Recipient name snapshot. |
| recipient_phone | varchar(60) | NULL | Recipient phone snapshot. |
| delivery_address | jsonb | NULL | Address snapshot for home delivery. |
| pickup_outlet_id | uuid | NULL FK | References `outlets(id)` for store pickup. |
| scheduled_at | timestamptz | NULL | Scheduled delivery/pickup time. |
| dispatched_at | timestamptz | NULL | When dispatched. |
| delivered_at | timestamptz | NULL | When delivered/picked up. |
| notes | text | NULL | Delivery notes. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- `delivery_number` must be generated from `document_sequences` with `document_type = 'delivery'`.
- Home delivery requires `delivery_zone_id` and `delivery_address`.
- Store pickup requires `pickup_outlet_id`.
- Status transitions must follow defined order status workflow.

---

## delivery_items

**Purpose:** Line-level fulfilled quantities for a delivery.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| delivery_id | uuid | NOT NULL FK | References `deliveries(id)`. |
| order_item_id | uuid | NOT NULL FK | References `order_items(id)`. |
| variant_id | uuid | NOT NULL FK | References `product_variants(id)`. |
| quantity_fulfilled | int | NOT NULL | Quantity fulfilled in this delivery. |
| created_at | timestamptz | NOT NULL | Creation time. |

**Rules:**
- Fulfilled quantity must not exceed the ordered quantity.
- Partial fulfillment is allowed; track remaining quantity at application layer.

---

## delivery_tracking

**Purpose:** Delivery tracking event timeline.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| delivery_id | uuid | NOT NULL FK | References `deliveries(id)`. |
| event_type | varchar(60) | NOT NULL | e.g., `picked_up_by_courier`, `out_for_delivery`, `delivered`, `delivery_failed`. |
| event_description | text | NULL | Human-readable event description. |
| location_snapshot | jsonb | NULL | Optional location data at event time. |
| occurred_at | timestamptz | NOT NULL | When the event occurred. |
| actor_id | uuid | NULL | Staff or system actor. |
| created_at | timestamptz | NOT NULL | Record creation time. |

**Rules:**
- Tracking events are append-only (immutable audit trail).
- Events must be ordered by `occurred_at`.
- Do not delete tracking events; archive if needed.

## Related Files

- [ecommerce-entities.md](ecommerce-entities.md)
- [../../07-modules/fulfillment-logistics/](../../07-modules/fulfillment-logistics/)
