---
title: System Overview
folder: 02-architecture
status: draft
owner: architecture-team
last_reviewed: 2026-04-25
tags: [system-overview, unified-commerce, pos, ecommerce]
source_documents: [updated-brd, schema-design, backend-architecture, frontend-architecture]
---

# System Overview

## Purpose

This file explains the whole Unified E-POS + E-Commerce platform at architecture level.
Read it before designing modules, APIs, database tables, or frontend flows.

## What This System Is

The platform is a multi-tenant SaaS system for retail businesses that need both physical store billing and online commerce.
It combines POS, E-Commerce, AI-assisted onboarding, inventory, customers, payments, returns, exchanges, reporting, and tenant-specific configuration in one shared platform.

The main product problem is disconnected retail operation: separate POS, separate online store, duplicated catalog work, stock mismatch, fragmented customer history, slow onboarding, and weak reporting.
The architecture solves this by using shared core data while keeping POS and E-Commerce workflows separate where their business behavior differs.

## High-Level Capability Map

| Area | Architecture responsibility |
|---|---|
| Platform Administration | Tenant creation, activation, subscriptions, feature capability assignment. |
| Tenant Management | Tenant-owned outlets, settings, themes, and operating mode. |
| Identity and Access | Tenant-bound staff, tenant/outlet roles, permissions, JWT-based access. |
| Catalog | Shared product, category, brand, supplier, variant, image, and attribute model. |
| Inventory | Outlet-wise balances, stock ledger, reservations, transfers, and stocktakes. |
| POS | Till sessions, scan billing, payments, receipts, returns, exchanges, hold/recall, offline mode. |
| E-Commerce | Product listing, cart, checkout, orders, addresses, fulfillment readiness. |
| Payments | Sale/order collection, refunds, exchange differences, payment allocations. |
| Reporting and Audit | Sales, stock, payment, return, offline sync, import, and sensitive-action visibility. |
| AI Onboarding | Product extraction, validation, deduplication, user review, and audit trail. |

## Shared Foundation, Separate Workflows

```text
Shared Foundations
├── tenants / outlets
├── products / variants / prices / images
├── inventory balances / stock movements
├── customers / memberships
├── payments / refunds
├── discounts / coupons
├── receipts / audit logs
└── settings / feature flags / themes

Workflow-specific Documents
├── POS: sales, sale_lines, tills, till_sessions, cash_movements
├── E-Commerce: carts, cart_items, orders, order_items, deliveries
└── Reverse Flow: returns, return_lines, exchanges, exchange_lines
```

POS and E-Commerce should not duplicate product or inventory master data.
They should use shared catalog and inventory foundations, then create their own transaction documents.

## Core Data Flow

```text
Product / Variant
      ↓
Price List + Tax Class + Inventory Balance
      ↓
POS Sale or E-Commerce Cart / Order
      ↓
Payment Allocation
      ↓
Stock Movement Ledger
      ↓
Inventory Balance Projection
      ↓
Receipt + Reporting + Audit
```

Implementation must use `variant_id` for sellable flows.
Do not price, stock, sell, reserve, return, or exchange directly against only the product master.

## POS Flow Summary

1. Cashier signs in and opens a till session.
2. Cashier scans barcode or searches SKU/name.
3. POS resolves variant, price, tax, stock, and cart line.
4. Cashier takes payment using cash, card, QR, wallet, or split payment.
5. System creates sale, sale lines, payment allocations, stock movements, and receipt.
6. Support for parking (hold) and retrieving (recall) in-progress sales without blocking the queue.
7. If offline, local queue stores transaction and syncs later.

Related flows:

- [../08-user-flows/cashier/scan-add-pay.md](../08-user-flows/cashier/scan-add-pay.md)
- [offline-first-architecture.md](offline-first-architecture.md)
- [../03-data/entities/pos-sales-entities.md](../03-data/entities/pos-sales-entities.md)

## E-Commerce Flow Summary

1. Customer or guest adds a variant to cart.
2. Cart stores pricing snapshot and totals.
3. Checkout creates order, order items, address snapshots, and payment record.
4. Inventory reservation and fulfillment processing update stock visibility.
5. Delivery and tracking records support fulfillment state.

Related data:

- [../03-data/entities/ecommerce-entities.md](../03-data/entities/ecommerce-entities.md)
- [../03-data/entities/logistics-entities.md](../03-data/entities/logistics-entities.md)

## Administration Model

Platform admin and tenant users are intentionally separate.
Platform admin controls tenant lifecycle and feature capability assignment; tenant admin manages business configuration inside the tenant boundary.

```text
Platform Admin
└── tenant creation / activation / subscription / feature assignment

Tenant Admin
└── outlets / staff / roles / catalog / pricing / settings / reports

Cashier / Manager / Inventory / E-Commerce Staff
└── operational workflows allowed by tenant-specific roles and permissions
```

Read next: [tenancy-model.md](tenancy-model.md) and [role-permission-capability-model.md](role-permission-capability-model.md).

## Implementation Boundaries

| Layer | Must handle |
|---|---|
| Backend API | Authentication, tenant context, request/response contracts, thin controllers. |
| Application | Use cases, orchestration, validation, permission checks, transaction boundaries. |
| Domain | Business rules that do not depend on database, API, or external services. |
| Infrastructure | EF Core, PostgreSQL, repositories, payment gateways, AI/OCR integrations. |
| Frontend Core | Auth, API client, offline queue, peripherals, configuration, utilities. |
| Frontend Features | POS, products, cart, sales, payments, returns, inventory, receipts. |
| Frontend State | Session, till, cart, UI, offline state, cart orchestration. |

## Read After This

- [architecture-principles.md](architecture-principles.md)
- [tenancy-architecture.md](tenancy-architecture.md)
- [backend-architecture.md](backend-architecture.md)
- [frontend-architecture.md](frontend-architecture.md)
