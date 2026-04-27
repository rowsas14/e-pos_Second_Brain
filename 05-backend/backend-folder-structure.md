---
project: Unified E-POS + E-Commerce
folder: 05-backend
stack: .NET Web API, Clean Architecture, PostgreSQL, EF Core
status: draft
source: Uploaded BRD, schema design, backend architecture, frontend architecture
last_reviewed: 2026-04-26
---
title: Backend Folder Structure
tags: [backend, folder-structure, clean-architecture, dotnet]

# Backend Folder Structure

## Purpose

This file defines the recommended backend folder structure.

It follows the uploaded backend architecture: feature-based API grouping, Application services, Domain entities, Infrastructure repositories, EF Core persistence, external services, and Unit of Work.

## Solution Layout

```text
src/
├── UnifiedCommerce.API/
├── UnifiedCommerce.Application/
├── UnifiedCommerce.Domain/
└── UnifiedCommerce.Infrastructure/
```

## API Project

```text
UnifiedCommerce.API/
├── Modules/
│   ├── Auth/
│   ├── Tenants/
│   ├── Outlets/
│   ├── Products/
│   ├── Inventory/
│   ├── Sales/
│   ├── Ecommerce/
│   ├── Payments/
│   ├── Returns/
│   ├── Exchanges/
│   ├── Customers/
│   └── Reports/
├── Middlewares/
└── Program.cs
```

Each API module uses this shape:

```text
Modules/Products/
├── Controllers/ProductsController.cs
├── Requests/CreateProductRequest.cs
└── Responses/ProductResponse.cs
```

Controller rule:

```text
Request -> Application Service -> Response
```

## Application Project

```text
UnifiedCommerce.Application/
├── Modules/
│   ├── Products/
│   │   ├── ProductService.cs
│   │   ├── ProductDto.cs
│   │   ├── ProductValidator.cs
│   │   └── Interfaces/
│   │       ├── IProductService.cs
│   │       └── IProductRepository.cs
│   ├── Inventory/
│   ├── Sales/
│   ├── Ecommerce/
│   ├── Payments/
│   ├── Returns/
│   ├── Exchanges/
│   ├── Customers/
│   ├── OfflineSync/
│   └── FeatureAccess/
├── Common/
│   ├── Interfaces/
│   ├── Exceptions/
│   │   └── Validation/
└── DependencyInjection.cs
```

Do not create CQRS command/query handler folders.

## Domain Project

```text
UnifiedCommerce.Domain/
├── Modules/
│   ├── PlatformAdministration/
│   ├── Tenancy/
│   ├── IdentityAccess/
│   ├── Catalog/
│   ├── Inventory/
│   ├── Sales/
│   ├── Ecommerce/
│   ├── Payments/
│   ├── ReturnsExchanges/
│   └── Configuration/
└── Common/
    ├── BaseEntity.cs
    ├── AuditableEntity.cs
    └── DomainException.cs
```

Domain entities should use schema names such as `Product`, `ProductVariant`, `StockMovement`, `Sale`, `Payment`, `Return`, and `Exchange`.

## Infrastructure Project

```text
UnifiedCommerce.Infrastructure/
├── Persistence/
│   ├── AppDbContext.cs
│   ├── Configurations/
│   ├── Migrations/
│   └── Seed/
├── Repositories/
├── Services/
├── UnitOfWork/EfUnitOfWork.cs
└── DependencyInjection.cs
```

## Key Rules

| Concern | Location |
|---|---|
| Controllers | API |
| Requests/responses | API |
| Services/DTOs/validators | Application |
| Repository interfaces | Application |
| Entities/domain rules | Domain |
| EF Core/repositories/providers | Infrastructure |

## Repository Rule

```text
Application:    IProductRepository
Infrastructure: ProductRepository
```

## EF Core Rule

Use one configuration class per entity.

```text
ProductConfiguration.cs
SaleConfiguration.cs
PaymentConfiguration.cs
StockMovementConfiguration.cs
```

## Offline Sync Placement

```text
Application/Modules/OfflineSync/
├── OfflineSyncService.cs
├── OfflineSyncDto.cs
├── OfflineSyncValidator.cs
└── Interfaces/
```

## Related Files

- [clean-architecture-rules.md](clean-architecture-rules.md)
- [naming-conventions.md](naming-conventions.md)
- [dto-handling.md](dto-handling.md)
- [../03-data/ef-core-implementation-notes.md](../03-data/ef-core-implementation-notes.md)
