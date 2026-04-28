---
title: Endpoint Design and API Versioning
folder: 04-api
status: draft
owner: backend-architecture
last_reviewed: 2026-04-25
tags: [api, endpoints, versioning, routes, clean-architecture]
---

# Endpoint Design and API Versioning

## Purpose

This file defines endpoint naming, route structure, resource boundaries, and API versioning rules.
API versioning is intentionally documented here; do not create a separate `api-versioning.md` or `versioning-strategy.md` file.

Read before this file:

- [api-overview.md](api-overview.md)
- [tenant-context-api-rules.md](tenant-context-api-rules.md)

Read after this file:

- [request-response-standard.md](request-response-standard.md)
- [idempotency-rules.md](idempotency-rules.md)

## Base Route Pattern

Use a clear versioned API prefix:

```text
/api/v1/{area}/{resource}
```

Recommended API areas:

| Area | Purpose |
|---|---|
| `platform` | Platform-admin-only APIs. |
| `tenant` | Tenant administration APIs inside one tenant. |
| `pos` | POS terminal APIs for cashier operations. |
| `ecommerce` | Storefront/customer online commerce APIs. |
| `backoffice` | Shared business/admin APIs such as inventory, reports, onboarding, and configuration. |

## Versioning Rules

1. Use URL versioning: `/api/v1/...`.
2. Keep versioning stable at the route prefix.
3. Do not version individual controllers differently inside the same route set unless a future migration requires it.
4. Breaking contract changes require a new major API version, for example `/api/v2/...`.
5. Non-breaking additions may stay in the same version.
6. Do not remove existing response fields used by frontend clients without an API change review.
7. API versioning rules belong in this file only.

## Resource Naming Rules

Use plural nouns for resource collections:

```text
/api/v1/tenant/outlets
/api/v1/backoffice/products
/api/v1/pos/sales
/api/v1/ecommerce/orders
```

Use IDs only for resource identity, not for tenant trust:

```text
GET /api/v1/backoffice/products/{productId}
```

The server must still validate that the resource belongs to the resolved tenant.

## Action Naming Rules

Prefer resource state changes over RPC-style names.
Use action endpoints only when the business operation is not a simple CRUD update.

| Business operation | Route style |
|---|---|
| Open till session | `POST /api/v1/pos/till-sessions` |
| Close till session | `POST /api/v1/pos/till-sessions/{sessionId}/close` |
| Complete sale | `POST /api/v1/pos/sales/{saleId}/complete` |
| Approve discount request | `POST /api/v1/backoffice/discount-requests/{requestId}/approve` |
| Process offline sync batch | `POST /api/v1/pos/offline-sync/batches` |
| Commit product import | `POST /api/v1/backoffice/product-import-sessions/{sessionId}/commit` |

## Platform Admin Route Boundary

Platform admin APIs operate outside tenant staff identity but may target a tenant as a managed object.

```text
POST /api/v1/platform/tenants
PATCH /api/v1/platform/tenants/{tenantId}/status
PUT /api/v1/platform/tenants/{tenantId}/feature-capabilities
```

Do not expose these routes to tenant users.

## Tenant Admin Route Boundary

Tenant admin APIs operate inside the authenticated tenant context.

```text
GET /api/v1/tenant/outlets
POST /api/v1/tenant/users
PUT /api/v1/tenant/roles/{roleId}/permissions
PUT /api/v1/tenant/settings/{settingKey}
```

Do not allow one tenant admin to send another tenant's ID to gain access.

## POS Route Boundary

POS endpoints must include the operational context required by the schema: outlet, till, and till session where applicable.
The server should derive or validate this context from authenticated session/device state.

```text
POST /api/v1/pos/till-sessions
POST /api/v1/pos/sales
POST /api/v1/pos/sales/{saleId}/lines
POST /api/v1/pos/sales/{saleId}/payments
PATCH /api/v1/pos/sales/{saleId}/hold
GET /api/v1/pos/sales/held
PATCH /api/v1/pos/sales/{saleId}/recall
POST /api/v1/pos/offline-sync/batches
```

## E-Commerce Route Boundary

E-Commerce customer APIs must remain tenant-scoped even when a customer is logged in.
Customer identity is not global across tenants.

```text
GET /api/v1/ecommerce/products
POST /api/v1/ecommerce/carts
POST /api/v1/ecommerce/carts/{cartId}/items
POST /api/v1/ecommerce/orders
GET /api/v1/ecommerce/orders/{orderId}
```

## Resource Identity Rules

| Resource type | API rule |
|---|---|
| Product saleable item | Use `variantId`, not only `productId`, for sales/cart/order/stock operations. |
| Inventory balance | Identify by outlet + variant. |
| Stock movement | Reference document and movement type must be explicit. |
| Sale | Use sale document APIs; do not use returns as negative sale lines. |
| Return | Use return document APIs. |
| Exchange | Use exchange document APIs. |
| Payment | Validate direction, purpose, status, and allocation amount. |

## Endpoint Review Checklist

- [ ] Is this platform, tenant, POS, E-Commerce, or backoffice scope?
- [ ] Does it resolve tenant context correctly?
- [ ] Does it require RBAC and feature access checks?
- [ ] Does it operate on the correct schema entity?
- [ ] Does it need idempotency?
- [ ] Does it affect inventory, payment, refund, return, exchange, or audit logs?
- [ ] Does the React feature API need a stable request/response shape?
