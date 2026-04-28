---
title: "AI IDE Project Understanding Guide"
folder: "00-start-here/"
document_type: "ai-ide-project-understanding"
status: "draft"
owners: "product-engineering"
last_reviewed: "2026-04-26"
tags:
  - ai-ide
  - project-understanding
  - unified-commerce
  - e-pos
  - ecommerce
  - multi-tenant
---

# AI IDE Project Understanding Guide

## Purpose

This file tells an AI IDE assistant which 2nd Brain files to read first to understand the Unified E-POS + E-Commerce project.

Use this file only for **project/system understanding**. Do not use it as a detailed backend, frontend, API, database, or feature implementation guide.

---

## Technology Stack

The AI assistant must remember this stack before suggesting architecture, folder placement, implementation approach, or code changes.

| Layer | Technology | Project Rule |
|---|---|---|
| Backend | .NET Web API | Use Clean Architecture with Repository Pattern and Service Pattern. Do not use CQRS. |
| Data Access | Entity Framework Core | Map PostgreSQL schema through EF Core entities, configurations, and migrations. |
| Database | PostgreSQL | Store tenant, catalog, POS, E-Commerce, inventory, payment, returns, audit, and configuration data. |
| Frontend | React with TypeScript | Use the project frontend structure: `bootstrap/`, `core/`, `features/`, `shells/`, `pages/`, `state/`, `shared-kernel/`. |
| Styling | Tailwind CSS | Use for consistent UI styling, including touchscreen-first POS screens. |
| Server State | TanStack Query | Use for API reads, mutations, caching, invalidation, and request status. |
| Client State | Zustand | Use for local app, session, till, cart, UI, offline, and workflow state only. |

---

## When To Use This File

Use this file when the user asks the AI assistant to understand the project before giving an implementation task.

Examples:

- “Read the project and understand the system.”
- “Understand the 2nd Brain before I give the next task.”
- “Explain what this Unified E-POS + E-Commerce project is.”

---

## Reading Rule For AI IDE

The AI assistant does **not** need to read every Markdown file to understand the project.

Read the minimum files below first. Read detailed backend, frontend, API, data, user-flow, or feature files only when the user gives that specific task.

---

## Minimum Files To Read First

| Order | File | Why Read It |
|---:|---|---|
| 1 | [00-start-here/README.md](./README.md) | Understand the 2nd Brain entry point. |
| 2 | [00-start-here/how-to-use-this-brain.md](./how-to-use-this-brain.md) | Understand how the documentation should be used. |
| 3 | [01-product/product-vision.md](../01-product/product-vision.md) | Understand the product direction. |
| 4 | [01-product/project-scope.md](../01-product/project-scope.md) | Understand in-scope and out-of-scope boundaries. |
| 5 | [01-product/business-objectives.md](../01-product/business-objectives.md) | Understand business problems and expected outcomes. |
| 6 | [02-architecture/system-overview.md](../02-architecture/system-overview.md) | Understand the whole system at a high level. |
| 7 | [02-architecture/tenancy-model.md](../02-architecture/tenancy-model.md) | Understand tenant isolation and tenant-bound rules. |
| 8 | [02-architecture/role-permission-capability-model.md](../02-architecture/role-permission-capability-model.md) | Understand configurable role and feature access. |
| 9 | [02-architecture/offline-first-architecture.md](../02-architecture/offline-first-architecture.md) | Understand offline-first POS billing and sync. |
| 10 | [02-architecture/backend-architecture.md](../02-architecture/backend-architecture.md) | Understand backend Clean Architecture boundaries. |
| 11 | [02-architecture/frontend-architecture.md](../02-architecture/frontend-architecture.md) | Understand frontend structure, POS UI, state, offline, and peripherals. |
| 12 | [04-api/api-overview.md](../04-api/api-overview.md) | Understand API boundaries, tenant context, JWT/RBAC, and feature access. |
| 13 | [03-data/database-overview.md](../03-data/database-overview.md) | Understand the shared schema direction. |
| 14 | [03-data/entity-relationship-map.md](../03-data/entity-relationship-map.md) | Understand how major data areas connect. |

---

## What The AI Assistant Must Understand

### 1. System Identity

This is a Unified E-POS + E-Commerce multi-tenant SaaS platform.

It supports physical store POS operations and online commerce operations using shared foundations for catalog, pricing, inventory, customers, payments, returns, exchanges, reporting, audit, and configuration.

### 2. Business Problem

The system solves disconnected POS and E-Commerce operations.

It must reduce duplicate product maintenance, stock mismatch, inconsistent pricing, fragmented customer records, slow onboarding, weak reporting, and poor operational control.

### 3. Core Product Areas

- E-POS billing and cashier workflow
- E-Commerce storefront and order handling
- AI-powered product onboarding and bulk customer import
- Catalog, pricing, product variants, and product images
- Inventory and stock movement tracking
- Customers and tenant-specific memberships
- Payments, discounts, coupons, returns, and exchanges
- Reporting, audit logging, tenant settings, themes, and feature configuration
- Offline-first POS billing and sync

### 4. Mandatory System Rules

| Area | Rule |
|---|---|
| Tenant isolation | Tenant data must not leak across backend, database, API, frontend state, reports, imports, offline sync, or feature configuration. |
| Platform admin | Platform admin is separate from tenant users and controls tenant creation, activation, subscription, support, and feature capability assignment. |
| Staff users | Staff users are tenant-bound and belong to exactly one tenant. |
| Customers | Customer records are tenant-specific; the same email or phone may exist under different tenants. |
| Role access | Default roles may have default rights, but permissions and feature access must be configurable per customer/tenant. |
| Authorization | Frontend may hide unavailable actions, but backend authorization is final. |
| POS UX | POS must be touchscreen-first, barcode-first, fast, and suitable for non-technical cashiers. |
| Offline POS | POS must support local queueing, auto sync, sync status, conflict handling, manager review, and audit logging. |
| Variant level | Selling, stock, pricing, cart, sale, and order flows must use `variant_id` where required. |
| Inventory | Stock movements are authoritative history; inventory balances are projection data. |
| Returns/exchanges | Returns and exchanges are separate business documents, not ordinary sales rows. |
| Payments | Payments must support sale, order, refund, and exchange-difference flows. |
| Audit | Sensitive actions must be audit-visible. |

---

## Files Not Needed For First Understanding

Do not read every file during first-level project understanding. Read only the minimum list above first.

| Folder | Read Later When |
|---|---|
| [04-api/](../04-api/) | Read only `api-overview.md` during first understanding. Read detailed API files only for API endpoint or API rule tasks. |
| [05-backend/](../05-backend/) | Read detailed backend files only for backend implementation tasks. |
| [06-frontend/](../06-frontend/) | Read detailed frontend files only for frontend implementation or UI tasks. |
| [07-modules/](../07-modules/) | Specific module or feature task. |
| [08-user-flows/](../08-user-flows/) | User-flow or role-flow task. |
| [12-templates/](../12-templates/) | New documentation creation task. |

---

## Expected AI Response After Reading

After reading the minimum files, the AI assistant should provide a short project understanding summary with:

1. What the system is
2. What problem it solves
3. Technology stack used
4. Main modules
5. Main users
6. Tenant isolation rules
7. Platform admin vs tenant user separation
8. Role and feature access model
9. Offline-first POS requirement
10. Key data model rules
11. What files should be read next for the upcoming task

The AI assistant should not start implementation until the user gives a specific implementation task.

---

## Do Not Do These During Project Understanding

- Do not create code.
- Do not create API endpoints.
- Do not create database migrations.
- Do not rewrite backend or frontend architecture.
- Do not invent new modules.
- Do not add Phase 2 features into Phase 1.
- Do not assume fixed role permissions.
- Do not ignore tenant isolation.
- Do not read every file unless the user asks for a full documentation audit.

---

## Next Reading Path

| Task Type | Read Next |
|---|---|
| Backend task | [05-backend/backend-overview.md](../05-backend/backend-overview.md) |
| Frontend task | [06-frontend/frontend-overview.md](../06-frontend/frontend-overview.md) |
| API task | [04-api/api-overview.md](../04-api/api-overview.md) |
| Data task | [03-data/database-overview.md](../03-data/database-overview.md) and related entity file |
| Feature task | Related `feature-spec.md` and `feature-history.md` |
| Cashier flow task | Related file inside [08-user-flows/cashier/](../08-user-flows/cashier/) |

---

## Final Rule

This file is the AI IDE’s project understanding entry guide.

It helps the AI assistant understand the system direction before implementation without forcing it to read the full 2nd Brain.

