---
title: Project Scope
owner: Product / Architecture
status: draft
last_reviewed: 2026-04-24
tags:
  - project-scope
  - phase-1
  - phase-2
  - unified-commerce
source_documents:
  - Updated BRD / Scope Document
  - Schema Design Document
  - Backend Architecture Document
  - Frontend Architecture Document
---

# Project Scope

## Purpose

This document defines the active scope boundary for the Unified E-POS + E-Commerce platform.
Use it before implementation to decide whether a feature belongs in Phase 1, Phase 2, or outside the current product boundary.

## Scope Summary

The project covers a multi-tenant SaaS platform that combines E-POS billing, E-Commerce storefront and order handling, AI-powered product onboarding, bulk customer import, shared catalog and inventory, pricing, payments, discounts, returns, exchanges, reporting, audit, and tenant-scoped configuration.

The active delivery direction is Phase 1.
Phase 2 items are future capabilities and must not be implemented as Phase 1 unless a later approved scope changes this boundary.

## Phase 1 Scope

| Area | Phase 1 Capability |
|---|---|
| Platform and tenant management | Tenant creation, activation, suspension, channel mode, outlets, tenant settings, and themes. |
| Identity and access | Platform admin separation, tenant-bound staff, tenant/outlet roles, permissions, RBAC, JWT, configurable feature access. |
| AI product onboarding | Excel, CSV, PDF invoice, image, mobile camera, and web URL extraction with validation and review. |
| Bulk customer import | Excel/CSV customer import with name/mobile validation, duplicate detection, preview, and error report. |
| Catalog | Categories, brands, suppliers, products, variants, attributes, images, price lists, SKU, barcode, return policy. |
| Inventory | Outlet-wise balances, stock movement ledger, reservations, transfers, stocktakes, adjustments, damage handling. |
| POS | Till sessions, scan/search billing, cart, hold/recall, payments, receipts, returns, exchanges, offline billing. |
| E-Commerce | Product listing, search, detail page, cart, checkout, order placement, customer account, guest cart readiness. |
| Payments | Cash, card, QR, wallet where enabled, Stripe for online payments, payment allocation, refunds, exchange differences. |
| Discounts and coupons | Discount request, approval, application records, coupon definition, and redemption tracking. |
| Reporting and audit | Daily sales, stock, revenue, return, tax, payment, discount, sync, import error, and audit visibility. |

## Phase 1 Non-Negotiable Rules

| Rule | Scope Impact |
|---|---|
| Tenant isolation is mandatory. | Every module must preserve tenant boundaries. |
| Platform admin and tenant users are separate. | Platform users must not be implemented as tenant staff with a special flag. |
| Staff users are tenant-bound. | Cross-tenant staff assignment is not allowed. |
| Customers are tenant-specific. | Same email/phone can exist separately under different tenants. |
| Feature access is configurable. | Platform Admin can change default role rights and feature permissions per tenant/customer. |
| POS is offline-first. | Local cache, local queue, auto sync, and conflict handling are part of POS scope. |
| POS is retail-terminal focused. | Barcode-first, touchscreen-first, low-typing, and always-visible totals are required. |
| Returns and exchanges are separate. | Do not model return/exchange as ordinary sale rows. |

## Phase 2 Scope

The following are future capabilities and outside the active Phase 1 baseline:

| Area | Future Capability |
|---|---|
| Vision POS | Camera-based product recognition and billing assistance. |
| Advanced AI extraction | More complex unstructured data extraction beyond Phase 1 onboarding flows. |
| Multi-file intelligent processing | Advanced processing across many documents or file sets. |
| AI stock taking | Computer-vision-based inventory counting. |
| Theft detection | Anomaly or camera-assisted theft monitoring. |
| Notorious character identification | Face-recognition-based identification features. |
| Advanced E-Commerce UI and delivery | Customizable storefront UI, deeper delivery management, and order tracking enhancements. |

Phase 2 items may be documented as future direction but must not drive Phase 1 database complexity, backend workflows, or frontend screens unless explicitly approved.

## Out of Scope for Phase 1

| Area | Reason |
|---|---|
| Full accounting or general ledger | Phase 1 only includes basic tax/accounting export and cash tracking direction. |
| Payroll and HR | Not part of unified commerce operations. |
| Full ERP procurement | Supplier and inventory foundations exist, but full procurement workflow is not Phase 1 baseline. |
| Advanced CRM automation | Customer management and membership foundation exist, but advanced CRM is not Phase 1. |
| Marketplace integrations | Initial release does not include marketplace integration. |
| Native mobile apps | Initial release focuses on web-based admin/POS and responsive access where applicable. |
| Advanced loyalty engine | Membership foundation is included; advanced loyalty automation is outside initial release. |

## Module Scope Map

| Module Folder                                                                    | Scope Direction                                                                                    |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| [../07-modules/tenant-management/](../07-modules/tenant-management/)             | Tenant identity, status, mode, outlets, and tenant setup.                                          |
| [../07-modules/platform-administration/](../07-modules/platform-administration/) | Platform-side tenant onboarding, support, subscription, and feature capability assignment.         |
| [../07-modules/identity-access/](../07-modules/identity-access/)                 | Tenant staff, roles, permissions, JWT, RBAC, and configurable access.                              |
| [../07-modules/catalog/](../07-modules/catalog/)                                 | Products, variants, categories, brands, suppliers, images, attributes, and channel availability.   |
| [../07-modules/inventory/](../07-modules/inventory/)                             | Stock balances, movement ledger, reservations, transfers, stocktakes, and adjustments.             |
| [../07-modules/sales-pos/](../07-modules/sales-pos/)                             | POS billing, till sessions, hold/recall, payments, receipts, returns, exchanges, and offline flow. |
| [../07-modules/ecommerce-orders/](../07-modules/ecommerce-orders/)               | Carts, checkout, order placement, address snapshots, statuses, and fulfillment readiness.          |
| [../07-modules/payments/](../07-modules/payments/)                               | Unified payment records, transactions, allocations, refunds, and exchange difference settlement.   |
| [../07-modules/returns-exchanges/](../07-modules/returns-exchanges/)             | Return documents, return lines, exchange documents, refund allocation, and stock effects.          |
| [../07-modules/settings-configuration/](../07-modules/settings-configuration/)   | Feature flags, tenant settings, UI themes, channel/outlet/user scoped configuration.               |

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
- Does it change backend, frontend, schema, API, and test documentation together?

If the answer is unclear, do not implement directly from assumption.
Create or update the related module feature spec first.

## Example Scope Decisions

| Request | Scope Decision |
|---|---|
| Add barcode scan billing to POS | Phase 1, POS scope. |
| Add AI product extraction from PDF invoice | Phase 1, AI onboarding scope. |
| Add computer-vision shelf stock counting | Phase 2, not Phase 1. |
| Add platform admin feature assignment by tenant | Phase 1, platform administration and access scope. |
| Add payroll for cashiers | Out of scope. |
| Add Stripe online payment | Phase 1, E-Commerce payment scope. |
| Add native mobile app | Out of Phase 1 unless separately approved. |

## Related Reading

Read next:

- [README.md](./README.md)
- [product-vision.md](./product-vision.md)
- [business-objectives.md](./business-objectives.md)
- [../02-architecture/system-overview.md](../02-architecture/system-overview.md)
- [../03-data/schema-rules.md](../03-data/schema-rules.md)
- [../04-api/api-principles.md](../04-api/api-principles.md)

