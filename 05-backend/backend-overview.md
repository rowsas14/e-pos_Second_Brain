---
project: Unified E-POS + E-Commerce
folder: 05-backend
stack: .NET Web API, Clean Architecture, PostgreSQL, EF Core
status: active
source_documents:
  - Unified_Commerce_Scope_V1.docx
  - Unified_Commerce_Database_Design_final_V2.docx
last_reviewed: 2026-04-30
title: Backend Overview
tags: [backend, overview, clean-architecture, pos, ecommerce]

# Backend Overview

## Purpose

This file explains the backend direction for the Unified E-POS + E-Commerce multi-tenant SaaS platform.

Read this before implementing backend modules. Then read [clean-architecture-rules.md](clean-architecture-rules.md), [backend-folder-structure.md](backend-folder-structure.md), and [../04-api/api-overview.md](../04-api/api-overview.md).

## Backend Mission

The backend is the system authority for tenant-scoped commerce operations.

It must support POS, E-Commerce, AI Product Onboarding, Inventory, Customers, Payments, Returns, Exchanges, Reporting, Tenant Configuration, and Offline Sync without breaking tenant isolation.

## Technology Direction

| Area | Decision |
|---|---|
| Backend | .NET Web API |
| Architecture | Clean Architecture |
| Data access | Repository Pattern + EF Core |
| Workflow layer | Application Services |
| Database | PostgreSQL |
| Not allowed | CQRS pattern |

## High-Level Request Flow

```text
HTTP Controller
  -> Application Service
      -> Domain Entity / Domain Rule
      -> Repository Interface
          -> Infrastructure Repository
              -> EF Core / PostgreSQL
```

Controllers expose APIs. Application services coordinate workflows. Domain protects core rules. Infrastructure handles database and external systems.

## Backend Scope by Business Area

| Area | Backend Responsibility |
|---|---|
| Platform administration | Platform admin identity (`platform_users`), tenant creation, feature capability assignment (`platform_features`, `tenant_feature_entitlements`). |
| Tenant foundation | Tenant, outlet, outlet addresses, document sequences, operating mode. |
| Identity and access | Staff users, roles, permissions, role-feature assignments, OTP verification. |
| Tax and pricing | Tax classes, rates, class-rate links, inclusive/exclusive calculation, rounding, refund reversal. |
| Catalog | Products, variants, attributes, templates, presets, categories, brands, suppliers, price lists, channel availability, product reviews. |
| Inventory | Stock ledger, balance projection, reservations, reservation expiry, channel allocation, transfers, stocktakes, purchase receipts. |
| POS devices and sessions | POS device registration, till assignment, till sessions, cash drawer movements, denomination count, session reconciliation. |
| POS operations | Sales, sale lines, hold/recall, void/cancel, price override, payment trigger, receipt trigger. |
| E-Commerce | Carts, cart items, orders, order items, order addresses, order status lifecycle, status history, wishlists, wishlist items. |
| E-Commerce fulfillment | Delivery methods, zones, rates, delivery documents, delivery items, delivery tracking. |
| Customers and loyalty | Customer records, auth accounts, OTP identities, addresses, loyalty programs, membership tiers, customer memberships, loyalty transactions. |
| Payments | Payment method types, tenant payment methods, provider configs, payments, transactions, allocations, refunds. |
| Discounts | Discount types, scopes, policies, requests, coupons, applications, coupon redemptions. |
| Returns and exchanges | Return documents, return lines, exchange documents, refund allocations, cross-channel rules. |
| Offline sync | Typed offline sale/payment queues, sync batches, conflict detection, sync audit. |
| Reporting | Daily sales/payment/inventory/discount-return read models, audit logs. |
| Tenant configuration | Feature flags, tenant settings, UI themes, receipt templates, platform features. |

## Non-Negotiable System Rules

| Rule | Backend meaning |
|---|---|
| Tenant isolation is mandatory | Every tenant-scoped command/query must enforce tenant scope |
| Platform admin and tenant users are separate | `platform_users` must not be mixed with tenant `users` |
| Staff users are tenant-bound | Staff cannot operate across tenants |
| Customer records are tenant-specific | Same email can exist under different tenants |
| Feature access is configurable | Do not hard-code role behavior |
| Variant is sellable unit | Sale, cart, order, stock, and price workflows use `variant_id` |
| Stock movements are authoritative | Stock changes must create ledger rows |
| Balances are projections | `inventory_balances` reflects computed current state |
| Returns/exchanges are separate documents | Do not model them as negative sales. |
| Payments are allocated | Payment rows connect to sales/orders/refunds/exchanges through allocations. |
| Document sequences are tenant-aware | All business document numbers generated via `document_sequences` with row-level locking. |
| Typed offline queues are staging only | `offline_sale_sync_queue` and `offline_payment_sync_queue` extend `offline_sync_items`; not duplicate sources of truth. |
| Tax is mandatory before go-live | Tax class must be assigned to all taxable variants before POS operations begin. |
| Cash drawer is POS-mandatory | Session reconciliation with denomination count and variance check are required. |
| Reporting read models from real events | `daily_*_summaries` populated from transactions, not manual entries. |
| OTP codes are hashed | Never store plain OTP; always store hash in `otp_verifications`. |
| Offline POS must sync safely | Use idempotency, order, conflict handling, and audit. |

## Backend Boundaries

### API Layer

Owns controllers, requests, responses, middleware, filters, and registration.

Must stay thin.

### Application Layer

Owns services, DTOs, validators, interfaces, repository contracts, Unit of Work contracts, and workflow orchestration.

### Domain Layer

Owns entities, business invariants, domain methods, and pure rules.

### Infrastructure Layer

Owns EF Core persistence, repository implementations, external providers, Unit of Work implementation, storage, and integration adapters.

## Example: POS Sale Completion

```text
Validate tenant/outlet/till/user
Validate feature access and permission
Validate active variants and stock rules
Create sale and sale lines
Create payment and allocation records
Create stock movements
Update balance projection
Create receipt payload
Write audit entries where needed
```

## Example: Offline Sync

```text
Accept sync batch
Validate idempotency
Process transactions in recorded order
Apply valid transactions atomically
Detect conflicts
Flag critical conflicts for manager review
Audit sync result
```

## What Backend Must Not Do

- Do not use CQRS command/query handlers.
- Do not place business workflow logic in controllers.
- Do not expose EF Core entities directly through API responses.
- Do not trust request-body `tenantId` as final tenant context.
- Do not update inventory balances without stock movement history.
- Do not hard-code default role permissions as final access.

## Related Files

- [clean-architecture-rules.md](clean-architecture-rules.md)
- [backend-folder-structure.md](backend-folder-structure.md)
- [authentication-authorization.md](authentication-authorization.md)
- [feature-access-handling.md](feature-access-handling.md)
- [offline-sync-backend-rules.md](offline-sync-backend-rules.md)
