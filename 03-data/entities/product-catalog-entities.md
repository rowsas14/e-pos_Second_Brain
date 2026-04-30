---
title: Product Catalog Entities
owner: Architecture / Data
status: active
last_reviewed: 2026-04-30
tags:
  - database
  - entities
  - catalog
  - products
  - attributes
  - reviews
source_documents:
  - Unified_Commerce_Database_Design_final_V2.docx
---

# Product Catalog Entities

## Module
4. Catalog, Tax and Pricing

## Tables
`brands`, `suppliers`, `supplier_addresses`, `categories`, `tax_classes`, `tax_rates`, `tax_class_rates`, `return_policies`, `products`, `product_variants`, `product_attributes`, `attribute_values`, `attribute_templates`, `attribute_template_values`, `attribute_presets`, `attribute_preset_items`, `category_attributes`, `variant_attribute_values`, `product_suppliers`, `product_images`, `price_lists`, `price_list_items`, `product_reviews`

---

## brands

**Purpose:** Tenant-owned product brand catalog.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| name | varchar(200) | NOT NULL | Brand name. |
| slug | varchar(200) | NULL | URL-friendly identifier for E-Commerce. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:** UNIQUE (tenant_id, name).

---

## suppliers

**Purpose:** Tenant-owned supplier directory.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| name | varchar(200) | NOT NULL | Supplier name. |
| contact_name | varchar(200) | NULL | Contact person. |
| email | varchar(200) | NULL | Supplier email. |
| phone | varchar(60) | NULL | Supplier phone. |
| status | varchar(30) | NOT NULL CHECK | `active`, `inactive`. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

---

## categories

**Purpose:** Tenant-owned hierarchical product categories.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| parent_id | uuid | NULL FK | References `categories(id)` for nested hierarchy. |
| name | varchar(200) | NOT NULL | Category name. |
| slug | varchar(200) | NULL | URL-friendly name. |
| is_active | boolean | NOT NULL DEFAULT true | Whether category is active. |
| sort_order | int | NOT NULL DEFAULT 0 | Display order. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

---

## tax_classes

**Purpose:** Product tax class definitions per tenant.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| code | varchar(60) | NOT NULL | Unique code inside tenant. |
| name | varchar(200) | NOT NULL | Display name. |
| is_default | boolean | NOT NULL DEFAULT false | Default class for unclassified products. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

---

## products

**Purpose:** Product master record.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| category_id | uuid | NULL FK | References `categories(id)`. |
| brand_id | uuid | NULL FK | References `brands(id)`. |
| name | varchar(500) | NOT NULL | Product name. |
| description | text | NULL | Full description for E-Commerce. |
| short_description | text | NULL | Short description. |
| status | varchar(30) | NOT NULL CHECK | `draft`, `active`, `inactive`. |
| is_pos_sellable | boolean | NOT NULL DEFAULT true | Whether product appears in POS. |
| is_ecommerce_visible | boolean | NOT NULL DEFAULT false | Whether product is listed online. |
| is_ecommerce_published | boolean | NOT NULL DEFAULT false | Whether product is published on E-Commerce storefront. |
| return_policy_id | uuid | NULL FK | References `return_policies(id)`. |
| slug | varchar(500) | NULL | URL-friendly identifier for E-Commerce. |
| tax_class_id | uuid | NULL FK | References `tax_classes(id)`. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- Sellable products must have at least one active variant.
- E-Commerce products require images and description before publishing.
- Return policy must be defined before return validation can be enforced.

---

## product_variants

**Purpose:** Sellable variant under a product. All transactions reference variant_id.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| product_id | uuid | NOT NULL FK | References `products(id)`. |
| sku | varchar(200) | NOT NULL | Unique SKU inside tenant. |
| barcode | varchar(200) | NULL | Barcode (unique inside tenant). |
| name | varchar(500) | NULL | Variant display name override. |
| status | varchar(30) | NOT NULL CHECK | `active`, `inactive`, `discontinued`. |
| cost_price | numeric(18,2) | NULL | Purchase cost reference. |
| is_pos_sellable | boolean | NOT NULL DEFAULT true | Inherits from product but can be overridden. |
| is_ecommerce_visible | boolean | NOT NULL DEFAULT false | Inherits from product but can be overridden. |
| weight_grams | int | NULL | Weight for delivery calculation. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, sku).
- UNIQUE (tenant_id, barcode) where barcode is not null.

---

## attribute_templates

**Purpose:** Reusable attribute group templates (e.g., `Clothing Attributes`, `Electronics Attributes`).

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| name | varchar(200) | NOT NULL | Template name. |
| description | text | NULL | Optional description. |
| is_active | boolean | NOT NULL DEFAULT true | Whether this template is available. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:** UNIQUE (tenant_id, name).

---

## attribute_template_values

**Purpose:** Attribute definitions inside a template.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| attribute_template_id | uuid | NOT NULL FK | References `attribute_templates(id)`. |
| attribute_id | uuid | NOT NULL FK | References `product_attributes(id)`. |
| is_required | boolean | NOT NULL DEFAULT false | Whether this attribute is required when template is applied. |
| sort_order | int | NOT NULL DEFAULT 0 | Display order within template. |

---

## attribute_presets

**Purpose:** Predefined attribute value combinations for fast product creation.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| name | varchar(200) | NOT NULL | Preset name. |
| description | text | NULL | Optional description. |
| is_active | boolean | NOT NULL DEFAULT true | Whether this preset is available. |
| created_at | timestamptz | NOT NULL | Creation time. |

**Rules:** UNIQUE (tenant_id, name).

---

## attribute_preset_items

**Purpose:** Attribute-value pairs within a preset.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| attribute_preset_id | uuid | NOT NULL FK | References `attribute_presets(id)`. |
| attribute_id | uuid | NOT NULL FK | References `product_attributes(id)`. |
| attribute_value_id | uuid | NOT NULL FK | References `attribute_values(id)`. |
| sort_order | int | NOT NULL DEFAULT 0 | Display order. |

---

## product_reviews

**Purpose:** Moderated customer product reviews linked to a product and optional order.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| product_id | uuid | NOT NULL FK | References `products(id)`. |
| customer_id | uuid | NOT NULL FK | References `customers(id)`. |
| order_item_id | uuid | NULL FK | References `order_items(id)`. Verified purchase link. |
| rating | int | NOT NULL CHECK (1..5) | Star rating. |
| title | varchar(300) | NULL | Review title. |
| body | text | NULL | Review body. |
| status | varchar(30) | NOT NULL CHECK | `pending`, `approved`, `rejected`. |
| reviewed_at | timestamptz | NULL | When moderator reviewed. |
| reviewed_by_id | uuid | NULL FK | References `users(id)`. |
| created_at | timestamptz | NOT NULL | Review submission time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, product_id, customer_id) to prevent duplicate reviews — enforce at application level.
- Reviews must be in `approved` status to display on storefront.
- Only reviews with `order_item_id` can be marked as verified purchase.

---

## price_lists

**Purpose:** Named price lists for different sales contexts.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| name | varchar(200) | NOT NULL | Price list name. |
| currency | char(3) | NOT NULL | ISO currency. |
| channel | varchar(30) | NOT NULL CHECK | `pos`, `ecommerce`, `all`. |
| is_tax_inclusive | boolean | NOT NULL DEFAULT true | Whether prices include tax. |
| is_default | boolean | NOT NULL DEFAULT false | Default price list for channel. |
| valid_from | date | NULL | Optional validity start. |
| valid_until | date | NULL | Optional validity end. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- Price list ranges for the same channel must not overlap.
- At most one default price list per channel.

---

## price_list_items

**Purpose:** Variant prices within a price list.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| price_list_id | uuid | NOT NULL FK | References `price_lists(id)`. |
| variant_id | uuid | NOT NULL FK | References `product_variants(id)`. |
| price | numeric(18,2) | NOT NULL | Variant price in this list. |
| sale_price | numeric(18,2) | NULL | Optional sale/promotional price. |
| sale_starts_at | timestamptz | NULL | Sale price start time. |
| sale_ends_at | timestamptz | NULL | Sale price end time. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, price_list_id, variant_id).
- Sale price must be less than regular price when defined.

## Related Files

- [inventory-entities.md](inventory-entities.md)
- [ecommerce-entities.md](ecommerce-entities.md)
- [../../07-modules/catalog/](../../07-modules/catalog/)
- [../../07-modules/tax/](../../07-modules/tax/)
