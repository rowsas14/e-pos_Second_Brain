---
project: Unified E-POS + E-Commerce
folder: 05-backend
stack: .NET Web API, Clean Architecture, PostgreSQL, EF Core
status: draft
source: Uploaded BRD, schema design, backend architecture, frontend architecture
last_reviewed: 2026-04-26
---
title: Backend Naming Conventions
tags: [backend, naming, conventions, dotnet]

# Backend Naming Conventions

## Purpose

This file defines backend naming conventions.

Read before creating backend files. Use with [backend-folder-structure.md](backend-folder-structure.md).

## General Rule

Use business names from the BRD and schema.

Prefer:

```text
ProductVariant
StockMovement
TillSession
SalePaymentAllocation
FeatureAccessService
```

Avoid vague names such as `DataManager`, `CommonService`, `HelperService`, or `ProcessHandler`.

Do not use CQRS names such as `CreateProductCommand`, `GetProductQuery`, or `CompleteSaleHandler`.

## Naming Table

| Concern | Pattern | Example |
|---|---|---|
| Controller | `<PluralResource>Controller` | `ProductsController` |
| Request | `<Action><Resource>Request` | `CreateProductRequest` |
| Response | `<Resource>Response` | `ProductResponse` |
| List response | `<Resource>ListResponse` | `ProductListResponse` |
| Service | `<Resource>Service` | `ProductService` |
| Service interface | `I<Resource>Service` | `IProductService` |
| Repository interface | `I<Resource>Repository` | `IProductRepository` |
| Repository implementation | `<Resource>Repository` | `ProductRepository` |
| DTO | `<Resource>Dto` | `ProductDto` |
| Create DTO | `Create<Resource>Dto` | `CreateProductDto` |
| Update DTO | `Update<Resource>Dto` | `UpdateProductDto` |
| List item DTO | `<Resource>ListItemDto` | `ProductListItemDto` |
| Validator | `<Action><Resource>Validator` | `CreateProductValidator` |
| EF configuration | `<Entity>Configuration` | `ProductConfiguration` |

## Controller Examples

```text
ProductsController
SalesController
PaymentsController
ReturnsController
ExchangesController
TenantsController
FeatureAccessController
```

Controllers live in the API project.

## Request Examples

```text
CreateProductRequest
UpdateProductRequest
CompleteSaleRequest
ApplyDiscountRequest
CreateReturnRequest
SubmitOfflineSyncBatchRequest
```

Requests live in the API project.

## Service Examples

```text
ProductService
InventoryService
SaleService
OrderService
PaymentService
ReturnService
ExchangeService
OfflineSyncService
FeatureAccessService
```

Services live in the Application project.

## Repository Examples

```text
IProductRepository -> ProductRepository
ISaleRepository -> SaleRepository
IPaymentRepository -> PaymentRepository
IReturnRepository -> ReturnRepository
```

Repository interfaces live in Application. Implementations live in Infrastructure.

## Domain Entity Names

Use singular names aligned with schema.

| Table | Entity |
|---|---|
| `products` | `Product` |
| `product_variants` | `ProductVariant` |
| `sales` | `Sale` |
| `sale_lines` | `SaleLine` |
| `payments` | `Payment` |
| `stock_movements` | `StockMovement` |
| `returns` | `Return` |
| `exchanges` | `Exchange` |

## EF Core Names

| Concern | Name |
|---|---|
| DbContext | `AppDbContext` or `UnifiedCommerceDbContext` |
| Unit of Work | `EfUnitOfWork` |
| Seeder | `<Module>SeedData` |
| Configuration | `<Entity>Configuration` |

## External Service Names

Use provider-neutral interfaces and provider-specific implementations.

| Interface | Implementation |
|---|---|
| `IPaymentGateway` | `StripePaymentGateway` |
| `ISmsSender` | Provider-specific sender |
| `IAiOnboardingClient` | AI provider adapter |
| `IObjectStorageService` | Storage provider adapter |

## Permission Code Names

Use lowercase dot notation.

```text
sales.complete
discount.approve
returns.create
payments.refund
inventory.adjust
features.configure
```

## Error Code Names

Use uppercase module prefix.

```text
SALE_TILL_SESSION_CLOSED
PAYMENT_OVER_ALLOCATED
TENANT_NOT_ACTIVE
FEATURE_NOT_ENABLED
SYNC_CONFLICT_REQUIRES_REVIEW
```

## Related Files

- [backend-folder-structure.md](backend-folder-structure.md)
- [dto-handling.md](dto-handling.md)
- [mapping-rules.md](mapping-rules.md)
