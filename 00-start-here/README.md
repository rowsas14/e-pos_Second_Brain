---
title: 00 Start Here
folder: 00-start-here
owner: Product / Architecture
status: active
last_reviewed: 2026-04-25
tags:
  - start-here
  - unified-commerce
  - e-pos
  - ecommerce
  - multi-tenant
---

# 00 Start Here

## Purpose

This folder is the entry point for the Unified E-POS + E-Commerce 2nd Brain.
Read this folder first before writing requirements, designing features, creating database changes, or asking an AI coding assistant to implement a module.

## System Summary

The system is a multi-tenant SaaS platform that combines in-store E-POS operations and online E-Commerce operations in one shared commerce foundation.
It centralizes catalog, pricing, stock, customer, order, discount, payment, return, exchange, reporting, onboarding, and tenant configuration while preserving strict tenant isolation.

The POS side must work like a real retail terminal, not like a generic web catalogue.
It must support barcode-first billing, fast checkout, minimal typing, always-visible totals, offline-first billing, local queueing, automatic sync, and conflict handling.

## Technology Stack

| Area | Stack |
|---|---|
| Backend | .NET Web API with Clean Architecture |
| Frontend | React with TypeScript |
| Styling | Tailwind CSS |
| Server state | TanStack Query |
| Client state | Zustand |
| Database | PostgreSQL |
| ORM | Entity Framework Core |

## Source Documents Used

This 2nd Brain must stay aligned with these uploaded source documents:

| Source | What it controls |
|---|---|
| Updated BRD / Scope Document | Business scope, Phase 1 / Phase 2 boundary, module scope, risks, operating model |
| Schema Design Document | Logical data model, tenant rules, tables, relationships, constraints |
| Backend Architecture Document | Backend layering, Clean Architecture responsibilities, module grouping |
| Frontend Architecture Document | Frontend folder structure, POS UI composition, state, offline/peripheral concerns |

## Non-Negotiable System Rules

These rules must be protected across every folder and feature document:

1. Tenant isolation is mandatory.
2. Platform admin users and tenant staff users must be separated.
3. Staff users are tenant-bound and must not work across tenants.
4. Customer records are tenant-specific; the same customer email may exist in different tenants.
5. Feature access is platform-admin assigned and tenant-configurable.
6. Default roles may have default rights, but permissions and feature access must be configurable per customer/tenant.
7. Product selling, pricing, cart, sale, and order flows operate on sellable variants.
8. Inventory must use stock movement history plus current balance projection.
9. POS must support offline-first billing, local queueing, auto sync, and conflict handling.
10. Returns and exchanges must be modeled as separate audited business documents, not negative sales rows.

## How This 2nd Brain Is Organized

```text
00-start-here/              Entry guide and documentation rules
01-product/                 Product vision, business objectives, and project scope
02-architecture/            System architecture, tenancy, backend, frontend, permissions
03-data/                    Database rules, schema principles, entity references
04-api/                     API standards, contracts, auth, errors, idempotency
05-backend/                 .NET Clean Architecture implementation rules
06-frontend/                React frontend implementation rules and POS UI rules
07-modules/                 Module and feature-level specifications
08-user-flows/              Cashier, admin, customer, and operations workflows
09-security-and-compliance/ Security and audit expectations
10-testing-quality/         QA, test strategy, and quality gates
11-delivery-and-operations/ Deployment, operations, and release support
12-templates/               Standard templates for docs and feature specs
13-project-history/         Decisions, changes, and project timeline notes
99-archive/                 Historical or retired material only
```

## Recommended Reading Path

### For a developer starting implementation

1. Read this file.
2. Read [how-to-use-this-brain.md](./how-to-use-this-brain.md).
3. Read [documentation-rules.md](./documentation-rules.md).
4. Read [../02-architecture/system-overview.md](../02-architecture/system-overview.md).
5. Read [../02-architecture/tenancy-model.md](../02-architecture/tenancy-model.md).
6. Read the relevant module under [../07-modules/](../07-modules/).
7. Read related user flows under [../08-user-flows/](../08-user-flows/).

### For database work

Start with [../03-data/database-overview.md](../03-data/database-overview.md), then read [../03-data/tenant-consistency-rules.md](../03-data/tenant-consistency-rules.md) before touching any tenant-scoped table.

### For backend work

Start with [../05-backend/backend-overview.md](../05-backend/backend-overview.md), then read the relevant module feature spec before creating commands, services, repositories, or EF Core mappings.

### For frontend work

Start with [../06-frontend/frontend-overview.md](../06-frontend/frontend-overview.md), then read [../06-frontend/pos-ui-principles.md](../06-frontend/pos-ui-principles.md) for cashier-facing work.

## Implementation Direction

The first implementation priority is the Phase 1 platform foundation:

- Tenant, outlet, staff, role, permission, and feature capability foundation
- Catalog, variants, pricing, product images, and inventory basics
- POS billing with till sessions, payment, receipts, returns, and exchanges
- Offline-first POS billing with local cache, queue, auto sync, and conflict handling
- E-Commerce cart, checkout, orders, and Stripe payment integration
- AI-assisted product onboarding with extraction, validation, deduplication, and audit review
- Bulk customer import with validation and duplicate detection
- Reporting and audit visibility for sensitive operational events

## Before Creating or Editing Any Document

Use this checklist:

- Is the content supported by the uploaded BRD, schema, backend architecture, or frontend architecture?
- Does the document preserve tenant isolation?
- Does it separate platform admin behavior from tenant user behavior?
- Does it avoid hard-coding role permissions globally?
- Does it link to the next related document?
- Is it useful for both humans and AI coding assistants?
- Is it practical enough to guide implementation?

## Next File

Read [how-to-use-this-brain.md](./how-to-use-this-brain.md) to understand how developers, architects, QA, product people, and AI coding assistants should navigate this documentation.
