---
title: Wishlist and Product Reviews Feature Spec
module: ecommerce-orders
feature: wishlist
owner: Backend / E-Commerce
status: active
last_reviewed: 2026-04-30
tags:
  - wishlist
  - reviews
  - ecommerce
  - feature-spec
source_documents:
  - Unified_Commerce_Scope_V1.docx (Module 3.15)
  - Unified_Commerce_Database_Design_final_V2.docx
---

# Customer Wishlist and Product Reviews — Feature Spec

## Purpose

Allow customers to save product variants for later purchase and submit moderated reviews after buying.

## Features to Build

**Wishlist:**
- Customer creates named wishlists
- Default wishlist auto-created on enrollment
- Add/remove product variant to/from wishlist
- View saved wishlist items
- Move item from wishlist to cart

**Product Reviews:**
- Customer submits product review after purchase (optional order link)
- Rating (1–5 stars), optional title and body
- Moderation queue (pending → approved/rejected)
- Approved reviews displayed on storefront
- Verified purchase badge for order-linked reviews

## Key Business Rules

| Rule | Behavior |
|---|---|
| Wishlists are tenant-specific and customer-specific. | A customer's wishlist is not visible to other tenants/customers. |
| At most one default wishlist per customer. | Enforce in application logic on `is_default` flag. |
| Wishlist items reference variant_id, not product_id. | Items track specific variant saved. |
| Reviews must be moderated before display. | Only `approved` status reviews appear on storefront. |
| Review uniqueness per customer per product. | One review per customer per product (application-level check). |
| Verified purchase links review to order_item_id. | Frontend can show "Verified Purchase" badge. |

## Data Model

Tables: `wishlists`, `wishlist_items`, `product_reviews`

See:
- [../../03-data/entities/ecommerce-entities.md](../../03-data/entities/ecommerce-entities.md)
- [../../03-data/entities/product-catalog-entities.md](../../03-data/entities/product-catalog-entities.md)

## Acceptance Criteria

- [ ] Customer can create a named wishlist.
- [ ] At most one default wishlist per customer.
- [ ] Variant can be added to wishlist and listed.
- [ ] Variant can be removed from wishlist.
- [ ] Wishlist items can be moved to cart.
- [ ] Customer can submit a product review with rating and optional body.
- [ ] New review enters `pending` moderation status.
- [ ] E-Commerce staff can approve or reject pending reviews.
- [ ] Only approved reviews are shown on product pages.
- [ ] Verified purchase badge shown when `order_item_id` is linked.

## Related Files

- [../../03-data/entities/ecommerce-entities.md](../../03-data/entities/ecommerce-entities.md)
- [../../03-data/entities/product-catalog-entities.md](../../03-data/entities/product-catalog-entities.md)
