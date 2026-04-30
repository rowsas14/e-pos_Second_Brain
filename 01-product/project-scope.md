---
title: Project Scope
owner: Product / Architecture
status: active
last_reviewed: 2026-04-30
tags:
  - project-scope
  - phase-1
  - phase-2
  - unified-commerce
source_documents:
  - Unified_Commerce_Scope_V1.docx
  - Unified_Commerce_Database_Design_final_V2.docx
  - Backend Architecture Document
  - Frontend Architecture Document
---

# Project Scope

## Purpose

This document defines the active scope boundary for the Unified E-POS + E-Commerce platform.
Use it before implementation to decide whether a feature belongs in Phase 1, Phase 2, or outside the current product boundary.

## Scope Summary

The project covers a multi-tenant SaaS platform that combines E-POS billing, E-Commerce storefront and order handling, CSV/Excel product and customer import, AI-assisted onboarding (Phase 2 for PDF/image), shared catalog and inventory, tax and pricing rules, POS device management, cash drawer and session management, payments, discounts, returns, exchanges, fulfillment, loyalty programs, customer wishlists, OTP verification, reporting read models, audit, and tenant-scoped configuration.

The active delivery direction is Phase 1.
Phase 2 items are future capabilities and must not be implemented as Phase 1 unless a later approved scope changes this boundary.

## Phase 1 Scope

| No. | Module | Phase 1 Capability |
|---|---|---|
| 3.1 | Platform and Tenant Management | Tenant lifecycle, outlet management, channel mode, base platform control, document sequences. |
| 3.2 | Authentication, Staff Identity, Role-Based and Feature Access | Login, tenant-bound staff, customer access, RBAC, roles, permissions, feature-to-role mapping, permission matrix, OTP verification. |
| 3.3 | Data Import and AI-Assisted Onboarding | **CSV/Excel import is Phase 1 core**. PDF invoice / image / camera AI extraction is **Phase 2**. Manual review, duplicate detection, validation. |
| 3.4 | Product and Catalog Management | Categories, brands, suppliers, products, variants, attributes, attribute templates/presets, barcodes, images, pricing, channel visibility, return policy, product reviews. |
| 3.5 | Tax and Pricing Rules | Tax classes, inclusive/exclusive pricing, rounding, discount-tax interaction, refund tax reversal, tax report readiness. |
| 3.6 | Inventory and Stock Management | Outlet-wise balances, movement ledger, reservations, reservation expiry, transfers, stocktakes, adjustments, damage handling, negative stock control, channel allocation. |
| 3.7 | POS Device, Terminal and Hardware Management | POS device registration, terminal assignment to outlet, till assignment to terminal, default printer per terminal, scanner configuration. |
| 3.8 | Cash Drawer, Shift and Session Management | Opening cash, cashier session, cash-in/cash-out, denomination count, expected vs counted cash, variance, shift close, manager approval threshold. |
| 3.9 | POS Sales and Checkout | Barcode scan, product search, cart, hold/recall, void/cancel, price override, payment trigger, receipt trigger, session lock. |
| 3.10 | Payments, Refunds and Receipt Management | Payment capture, allocation, cash/card/QR/split, payment status lifecycle, refund references, receipt generation, reprint with permission. |
| 3.11 | Discounts, Coupons and Approval Management | Discount request/approval, line/sale/order discounts, fixed/percentage, stacking rules, coupon expiry/limits, discount audit. |
| 3.12 | Returns and Exchanges | Return/exchange documents, policy validation, partial returns, cross-channel return rules, refund allocation, exchange difference, inventory restoration. |
| 3.13 | E-Commerce Storefront, Cart, Checkout and Orders | Product listing, cart, checkout, order placement, order status lifecycle, address snapshots, customer order history, cart expiry. |
| 3.14 | E-Commerce Fulfillment, Pickup and Delivery | Delivery methods, delivery zones, delivery zone rates, fulfillment records, delivery tracking, pickup support. |
| 3.15 | Customer, Wishlist, Reviews and Loyalty/Membership | Customer management, OTP-based identity, wishlists, product reviews (moderated), loyalty programs, membership tiers, loyalty transactions. |
| 3.16 | Offline-First POS | Local catalog/pricing/tax cache, offline billing, typed offline transaction queues, sync on reconnection, conflict handling, sync audit. |
| 3.17 | Reporting, Dashboards and Audit | Daily sales/payment/inventory/discount-return summaries, shift/cash reports, stock movement reports, audit logs, offline sync reports, sensitive action traceability. |
| 3.18 | Tenant Configuration, Feature Flags and Themes | Tenant/outlet/channel/user scoped settings, feature flags, UI themes, receipt templates, configuration audit. |
| 3.19 | Security, Validation and Operational Controls | Tenant isolation validation, idempotency for payment/order/sync, status transition validation, manager override controls, data protection rules. |

## Phase 1 Non-Negotiable Rules

| Rule | Scope Impact |
|---|---|
| Tenant isolation is mandatory. | Every module must preserve tenant boundaries. |
| Platform admin and tenant users are separate. | Platform users must not be implemented as tenant staff with a special flag. |
| Staff users are tenant-bound. | Cross-tenant staff assignment is not allowed. |
| Customers are tenant-specific. | Same email/phone can exist separately under different tenants. |
| Feature access is configurable. | Platform Admin can change default role rights and feature permissions per tenant/customer. |
| POS is offline-first. | Local cache, typed offline queues, auto sync, and conflict handling are part of POS scope. |
| POS is retail-terminal focused. | Barcode-first, touchscreen-first, low-typing, and always-visible totals are required. |
| Returns and exchanges are separate. | Do not model return/exchange as ordinary sale rows. |
| Variant-level flows are required. | Cart, sale, order, stock, pricing, return, exchange must all reference `variant_id`. |
| Document sequences are tenant-aware. | Use `document_sequences` for sale, order, return, exchange, receipt, transfer, purchase_receipt, stock_adjustment, delivery numbers. |
| CSV/Excel import is Phase 1 core. | PDF/image/camera AI extraction is Phase 2. |
| Tax module is mandatory Phase 1. | Tax classes, inclusive/exclusive, rounding, refund reversal must be defined before POS goes live. |
| Cash drawer reconciliation is mandatory. | Opening cash, cash movements, denomination count, variance, and shift close are Phase 1 POS requirements. |

## Phase 2 Scope

The following are future capabilities and outside the active Phase 1 baseline:

| Area | Future Capability |
|---|---|
| AI PDF/image extraction | AI-assisted product onboarding from PDF invoices, images, and camera captures. |
| Vision POS | Camera-based product recognition and billing assistance. |
| Advanced AI stock taking | Computer-vision-based inventory counting. |
| Theft detection | Anomaly or camera-assisted theft monitoring. |
| Courier API integration | Third-party courier tracking and delivery API integration. |
| Advanced theme builder | Tenant-controlled UI theme designer beyond token-level configuration. |
| Advanced loyalty automation | Complex point rules engine beyond basic earn/redeem. |
| Advanced E-Commerce delivery | Deeper delivery management beyond zone/rate/tracking foundations. |
| Advanced analytics dashboards | Beyond daily summary read models. |

Phase 2 items may be documented as future direction but must not drive Phase 1 database complexity, backend workflows, or frontend screens unless explicitly approved.

## Out of Scope for Phase 1

| Area | Reason |
|---|---|
| Full accounting or general ledger | Phase 1 only includes basic tax/cash tracking and report direction. |
| Payroll and HR | Not part of unified commerce operations. |
| Full ERP procurement | Supplier and inventory foundations exist, but full procurement workflow is not Phase 1 baseline. |
| Advanced CRM automation | Customer management and membership foundation exist, but advanced CRM is not Phase 1. |
| Marketplace integrations | Initial release does not include marketplace integration. |
| Native mobile apps | Initial release focuses on web-based admin/POS and responsive access where applicable. |

## Module Scope Map

| Module Folder | Scope Direction |
|---|---|
| `07-modules/tenant-management/` | Tenant identity, status, mode, outlets, outlet addresses, document sequences, and tenant setup. |
| `07-modules/platform-administration/` | Platform-side tenant onboarding, support, subscription, and feature capability assignment (`platform_features`, `tenant_feature_entitlements`). |
| `07-modules/identity-access/` | Tenant staff, roles, permissions, JWT, RBAC, configurable access, OTP verification. |
| `07-modules/catalog/` | Products, variants, categories, brands, suppliers, images, attributes, attribute templates/presets, product reviews, and channel availability. |
| `07-modules/tax/` | Tax classes, tax rates, tax class rates, inclusive/exclusive pricing, rounding rules, refund tax reversal. |
| `07-modules/inventory/` | Stock balances, movement ledger, reservations, reservation expiry, channel allocations, purchase receipts, transfers, stocktakes, and adjustments. |
| `07-modules/sales-pos/` | POS devices, till management, cash drawer, session, POS billing, hold/recall, void/cancel, payments, receipts, returns, exchanges, and offline flow. |
| `07-modules/ecommerce-orders/` | Carts, checkout, order placement, order status lifecycle, address snapshots, wishlists, fulfillment readiness. |
| `07-modules/fulfillment-logistics/` | Delivery methods, delivery zones, delivery zone rates, fulfillment records, delivery items, delivery tracking. |
| `07-modules/payments/` | Unified payment records, payment method types, tenant payment methods, provider configs, transactions, allocations, refunds. |
| `07-modules/returns-exchanges/` | Return documents, return lines, exchange documents, refund allocation, cross-channel rules, stock effects. |
| `07-modules/customers/` | Tenant-specific customer profiles, auth accounts, OTP identities, customer addresses. |
| `07-modules/memberships/` | Loyalty programs, membership tiers, customer memberships, loyalty transactions. |
| `07-modules/discounts-promotions/` | Discount types, scopes, policies, requests, coupons, applications, coupon redemptions. |
| `07-modules/settings-configuration/` | Feature flags, tenant settings, UI themes, receipt templates, channel/outlet/user scoped configuration. |
| `07-modules/reporting/` | Daily sales summaries, daily payment summaries, daily inventory summaries, daily discount/return summaries, audit logs. |

## Implementation Boundary Checklist

Before implementing a feature, answer these questions:

- Is it explicitly inside Phase 1 scope?
- Which module owns it?
- Does it need `tenant_id` enforcement?
- Does it involve platform admin, tenant admin, staff, or customer identity?
- Does it affect configurable role rights or feature access?
- Does it affect POS offline behavior?
- Does it affect inventory movement or stock projection?
- Does it need audit logging?
- Does it require a document sequence number?
- Does it affect tax calculation or tax reversal?
- Does it affect cash drawer or session reconciliation?
- Does it change backend, frontend, schema, API, and test documentation together?

If the answer is unclear, do not implement directly from assumption.
Create or update the related module feature spec first.

## Related Reading

Read next:

- [README.md](./README.md)
- [product-vision.md](./product-vision.md)
- [business-objectives.md](./business-objectives.md)
- [../02-architecture/system-overview.md](../02-architecture/system-overview.md)
- [../03-data/database-overview.md](../03-data/database-overview.md)
- [../04-api/api-overview.md](../04-api/api-overview.md)
