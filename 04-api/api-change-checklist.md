---
title: API Change Checklist
folder: 04-api
status: draft
owner: architecture
last_reviewed: 2026-04-25
tags: [api, checklist, implementation, review]
---

# API Change Checklist

## Purpose

Use this checklist before creating, changing, or removing any API endpoint.
It keeps implementation aligned with the BRD, schema, backend Clean Architecture, frontend feature architecture, and tenant isolation rules.

Read before this file:

- [api-overview.md](api-overview.md)
- [endpoint-design.md](endpoint-design.md)
- [tenant-context-api-rules.md](tenant-context-api-rules.md)
- [feature-access-api-rules.md](feature-access-api-rules.md)

## 1. Scope Check

- [ ] Is the endpoint required by the uploaded BRD/scope?
- [ ] Is it part of Platform Admin, Tenant Admin, POS, E-Commerce, backoffice, reporting, sync, or onboarding?
- [ ] Is it Phase 1 or Phase 2?
- [ ] Does it avoid unrelated modules or invented requirements?

## 2. Route Check

- [ ] Route follows [endpoint-design.md](endpoint-design.md).
- [ ] Route uses `/api/v1/...`.
- [ ] API versioning is not documented separately.
- [ ] Resource names are clear and plural where appropriate.
- [ ] Action route is used only for real business commands.

## 3. Tenant and Identity Check

- [ ] Tenant context is resolved server-side.
- [ ] Platform admin and tenant staff are separated.
- [ ] Staff user belongs to the tenant.
- [ ] Customer record belongs to the tenant.
- [ ] Resource IDs are validated against tenant ownership.
- [ ] Cross-tenant existence is not leaked through errors.

## 4. Authorization and Feature Check

- [ ] JWT authentication is required where needed.
- [ ] RBAC permission is checked.
- [ ] Tenant/outlet role scope is checked where applicable.
- [ ] Feature access is checked.
- [ ] Default role assumptions are not hard-coded.
- [ ] Feature configuration changes are audited.

## 5. Data Model Check

- [ ] Endpoint maps to the uploaded schema entities.
- [ ] Product selling operations use `variantId`.
- [ ] Stock operations use stock movement ledger rules.
- [ ] Inventory balance is treated as projection.
- [ ] Returns/exchanges are separate documents.
- [ ] Payments validate direction, purpose, status, and allocation.
- [ ] Same-tenant relationships are validated.

## 6. Request and Response Check

- [ ] Request DTO is explicit and not a database entity.
- [ ] Response follows [request-response-standard.md](request-response-standard.md).
- [ ] Errors follow [error-contract.md](error-contract.md).
- [ ] Frontend can use the response with TanStack Query/Zustand patterns.
- [ ] Sensitive/internal fields are not exposed.

## 7. Idempotency and Concurrency Check

- [ ] Idempotency is used for payment/order/sale/offline/import/return/exchange commands where required.
- [ ] Duplicate retry behavior is defined.
- [ ] Concurrency risks are handled.
- [ ] Offline sync conflict behavior is defined where relevant.
- [ ] Database uniqueness rules are considered.

## 8. Audit and Reporting Check

- [ ] Sensitive action is audit-visible.
- [ ] Report-impacting data is written consistently.
- [ ] Offline sync outcomes are traceable where relevant.
- [ ] Import/deduplication decisions are traceable where relevant.

## 9. Clean Architecture Check

- [ ] Controller remains thin.
- [ ] Application layer owns workflow orchestration.
- [ ] Domain layer holds pure business rules where applicable.
- [ ] Infrastructure handles EF Core, database, and external integrations.
- [ ] No EF Core query logic is placed directly in controllers.

## 10. Frontend Integration Check

- [ ] React feature folder has a clear API client location.
- [ ] Query keys include tenant/outlet/filter context where needed.
- [ ] POS endpoints support fast cashier workflow.
- [ ] Errors are usable by non-technical cashiers/admin users.
- [ ] Offline POS flows have clear sync states.

## Final Approval

Before implementation, confirm:

```text
This endpoint is source-aligned, tenant-safe, permission-safe, feature-aware, idempotent where needed, and usable by the frontend feature that calls it.
```
