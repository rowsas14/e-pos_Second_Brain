---
title: Tenancy Architecture
folder: 02-architecture
status: draft
owner: architecture-team
last_reviewed: 2026-04-25
tags: [tenancy, backend, database, frontend, isolation]
source_documents: [updated-brd, schema-design, backend-architecture, frontend-architecture]
---

# Tenancy Architecture

## Purpose

This file explains how tenant isolation should be enforced across backend, database, frontend, reporting, and offline sync.
Read after [tenancy-model.md](tenancy-model.md).

## Isolation Layers

Tenant isolation must be enforced in more than one place.
Frontend hiding alone is not tenant isolation.

```text
Request / UI Context
      ↓
API Authentication + Tenant Context
      ↓
Application Permission + Same-Tenant Validation
      ↓
EF Core Query Filters / Repository Filters
      ↓
PostgreSQL Constraints and Indexes
      ↓
Audit / Reporting / Offline Sync Tenant Scope
```

## Backend Tenant Context

Every tenant-scoped request should resolve:

| Context value | Used for |
|---|---|
| `tenant_id` | Data filtering, validation, audit, settings. |
| `user_id` | Actor identity for staff actions. |
| `outlet_id` | POS, inventory, outlet-scoped access. |
| `role/permissions` | Backend authorization. |
| `feature access` | Capability availability and UI/API behavior. |

Platform-admin requests are different.
They operate on platform administration flows and must not impersonate tenant staff without explicit support/audit rules.

## Application-Level Validation

The Application layer must validate same-tenant relationships before saving changes.

Examples:

| Operation | Required validation |
|---|---|
| Assign role to user | user, role, assignment tenant must match. |
| Add product to sale | sale, variant, price, outlet, till session must be in same tenant. |
| Create stock movement | variant and outlet must belong to same tenant. |
| Process return | return source sale/order and return document must be in same tenant. |
| Configure feature flag | scoped user/outlet must belong to feature flag tenant. |

Do not depend only on foreign keys when tenant consistency spans multiple tables.

## Database Isolation

The schema uses repeated `tenant_id` across operational tables to make tenant ownership explicit.
This should be preserved in EF Core entities and migrations.

Database implementation rules:

- Add tenant-aware unique indexes where the schema defines tenant-level uniqueness.
- Use partial unique indexes where optional normalized email, phone, barcode, or idempotency keys require uniqueness only when present.
- Use check constraints for known statuses and modes where practical.
- Add foreign keys according to the schema model.
- Use service-level validation for same-tenant constraints that are difficult to enforce through simple FKs.

Read: [../03-data/ef-core-implementation-notes.md](../03-data/ef-core-implementation-notes.md).

## EF Core Query Filtering

Tenant-scoped repositories or DbContext query paths should apply tenant filters by default.

Expected behavior:

```text
Tenant-scoped query:
products where tenant_id = currentTenantId

Forbidden behavior:
products without tenant filter and filtered only in frontend
```

Exceptions must be deliberate and limited to platform administration, support tools, or cross-tenant operational dashboards approved by platform governance.

## Frontend Tenant Isolation

Frontend must reflect the current tenant and permissions but must not be the source of truth for isolation.

Frontend responsibilities:

- Use `SessionProvider` and session state to hold current session context.
- Use `RoleGuard` and route guards to hide unavailable screens.
- Use feature flags/settings to conditionally display tenant-enabled capabilities.
- Include tenant/outlet context in API flows when required by the backend contract.
- Do not show cached offline data from one tenant in another tenant session.

Read: [frontend-architecture.md](frontend-architecture.md).

## Offline Tenant Isolation

Offline POS introduces local storage risk.
Local cached catalog, pricing, queue items, and session data must be bound to tenant and outlet context.

Offline records should carry:

- tenant identifier
- outlet identifier
- till session identifier where applicable
- local device/source id
- created timestamp
- sync state

Read: [offline-first-architecture.md](offline-first-architecture.md) and [../03-data/offline-sync-data-model.md](../03-data/offline-sync-data-model.md).

## Reporting Isolation

Reports must apply tenant scope before aggregation.
Outlet/channel filters should be applied inside tenant scope.

Examples:

| Report | Minimum filter |
|---|---|
| Daily sales | tenant, date range; optional outlet/channel. |
| Payment summary | tenant, date range; optional method/outlet. |
| Stock report | tenant, outlet, variant/category. |
| Return summary | tenant, date range; optional outlet/source domain. |
| Offline sync status | tenant, outlet, till/device. |

## Audit Isolation

Audit logs are tenant-scoped for tenant operations.
If `actor_user_id` is populated, that user must belong to the same tenant as the audit log.

Sensitive events requiring tenant-safe audit:

- role/permission changes
- feature configuration changes
- discounts and approvals
- refunds and exchanges
- stock adjustments
- offline conflict resolution
- AI onboarding import and deduplication decisions

## Risk Controls

| Risk | Control |
|---|---|
| Missing tenant filter | Repository/query filter pattern and review checklist. |
| Cross-tenant FK reference | Application same-tenant validation. |
| Wrong cached data in POS | Tenant/outlet bound local cache. |
| Platform admin misuse | Separate identity model and audit trail. |
| Report leakage | Tenant filter before aggregation. |

## Read Next

- [role-permission-capability-model.md](role-permission-capability-model.md)
- [backend-architecture.md](backend-architecture.md)
- [../03-data/tenant-consistency-rules.md](../03-data/tenant-consistency-rules.md)
