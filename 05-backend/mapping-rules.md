---
project: Unified E-POS + E-Commerce
folder: 05-backend
stack: .NET Web API, Clean Architecture, PostgreSQL, EF Core
status: draft
source: Uploaded BRD, schema design, backend architecture, frontend architecture
last_reviewed: 2026-04-26
---
title: Mapping Rules
tags: [backend, mapping, dto, domain, maintainability]

# Mapping Rules

## Purpose

This file defines safe mapping rules between API requests, Application DTOs, Domain entities, EF Core persistence, and API responses.

Read with [dto-handling.md](dto-handling.md).

## Mapping Direction

```text
API Request
  -> Application DTO
      -> Domain Entity
          -> EF Core Persistence

Domain Entity / Projection
  -> Application DTO
      -> API Response
```

Do not skip boundaries for convenience.

## Core Rule

Mapping must not hide business rules.

Validation and workflow rules belong in Application/Domain, not inside mapping profiles.

## Manual vs Automated Mapping

Prefer explicit/manual mapping for critical workflows:

- POS sale completion.
- Payment allocation.
- Refund creation.
- Return/exchange processing.
- Inventory stock movement.
- Offline sync.
- Feature access changes.
- Tenant/user/role permission changes.

Automated mapping may be acceptable for simple read/list models if it does not hide rules.

## Why Manual Mapping Is Safer

Blind automated mapping can accidentally map client-provided tenant ID, unauthorized status changes, payment amounts, audit fields, navigation properties, or cross-tenant IDs.

## Request to DTO Mapping

Example:

```text
CreateProductRequest -> CreateProductDto
```

Rules:

- Tenant ID comes from trusted context.
- User ID comes from authenticated actor.
- Only allowed request fields are mapped.
- Normalize strings where needed.
- Validate before workflow proceeds.

## DTO to Domain Mapping

Example:

```text
CreateProductDto -> Product -> ProductVariant[]
```

Rules:

- Use domain constructors/factory methods where useful.
- Validate tenant-owned references first.
- Use variants for sellable units.
- Do not set database-generated values from client.

## Domain to Response Mapping

Example:

```text
Product -> ProductResponse
```

Rules:

- Return only safe fields.
- Avoid internal audit details.
- Avoid full object graphs unless required.
- Use lightweight list responses.

## EF Core Mapping

EF Core configuration belongs in Infrastructure.

Configure table names, primary keys, foreign keys, decimal precision, JSONB fields, unique constraints, and indexes.

Do not replace workflow validation with EF mapping.

## Product Create Example

```text
CreateProductRequest: name, categoryId, brandId, variants[]
Trusted context: tenantId, createdBy
CreateProductDto: tenantId, name, categoryId, brandId, variants[]
Product entity: TenantId, Name, CategoryId, BrandId, Variants
```

Never map final tenant ID from request body.

## Sale Completion Example

```text
CompleteSaleRequest: outletId, tillSessionId, lines[], payments[]
CompleteSaleDto: tenantId, cashierUserId, outletId, tillSessionId, lines[], payments[]
Workflow output: Sale, SaleLines, Payments, Allocations, StockMovements, Receipt
```

This is workflow orchestration, not simple object copy.

## Offline Sync Example

```text
SubmitOfflineSyncBatchRequest: deviceId, transactions[]
SubmitOfflineSyncBatchDto: tenantId, outletId, submittedBy, deviceId, orderedTransactions[]
```

Backend maps and validates each transaction separately.

## Fields Not to Blindly Map

Never blindly map `tenantId`, `createdBy`, `approvedBy`, `resolvedBy`, `status`, `paymentStatusId`, `capturedAmount`, `availableQty`, `receiptNumber`, `saleNumber`, `orderNumber`, audit snapshots, or `passwordHash`.

These require service logic.

## Mapping Location

| Mapping | Place |
|---|---|
| API Request -> DTO | API boundary |
| DTO -> Domain | Application service/factory |
| Domain -> DTO | Application service/read projection |
| DTO -> API Response | API boundary |
| EF configuration | Infrastructure |
| Provider payload -> internal record | Infrastructure adapter |

## Mapper Naming

If mapping grows, use module-specific mappers such as `ProductMapper`, `SaleMapper`, `PaymentMapper`, `ReturnMapper`, and `OfflineSyncMapper`.

Avoid one global mapper file for all modules.

## Checklist

- [ ] Tenant context is trusted.
- [ ] Domain entity is not returned directly.
- [ ] Sensitive fields are not exposed.
- [ ] Status changes are controlled by service logic.
- [ ] Payment and stock fields are not blindly copied.
- [ ] Response is shaped for the API use case.

## Related Files

- [dto-handling.md](dto-handling.md)
- [validation-rules.md](validation-rules.md)
- [backend-implementation-checklist.md](backend-implementation-checklist.md)
