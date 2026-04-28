---
title: "Backend Folder Structure"
folder: "05-backend/"
document_type: "backend-guide"
status: "active"
owner: "backend-team"
last_reviewed: "2026-04-27"
tags:
  - backend
  - folder-structure
  - clean-architecture
  - dotnet
  - caching
---

# Backend Folder Structure

## Purpose

This file defines the recommended backend folder structure for the Unified E-POS + E-Commerce backend.

The backend uses .NET Web API with Clean Architecture, Service Pattern, Repository Pattern, PostgreSQL, and EF Core. CQRS is not used.

---

## Related Documents

| Document | Why to Read |
|---|---|
| [Backend Overview](./backend-overview.md) | Understand backend boundaries. |
| [Clean Architecture Rules](./clean-architecture-rules.md) | Understand layer responsibilities. |
| [Caching Strategy](./caching-strategy.md) | Understand PostgreSQL caching placement. |
| [DTO Handling](./dto-handling.md) | Understand request/DTO/response placement. |
| [Mapping Rules](./mapping-rules.md) | Understand mapping boundaries. |

---

## Recommended Structure

```text
POSSystem/
├── POS.API/
├── POS.Application/
├── POS.Domain/
└── POS.Infrastructure/
```

---

## API / Presentation Layer

```text
POS.API/
├── Modules/
│   ├── Auth/
│   │   ├── Controllers/
│   │   ├── Requests/
│   │   └── Responses/
│   ├── Products/
│   │   ├── Controllers/
│   │   ├── Requests/
│   │   └── Responses/
│   ├── Sales/
│   ├── Orders/
│   ├── Payments/
│   ├── Customers/
│   ├── Inventory/
│   ├── ReturnsExchanges/
│   └── TenantConfiguration/
├── Middlewares/
├── Filters/
└── Extensions/
```

API layer responsibilities:

- Define controllers.
- Define API request models.
- Define API response models.
- Register dependencies.
- Run middleware and filters.
- Keep controllers thin.

API layer must not:

- contain business workflow logic,
- contain EF Core queries,
- contain cache business rules,
- expose EF Core entities directly.

---

## Application Layer

```text
POS.Application/
├── Modules/
│   ├── Products/
│   │   ├── ProductService.cs
│   │   ├── ProductDto.cs
│   │   ├── ProductValidator.cs
│   │   └── Interfaces/
│   │       └── IProductService.cs
│   ├── Sales/
│   ├── Orders/
│   ├── Payments/
│   ├── Customers/
│   ├── Inventory/
│   ├── ReturnsExchanges/
│   └── TenantConfiguration/
└── Common/
    ├── Interfaces/
    │   ├── Persistence/
    │   ├── Caching/
    │   │   ├── ICacheService.cs
    │   │   ├── ICacheKeyService.cs
    │   │   └── ICacheInvalidationService.cs
    │   └── Services/
    └── Responses/
        └── ApiResponse.cs
```

Application layer responsibilities:

- Orchestrate business workflows.
- Validate application-level use cases.
- Use service and repository interfaces.
- Use cache abstractions when needed.
- Map between DTOs and domain/application models.
- Coordinate Unit of Work transactions.

Application layer must not:

- depend on EF Core implementation details,
- call external providers directly,
- contain controller-specific request models,
- depend on PostgreSQL cache implementation.

---

## Domain Layer

```text
POS.Domain/
├── Modules/
│   ├── Products/
│   ├── Sales/
│   ├── Orders/
│   ├── Payments/
│   ├── Customers/
│   ├── Inventory/
│   └── ReturnsExchanges/
└── Common/
    └── BaseEntity.cs
```

Domain layer responsibilities:

- Hold entities.
- Hold core domain rules.
- Protect invariants.
- Avoid infrastructure dependencies.

Domain layer must not:

- reference EF Core,
- reference cache services,
- reference API request/response models,
- call external services.

---

## Infrastructure Layer

```text
POS.Infrastructure/
├── Persistence/
│   ├── AppDbContext.cs
│   ├── Configurations/
│   └── Migrations/
├── Repositories/
│   ├── Products/
│   ├── Sales/
│   ├── Orders/
│   ├── Payments/
│   ├── Customers/
│   └── Inventory/
├── Caching/
│   ├── PostgresCacheService.cs
│   ├── CacheKeyService.cs
│   ├── CacheInvalidationService.cs
│   ├── CacheSerializer.cs
│   └── CacheOptions.cs
├── Services/
│   ├── PaymentGateway/
│   ├── SmsWhatsApp/
│   ├── AiOnboarding/
│   └── Storage/
└── UnitOfWork/
```

Infrastructure responsibilities:

- EF Core DbContext and configurations.
- Repository implementations.
- PostgreSQL persistence.
- PostgreSQL distributed cache implementation.
- External integrations.
- Unit of Work implementation.

---

## Feature Module Rule

Each business module should be grouped consistently across layers.

Example:

```text
ProductsController       → API
ProductService           → Application
IProductService          → Application
ProductValidator         → Application
Product                  → Domain
IProductRepository       → Application/Common/Interfaces/Persistence
ProductRepository        → Infrastructure/Repositories/Products
ProductConfiguration     → Infrastructure/Persistence/Configurations
```

---

## Caching Placement Rule

| Concern | Location |
|---|---|
| Cache interface | `POS.Application/Common/Interfaces/Caching/` |
| Cache key rules | Application interface + Infrastructure implementation |
| PostgreSQL cache implementation | `POS.Infrastructure/Caching/` |
| Cache dependency registration | `POS.API/Extensions/` |
| Cache table migration | `POS.Infrastructure/Persistence/Migrations/` |

Do not put cache logic in controllers or Domain.

---

## Checklist

- [ ] Controller is thin.
- [ ] Application service owns workflow.
- [ ] Domain owns core rules.
- [ ] Infrastructure owns DB/cache/external systems.
- [ ] DTOs are not EF Core entities.
- [ ] Repository pattern is used.
- [ ] CQRS is not introduced.
- [ ] Cache uses Application abstraction and Infrastructure implementation.
