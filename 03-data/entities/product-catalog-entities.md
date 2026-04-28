---
title: "Product and Catalog Entities"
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
 
# Product and Catalog Entities

## Purpose

Documents shared catalog entities used by POS and E-Commerce. Sellable flows must use product variants, not only product master records.

## Entities

### `brands`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id
- **Important columns:** name, code, status
- **Key constraints/rules:** Unique `(tenant_id, name)`; unique `(tenant_id, code)` where code is not null.

### `suppliers`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id
- **Important columns:** name, contact_name, email, phone, status, created_at
- **Key constraints/rules:** Tenant-owned supplier master.

### `supplier_addresses`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, supplier_id
- **Important columns:** line1, line2, city, state, postal_code, country_code, is_primary
- **Key constraints/rules:** At most one primary address per supplier.

### `categories`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, parent_id
- **Important columns:** name, slug, sort_order, is_active, created_at
- **Key constraints/rules:** Unique `(tenant_id, slug)`; parent category must belong to same tenant.

### `return_policy_types`

- **Primary key:** `id` smallint
- **Foreign keys:** None
- **Important columns:** code, name
- **Key constraints/rules:** Reference codes: returnable, non_returnable, exchange_only, final_sale.

### `tax_classes`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id
- **Important columns:** code, name, applies_to, is_active
- **Key constraints/rules:** Unique `(tenant_id, code)`; maps products to tax behavior.

### `products`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, category_id, brand_id, tax_class_id, return_policy_type_id
- **Important columns:** product_type, name, slug, descriptions, status, channel sellable flags, track_inventory, is_limited_edition
- **Key constraints/rules:** Unique `(tenant_id, slug)`; product_type simple/variant_parent/bundle/service; status draft/active/archived.

### `product_variants`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, product_id
- **Important columns:** sku, barcode, name, weight, purchase limits, variant_signature, status, created_at
- **Key constraints/rules:** Unique `(tenant_id, sku)`; barcode unique where not null; every sellable product needs at least one active variant.

### `product_attributes`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id
- **Important columns:** code, name, data_type, is_variant_defining, status
- **Key constraints/rules:** Unique `(tenant_id, code)`; data_type text/number/boolean/select.

### `attribute_values`

- **Primary key:** `id` uuid
- **Foreign keys:** attribute_id
- **Important columns:** value_code, value_text, sort_order, is_active
- **Key constraints/rules:** Unique `(attribute_id, value_code)`.

### `category_attributes`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, category_id, attribute_id
- **Important columns:** is_required, sort_order, is_active
- **Key constraints/rules:** Unique `(category_id, attribute_id)`; category and attribute tenant must match.

### `variant_attribute_values`

- **Primary key:** `id` uuid
- **Foreign keys:** variant_id, attribute_id, attribute_value_id
- **Important columns:** selected value mapping
- **Key constraints/rules:** Unique `(variant_id, attribute_id)`; selected value must belong to same attribute.

### `product_suppliers`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, product_id, supplier_id
- **Important columns:** supplier_sku, purchase_price, lead_time_days, is_primary, status
- **Key constraints/rules:** Unique `(product_id, supplier_id)`; at most one primary supplier per product.

### `product_images`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, product_id, variant_id
- **Important columns:** storage_key, alt_text, sort_order, is_primary, created_at
- **Key constraints/rules:** At most one primary product-level and variant-level image per related object.

### `price_lists`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id
- **Important columns:** name, channel, currency, starts_at, ends_at, priority, is_active
- **Key constraints/rules:** Channel pos/ecommerce/both.

### `price_list_items`

- **Primary key:** `id` uuid
- **Foreign keys:** price_list_id, variant_id, outlet_id
- **Important columns:** list_price, sale_price
- **Key constraints/rules:** Unique by price list and variant, with optional outlet override uniqueness.

## Module rules

- Catalog records are tenant-scoped where required.
- POS and E-Commerce share catalog foundations.
- Price, stock, cart, sale, and order flows operate at `variant_id` level.
- Product images are required for storefront and product management use.

## Related files

- [inventory-entities.md](inventory-entities.md)
- [pos-sales-entities.md](pos-sales-entities.md)
- [ecommerce-entities.md](ecommerce-entities.md)
- [tax-receipt-audit-configuration-entities.md](tax-receipt-audit-configuration-entities.md)
