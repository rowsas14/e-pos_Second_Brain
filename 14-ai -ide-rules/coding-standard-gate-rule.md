---
title: "AI IDE Coding Standard Gate Rule"
folder: "16-ai-ide/"
document_type: "ai-ide-coding-rule"
status: "active"
owner: "product-engineering"
last_reviewed: "2026-04-28"
tags: [ai-ide, coding-standards, backend, frontend, gate-rule, unified-commerce]
---

# AI IDE Coding Standard Gate Rule

## Purpose

This file tells the AI IDE what coding standard files must be read before writing or changing code.

The goal is to keep AI-generated code consistent with the Unified E-POS + E-Commerce architecture and 2nd Brain rules.

## Main Rule

Before writing code, read the correct coding standards.

| Task Type | Must Read |
|---|---|
| Backend implementation | [Backend Coding Standards](../05-backend/backend-coding-standards.md) |
| Frontend implementation | [Frontend Coding Standards](../06-frontend/frontend-coding-standards.md) |
| Frontend page implementation | [Frontend Page UI UX Gate Rule](./frontend-page-ui-ux-gate-rule.md) |
| Backend feature implementation | [Backend Implementation Documentation Gate Rule](./backend-implementation-documentation-gate-rule.md) |
| Frontend feature implementation | [Frontend Implementation Documentation Gate Rule](./frontend-implementation-documentation-gate-rule.md) |

## Before Coding Checklist

The AI IDE must confirm:

- [ ] Feature spec exists.
- [ ] Feature history exists.
- [ ] Related user-flow was checked if workflow is affected.
- [ ] Correct backend or frontend implementation gate rule was read.
- [ ] Correct coding standard file was read.
- [ ] Related API/data/frontend/backend docs were read only as needed.
- [ ] No unrelated module is being modified.

## Backend Coding Gate

Before backend code:

1. Read [Backend Implementation Documentation Gate Rule](./backend-implementation-documentation-gate-rule.md).
2. Read [Backend Coding Standards](../05-backend/backend-coding-standards.md).
3. Read the related `feature-spec.md`.
4. Read the related `feature-history.md`.
5. Read related entity/API/backend docs.

Backend must follow:

- Clean Architecture,
- Service Pattern,
- Repository Pattern,
- no CQRS,
- thin controllers,
- tenant isolation,
- configurable feature access,
- safe DTO/mapping rules.

## Frontend Coding Gate

Before frontend code:

1. Read [Frontend Implementation Documentation Gate Rule](./frontend-implementation-documentation-gate-rule.md).
2. Read [Frontend Coding Standards](../06-frontend/frontend-coding-standards.md).
3. Read the related `feature-spec.md`.
4. Read the related `feature-history.md`.
5. Read related API/frontend/user-flow docs.

Frontend must follow:

- React with TypeScript,
- Tailwind CSS,
- TanStack Query for server state,
- Zustand for local workflow state,
- IndexedDB/offline layer for offline POS data,
- backend authorization as final authority.

## Frontend Page UI Gate

Before implementing or changing a frontend page:

1. Read [Frontend Page UI UX Gate Rule](./frontend-page-ui-ux-gate-rule.md).
2. Check whether the page is consistent, modern, readable, and usable by non-technical users.
3. If the page violates the guide, refactor the affected UI before continuing feature implementation.

This is especially important for:

- POS cashier pages,
- payment pages,
- return/exchange pages,
- admin forms,
- manager approval screens,
- tenant configuration screens.

## Refactor Rule

If existing code violates coding standards:

- Refactor only the affected area.
- Do not redesign unrelated modules.
- Do not change behaviour unless the feature spec or bug fix requires it.
- Preserve tenant, permission, feature access, and offline rules.

## Do Not Do

The AI IDE must not:

- write backend code without reading backend standards,
- write frontend code without reading frontend standards,
- implement pages without UI/UX gate rule,
- use CQRS,
- put backend business logic in controllers,
- expose EF Core entities directly,
- store server state in Zustand,
- use frontend hiding as authorization,
- ignore tenant isolation,
- add unrelated files or modules,
- invent behaviour not in feature spec.

## Final Gate Checklist

Before finishing any coding task:

- [ ] Correct coding standard was followed.
- [ ] Feature spec was followed.
- [ ] Feature history was checked.
- [ ] Architecture boundaries were respected.
- [ ] Tenant isolation was preserved.
- [ ] Feature access rules were preserved.
- [ ] No unrelated module was changed.
- [ ] Feature history was updated if behaviour changed or bug was fixed.
