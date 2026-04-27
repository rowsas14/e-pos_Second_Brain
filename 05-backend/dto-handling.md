---
project: Unified E-POS + E-Commerce
folder: 05-backend
stack: .NET Web API, Clean Architecture, PostgreSQL, EF Core
status: draft
source: Uploaded BRD, schema design, backend architecture, frontend architecture
last_reviewed: 2026-04-26
---
title: DTO Handling
tags: [backend, dto, requests, responses, mapping]

# DTO Handling

## Purpose

This file defines how API request models, API response models, and Application DTOs should be used.

Read with [mapping-rules.md](mapping-rules.md) before implementing endpoints or services.

## Core Rule

Do not expose EF Core entities directly through API responses.

Do not accept EF Core entities directly from API requests.

## Model Types

| Type | Location | Purpose |
|---|---|---|
| Request model | API | HTTP input shape |
| Response model | API | HTTP output shape |
| Application DTO | Application | Use-case data passed inside services |
| Domain entity | Domain | Business state and rules |
| EF configuration | Infrastructure | Persistence mapping |

## Request Models

Request models belong to the API project.

Use them for create, update, edit/patch, delete/archive, search/list, workflow actions, and offline sync batch submission.

Examples:

```text
CreateProductRequest
UpdateProductRequest
CompleteSaleRequest
CreateReturnRequest
SubmitOfflineSyncBatchRequest
```

Request models should not contain trusted tenant context as final authority, server-generated IDs, audit fields, password hashes, EF navigation properties, or internal workflow state.

## Application DTOs

Application DTOs belong to Application project.

Use them when a service needs stable internal data.

Example:

```text
CreateProductRequest -> CreateProductDto -> Product entity
```

DTOs may include trusted server context such as tenant ID, current user ID, and outlet ID.

## Response Models

Response models belong to the API project.

Return only safe client data.

Do not return password hashes, OTP hashes, internal provider payloads, other tenant data, full EF navigation graphs, sensitive audit internals, or payment secrets.

## DTO Patterns

| Operation | Recommended shape |
|---|---|
| Create | `Create<Resource>Dto` with creation fields and trusted context |
| Update | `Update<Resource>Dto` with editable fields only |
| Edit/Patch | Explicit nullable/optional behavior |
| Delete | Prefer archive/inactive/suspended workflow |
| Read | `<Resource>Dto` for one record |
| List | `<Resource>ListItemDto` lightweight model |
| Search | `<Resource>SearchCriteriaDto` with filters/sort/page |
| Workflow | Action-specific DTO such as `CompleteSaleDto` |

## Create DTO Rule

Create DTOs must not accept `createdAt`, `createdBy`, or final tenant ownership from client input.

Example fields for product creation:

```text
tenantId from trusted context
categoryId
brandId
taxClassId
name
productType
sellable flags
variants
```

## Update DTO Rule

Update DTOs should include editable fields only.

Do not allow update DTOs to change immutable tenant ownership.

## Delete / Archive Rule

Prefer controlled status changes.

| Record | Preferred action |
|---|---|
| Product/variant | archive or inactive |
| User | inactive or suspended |
| Coupon | inactive or expired |
| Tenant | suspended or inactive |

## Workflow DTOs

Use action-specific DTOs for POS and operational flows.

```text
OpenTillSessionDto
CompleteSaleDto
ApplySaleDiscountDto
CreateReturnDto
CreateExchangeDto
SubmitOfflineSyncBatchDto
```

## Payment DTOs

Separate DTOs for payment creation, provider transaction events, sale/order allocation, refund creation, and exchange difference payment/refund.

Do not use one huge payment DTO for all operations.

## Offline Sync DTOs

Offline sync DTOs should include batch ID, device ID, ordered transactions, idempotency keys, recorded timestamps, transaction payloads, and per-transaction result shape.

## Mapping Responsibility

| Mapping | Where |
|---|---|
| Request -> Application DTO | API or boundary mapper |
| DTO -> Domain entity | Application service/factory |
| Domain -> DTO | Application service/read projection |
| DTO -> Response | API or boundary mapper |
| EF row -> Domain | Infrastructure / EF Core |

## Related Files

- [mapping-rules.md](mapping-rules.md)
- [validation-rules.md](validation-rules.md)
- [naming-conventions.md](naming-conventions.md)
- [../04-api/request-response-standard.md](../04-api/request-response-standard.md)
