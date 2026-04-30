---
title: Attribute Templates and Presets Feature Spec
module: catalog
feature: attribute-template-management
owner: Backend / Catalog
status: active
last_reviewed: 2026-04-30
tags:
  - catalog
  - attributes
  - templates
  - presets
  - feature-spec
source_documents:
  - Unified_Commerce_Database_Design_final_V2.docx (Module 4 — attribute_templates, attribute_presets)
---

# Attribute Templates and Presets — Feature Spec

## Purpose

Allow tenant admins to create reusable attribute group templates and predefined attribute value presets to speed up product creation and enforce consistency.

## Features to Build

**Attribute Templates:**
- Create named attribute group templates (e.g., "Clothing Attributes", "Electronics Attributes")
- Add/remove attribute definitions to a template
- Mark attributes as required within template
- Apply template to a product to bulk-assign attributes

**Attribute Presets:**
- Create named attribute value presets (e.g., "Red L Shirt", "256GB Black Phone")
- Presets contain specific attribute + value pairs
- Apply preset to a variant to bulk-assign attribute values

**Product Reviews (Catalog side):**
- Moderation queue for pending reviews
- Approve or reject submitted product reviews
- Approved reviews visible on E-Commerce product page
- Verified purchase badge when linked to order_item_id

## Key Business Rules

| Rule | Behavior |
|---|---|
| Template attributes without required flag are optional. | `attribute_template_values.is_required` controls mandatory status. |
| Preset items must reference valid attribute + value pairs. | Application validates before saving. |
| Reviews require moderation before display. | Only `approved` status reviews appear on storefront. |
| One review per customer per product. | Application-level uniqueness check. |

## Data Model

Tables: `attribute_templates`, `attribute_template_values`, `attribute_presets`, `attribute_preset_items`, `product_reviews`

See: [../../03-data/entities/product-catalog-entities.md](../../03-data/entities/product-catalog-entities.md)

## Acceptance Criteria

- [ ] Attribute template can be created with a set of attributes.
- [ ] Template can be applied to a product to bulk-assign attributes.
- [ ] Required attributes from template are flagged as mandatory.
- [ ] Attribute preset can be created with attribute-value pairs.
- [ ] Preset can be applied to a product variant to bulk-assign values.
- [ ] Product review moderation queue is visible to authorized staff.
- [ ] E-Commerce staff can approve or reject pending reviews.
- [ ] Approved reviews appear on product page with rating.
- [ ] Verified purchase badge appears when review is order-linked.

## Related Files

- [product-attribute-management/feature-spec.md](../product-attribute-management/feature-spec.md)
- [../../03-data/entities/product-catalog-entities.md](../../03-data/entities/product-catalog-entities.md)
