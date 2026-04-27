---
title: Architecture Documentation Index
folder: 02-architecture
status: draft
owner: architecture-team
last_reviewed: 2026-04-25
tags: [architecture, unified-commerce, pos, ecommerce, multi-tenant]
source_documents: [updated-brd, schema-design, backend-architecture, frontend-architecture]
---

# Architecture Documentation Index

## Purpose

This folder explains how the Unified E-POS + E-Commerce platform is structured from a solution architecture view.
It should be read before backend, frontend, database, module, or user-flow implementation work starts.

The architecture is based only on the uploaded BRD, schema design, backend architecture, and frontend architecture documents.
It focuses on implementation boundaries, not generic architecture theory.

## System Direction

The system is a multi-tenant SaaS platform that combines:

- E-POS billing and store operations
- E-Commerce storefront, cart, checkout, and orders
- AI-powered product onboarding
- Inventory, pricing, customer, payment, returns, exchanges, reporting, and tenant configuration
- Offline-first POS billing with sync and conflict handling

The platform must protect tenant boundaries while allowing platform-level governance and tenant-level configuration.

## Read Order

| Step | File | Read when |
|---:|---|---|
| 1 | [system-overview.md](system-overview.md) | You need the complete system shape. |
| 2 | [architecture-principles.md](architecture-principles.md) | You need the rules that guide design decisions. |
| 3 | [tenancy-model.md](tenancy-model.md) | You need to understand tenant, staff, customer, and outlet boundaries. |
| 4 | [tenancy-architecture.md](tenancy-architecture.md) | You are implementing tenant isolation across API, DB, and UI. |
| 5 | [role-permission-capability-model.md](role-permission-capability-model.md) | You are implementing roles, permissions, feature access, or UI guards. |
| 6 | [offline-first-architecture.md](offline-first-architecture.md) | You are implementing POS offline billing and sync. |
| 7 | [backend-architecture.md](backend-architecture.md) | You are implementing .NET backend modules. |
| 8 | [frontend-architecture.md](frontend-architecture.md) | You are implementing React frontend modules. |
| 9 | [scalability-considerations.md](scalability-considerations.md) | You are checking growth risks before implementation. |

## Architecture Map

```text
Unified Commerce SaaS
├── Platform Administration
│   ├── tenant creation / activation
│   ├── subscription oversight
│   └── feature capability assignment
├── Tenant Operations
│   ├── POS
│   ├── E-Commerce
│   ├── Inventory
│   ├── Customers
│   ├── Payments
│   ├── Returns / Exchanges
│   └── Reporting
├── Backend
│   ├── API layer
│   ├── Application layer
│   ├── Domain layer
│   └── Infrastructure layer
├── Frontend
│   ├── bootstrap
│   ├── core
│   ├── features
│   ├── shells
│   ├── pages
│   ├── state
│   └── shared-kernel
└── Database
    ├── PostgreSQL
    ├── EF Core
    ├── tenant-scoped operational tables
    └── ledger/projection inventory model
```

## Non-Negotiable Architecture Rules

| Rule | Meaning for implementation |
|---|---|
| Tenant isolation is mandatory | Every tenant-scoped read/write must be filtered and validated by `tenant_id`. |
| Platform admin is separate from tenant users | Platform users must not be stored as tenant staff users. |
| Staff users are tenant-bound | A staff user belongs to exactly one tenant. |
| Customer records are tenant-specific | The same email/phone may exist in multiple tenants as separate customer records. |
| Feature access is configurable | Default roles are templates, not fixed global access rules. |
| POS is offline-first | Billing must continue with cached data and queued sync when disconnected. |
| Product selling happens at variant level | Price, stock, cart, sale, and order flows must use `variant_id`. |
| Inventory uses ledger plus projection | `stock_movements` is the history; `inventory_balances` is current state. |
| Returns/exchanges are separate documents | Do not model reverse flow as normal negative sales. |
| Sensitive actions are auditable | Discounts, refunds, stock changes, sync conflicts, and feature changes must be traceable. |

## Related Folders

- Product direction: [../01-product/README.md](../01-product/README.md)
- Data model: [../03-data/README.md](../03-data/README.md)
- API rules: [../04-api/README.md](../04-api/README.md)
- Backend rules: [../05-backend/README.md](../05-backend/README.md)
- Frontend rules: [../06-frontend/README.md](../06-frontend/README.md)
- Module documentation: [../07-modules/README.md](../07-modules/README.md)
- User flows: [../08-user-flows/README.md](../08-user-flows/README.md)

## AI Assistant Usage Rule

Before generating code, an AI coding assistant should read:

1. This file
2. The relevant architecture file from this folder
3. The relevant data entity reference from [../03-data/entities/](../03-data/entities/)
4. The relevant module feature spec under [../07-modules/](../07-modules/)
5. The relevant user flow under [../08-user-flows/](../08-user-flows/)

Do not implement a feature using only a single feature file if it touches tenancy, permissions, inventory, payments, returns, offline sync, or audit logs.
