---
title: Folder Structure Guide
folder: 00-start-here
owner: Product / Architecture
status: active
last_reviewed: 2026-04-25
tags:
  - folder-structure
  - navigation
  - obsidian
  - github-docs
---

# Folder Structure Guide

## Purpose

This file explains the cleaned 2nd Brain folder structure for the Unified E-POS + E-Commerce project.
Use it to decide where documentation belongs and what to read before implementation.

## Structure Principles

The structure is designed for human navigation, developer implementation, QA review, and AI coding assistant context loading.
It is module-based, user-flow-based, and architecture-focused.

It avoids unnecessary files and keeps feature documentation close to the module that owns the behavior.
Do not add unrelated modules without an approved scope change.

## Top-Level Folder Map

| Folder | Purpose |
|---|---|
| `00-start-here/` | Entry point, documentation rules, usage guide, folder navigation |
| `01-product/` | Product vision, business objectives, and Phase scope from the BRD |
| `02-architecture/` | System overview, tenancy, role/permission capability model, backend/frontend architecture |
| `03-data/` | PostgreSQL and EF Core data rules, schema principles, entity references |
| `04-api/` | API contracts, endpoint rules, auth, errors, pagination, idempotency, versioning |
| `05-backend/` | .NET Web API Clean Architecture implementation rules |
| `06-frontend/` | React TypeScript frontend rules, POS UI rules, state, routing, themes |
| `07-modules/` | Module-level feature specs and feature histories |
| `08-user-flows/` | Operational flows for cashier, tenant admin, platform admin, customer, and e-commerce operations |
| `09-security-and-compliance/` | Security, audit, tenant isolation, and compliance-related rules |
| `10-testing-quality/` | QA strategy, test coverage, and quality gates |
| `11-delivery-and-operations/` | Deployment, release, runtime, and operational support documentation |
| `12-templates/` | Reusable documentation templates |
| `13-project-history/` | Project decisions, changelog, and timeline notes |
| `99-archive/` | Retired or historical documents only |

## Final Recommended Tree

```text
unified-commerce-2nd-brain/
├── README.md
├── 00-start-here/
├── 01-product/
├── 02-architecture/
├── 03-data/
├── 04-api/
├── 05-backend/
├── 06-frontend/
├── 07-modules/
├── 08-user-flows/
├── 09-security-and-compliance/
├── 10-testing-quality/
├── 11-delivery-and-operations/
├── 12-templates/
├── 13-project-history/
└── 99-archive/
```

## Folder Usage Rules

| Folder | Use it for | Read next |
|---|---|---|
| `01-product/` | Business objectives, product scope, Phase boundaries, product vision | [project-scope.md](../01-product/project-scope.md) |
| `02-architecture/` | Tenancy, system boundaries, role/permission capability model, backend/frontend architecture | [system-overview.md](../02-architecture/system-overview.md) |
| `03-data/` | PostgreSQL schema principles, tenant consistency rules, entity references, migrations, seed strategy | [database-overview.md](../03-data/database-overview.md) |
| `04-api/` | Endpoint naming, request/response standards, auth, errors, pagination, idempotency, versioning | [api-overview.md](../04-api/api-overview.md) |
| `05-backend/` | Clean Architecture rules, services, repositories, DTOs, validation, transactions, exceptions, mapping | [backend-overview.md](../05-backend/backend-overview.md) |
| `06-frontend/` | React structure, TanStack Query, Zustand, routing, POS UI, tenant themes, error states | [frontend-overview.md](../06-frontend/frontend-overview.md) |

## Module Folder Pattern

Feature documentation belongs under `07-modules/`.
A module owns a business area such as catalog, inventory, sales POS, payments, returns, tenant management, settings, or reporting.

Recommended pattern:

```text
07-modules/{module-name}/features/{feature-name}/
├── feature-spec.md
└── feature-history.md
```

Use `feature-spec.md` for current behavior.
Use `feature-history.md` for important changes, decisions, or business evolution.

## Module List

The module folders must stay aligned with the BRD and schema: `catalog`, `customers`, `discounts-promotions`, `ecommerce-orders`, `fulfillment-logistics`, `identity-access`, `inventory`, `memberships`, `payments`, `platform-administration`, `pricing`, `receipts`, `reporting`, `returns-exchanges`, `sales-pos`, `settings-configuration`, `tax`, and `tenant-management`.

## User Flow Folder Pattern

User flows belong under `08-user-flows/`.
Use this folder when the document explains the steps a user takes to complete a business operation.

Examples include cashier scan-add-pay, cash payment, split payment, hold/recall sale, return flow, exchange flow, tenant admin outlet setup, customer checkout, and E-Commerce order processing.
A user flow should link back to the owning module feature spec.

## Archive Rule

Use `99-archive/` only for retired or historical material.
Do not place active requirements in archive.

Do not let AI coding assistants treat archive files as current implementation source.

## File Naming Rules

Use lowercase kebab-case file names:

```text
role-permission-capability-model.md
frontend-folder-structure.md
feature-spec.md
tenant-consistency-rules.md
```

Avoid vague names such as `notes.md`, `misc.md`, `new.md`, or `final-final.md`.

## Practical Navigation Example

For a return feature change, start with [README.md](./README.md), read [documentation-rules.md](./documentation-rules.md), then read the returns/exchanges feature spec, related cashier return flow, payment allocation rules, inventory movement rules, and the required backend/frontend/data/API rules.

## Next File

After understanding the structure, continue with [../01-product/project-scope.md](../01-product/project-scope.md) to understand the business delivery boundary.
