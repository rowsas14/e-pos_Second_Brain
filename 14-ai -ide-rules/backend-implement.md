---
title: "AI IDE Backend Feature Implementation Guide"
folder: "16-ai-ide/"
document_type: "ai-ide-implementation-guide"
status: "active"
owner: "product-engineering"
last_reviewed: "2026-04-28"
tags:
  - ai-ide
  - backend
  - implementation
  - clean-architecture
  - dotnet
  - ef-core
  - unified-commerce
---

# AI IDE Backend Feature Implementation Guide

## Purpose

Use this file when a feature documentation folder already exists and the next task is to implement the backend part of that feature.

This guide tells the AI IDE which 2nd Brain files to read before backend implementation and how to apply the project rules.

Do not use this file to write new feature documentation. For feature documentation, use [AI IDE New Feature Documentation Rules](./ai-ide-new-feature-documentation-rules-with-links.md).

---

## Backend Stack

| Area | Stack / Rule |
|---|---|
| API | .NET Web API |
| Architecture | Clean Architecture |
| Pattern | Service Pattern + Repository Pattern |
| ORM | Entity Framework Core |
| Database | PostgreSQL |
| CQRS | Not allowed |
| Controllers | Thin controllers only |
| Business workflow | Application layer services |
| Domain rules | Domain layer |
| Data access | Infrastructure repositories |
| External integrations | Infrastructure services |

---

## Non-Negotiable Backend Rules

- Do not use CQRS.
- Keep controllers thin.
- Use Service Pattern and Repository Pattern.
- Use interfaces for services, repositories, infrastructure contracts, and shared abstractions.
- Application layer handles workflow orchestration.
- Domain layer holds entities and domain rules.
- Infrastructure layer handles EF Core, repositories, external services, and Unit of Work.
- Never expose EF Core entities directly as API responses.
- Tenant isolation must be enforced in backend logic.
- Backend authorization is mandatory even if frontend hides a button.
- Feature access must be checked using tenant-specific configuration.
- Audit sensitive actions.

---

---
---

## Missing Feature Documentation and User Flow Rule

Before implementing any backend feature, the AI IDE must check whether the related module feature documentation exists.

read this : 

Required feature folder:

```text
07-modules/[module-name]/features/[feature-name]/
├── feature-spec.md
└── feature-history.md
```

If the module folder or feature folder does not exist:

1. Create the required folder path.
2. Copy [feature-spec-template.md](../12-templates/feature-spec-template.md) into `feature-spec.md`.
3. Copy [feature-history-template.md](../12-templates/feature-history-template.md) into `feature-history.md`.
4. Read the minimum project documents, the related entity file, API rules, backend rules, and relevant architecture files.
5. Fill the feature documentation with confirmed scope only.
6. Do not invent requirements.
7. Add unclear decisions to `Open Questions`.
8. Start backend implementation only after `feature-spec.md` and `feature-history.md` exist.

### User Flow Check

A user-flow file is required only when the backend feature affects a real workflow.

Examples:

- POS sale flow,
- payment flow,
- return flow,
- exchange flow,
- discount approval flow,
- till session flow,
- offline billing/sync flow,
- AI onboarding workflow,
- tenant/admin configuration workflow.

If the related user-flow file is missing and the feature clearly affects a workflow:

1. Create the correct folder under `08-user-flows/[actor-or-area]/`.
2. Create the required user-flow `.md` file.
3. Follow the existing user-flow template and 2nd Brain documentation rules.
4. Read the relevant product, architecture, data, API, backend, and frontend files before writing it.
5. Then continue backend implementation.

If the feature is backend-only, reference-data-only, cache-only, or technical-only, do not create a user-flow file unless the user asks.

### Backend Implementation Start Rule

```text
Do not implement backend code until:
- feature-spec.md exists,
- feature-history.md exists,
- related user-flow exists if the feature affects a workflow,
- related entity/API/backend docs have been read.
```

## Coding Standard Rule

Before writing or changing backend code, read:

- [Backend Coding Standards](../05-backend/backend-coding-standards.md)

Backend implementation must follow the backend coding standard before any code is generated or refactored.

Rules:

- Do not use CQRS.
- Keep controllers thin.
- Keep business workflow in Application services.
- Keep Domain pure.
- Keep EF Core, repositories, external services, PostgreSQL cache, and Unit of Work in Infrastructure.
- Do not expose EF Core entities directly through API responses.
- Enforce tenant isolation, RBAC, and feature access in backend.
- Follow DTO, mapping, validation, exception, transaction, audit, and caching standards.

If existing backend code does not follow the coding standard, refactor only the affected area before continuing implementation.

## Files to Read Once Per Backend Implementation Session

If this is a new AI IDE session, read these files first.

| File | Why to Read |
|---|---|
| [00-start-here/README.md](../00-start-here/README.md) | Understand the documentation structure. |
| [00-start-here/documentation-rules.md](../00-start-here/documentation-rules.md) | Follow 2nd Brain documentation rules if updating docs. |
| [01-product/project-scope.md](../01-product/project-scope.md) | Confirm the feature is within approved system scope. |
| [02-architecture/system-overview.md](../02-architecture/system-overview.md) | Understand the whole platform. |
| [02-architecture/tenancy-model.md](../02-architecture/tenancy-model.md) | Understand tenant isolation rules. |
| [02-architecture/role-permission-capability-model.md](../02-architecture/role-permission-capability-model.md) | Understand configurable role and feature access. |
| [05-backend/backend-overview.md](../05-backend/backend-overview.md) | Understand backend purpose and boundaries. |
| [05-backend/clean-architecture-rules.md](../05-backend/clean-architecture-rules.md) | Understand allowed layer responsibilities. |
| [05-backend/backend-folder-structure.md](../05-backend/backend-folder-structure.md) | Understand where backend files belong. |

If these files were already read in the same session, do not read them again unless the task is unclear.

---

## Files to Read for Every Feature Backend Implementation

For any feature implementation, read these files.

| File | Required? | Why to Read |
|---|---:|---|
| `07-modules/[module]/features/[feature]/feature-spec.md` | Yes | Main source for the feature behaviour. |
| `07-modules/[module]/features/[feature]/feature-history.md` | Yes | Check previous bugs, changes, and notes. |
| [04-api/api-overview.md](../04-api/api-overview.md) | Yes | Understand API boundaries. |
| [04-api/endpoint-design.md](../04-api/endpoint-design.md) | Yes | Follow endpoint naming and API versioning rules. |
| [04-api/request-response-standard.md](../04-api/request-response-standard.md) | Yes | Follow request/response shape. |
| [04-api/error-contract.md](../04-api/error-contract.md) | Yes | Return consistent errors. |
| [04-api/auth-and-authorization.md](../04-api/auth-and-authorization.md) | Yes | Apply JWT and RBAC rules. |
| [04-api/tenant-context-api-rules.md](../04-api/tenant-context-api-rules.md) | Yes | Resolve tenant context safely. |
| [04-api/feature-access-api-rules.md](../04-api/feature-access-api-rules.md) | Yes | Apply feature access checks. |
| [05-backend/validation-rules.md](../05-backend/validation-rules.md) | Yes | Place validation in the right layer. |
| [05-backend/exception-handling.md](../05-backend/exception-handling.md) | Yes | Use global exception handling. |
| [05-backend/dto-handling.md](../05-backend/dto-handling.md) | Yes | Create request, response, and application DTOs correctly. |
| [05-backend/mapping-rules.md](../05-backend/mapping-rules.md) | Yes | Map request → DTO → domain/entity → response safely. |
| [05-backend/naming-conventions.md](../05-backend/naming-conventions.md) | Yes | Name files/classes consistently. |
| [05-backend/backend-implementation-checklist.md](../05-backend/backend-implementation-checklist.md) | Yes | Final backend implementation checklist. |

---

## Conditional Backend Files to Read

Read these only when the feature touches that area.

| Feature Impact | File to Read |
|---|---|
| Database / EF Core mapping | [03-data/ef-core-implementation-notes.md](../03-data/ef-core-implementation-notes.md) |
| Migration required | [03-data/migration-strategy.md](../03-data/migration-strategy.md) |
| Indexing or search performance | [03-data/indexing-strategy.md](../03-data/indexing-strategy.md) |
| Tenant consistency | [03-data/tenant-consistency-rules.md](../03-data/tenant-consistency-rules.md) |
| Reference / enum data | [03-data/enum-and-reference-data-policy.md](../03-data/enum-and-reference-data-policy.md) |
| Seed data | [03-data/seed-data-strategy.md](../03-data/seed-data-strategy.md) |
| Offline POS sync | [05-backend/offline-sync-backend-rules.md](../05-backend/offline-sync-backend-rules.md) |
| Idempotent operation | [04-api/idempotency-rules.md](../04-api/idempotency-rules.md) |
| Concurrent updates | [04-api/concurrency-rules.md](../04-api/concurrency-rules.md) |
| Pagination / search / sorting | [04-api/pagination-filtering-sorting.md](../04-api/pagination-filtering-sorting.md) |

---

## Entity Files to Read by Feature Area

Read only the entity files affected by the feature.

| Feature Area | Entity Reference |
|---|---|
| Platform administration | [platform-admin-entities.md](../03-data/entities/platform-admin-entities.md) |
| Tenant / outlet | [tenant-outlet-entities.md](../03-data/entities/tenant-outlet-entities.md) |
| Identity / access | [identity-access-entities.md](../03-data/entities/identity-access-entities.md) |
| Catalog / product | [product-catalog-entities.md](../03-data/entities/product-catalog-entities.md) |
| Inventory / stock | [inventory-entities.md](../03-data/entities/inventory-entities.md) |
| Customer | [customer-entities.md](../03-data/entities/customer-entities.md) |
| POS sales | [pos-sales-entities.md](../03-data/entities/pos-sales-entities.md) |
| E-Commerce | [ecommerce-entities.md](../03-data/entities/ecommerce-entities.md) |
| Discounts / coupons | [discounts-coupons-entities.md](../03-data/entities/discounts-coupons-entities.md) |
| Payments / refunds | [payments-entities.md](../03-data/entities/payments-entities.md) |
| Returns / exchanges | [returns-exchanges-entities.md](../03-data/entities/returns-exchanges-entities.md) |
| Logistics / delivery | [logistics-entities.md](../03-data/entities/logistics-entities.md) |
| Tax / receipt / audit / config | [tax-receipt-audit-configuration-entities.md](../03-data/entities/tax-receipt-audit-configuration-entities.md) |

Example:

```text
Feature: Product Image Upload
Read:
- feature-spec.md
- feature-history.md
- product-catalog-entities.md
- API docs
- backend DTO/mapping/validation docs
```

---

## Backend Implementation Flow

Follow this order.

1. Read the feature spec.
2. Read the feature history.
3. Identify affected module and schema entities.
4. Read the relevant entity reference file.
5. Identify required API endpoints from the feature spec.
6. Create or update API request/response models.
7. Create or update Application DTOs.
8. Create or update validators.
9. Create or update service interface.
10. Create or update Application service.
11. Create or update repository interface if needed.
12. Create or update Infrastructure repository implementation.
13. Create or update EF Core configuration if schema mapping changes.
14. Add migration only if schema changes are required.
15. Add tenant, permission, feature access, and business validation.
16. Add transaction / Unit of Work boundary where needed.
17. Add audit logging where the feature touches sensitive actions.
18. Add idempotency where required.
19. Return API responses using the standard response/error contract.
20. Update feature history only if bug fix or behaviour change is made.

---

## Clean Architecture Placement

| Concern | Correct Location |
|---|---|
| Controllers | API / Presentation |
| API request models | API / Presentation |
| API response models | API / Presentation |
| Application DTOs | Application |
| Validators | Application |
| Service interfaces | Application |
| Business workflow services | Application |
| Repository interfaces | Application or shared contracts area, based on backend docs |
| Domain entities | Domain |
| Domain rules | Domain |
| EF Core DbContext | Infrastructure / Persistence |
| EF Core configurations | Infrastructure / Persistence / Configurations |
| Repository implementations | Infrastructure / Repositories |
| External services | Infrastructure / Services |
| Unit of Work | Infrastructure / UnitOfWork |
| Global exception middleware | API / Presentation / Middlewares |

---

## Backend Validation Rules

Always check:

- Tenant ownership.
- Staff user belongs to the active tenant.
- Platform Admin and tenant users are not mixed.
- Feature capability is enabled for the tenant.
- Role/permission allows the action.
- Variant exists and belongs to the tenant where applicable.
- Product is sellable through the intended channel where applicable.
- Stock movement rules are valid where inventory is affected.
- Payment allocation does not exceed captured amount.
- Return/exchange links to valid original sale/order line.
- Offline sync payload is idempotent and safe to replay.

---

## Offline Backend Rules

If the feature affects offline POS, read:

- [offline-sync-backend-rules.md](../05-backend/offline-sync-backend-rules.md)
- [offline-sync-data-model.md](../03-data/offline-sync-data-model.md)
- [idempotency-rules.md](../04-api/idempotency-rules.md)

Backend must:

- Accept queued offline transaction submissions.
- Validate tenant, outlet, till session, user, and feature access again.
- Preserve transaction ordering where required.
- Use idempotency keys to avoid duplicate processing.
- Detect conflicts.
- Flag critical conflicts for manager review.
- Write audit logs for sync attempts and conflict resolution.

---

## Backend Do Not Do

Do not:

- Use CQRS.
- Put business workflow inside controllers.
- Put EF Core queries inside controllers.
- Put external integration code in Application or Domain.
- Return EF Core entities directly.
- Trust frontend authorization.
- Skip tenant checks because the UI already filtered data.
- Create global roles that bypass tenant configuration.
- Treat returns/exchanges as negative sales.
- Store negative stock movement quantities when schema says positive quantity with movement type.
- Add new schema tables unless the feature spec and source documents require it.

---

## Backend Completion Checklist

Before marking backend implementation ready:

- [ ] Feature spec was read.
- [ ] Feature history was checked.
- [ ] Correct entity reference file was read.
- [ ] API endpoints follow endpoint design rules.
- [ ] Request and response models are not EF entities.
- [ ] Application DTOs are mapped safely.
- [ ] Validators are placed correctly.
- [ ] Service interface exists where needed.
- [ ] Service implementation holds workflow orchestration.
- [ ] Repository interface and implementation are placed correctly.
- [ ] EF Core changes follow schema and migration rules.
- [ ] Tenant isolation is enforced.
- [ ] Permission and feature access are enforced.
- [ ] Sensitive actions are audit-visible.
- [ ] Idempotency is handled where required.
- [ ] Exceptions use the standard error contract.
- [ ] Controllers remain thin.
- [ ] No CQRS pattern was introduced.
