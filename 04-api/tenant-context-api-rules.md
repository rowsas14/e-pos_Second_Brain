---
title: Tenant Context API Rules
folder: 04-api
status: draft
owner: backend-architecture
last_reviewed: 2026-04-25
tags: [api, tenant-isolation, multi-tenant, security]
---

# Tenant Context API Rules

## Purpose

This file defines how tenant context must be handled in APIs.
Tenant isolation is mandatory across backend, database, frontend, reports, offline sync, feature access, and audit logs.

Read before this file:

- [../02-architecture/tenancy-model.md](../02-architecture/tenancy-model.md)
- [../03-data/tenant-consistency-rules.md](../03-data/tenant-consistency-rules.md)

Read after this file:

- [auth-and-authorization.md](auth-and-authorization.md)
- [feature-access-api-rules.md](feature-access-api-rules.md)

## Core Rule

Every tenant-scoped API request must resolve exactly one tenant context before accessing tenant data.
Do not query or mutate tenant-owned records without tenant context.

## Tenant Context Sources

The implementation may resolve tenant context from a trusted route, host, session, token, or configured tenant selection flow.
Regardless of transport choice, the resolved tenant must be server-controlled and validated.

Do not treat arbitrary request-body `tenantId` as trusted context for tenant operations.

## Tenant-Scoped Entities

Tenant context applies to entities such as:

- outlets
- users
- roles
- products and variants
- inventory balances and stock movements
- customers and memberships
- sales and sale lines
- carts and orders
- discounts and coupons
- payments and refunds
- returns and exchanges
- deliveries
- receipts
- feature flags, themes, and settings
- audit logs

See [../03-data/entities/](../03-data/entities/) for entity references.

## API Request Flow

```text
Incoming Request
  -> Authenticate actor
  -> Resolve tenant context
  -> Validate actor belongs to tenant or has platform authority
  -> Validate resource belongs to tenant
  -> Validate permission and feature access
  -> Execute use case
  -> Persist using tenant-aware rules
  -> Audit sensitive action
```

## Platform Admin Exception

Platform Admin APIs can target tenants as managed platform resources.
This is not the same as becoming a tenant staff user.

Example platform admin action:

```text
PUT /api/v1/platform/tenants/{tenantId}/feature-capabilities
```

The action targets a tenant, but it is authorized by platform identity and must be audited.

## Tenant Staff Rule

Tenant staff users are tenant-bound.
A tenant staff user must never select or submit another tenant ID to cross into another tenant's data.

Required validations:

- `users.tenant_id` matches resolved tenant
- role assignment belongs to the same tenant
- outlet assignment belongs to the same tenant
- resource belongs to the same tenant

## Customer Rule

Customer records are tenant-specific.
E-Commerce customer APIs must validate customer, auth account, cart, order, address, and membership under the same tenant.

The same email under two tenants means two separate customer identities.

## POS Tenant Context

POS APIs need tenant context plus operational context.

| Context | Required for |
|---|---|
| Tenant | All POS operations. |
| Outlet | Sales, inventory, till, returns, exchanges. |
| Till | Till session and cash movement. |
| Till session | Sales completion, cash movements, reconciliation. |
| Device/source id | Offline queue and sync traceability where used. |

## E-Commerce Tenant Context

Storefront and checkout APIs must filter by tenant and channel availability.
Product listing, carts, orders, addresses, payments, deliveries, and customer memberships must not cross tenant boundaries.

## EF Core Enforcement

EF Core implementation should use tenant-aware query predicates and/or global query filters for tenant-owned aggregates.
Application services must still validate same-tenant relationships because not all constraints can be safely handled by query filters alone.

Read: [../03-data/ef-core-implementation-notes.md](../03-data/ef-core-implementation-notes.md)

## Error Behavior

If tenant context is missing:

```text
TENANT_CONTEXT_REQUIRED
```

If tenant context is present but the actor/resource is outside scope:

```text
TENANT_ACCESS_DENIED
```

Do not leak cross-tenant resource existence in error messages.

## Checklist

- [ ] Does the endpoint resolve one tenant context?
- [ ] Is tenant context server-controlled?
- [ ] Does authenticated actor belong to the tenant?
- [ ] Does every resource ID belong to the tenant?
- [ ] Are joined entities checked for same-tenant consistency?
- [ ] Is platform admin behavior separated from tenant staff behavior?
- [ ] Are audit logs written under the correct tenant where applicable?
