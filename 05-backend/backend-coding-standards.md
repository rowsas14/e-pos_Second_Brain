---
title: "Backend Coding Standards"
folder: "05-backend/"
document_type: "backend-standard"
status: "active"
owner: "backend-team"
last_reviewed: "2026-04-28"
tags: [backend, coding-standards, dotnet, clean-architecture, ef-core, postgresql, no-cqrs]
---

# Backend Coding Standards

## Purpose

This file defines backend coding standards for the Unified E-POS + E-Commerce backend.

Use this before writing or refactoring backend code.

## Related Documents

| Document | Why to Read |
|---|---|
| [Backend Overview](./backend-overview.md) | Understand backend purpose and boundaries. |
| [Clean Architecture Rules](./clean-architecture-rules.md) | Understand layer responsibilities. |
| [Backend Folder Structure](./backend-folder-structure.md) | Place files correctly. |
| [Validation Rules](./validation-rules.md) | Place validation correctly. |
| [Exception Handling](./exception-handling.md) | Return safe errors. |
| [Authentication Authorization](./authentication-authorization.md) | Apply JWT and RBAC. |
| [Feature Access Handling](./feature-access-handling.md) | Enforce tenant-configured feature access. |
| [DTO Handling](./dto-handling.md) | Avoid exposing EF Core entities. |
| [Mapping Rules](./mapping-rules.md) | Map request, DTO, domain, and response safely. |
| [Caching Strategy](./caching-strategy.md) | Read when backend caching is used. |

## Core Rules

- Do not use CQRS.
- Keep controllers thin.
- Use Service Pattern and Repository Pattern.
- Use interfaces for services, repositories, infrastructure contracts, and shared abstractions.
- Application layer owns workflow orchestration.
- Domain layer owns entities and domain rules.
- Infrastructure layer owns EF Core, repositories, external integrations, cache implementation, and Unit of Work.
- API responses must not expose EF Core entities directly.
- Backend authorization is mandatory even if frontend hides the action.
- Tenant isolation must be enforced in backend code.

## Naming Standards

| Item | Naming |
|---|---|
| Controller | `ProductsController` |
| Service interface | `IProductService` |
| Service implementation | `ProductService` |
| Repository interface | `IProductRepository` |
| Repository implementation | `ProductRepository` |
| Request model | `CreateProductRequest` |
| Response model | `ProductResponse` |
| Application DTO | `ProductDto` |
| Validator | `CreateProductValidator` |
| EF configuration | `ProductConfiguration` |
| Options class | `CacheOptions` |

Rules:

- Use PascalCase for C# types.
- Use camelCase for local variables and parameters.
- Use clear business names.
- Avoid unclear abbreviations.

## Controller Standard

Controllers must:

- accept HTTP requests,
- call Application services,
- return standard responses,
- avoid business workflow logic.

Controllers must not:

- use EF Core DbContext directly,
- contain pricing, stock, return, payment, or permission logic,
- build cache keys,
- expose EF Core entities.

## Application Service Standard

Application services must:

- orchestrate feature workflow,
- check tenant context,
- check permission and feature access,
- apply validation,
- call repositories through interfaces,
- coordinate Unit of Work where needed,
- use cache interfaces where safe,
- return DTOs or service results.

Application services must not:

- depend on EF Core provider details,
- call external APIs directly,
- expose HTTP-specific concerns,
- skip tenant checks.

## Repository Standard

Repositories must:

- perform database reads/writes,
- use EF Core in Infrastructure,
- apply tenant filters for tenant-owned data,
- keep queries focused and readable.

Repositories must not decide business permissions, feature access, return approval, or payment validity.

## DTO and Response Standard

| Type | Location | Purpose |
|---|---|---|
| Request | API layer | HTTP input. |
| Response | API layer | HTTP output. |
| DTO | Application layer | Use-case data transfer. |
| Entity | Domain/Infrastructure persistence | Business/persistence model. |

Rules:

- Do not return EF Core entities directly.
- Do not bind API requests directly to EF entities.
- Do not expose internal columns unnecessarily.

## Validation Standard

| Validation Type | Location |
|---|---|
| Required fields / input shape | API or Application validator |
| Tenant ownership | Application + repository/database where possible |
| Permission / feature access | Application/backend authorization |
| Domain invariant | Domain entity/service |
| Workflow validation | Application service |
| External provider response | Infrastructure service + Application handling |

Always validate tenant ownership before reading or mutating tenant-scoped data.

## EF Core Standard

EF Core code must:

- live in Infrastructure,
- use configurations for entity mapping,
- define indexes and constraints clearly,
- use correct decimal precision for money,
- respect tenant-scoped uniqueness,
- use transactions where writes span multiple tables.

Avoid large unbounded queries, N+1 query patterns, and undocumented schema changes.

## Transaction and Unit of Work Standard

Use transaction/Unit of Work when a workflow affects multiple records.

Required for:

- sales,
- payments,
- stock movements,
- returns,
- exchanges,
- offline sync processing,
- discount approval,
- feature configuration changes.

## Tenant Isolation Standard

Every tenant-scoped operation must verify:

- authenticated tenant,
- target record tenant,
- outlet tenant where applicable,
- customer tenant where applicable,
- role/permission tenant,
- feature configuration tenant,
- cache key tenant if caching is used.

Never trust tenant id from request body for normal tenant users.

## Authorization and Feature Access Standard

Protected actions must check:

1. JWT authentication.
2. Tenant context.
3. Role permission.
4. Feature capability.
5. Tenant-side feature configuration.
6. Outlet/channel/user scope if applicable.

Default roles are only starting templates. Final access is tenant/customer configurable.

## Caching Standard

If backend caching is used:

- read [Caching Strategy](./caching-strategy.md),
- use Application cache interfaces,
- keep PostgreSQL cache implementation in Infrastructure,
- include tenant context in cache keys,
- define invalidation after writes,
- do not cache final stock/payment/offline sync decisions.

Do not create business cache tables like `product_cache` or `price_cache`.

## Audit and Logging Standard

Audit sensitive actions:

- discount approval or override,
- refund,
- return/exchange exception,
- stock adjustment,
- offline sync conflict resolution,
- feature configuration change,
- role/permission change,
- AI onboarding correction or deduplication decision.

## Backend Code Review Checklist

- [ ] No CQRS pattern introduced.
- [ ] Controller is thin.
- [ ] Application service owns workflow.
- [ ] Domain stays pure.
- [ ] Infrastructure owns EF Core/cache/external integrations.
- [ ] Tenant isolation is enforced.
- [ ] Permission and feature access are enforced.
- [ ] DTOs and mappings are safe.
- [ ] EF Core entities are not returned directly.
- [ ] Transactions are used where needed.
- [ ] Audit logging is added for sensitive actions.
- [ ] Cache rules are followed if cache is used.
- [ ] No unrelated module was changed.
