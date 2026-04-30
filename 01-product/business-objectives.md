---
title: Business Objectives
owner: Product / Architecture
status: active
last_reviewed: 2026-04-30
tags:
  - business-objectives
  - product
  - pos
  - ecommerce
source_documents:
  - Unified_Commerce_Scope_V1.docx
  - Unified_Commerce_Database_Design_final_V2.docx
---

# Business Objectives

## Purpose

This document defines the business outcomes the Unified E-POS + E-Commerce platform must support.

## Primary Business Goal

Provide one tenant-isolated SaaS platform that allows retailers to manage physical store operations and online sales without maintaining disconnected systems.
The platform must reduce manual work, improve stock accuracy, enforce accurate tax, reconcile cash at every shift, speed up billing, support online orders, and allow each tenant to configure its own operational model.

## Objective Summary

| Objective | Implementation Meaning |
|---|---|
| Unify POS and E-Commerce | Use shared foundations for catalog, stock, pricing, customers, payments, returns, discounts, loyalty, reports, and configuration. |
| Reduce onboarding effort | Support CSV/Excel product and customer import with preview, validation, deduplication, and audit visibility. Phase 2: AI-assisted PDF/image extraction. |
| Protect tenant data | Enforce tenant boundaries in schema, backend, APIs, frontend state, reports, sync, and configuration. |
| Speed up retail checkout | Build POS around scan/search, quick cart updates, always-visible totals, and simple payment flow. |
| Accurate cash reconciliation | Support opening cash, cash-in/out, denomination count, expected vs counted cash, variance, and shift close. |
| Enforce correct tax | Use tax classes, inclusive/exclusive pricing, rounding rules, and correct refund tax reversal. |
| Keep POS running offline | Support offline billing, typed offline queueing, automatic sync, conflict handling, and visible sync state. |
| Support flexible customer operations | Let platform admin assign feature capabilities and tenant configure feature behavior and role access. |
| Support loyalty and engagement | Enable loyalty programs, membership tiers, wishlists, and moderated product reviews. |
| Prepare for SaaS growth | Support POS-only, E-Commerce-only, and hybrid tenants with multi-outlet readiness. |

## Business Objective 1: One Unified Commerce Platform

The platform must remove duplicate operational work between store sales and online sales.
Products, variants, prices, stock, customer records, payments, returns, exchanges, loyalty, and reports should be managed through shared foundations.

Implementation checks:

- POS sale lines, carts, and order items must operate at sellable `variant_id` level.
- E-Commerce must reuse catalog, pricing, inventory, payment, and customer foundations.
- Tax must be consistent across POS and E-Commerce using the same tax class rules.
- Reporting must support outlet and channel views without splitting the business data model.

## Business Objective 2: Faster Product and Customer Onboarding

Retailers already have product and customer data in Excel and CSV.
Phase 1 must support CSV/Excel import as the core onboarding method.
Phase 2 will add AI-assisted extraction from PDF invoices, images, and camera captures.

Required Phase 1 onboarding behavior:

| Area | Required Support |
|---|---|
| Product import | Excel and CSV import with field mapping and validation. |
| Customer import | Excel and CSV import with required name and mobile number. |
| Validation | Detect missing, invalid, or inconsistent records before saving. |
| Deduplication | Detect duplicate products and customers using configured matching rules. |
| Review | User must confirm records before committing. |
| Audit | Corrections, deduplication decisions, and import outcomes must be traceable. |

## Business Objective 3: Reliable Front-Counter POS

The POS must work for non-technical cashiers under real retail pressure.
It must prioritize billing speed, clear totals, scan-first entry, large touch targets, simple actions, and low training effort.

Implementation checks:

- Search/scan must be a primary POS action.
- Cart total and amount payable must remain visible during checkout.
- Payment flow must support cash, card, QR, digital wallet where enabled, and split payment.
- Hold, recall, receipt, return, and exchange flows must be operationally clear.
- Void, cancel, and price override must be permission-controlled and audited.

## Business Objective 4: Cash Drawer Accuracy

Real POS operations require controlled cash management at every cashier shift.

Required cash drawer behavior:

1. Opening cash is recorded at shift start.
2. Cash-in and cash-out movements are recorded with reason and actor.
3. At shift close, cashier enters counted cash by denomination.
4. System calculates expected cash and variance.
5. Manager approves or reviews variance above configured threshold.
6. Shift and cash report is generated and auditable.

## Business Objective 5: Tax Correctness

Every taxable transaction must calculate tax consistently.

Required tax behavior:

1. Every product variant must be linked to a tax class.
2. System must know whether listed price includes or excludes tax.
3. Discount-before-tax and discount-after-tax behavior must be defined.
4. Refunded tax must follow original sale/order tax calculation.
5. Rounding must be consistent across POS, E-Commerce, receipt, and reports.
6. Tax report must show totals by date, outlet, and channel.

## Business Objective 6: Offline-First POS Continuity

Retail stores cannot stop billing because the internet is unavailable.

Required offline behavior:

1. Cache active product catalog, pricing, and tax data locally.
2. Allow item lookup, cart management, allowed payments, and receipt generation offline.
3. Store transactions in typed offline queues (`offline_sale_sync_queue`, `offline_payment_sync_queue`).
4. Disable network-dependent payment methods with clear cashier feedback.
5. Auto-sync queued transactions when internet returns.
6. Show sync states: pending, in progress, completed, failed.
7. Detect and log conflicts for manager review.

## Business Objective 7: Customer Engagement Foundation

The platform must support tenant-specific customer engagement features.

Required engagement behavior:

| Feature | Behavior |
|---|---|
| Loyalty programs | Tenant-owned point earn/redeem rules with tier configuration. |
| Membership | Customer membership record with current points projection. |
| Wishlists | Customer-saved product variants for E-Commerce. |
| Product reviews | Moderated reviews linked to product and optional order. |
| OTP verification | Secure OTP issuance, attempt tracking, and abuse control. |

## Business Objective 8: Accurate Inventory and Stock Visibility

Stock correctness is central to both POS and E-Commerce.

Implementation checks:

- Inventory balance is a projection; stock movements are authoritative history.
- Movements must cover sale out, return in, exchange, reservation, release, adjustment, damage, transfer, and stocktake.
- Online order reservations must protect stock before fulfillment.
- Reservation expiry must release stock automatically.
- Channel allocations must be tracked separately from on-hand balances.

## Business Objective 9: Auditable Sensitive Operations

The platform must make important decisions traceable.

| Action | Why Traceable |
|---|---|
| Discount approval | Prevent unauthorized price reduction. |
| Refund payout | Track money leaving the business. |
| Void/cancel sale | Explain cancelled transactions. |
| Stock adjustment | Explain inventory differences. |
| Cash movement | Reconcile cash drawer. |
| OTP verification | Track authentication events. |
| Loyalty adjustment | Prevent fraudulent point changes. |
| Import correction | Preserve review decisions. |
| Offline conflict resolution | Explain sync differences. |
| Feature access change | Explain why a user/role gained or lost capability. |

## Success Indicators

| Indicator | Expected Direction |
|---|---|
| Onboarding time | Reduced through CSV/Excel import and future AI extraction. |
| POS checkout friction | Reduced through barcode-first and touchscreen-first workflows. |
| Cash reconciliation errors | Reduced through structured denomination count and variance tracking. |
| Tax calculation inconsistency | Eliminated through shared tax class rules. |
| Stock mismatch | Reduced through shared inventory and movement ledger. |
| Manual duplicate maintenance | Reduced through shared catalog and deduplication. |
| Tenant configuration developer dependency | Reduced through tenant settings, themes, feature flags, and role configuration. |
| Offline downtime impact | Reduced through local queueing and auto sync. |

## Related Reading

- [product-vision.md](./product-vision.md)
- [project-scope.md](./project-scope.md)
- [../02-architecture/system-overview.md](../02-architecture/system-overview.md)
- [../03-data/database-overview.md](../03-data/database-overview.md)
