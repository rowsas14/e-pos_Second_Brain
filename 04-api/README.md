---
title: API Documentation Index
folder: 04-api
status: draft
owner: architecture
last_reviewed: 2026-04-25
tags: [api, backend, clean-architecture, multi-tenant, unified-commerce]
---

# API Documentation Index

## Purpose

This folder defines the API rules for the Unified E-POS + E-Commerce multi-tenant SaaS platform.
It explains how endpoints must protect tenant boundaries, support POS and E-Commerce workflows, and align with the .NET Web API Clean Architecture backend.

This is not a generic REST guide.
Every rule in this folder exists because the project requires strict tenant isolation, configurable feature access, offline-first POS, and shared commerce foundations.

## Read Before This Folder

1. [../00-start-here/README.md](../00-start-here/README.md)
2. [../01-product/project-scope.md](../01-product/project-scope.md)
3. [../02-architecture/system-overview.md](../02-architecture/system-overview.md)
4. [../02-architecture/tenancy-model.md](../02-architecture/tenancy-model.md)
5. [../03-data/database-overview.md](../03-data/database-overview.md)

## Files in This Folder

| File | Purpose |
|---|---|
| [api-overview.md](api-overview.md) | API surface for platform, tenant, POS, E-Commerce, and shared commerce flows. |
| [endpoint-design.md](endpoint-design.md) | Endpoint naming, route structure, resource boundaries, and API versioning rules. |
| [request-response-standard.md](request-response-standard.md) | Request and response shapes used by the .NET Web API layer. |
| [error-contract.md](error-contract.md) | Error payloads for validation, authorization, tenant, sync, and business failures. |
| [auth-and-authorization.md](auth-and-authorization.md) | JWT authentication, RBAC, and permission enforcement. |
| [tenant-context-api-rules.md](tenant-context-api-rules.md) | Tenant context handling for tenant-scoped APIs. |
| [feature-access-api-rules.md](feature-access-api-rules.md) | Tenant-specific feature access and role permission enforcement. |
| [idempotency-rules.md](idempotency-rules.md) | Duplicate-protection rules for money, stock, sync, imports, returns, and exchanges. |
| [pagination-filtering-sorting.md](pagination-filtering-sorting.md) | List endpoint query rules. |
| [concurrency-rules.md](concurrency-rules.md) | Safety rules for concurrent stock, payment, sync, import, return, and feature actions. |
| [api-change-checklist.md](api-change-checklist.md) | Checklist before adding or changing an endpoint. |

## API Design Boundaries

| Access model | API responsibility |
|---|---|
| Platform Admin | Tenant onboarding, activation/suspension, feature capability assignment, support controls. |
| Tenant Staff | POS, inventory, catalog, pricing, customer, return, exchange, reporting, and configuration inside one tenant. |
| E-Commerce Customer | Customer account, storefront, cart, checkout, order tracking, and membership access inside one tenant. |

## Non-Negotiable API Rules

1. Tenant isolation is mandatory for every tenant-scoped endpoint.
2. Platform admin and tenant staff APIs must not share the same identity model.
3. Staff users are tenant-bound and must not operate across tenants.
4. Customer records are tenant-specific and must not become global customer identities.
5. Feature access is platform-admin assigned and tenant-configurable.
6. Default roles are templates only; final permissions must be tenant-specific.
7. POS APIs must support offline billing, local queueing, auto sync, and conflict handling.
8. Product, stock, sale, cart, and order APIs must operate at variant level where sellable items are involved.
9. Returns and exchanges must use separate business documents, not negative sales.
10. Sensitive actions must be auditable.

## Clean Architecture Alignment

API controllers must stay thin.
They should validate transport-level input, resolve authentication context, call Application layer use cases, and return standardized responses.

```text
Controller
  -> Application Service / Use Case
      -> Domain Rules
      -> Infrastructure Persistence / Integration
```

Do not place pricing, stock, payment allocation, return approval, or feature-access business rules directly inside controllers.

## Frontend Alignment

The React frontend uses TanStack Query for server state and Zustand for client/session/cart/offline state.
API responses should be stable enough for feature API clients under products, cart, sales, payments, returns, inventory, receipts, and config.

Read next:

- [api-overview.md](api-overview.md)
- [endpoint-design.md](endpoint-design.md)
- [tenant-context-api-rules.md](tenant-context-api-rules.md)
