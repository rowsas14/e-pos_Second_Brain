---
title: Tax and Pricing Rules Feature Spec
module: tax
feature: tax-pricing-rules
owner: Backend / Catalog
status: active
last_reviewed: 2026-04-30
tags:
  - tax
  - pricing
  - feature-spec
source_documents:
  - Unified_Commerce_Scope_V1.docx (Module 3.5)
  - Unified_Commerce_Database_Design_final_V2.docx
---

# Tax and Pricing Rules — Feature Spec

## Purpose

Standardize tax and pricing calculations across POS sales, E-Commerce orders, discounts, returns, and refunds.
Tax must be consistent, auditable, and correctly reversed on refunds.

## Phase 1 Scope

This module is **Phase 1 mandatory**. No POS sale or E-Commerce order should go live without tax class configuration.

## Features to Build

- Tax class management (create, update, assign default)
- Tax rate management (rate value, date validity)
- Tax class to tax rate linking (`tax_class_rates`)
- Product variant tax class assignment
- Tax inclusive vs tax exclusive pricing rules per price list
- POS tax calculation on sale lines
- E-Commerce tax calculation on order lines
- Discount-before-tax and discount-after-tax behavior (configurable per tenant)
- Rounding rules (configurable: round half-up, round half-even)
- Return and refund tax reversal (must follow original calculation)
- Tax report readiness (totals by date, outlet, channel)

## Key Business Rules

| Rule | Behavior |
|---|---|
| Every taxable product must have a tax class. | Non-classified products fall to default tax class. |
| Price lists define inclusive/exclusive. | `price_lists.is_tax_inclusive` controls display and calculation. |
| Discount-tax interaction must be explicit. | Configure whether discount applies before or after tax. |
| Refunded tax must match original. | Do not recalculate tax on refund; reverse the original tax amount. |
| Rounding must be consistent. | Same rounding rule applies across POS, E-Commerce, receipt, and reports. |

## Data Model

Relevant tables: `tax_classes`, `tax_rates`, `tax_class_rates`, `price_lists`

See: [../../03-data/entities/product-catalog-entities.md](../../03-data/entities/product-catalog-entities.md)

## Step-by-Step Flow

1. Admin configures tax classes and tax rates.
2. Product or variant is assigned to a tax class.
3. Price list defines inclusive or exclusive.
4. System calculates tax during POS or online checkout.
5. Discounts are applied according to configured tax rule.
6. Returns and refunds reverse the correct tax amount.
7. Reports show tax totals by date, outlet, and channel.

## Acceptance Criteria

- [ ] Tax class can be created, edited, and set as default.
- [ ] Tax rates can be defined with date validity periods.
- [ ] Product variant is linked to a tax class.
- [ ] POS sale calculates correct tax per line based on tax class.
- [ ] E-Commerce order calculates correct tax per item.
- [ ] Tax inclusive display shows correct breakdown.
- [ ] Tax exclusive display adds tax correctly on checkout.
- [ ] Discount-before-tax and discount-after-tax produce different totals correctly.
- [ ] Refund reverses exactly the original tax amount.
- [ ] Tax totals appear correctly in daily summary reports.

## Related Files

- [../../03-data/entities/product-catalog-entities.md](../../03-data/entities/product-catalog-entities.md)
- [../../02-architecture/system-overview.md](../../02-architecture/system-overview.md)
