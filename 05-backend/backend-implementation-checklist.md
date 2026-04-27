---
project: Unified E-POS + E-Commerce
folder: 05-backend
stack: .NET Web API, Clean Architecture, PostgreSQL, EF Core
status: draft
source: Uploaded BRD, schema design, backend architecture, frontend architecture
last_reviewed: 2026-04-26
---
title: Backend Implementation Checklist
tags: [backend, checklist, implementation, quality]

# Backend Implementation Checklist

## Purpose

Use this checklist before backend implementation, review, or pull request.

Read with [backend-overview.md](backend-overview.md), [validation-rules.md](validation-rules.md), and [feature-access-handling.md](feature-access-handling.md).

## Architecture

- [ ] No CQRS folders, commands, queries, or handlers were introduced.
- [ ] Controller is thin.
- [ ] Workflow is in Application service.
- [ ] Domain rules are in Domain entities/services.
- [ ] EF Core access is only in Infrastructure.
- [ ] Repository interface is in Application.
- [ ] Repository implementation is in Infrastructure.
- [ ] External provider code is behind an interface.
- [ ] Unit of Work is used for multi-table workflows.

## Tenant Isolation

- [ ] Tenant context is resolved from trusted source.
- [ ] Tenant-scoped queries filter by tenant.
- [ ] Referenced records are checked against same tenant.
- [ ] Request body `tenantId` does not override authenticated context.
- [ ] Platform admin and tenant staff flows are separated.
- [ ] Customer identity is tenant-specific.
- [ ] Staff user is tenant-bound.

## Authorization

- [ ] JWT authentication is enforced.
- [ ] Role permission check is implemented.
- [ ] Feature access check is implemented.
- [ ] Tenant-side feature flag/config is checked.
- [ ] Default role names are not hard-coded as final access.
- [ ] Outlet/channel/user scope is checked where relevant.
- [ ] Sensitive authorization failures are logged/audited.

## DTO and Mapping

- [ ] API request model is separate from EF Core entity.
- [ ] API response model is separate from EF Core entity.
- [ ] Application DTO is used where useful.
- [ ] Mapping is explicit and readable.
- [ ] Domain entity is not exposed directly.
- [ ] Create/update/delete/read/list/search shapes are separated where useful.

## Validation

- [ ] Required fields are validated.
- [ ] Tenant ownership is validated.
- [ ] Permission and feature access are validated.
- [ ] State transitions are validated.
- [ ] Cross-entity rules are validated.
- [ ] Validation errors use standard error contract.
- [ ] Business rule exceptions are safe and meaningful.

## EF Core

- [ ] Entity configuration exists.
- [ ] Primary keys match schema.
- [ ] Foreign keys are configured.
- [ ] Unique constraints are configured.
- [ ] Tenant-scoped indexes are configured.
- [ ] Decimal precision is configured.
- [ ] JSONB fields are configured where needed.
- [ ] Migration does not break tenant isolation.
- [ ] Reference seed data is controlled.

## Inventory

- [ ] Stock changes create `stock_movements`.
- [ ] Stock movement quantity is positive.
- [ ] Movement type determines direction.
- [ ] `inventory_balances` is projection data.
- [ ] Variant ID is used for stock.
- [ ] Sale/order/return/exchange stock effects are auditable.

## POS Sale

- [ ] Till session is open.
- [ ] Outlet belongs to tenant.
- [ ] Cashier has access.
- [ ] Sale lines use active variants.
- [ ] Pricing/tax snapshot is frozen.
- [ ] Payment allocation is valid.
- [ ] Stock movement is created.
- [ ] Receipt payload is created.

## Payments

- [ ] Payment direction is valid.
- [ ] Payment purpose is valid.
- [ ] Captured amount is not over-allocated.
- [ ] Allocation matches sale/order/refund/exchange workflow.
- [ ] Refund payout uses outbound payment row.
- [ ] Idempotency key is enforced.
- [ ] Provider transaction is logged safely.

## Returns and Exchanges

- [ ] Return has exactly one source: sale or order.
- [ ] Return lines reference valid source lines/items.
- [ ] Return quantity does not exceed eligible amount.
- [ ] Restock action is valid.
- [ ] Exchange originates from one return.
- [ ] Difference direction matches payment/refund allocation.
- [ ] Return/exchange is not modeled as negative sale.

## Offline Sync

- [ ] Batch has idempotency support.
- [ ] Transaction order is preserved.
- [ ] Duplicate offline transaction is safely handled.
- [ ] Transaction apply is atomic.
- [ ] Conflicts are detected.
- [ ] Critical conflicts are flagged for manager review.
- [ ] Sync result is returned per transaction.
- [ ] Sync events are audited.

## Tests

- [ ] Application service tests cover validation.
- [ ] Domain tests cover core rules.
- [ ] Repository tests cover tenant filtering.
- [ ] Integration tests cover transaction workflows.
- [ ] Auth tests cover permission and feature access.
- [ ] Offline sync tests cover idempotency and conflicts.

## Related Files

- [validation-rules.md](validation-rules.md)
- [dto-handling.md](dto-handling.md)
- [mapping-rules.md](mapping-rules.md)
