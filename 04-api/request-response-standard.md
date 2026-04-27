---
title: Request and Response Standard
folder: 04-api
status: draft
owner: backend-architecture
last_reviewed: 2026-04-25
tags: [api, request, response, dotnet, frontend]
---

# Request and Response Standard

## Purpose

This file defines the standard request and response style for .NET Web API controllers.
The backend architecture includes API request/response models and a shared `ApiResponse` wrapper, so this document keeps endpoint contracts predictable.

Read before this file:

- [endpoint-design.md](endpoint-design.md)
- [error-contract.md](error-contract.md)

Read after this file:

- [pagination-filtering-sorting.md](pagination-filtering-sorting.md)
- [api-change-checklist.md](api-change-checklist.md)

## Request DTO Rules

Requests must be explicit and feature-specific.
Do not pass database entities directly through controllers.

| Rule | Required practice |
|---|---|
| Controller model | Use API request classes under the API layer module. |
| Application input | Map API requests into Application DTOs or commands. |
| Validation | Validate required fields before Application logic executes. |
| Tenant identity | Do not trust `tenant_id` from the body for tenant-scoped operations. |
| User identity | Resolve authenticated user from JWT/context. |
| Variant operations | Use `variantId` for cart, sale, order, pricing, and stock operations. |

## Response Wrapper

Use a consistent response envelope for standard API responses.

```json
{
  "success": true,
  "data": {},
  "error": null,
  "meta": {
    "requestId": "req_..."
  }
}
```

For failures, use [error-contract.md](error-contract.md).

## Success Response Rules

| Endpoint type | Response style |
|---|---|
| Create | Return created resource summary or created document identifier. |
| Update | Return updated resource summary or status result. |
| Delete/deactivate | Return success status; prefer status change where schema uses status. |
| List | Return collection plus pagination metadata. |
| Command/action | Return business operation result with relevant document state. |

## Example: Add POS Sale Line Request

Sale lines must use `variantId` because price, stock, cart, sale, and order flows operate at variant level.

```json
{
  "variantId": "uuid",
  "quantity": 2
}
```

The backend must resolve price, tax, discount eligibility, and stock behavior through Application services.
The client should not calculate authoritative sale totals.

## Example: Create Product Variant Request

Product and variant details must follow [../03-data/entities/product-catalog-entities.md](../03-data/entities/product-catalog-entities.md).

```json
{
  "productId": "uuid",
  "sku": "SKU-001",
  "barcode": "optional-barcode",
  "name": "Variant display name",
  "status": "active"
}
```

## Money and Quantity Rules

| Field type | API rule |
|---|---|
| Money | Use decimal-compatible JSON numbers; backend persists as `numeric(12,2)` where defined. |
| Inventory quantity | Support decimal quantities where schema uses `numeric(14,3)`. |
| Currency | Use three-character currency code where required. |
| Tax/pricing snapshot | Return snapshot where the business document needs frozen pricing context. |

## Tenant Context in Responses

Tenant-scoped responses should normally not expose `tenantId` unless the frontend needs it for administration or diagnostics.
The server must still ensure every returned row belongs to the resolved tenant.

## Frontend Compatibility Rules

The React frontend uses TanStack Query for server state.
Response shapes should be stable so cache keys and feature APIs remain predictable.

| Backend response | Frontend usage |
|---|---|
| Entity summary | Feature list/table/card. |
| Entity detail | Form edit/details page. |
| Command result | POS/payment/return/exchange workflow state. |
| Error contract | Form errors, toast, blocking modal, manager review flow. |
| Pagination meta | Table or infinite query behavior. |

## Do Not Return

- Password hashes.
- Raw payment provider secrets.
- Cross-tenant records.
- Internal platform admin data to tenant users.
- Full audit payloads to unauthorized roles.
- Offline conflict details to cashiers when manager review is required.

## Checklist

- [ ] Does it expose only fields needed by the feature?
- [ ] Does it avoid leaking another tenant's data?
- [ ] Does it avoid returning database entities directly?
- [ ] Does it include enough business state for the workflow to continue?
- [ ] Does the error path use [error-contract.md](error-contract.md)?
