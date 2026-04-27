---
project: Unified E-POS + E-Commerce
folder: 05-backend
stack: .NET Web API, Clean Architecture, PostgreSQL, EF Core
status: draft
source: Uploaded BRD, schema design, backend architecture, frontend architecture
last_reviewed: 2026-04-26
---
title: Clean Architecture Rules
tags: [backend, clean-architecture, layers]

# Clean Architecture Rules

## Purpose

This file defines backend layer rules.

Read after [backend-overview.md](backend-overview.md). Read before adding controllers, services, repositories, validators, DTOs, or EF Core classes.

## Mandatory Rule

This backend must not use CQRS.

Do not create `Commands`, `Queries`, `Handlers`, or MediatR-style use-case handlers. Use Application Services, Repository Pattern, and Service Pattern.

## Dependency Direction

```text
API -> Application -> Domain
Infrastructure -> implements Application interfaces
```

Domain must not depend on API, Application, Infrastructure, EF Core, HTTP, or external services.

## Layer Rules

| Layer | Owns | Must not do |
|---|---|---|
| API | Controllers, requests, responses, middleware, filters | Run EF queries, apply business workflows, return EF entities |
| Application | Services, DTOs, validators, interfaces, repository contracts, Unit of Work contracts | Use DbContext directly or call provider SDKs directly |
| Domain | Entities, domain methods, domain services, pure rules | Access database, HTTP, EF Core, SMS, payments, AI providers |
| Infrastructure | DbContext, configurations, repositories, migrations, provider adapters | Own business workflow decisions or bypass validation |

## API / Presentation Layer

The API layer accepts HTTP requests, resolves authenticated context, calls Application services, and returns standardized responses.

Controllers must stay thin.

## Application Layer

The Application layer orchestrates use cases.

It validates tenant ownership, checks permissions, checks feature access, coordinates repositories, uses Unit of Work, calls domain methods, and triggers audit/payment/inventory/receipt/offline sync work through interfaces.

## Domain Layer

The Domain layer protects business invariants.

Examples:

- Stock movement quantity must be positive.
- A sale cannot complete without lines.
- A return references either a sale or order.
- Exchange starts from one return.
- Payment allocation must not exceed captured amount.

## Infrastructure Layer

Infrastructure implements Application interfaces.

It contains EF Core, PostgreSQL mappings, repository implementations, Unit of Work implementation, external provider clients, migrations, seed data, and storage adapters.

## Placement Rules

| Concern | Correct location |
|---|---|
| Controller | API |
| Request/response model | API |
| Application service | Application |
| Service interface | Application |
| Repository interface | Application |
| Validator / DTO | Application |
| Entity/domain rule | Domain |
| EF Core configuration | Infrastructure |
| Repository implementation | Infrastructure |
| External provider implementation | Infrastructure |

## Interface Rules

Use interfaces for services, repositories, Unit of Work, tenant context, current user context, feature access checker, audit writer, payment gateway, AI onboarding client, SMS/WhatsApp sender, and object storage if used.

## Transaction Rules

Use Unit of Work for multi-table workflows.

| Workflow | Transaction |
|---|---|
| Sale completion | Yes |
| Order placement | Yes |
| Payment allocation | Yes |
| Return/refund | Yes |
| Exchange completion | Yes |
| Offline transaction apply | Yes |
| Read-only list/search | Usually no |

## Tenant Rule

Application services must validate tenant ownership before changing tenant-scoped data.

Do not use client-submitted tenant ID as final authority.

## Related Files

- [backend-folder-structure.md](backend-folder-structure.md)
- [validation-rules.md](validation-rules.md)
- [dto-handling.md](dto-handling.md)
- [mapping-rules.md](mapping-rules.md)
