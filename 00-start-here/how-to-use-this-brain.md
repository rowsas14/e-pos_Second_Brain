---
title: How to Use This 2nd Brain
folder: 00-start-here
owner: Product / Architecture
status: active
last_reviewed: 2026-04-25
tags:
  - guide
  - documentation-workflow
  - ai-assistant
  - implementation
---

# How to Use This 2nd Brain

## Purpose

This file explains how to use the documentation before design, development, QA, or AI-assisted implementation.
It keeps the project aligned with the uploaded BRD, schema design, backend architecture, and frontend architecture.

## Main Rule

Do not implement from memory.
Before changing code or writing a new feature document, read the relevant product, architecture, data, API, backend, frontend, module, and user-flow documents.

## Who Should Use This

| User | How to use it |
|---|---|
| Product owner | Confirm scope, Phase 1 boundaries, and module behavior |
| Solution architect | Validate tenancy, system boundaries, and cross-module design |
| Backend developer | Follow Clean Architecture, tenant rules, API contracts, and data rules |
| Frontend developer | Follow POS UX rules, routing, state, API usage, and theme rules |
| QA engineer | Read feature specs and user flows before test case design |
| AI coding assistant | Read required docs first, then implement only within the documented scope |

## First-Time Reading Flow

```text
README.md
   ↓
how-to-use-this-brain.md
   ↓
documentation-rules.md
   ↓
folder-structure-guide.md
   ↓
01-product/ + 02-architecture/
   ↓
03-data/ + 04-api/
   ↓
05-backend/ or 06-frontend/
   ↓
07-modules/ + 08-user-flows/
```

## Read Before Implementation

Use this table before starting any feature.

| Work type | Must read first |
|---|---|
| New backend feature | Module `feature-spec.md`, [../05-backend/backend-overview.md](../05-backend/backend-overview.md), [../04-api/api-overview.md](../04-api/api-overview.md), [../03-data/tenant-consistency-rules.md](../03-data/tenant-consistency-rules.md) |
| New frontend feature | Module `feature-spec.md`, [../06-frontend/frontend-overview.md](../06-frontend/frontend-overview.md), related user flow under [../08-user-flows/](../08-user-flows/) |
| Database change | [../03-data/database-overview.md](../03-data/database-overview.md), [../03-data/schema-principles.md](../03-data/schema-principles.md), [../03-data/tenant-consistency-rules.md](../03-data/tenant-consistency-rules.md) |
| Role or permission change | [../02-architecture/role-permission-capability-model.md](../02-architecture/role-permission-capability-model.md), identity-access module specs |
| POS cashier change | [../06-frontend/pos-ui-principles.md](../06-frontend/pos-ui-principles.md), [../06-frontend/cashier-speed-rules.md](../06-frontend/cashier-speed-rules.md), related cashier flow |
| Offline POS change | Offline user flow, sales POS specs, frontend offline rules, backend sync rules when available |
| AI onboarding change | AI onboarding module specs, catalog specs, data rules, audit rules |
| Return or exchange change | Returns/exchanges module specs, payment allocation rules, inventory movement rules |

## How to Use Module Documents

Each feature should be documented close to the module that owns the behavior.
A feature folder normally contains:

```text
feature-spec.md       Current implementation-facing behavior
feature-history.md    Important changes, decisions, and evolution
```

The `feature-spec.md` should answer:

1. What problem does this feature solve?
2. Who can use it?
3. What data does it read and write?
4. What permissions are required?
5. What validation and business rules apply?
6. What backend, frontend, API, and database areas are affected?
7. What user flow should QA test?

## AI Coding Assistant Workflow

When asking an AI IDE or coding assistant to implement a feature, include this instruction pattern:

```text
Read the 2nd Brain documents first.
Start with 00-start-here/README.md and documentation-rules.md.
Then read the relevant module feature-spec.md, related user flow, data rules, API rules, backend rules, and frontend rules.
Implement only the requested feature.
Do not modify unrelated modules.
Preserve tenant isolation, configurable role permissions, and platform-admin/tenant-user separation.
```

## Documentation Update Workflow

When a feature changes, update documentation in this order:

1. Update the feature's `feature-spec.md` if behavior changed.
2. Update the feature's `feature-history.md` if the change is important.
3. Update related data/API/backend/frontend docs only if the rule changed globally.
4. Update user flows only if the user journey changed.
5. Do not update unrelated modules.

## What Not to Do

- Do not create new modules that are not in the BRD or schema.
- Do not describe Phase 2 AI vision features as Phase 1 delivery.
- Do not merge platform admin users with tenant staff users.
- Do not make customer identity global across tenants.
- Do not hard-code default role permissions as permanent behavior.
- Do not model returns or exchanges as ordinary negative sales.
- Do not bypass offline queue, sync, and conflict documentation for POS billing.

## Practical Example: POS Checkout Change

Before changing POS checkout, read:

1. [../07-modules/sales-pos/features/pos-checkout/feature-spec.md](../07-modules/sales-pos/features/pos-checkout/feature-spec.md)
2. [../08-user-flows/cashier/scan-add-pay.md](../08-user-flows/cashier/scan-add-pay.md)
3. [../06-frontend/pos-ui-principles.md](../06-frontend/pos-ui-principles.md)
4. [../06-frontend/cashier-speed-rules.md](../06-frontend/cashier-speed-rules.md)
5. [../03-data/e-pos-entities-reference.md](../03-data/e-pos-entities-reference.md)
6. [../04-api/request-response-standard.md](../04-api/request-response-standard.md)
7. [../05-backend/application-layer-rules.md](../05-backend/application-layer-rules.md)

Then implement only the checkout behavior requested.

## Practical Example: Product Photo Upload Change

Before changing product photo upload, read:

1. Catalog product image feature spec
2. [../03-data/shared-entities-reference.md](../03-data/shared-entities-reference.md)
3. [../06-frontend/frontend-module-map.md](../06-frontend/frontend-module-map.md)
4. [../05-backend/backend-folder-structure.md](../05-backend/backend-folder-structure.md)
5. [../04-api/endpoint-design-rules.md](../04-api/endpoint-design-rules.md)

Product media belongs to catalog and must stay tenant-scoped.

## Next File

Read [documentation-rules.md](./documentation-rules.md) before creating or editing any Markdown file in this 2nd Brain.
