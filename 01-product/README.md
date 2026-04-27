---
title: Product Documentation Index
owner: Product / Architecture
status: draft
last_reviewed: 2026-04-24
tags:
  - product
  - unified-commerce
  - e-pos
  - ecommerce
  - start-here
source_documents:
  - Updated BRD / Scope Document
  - Schema Design Document
  - Backend Architecture Document
  - Frontend Architecture Document
---

# Product Documentation Index

## Purpose

This folder explains the product direction for the Unified E-POS + E-Commerce multi-tenant SaaS platform.
It should be read before architecture, schema, backend, frontend, module, user-flow, or QA documentation.

The goal is to keep the product intent clear for developers, architects, QA engineers, product people, and AI coding assistants.
Use this folder to understand what the platform is solving, which capabilities are in scope, and which boundaries must not be broken during implementation.

## Product Summary

The platform combines in-store E-POS operations and online E-Commerce operations inside one shared SaaS foundation.
It centralizes catalog, pricing, inventory, customer records, orders, payments, discounts, returns, exchanges, reporting, onboarding, and tenant configuration.

The system must support different tenant operating modes:

| Tenant Mode | Meaning |
|---|---|
| POS only | Tenant uses in-store billing and store operations only. |
| E-Commerce only | Tenant uses online store, cart, checkout, orders, and online payments only. |
| Hybrid | Tenant uses both POS and E-Commerce with shared catalog, stock, customers, and reporting foundations. |

The POS experience is not a generic admin web form.
It must behave like a retail terminal: fast, touchscreen-first, barcode-first, low-typing, reliable, and usable by non-technical cashiers.

## Folder Files

| File | Purpose |
|---|---|
| [product-vision.md](./product-vision.md) | Explains the product problem, platform direction, operating model, and non-negotiable rules. |
| [business-objectives.md](./business-objectives.md) | Defines the business goals that implementation must support. |
| [project-scope.md](./project-scope.md) | Defines Phase 1 scope, Phase 2 boundaries, and module-level inclusion/exclusion. |

## Required Reading Order

1. Read [product-vision.md](./product-vision.md) first.
2. Read [business-objectives.md](./business-objectives.md) to understand why the platform exists.
3. Read [project-scope.md](./project-scope.md) before implementing any feature.
4. Then continue to the architecture and module folders.

Recommended next documents after this folder:

- [../02-architecture/README.md](../02-architecture/README.md)
- [../03-data/database-overview.md](../03-data/database-overview.md)
- [../07-modules/README.md](../07-modules/README.md)
- [../08-user-flows/README.md](../08-user-flows/README.md)

## Product Areas Covered

| Area | Product Intent |
|---|---|
| Tenant management | Support SaaS onboarding, tenant activation, suspension, outlets, channel mode, and configuration. |
| Identity and access | Separate platform admin from tenant staff; keep staff tenant-bound; support configurable role and feature access. |
| E-POS | Provide fast billing, payment, receipts, returns, exchanges, till sessions, and offline operation. |
| E-Commerce | Provide storefront browsing, cart, checkout, order handling, customer account flow, and online payment readiness. |
| AI onboarding | Reduce product setup effort using Excel, CSV, PDF invoices, images, camera capture, and web URL extraction. |
| Inventory | Maintain outlet-wise stock, stock movements, reservations, stocktakes, and transfers. |
| Payments | Support unified payment records, allocations, refunds, and exchange difference handling. |
| Reporting and audit | Provide sales, stock, payment, return, discount, sync, import, and audit visibility. |

## Non-Negotiable Product Rules

These rules come from the uploaded BRD and schema direction and must guide every implementation decision.

| Rule | Implementation Meaning |
|---|---|
| Tenant isolation is mandatory. | Queries, commands, reports, jobs, sync, and configuration must always respect `tenant_id`. |
| Platform admin and tenant users are separate. | Platform-side users must not be mixed into tenant staff tables or tenant role assignments. |
| Staff users are tenant-bound. | A staff user belongs to exactly one tenant and cannot operate across tenants. |
| Customers are tenant-specific. | The same customer email or phone can exist separately under different tenants. |
| Feature access is configurable. | Default role rights are templates only; effective access must be tenant/customer configurable. |
| POS must be offline-first. | Billing, local queueing, auto sync, and conflict handling are required for POS resilience. |
| POS must be fast and cashier-friendly. | Scan/search, visible totals, large tap targets, and minimal typing are required. |
| Sales, returns, and exchanges are separate flows. | Reverse transactions must be explicit and auditable, not hidden as negative sale rows. |

## How AI Coding Assistants Should Use This Folder

Before generating code, migrations, API endpoints, UI screens, or tests, an AI assistant must read this folder and confirm:

- Which product area the task belongs to.
- Whether the task is Phase 1 or Phase 2.
- Whether tenant isolation applies.
- Whether staff, customer, platform admin, and feature-access rules are affected.
- Whether POS offline behavior is involved.
- Which related architecture, data, frontend, backend, module, or user-flow file should be read next.

## Implementation Guardrail

Do not implement a feature only because it sounds useful.
Implementation must be traceable to the uploaded BRD scope, schema model, backend architecture, frontend architecture, or a later approved module feature spec.

