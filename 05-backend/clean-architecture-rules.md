---
title: "Clean Architecture Rules"
folder: "05-backend/"
document_type: "backend-guide"
status: "active"
owner: "backend-team"
last_reviewed: "2026-04-27"
tags:
  - backend
  - clean-architecture
  - dotnet
  - no-cqrs
  - caching
---

# Clean Architecture Rules

## Purpose

This file defines backend layer rules for the Unified E-POS + E-Commerce platform.

The backend uses .NET Web API with Clean Architecture, Service Pattern, Repository Pattern, PostgreSQL, and EF Core. CQRS is not used.

---

## Related Documents

| Document | Why to Read |
|---|---|
| [Backend Overview](./backend-overview.md) | Understand backend boundaries. |
| [Backend Folder Structure](./backend-folder-structure.md) | Understand file placement. |
| [Caching Strategy](./caching-strategy.md) | Understand cache layer placement. |
| [Validation Rules](./validation-rules.md) | Understand validation placement. |
| [DTO Handling](./dto-handling.md) | Understand DTO boundaries. |

---

## No CQRS Rule

This project must not use CQRS.

Do not create:

```text
Commands/
Queries/
Handlers/
MediatR request handlers
```

Use:

```text
Controller → Application Service → Repository → EF Core
```

---

## API / Presentation Layer

Allowed:

- Controllers.
- Request models.
- Response models.
- Middlewares.
- Filters.
- Dependency registration.

Not allowed:

- Business workflow logic.
- EF Core queries.
- Direct external provider calls.
- Direct cache provider calls.
- Returning EF Core entities.

---

## Application Layer

Allowed:

- Service interfaces.
- Service implementations.
- Application DTOs.
- Validators.
- Workflow orchestration.
- Repository interface usage.
- Cache interface usage.
- Transaction coordination through Unit of Work abstraction.

Not allowed:

- EF Core DbContext usage.
- Provider-specific PostgreSQL cache logic.
- HTTP-specific response handling.
- External API implementation details.

---

## Domain Layer

Allowed:

- Domain entities.
- Value objects.
- Domain rules.
- Pure domain services where needed.
- Business invariants.

Not allowed:

- EF Core dependency.
- API dependency.
- Cache dependency.
- External service dependency.
- Infrastructure dependency.

---

## Infrastructure Layer

Allowed:

- EF Core DbContext.
- EF Core configurations.
- Repository implementations.
- PostgreSQL distributed cache implementation.
- External payment/SMS/AI/storage integrations.
- Unit of Work implementation.

Not allowed:

- Controller logic.
- UI-specific behavior.
- Business workflow ownership.

---

## Caching Rule

Caching must follow the same architecture boundary.

| Layer | Caching Responsibility |
|---|---|
| API | Register cache services only. |
| Application | Use cache interfaces and decide cache usage. |
| Domain | No cache dependency. |
| Infrastructure | Implement PostgreSQL distributed cache. |

Cache must not bypass:

- tenant isolation,
- permission checks,
- feature access checks,
- final stock validation,
- payment correctness,
- offline sync validation.

---

## Repository Rule

Repositories should handle persistence access only.

They should not own business decisions such as:

- whether a cashier can apply a discount,
- whether a feature is enabled,
- whether a return is allowed,
- whether payment allocation is valid.

Those decisions belong in Application services and Domain rules.

---

## Service Rule

Application services own the feature workflow.

Example:

```text
ProductService
  ↓ validates tenant and feature access
  ↓ checks cache if useful
  ↓ calls ProductRepository
  ↓ maps result to DTO
  ↓ invalidates cache after write
```

---

## Checklist

- [ ] No CQRS pattern was introduced.
- [ ] Controllers are thin.
- [ ] Application services own workflow.
- [ ] Domain stays pure.
- [ ] Infrastructure owns EF Core, cache, and external integrations.
- [ ] Cache uses Application interfaces.
- [ ] Tenant isolation is enforced.
- [ ] Feature access is enforced in backend.
