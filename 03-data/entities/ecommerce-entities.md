---
title: E-Commerce Entities
owner: Architecture / Data
status: active
last_reviewed: 2026-04-30
tags:
  - database
  - entities
  - ecommerce
  - orders
  - cart
  - wishlist
  - order-status
source_documents:
  - Unified_Commerce_Database_Design_final_V2.docx
---

# E-Commerce Entities

## Module
7. Customer, Cart and E-Commerce Orders

## Tables
`carts`, `cart_items`, `orders`, `order_items`, `order_addresses`, `order_status_transitions`, `order_status_history`, `wishlists`, `wishlist_items`

---

## carts

**Purpose:** Shopping cart header for E-Commerce.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| customer_id | uuid | NULL FK | References `customers(id)`. Null = guest cart. |
| guest_token | varchar(200) | NULL | Token for guest cart identification. |
| status | varchar(30) | NOT NULL CHECK | `active`, `converted`, `expired`, `abandoned`. |
| channel | varchar(30) | NOT NULL DEFAULT 'ecommerce' | Channel context. |
| currency | char(3) | NOT NULL | Currency code snapshot. |
| expires_at | timestamptz | NULL | Cart expiry time. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- Either `customer_id` or `guest_token` must be present, not both null.
- Expired carts must release any soft stock reservations.
- Converted carts should reference the resulting `order_id`.

---

## cart_items

**Purpose:** Line items in a shopping cart.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| cart_id | uuid | NOT NULL FK | References `carts(id)`. |
| variant_id | uuid | NOT NULL FK | References `product_variants(id)`. |
| quantity | int | NOT NULL | Quantity in cart. |
| unit_price_snapshot | numeric(18,2) | NULL | Price at time of add (snapshot for display). |
| added_at | timestamptz | NOT NULL | When item was added. |
| updated_at | timestamptz | NOT NULL | Last update. |

**Rules:**
- UNIQUE (tenant_id, cart_id, variant_id).
- Price and stock must be re-validated at checkout, not just at add-to-cart.
- Quantity must be >= 1.

---

## orders

**Purpose:** E-Commerce order header.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| order_number | varchar(100) | NOT NULL | Tenant-unique from `document_sequences`. |
| customer_id | uuid | NULL FK | References `customers(id)`. |
| cart_id | uuid | NULL FK | References `carts(id)`. |
| status | varchar(40) | NOT NULL CHECK | `pending_payment`, `paid`, `processing`, `ready_for_pickup`, `dispatched`, `delivered`, `cancelled`, `refunded`. |
| payment_status | varchar(40) | NOT NULL CHECK | `unpaid`, `partially_paid`, `paid`, `partially_refunded`, `refunded`, `failed`. |
| fulfillment_status | varchar(40) | NOT NULL CHECK | `unfulfilled`, `partially_fulfilled`, `fulfilled`, `cancelled`. |
| channel | varchar(30) | NOT NULL DEFAULT 'ecommerce' | Channel context. |
| currency | char(3) | NOT NULL | Currency code snapshot. |
| subtotal | numeric(18,2) | NOT NULL | Sum of item totals before discounts and tax. |
| total_discount | numeric(18,2) | NOT NULL DEFAULT 0 | Total discount applied. |
| total_tax | numeric(18,2) | NOT NULL DEFAULT 0 | Total tax. |
| delivery_fee | numeric(18,2) | NOT NULL DEFAULT 0 | Delivery fee charged. |
| grand_total | numeric(18,2) | NOT NULL | Final payable amount. |
| notes | text | NULL | Customer or internal notes. |
| cancelled_at | timestamptz | NULL | Cancellation timestamp. |
| cancelled_by_id | uuid | NULL | Actor who cancelled. |
| cancellation_reason | text | NULL | Reason for cancellation. |
| created_at | timestamptz | NOT NULL | Order creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- `order_number` generated from `document_sequences` with `document_type = 'order'`.
- Order status transitions must follow `order_status_transitions` allowed rules.
- All status changes must be recorded in `order_status_history`.

### Order Status Lifecycle

```
pending_payment → paid → processing → ready_for_pickup / dispatched → delivered
cancelled (from any state before fulfilled with manager permission)
refunded (after delivered/cancelled with refund)
```

---

## order_items

**Purpose:** E-Commerce order line items.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| order_id | uuid | NOT NULL FK | References `orders(id)`. |
| variant_id | uuid | NOT NULL FK | References `product_variants(id)`. |
| quantity | int | NOT NULL | Ordered quantity. |
| unit_price | numeric(18,2) | NOT NULL | Price per unit snapshot. |
| tax_amount | numeric(18,2) | NOT NULL DEFAULT 0 | Tax snapshot. |
| discount_amount | numeric(18,2) | NOT NULL DEFAULT 0 | Discount applied. |
| line_total | numeric(18,2) | NOT NULL | (unit_price × quantity) - discount + tax. |
| tax_class_id | uuid | NULL FK | Tax class snapshot. |
| created_at | timestamptz | NOT NULL | Creation time. |

**Rules:**
- Always reference `variant_id`, not just `product_id`.
- Prices, tax, and discounts must be snapshots at time of order creation.

---

## order_addresses

**Purpose:** Immutable order address snapshots (billing and shipping).

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| order_id | uuid | NOT NULL FK | References `orders(id)`. |
| address_type | varchar(20) | NOT NULL CHECK | `billing`, `shipping`. |
| recipient_name | varchar(200) | NOT NULL | Name snapshot. |
| recipient_phone | varchar(60) | NULL | Phone snapshot. |
| line1 | varchar(250) | NOT NULL | Address line 1. |
| line2 | varchar(250) | NULL | Address line 2. |
| city | varchar(120) | NOT NULL | City. |
| state | varchar(120) | NULL | Province/state. |
| postal_code | varchar(30) | NULL | Postal code. |
| country_code | char(2) | NOT NULL | ISO country code. |
| created_at | timestamptz | NOT NULL | Creation time. |

**Rules:**
- Address snapshots are immutable. Even if customer updates their address, order address stays the same.
- UNIQUE (tenant_id, order_id, address_type).

---

## order_status_transitions

**Purpose:** Defines allowed status transitions for order/payment/fulfillment workflows.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| entity_type | varchar(40) | NOT NULL CHECK | `order`, `payment`, `fulfillment`. |
| from_status | varchar(40) | NOT NULL | Source status. |
| to_status | varchar(40) | NOT NULL | Target status. |
| requires_permission | varchar(100) | NULL | Permission code required to perform this transition. |
| description | text | NULL | Human-readable description. |

**Rules:**
- UNIQUE (entity_type, from_status, to_status).
- Application must validate against this table before applying a status change.
- Cannot transition to a status not present as a valid `to_status` for the current `from_status`.

---

## order_status_history

**Purpose:** Status change history for order/payment/fulfillment statuses.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| order_id | uuid | NOT NULL FK | References `orders(id)`. |
| entity_type | varchar(40) | NOT NULL CHECK | `order`, `payment`, `fulfillment`. |
| from_status | varchar(40) | NOT NULL | Previous status. |
| to_status | varchar(40) | NOT NULL | New status. |
| changed_by_type | varchar(40) | NULL | `staff`, `customer`, `system`. |
| changed_by_id | uuid | NULL | Actor reference. |
| note | text | NULL | Optional note. |
| occurred_at | timestamptz | NOT NULL | When the transition occurred. |
| created_at | timestamptz | NOT NULL | Record creation time. |

**Rules:**
- Status history records are immutable (append-only).
- Every status transition must write a status history record.
- Used for order timeline display and operational audit.

---

## wishlists

**Purpose:** Customer wishlist header for E-Commerce saved items.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| customer_id | uuid | NOT NULL FK | References `customers(id)`. |
| name | varchar(200) | NOT NULL | Wishlist name (e.g., `My Wishlist`, `Gift Ideas`). |
| is_default | boolean | NOT NULL DEFAULT false | Default wishlist flag. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, customer_id, name).
- At most one default wishlist per customer (enforce in application logic).

---

## wishlist_items

**Purpose:** Variant items saved under a customer wishlist.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| wishlist_id | uuid | NOT NULL FK | References `wishlists(id)`. |
| variant_id | uuid | NOT NULL FK | References `product_variants(id)`. |
| added_at | timestamptz | NOT NULL | When item was added. |

**Rules:**
- UNIQUE (tenant_id, wishlist_id, variant_id).
- `wishlist_id` and `variant_id` must belong to the same `tenant_id`.

## Related Files

- [customer-entities.md](customer-entities.md)
- [fulfillment-delivery-entities.md](fulfillment-delivery-entities.md)
- [payments-entities.md](payments-entities.md)
- [../../07-modules/ecommerce-orders/](../../07-modules/ecommerce-orders/)
