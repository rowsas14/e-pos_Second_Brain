---
title: Product Vision
owner: Product / Architecture
status: active
last_reviewed: 2026-04-30
tags:
  - product-vision
  - unified-commerce
  - multi-tenant-saas
  - pos
  - ecommerce
source_documents:
  - Unified_Commerce_Scope_V1.docx
  - Unified_Commerce_Database_Design_final_V2.docx
---

# Product Vision

## Purpose

This document explains the product direction for the Unified E-POS + E-Commerce platform.

## Vision Statement

Build a unified commerce SaaS platform where a retail business can manage physical store sales and online sales through one shared operational foundation.
The platform must reduce duplicate work, prevent stock mismatch, enforce accurate tax calculation, speed up POS billing, reconcile cash at every shift, support tenant-specific configuration, and make onboarding easier through CSV/Excel import and Phase 2 AI-assisted product setup.

## Problem Being Solved

Retail businesses often use separate tools for shop billing, online sales, inventory, customers, reports, and product onboarding.

The platform solves this by providing one tenant-isolated system for:

- POS billing and checkout with cash drawer reconciliation.
- E-Commerce product listing and order handling with fulfillment and delivery.
- Shared catalog, pricing, inventory, customer, and loyalty foundations.
- CSV/Excel product and customer import as core Phase 1; AI-assisted PDF/image extraction as Phase 2.
- Tax and pricing rules across POS and E-Commerce.
- Loyalty programs and membership management.
- Customer wishlists and moderated product reviews.
- OTP-based customer identity verification.
- Document sequences for tenant-unique business document numbers.

## Operating Modes

| Mode | Behavior |
|---|---|
| POS only | Store billing, cash drawer, receipts, inventory, returns, exchanges, POS reporting. |
| E-Commerce only | Online storefront, cart, checkout, order handling, fulfillment, online payment, reporting. |
| Hybrid | Both channels with shared product, inventory, customer, loyalty, payment, discount foundations. |

## Core Product Principles

| Principle | Required Behavior |
|---|---|
| One commerce foundation | POS and E-Commerce share catalog, pricing, inventory, customer, payment, discount, loyalty, and reporting. |
| Strict tenant isolation | Every operational record belongs to one tenant and must not leak across tenants. |
| Configurable access | Default role rights exist, but final feature access is configurable per tenant/customer. |
| Fast POS operation | Barcode scan, quick add, visible cart totals, and simple payment flow. |
| Cash drawer accuracy | Opening cash, cash movements, denomination count, shift variance reporting. |
| Tax correctness | Every taxable product has a tax class. Inclusive/exclusive clearly defined. Refunds reverse correct tax. |
| Offline resilience | POS continues billing using local cache and typed offline sync queues. |
| Auditable sensitive actions | Discounts, refunds, voids, stock changes, imports, sync conflicts, cash movements must be traceable. |
| Clear reverse flows | Returns and exchanges are separate business documents, not ordinary sale rows. |
| Variant-level precision | All selling, stocking, pricing, and returns reference `variant_id`. |
| Document number control | Business document numbers are tenant-unique and managed by `document_sequences`. |

## Phase 1 Direction

Includes: tenant foundation, role and feature access, OTP verification, POS with cash drawer and device management, E-Commerce with fulfillment, CSV/Excel import, inventory, tax and pricing, payments, discounts, returns, exchanges, loyalty programs, wishlists, product reviews, reporting read models, and offline-first POS.

## Phase 2 Direction

AI-assisted PDF/image product extraction, vision POS, AI stock taking, theft detection, courier API integration, advanced loyalty automation, advanced E-Commerce delivery enhancements.

## User Groups

| User Group | Product Need |
|---|---|
| Platform Admin | Tenant onboarding, activation, support, subscription, feature capability assignment. |
| Tenant Admin | Outlets, users, roles, themes, catalog, pricing, tax, loyalty, reports. |
| Store Manager | Approvals, cash movement, stock events, discount approvals, offline conflicts, hardware setup. |
| Cashier | Fast billing, payments, receipts, returns, exchanges, cash drawer operations. |
| Inventory Staff | Stock adjustments, stocktakes, transfers, product import review. |
| E-Commerce Staff | Product listing, online orders, fulfillment, cancellations, refunds, status updates. |
| Customer | Buy in store or online, wishlist, reviews, OTP login, order history, loyalty membership. |

## System Boundary

```text
Unified Commerce SaaS
├── Platform Administration
├── Tenant / Outlet Configuration + Document Sequences
├── Staff Identity + OTP Verification
├── Shared Catalog, Pricing, Tax, Inventory, Customer
├── Loyalty Programs and Membership
├── Customer Wishlists and Product Reviews
├── E-POS Operations + POS Devices + Cash Drawer
├── E-Commerce Operations + Fulfillment + Delivery
├── CSV/Excel Import Onboarding (Phase 2: PDF/AI)
├── Payments, Discounts, Returns, Exchanges
├── Reporting Read Models and Audit
└── Offline POS Sync Support
```

## Related Reading

- [business-objectives.md](./business-objectives.md)
- [project-scope.md](./project-scope.md)
- [../02-architecture/tenancy-model.md](../02-architecture/tenancy-model.md)
- [../03-data/database-overview.md](../03-data/database-overview.md)
