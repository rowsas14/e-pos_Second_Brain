---
project: Unified E-POS + E-Commerce
folder: 05-backend
stack: .NET Web API, Clean Architecture, PostgreSQL, EF Core
status: draft
source: Uploaded BRD, schema design, backend architecture, frontend architecture
last_reviewed: 2026-04-26
---
title: Validation Rules
tags: [backend, validation, tenant-isolation, business-rules]

# Validation Rules

## Purpose

This file defines backend validation responsibilities for inputs and business workflows.

Read after [clean-architecture-rules.md](clean-architecture-rules.md). Use it before implementing create, update, sale, order, payment, return, exchange, or offline sync workflows.

## Validation by Layer

| Layer | Responsibility |
|---|---|
| API | Request shape, required fields, primitive format |
| Application | Tenant checks, permissions, feature access, workflow rules |
| Domain | Entity invariants and state transitions |
| Infrastructure | Database constraints, uniqueness, foreign keys |

## API Validation

Validate required fields, string length, numeric ranges, date/time format, allowed values, file upload type/size, and pagination/filter inputs.

API validation must not replace Application workflow validation.

## Application Validation

Application services must validate tenant context, user permission, feature availability, entity ownership, cross-entity consistency, transaction safety, and workflow state.

## Tenant Validation

Every tenant-scoped workflow must check that all referenced records belong to the same tenant.

Example product create:

```text
category_id, brand_id, tax_class_id, supplier_id
must all belong to the current tenant
```

Do not allow Tenant A to reference Tenant B records.

## Platform Admin Validation

Validate that platform APIs use platform identity and tenant APIs use tenant user identity.

Tenant staff cannot call platform-only APIs. Platform admin does not automatically become tenant staff.

## Feature Access Validation

Before sensitive workflows:

1. Authenticate user.
2. Resolve tenant.
3. Check role permission.
4. Check feature capability assigned to tenant.
5. Check tenant-side feature flag/config.
6. Check outlet/channel/user scope where needed.

## Variant-Level Validation

Sale, cart, order, stock, and pricing workflows must operate at `variant_id`.

Validate that the variant exists, belongs to the tenant, is active, parent product is sellable for the channel, and SKU/barcode uniqueness is respected.

## POS Sale Validation

| Check | Rule |
|---|---|
| Tenant/outlet | Same tenant and valid outlet |
| Till session | Open |
| Cashier | Assigned and authorized |
| Lines | Active variants only |
| Quantity | Greater than zero |
| Pricing | Snapshot frozen |
| Payment | Allocation valid |
| Inventory | Stock movement required |
| Receipt | Payload generated |

## E-Commerce Order Validation

Validate tenant cart, tenant customer or guest token, active variant items, price/tax/discount totals, address snapshot, reservation rules, and tenant-unique order number.

## Inventory Validation

Inventory uses `stock_movements` as authoritative ledger.

| Area | Rule |
|---|---|
| Quantity | Positive only |
| Movement type | Determines direction |
| Source channel | `pos`, `ecommerce`, or `backoffice` |
| Reference | Sale/order/return/transfer/stocktake/adjustment |
| Balance | Projection update follows movement |

Do not store negative stock movement quantity.

## Payment Allocation Validation

Validate tenant ownership, payment direction, payment purpose, captured amount, allocation total, refund limit, and idempotency key.

Example:

```text
sale allocation -> inbound payment, purpose = sale
refund payout -> outbound payment, purpose = refund
```

## Return Validation

Returns are separate documents.

Validate exactly one source sale/order, valid source lines/items, eligible quantity, return policy, restock action, and refund total.

## Exchange Validation

Validate one source return, active replacement variants, difference direction, matching payment/refund allocation, and required stock movements.

## Offline Sync Validation

Validate batch idempotency, device/source context, transaction order, duplicates, offline-safe payment mode, stock/payment conflicts, manager review requirement, and audit logging.

## Delete Validation

Prefer controlled status changes:

| Record | Safer action |
|---|---|
| Product/variant | archive or inactive |
| User | inactive or suspended |
| Coupon | inactive or expired |
| Tenant | suspended or inactive |

## Related Files

- [exception-handling.md](exception-handling.md)
- [authentication-authorization.md](authentication-authorization.md)
- [feature-access-handling.md](feature-access-handling.md)
- [offline-sync-backend-rules.md](offline-sync-backend-rules.md)
