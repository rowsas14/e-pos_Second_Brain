---
title: "AI IDE New Feature Documentation Rules"
folder: "16-ai-ide/"
document_type: "ai-ide-instruction"
status: "active"
owner: "product-engineering"
last_reviewed: "2026-04-26"
tags:
  - ai-ide
  - feature-documentation
  - feature-spec
  - feature-history
  - second-brain
  - unified-commerce
  - e-pos
  - ecommerce
  - multi-tenant
---

# AI IDE New Feature Documentation Rules

## Purpose

This file tells an AI IDE assistant what to read and what templates to copy when creating documentation for any new feature in the Unified E-POS + E-Commerce 2nd Brain.

Use this file only for feature documentation tasks.

Do not use this file for backend implementation, frontend implementation, database migration, QA test writing, or deployment work.

---

## Project Context

The system is a Unified E-POS + E-Commerce multi-tenant SaaS platform.

| Area | Stack |
|---|---|
| Backend | .NET Web API with Clean Architecture |
| Backend Pattern | Service Pattern + Repository Pattern |
| Frontend | React with TypeScript |
| Styling | Tailwind CSS |
| Server State | TanStack Query |
| Client State | Zustand |
| Database | PostgreSQL |
| ORM | Entity Framework Core |
| Documentation | Obsidian / GitHub Markdown 2nd Brain |

---

## Non-Negotiable System Rules

The AI IDE must remember these rules before writing any feature documentation:

- Tenant isolation is mandatory.
- Platform Admin and tenant users must be separated.
- Staff users are tenant-bound.
- Customer records are tenant-specific.
- Feature access is assigned by Platform Admin and configured inside tenant scope.
- Default roles may have default rights, but permissions and feature access must be configurable per customer/tenant.
- POS must support offline-first billing, local queueing, auto sync, and conflict handling.
- POS must be touchscreen-first, barcode-first, fast, and suitable for non-technical cashiers.
- Inventory must use stock movements as the authoritative ledger.
- Inventory balances are projection data.
- Product, pricing, stock, cart, POS sale lines, and E-Commerce order items must operate using `variant_id` where required.
- Returns and exchanges must be separate business documents, not ordinary sales rows.
- Sensitive actions must be audit-visible.

---

## Same Session Reading Rule

If the AI IDE already read the project understanding files in the same working session, do not read them again for every feature.

Re-read the full minimum project files only when:

- starting a new AI IDE session,
- the 2nd Brain files have changed,
- the feature touches system-wide architecture or tenant rules,
- the AI IDE is unsure about scope, permissions, data model, or offline behavior.

For normal feature documentation in the same session, read only the target module files and the templates.

---

## Minimum Project Files to Read Once Per Session

At the beginning of a new AI IDE session, read these files first.

| File | Reason |
|---|---|
| [00-start-here/README.md](../00-start-here/README.md) | Understand the 2nd Brain entry point. |
| [00-start-here/documentation-rules.md](../00-start-here/documentation-rules.md) | Follow documentation rules and line limits. |
| [01-product/project-scope.md](../01-product/project-scope.md) | Confirm whether the feature is inside approved project scope. |
| [02-architecture/system-overview.md](../02-architecture/system-overview.md) | Understand the full Unified E-POS + E-Commerce system. |
| [02-architecture/tenancy-model.md](../02-architecture/tenancy-model.md) | Understand tenant isolation and tenant-bound users. |
| [02-architecture/role-permission-capability-model.md](../02-architecture/role-permission-capability-model.md) | Understand configurable role permissions and feature capability access. |
| [03-data/database-overview.md](../03-data/database-overview.md) | Understand the database direction and schema rules. |
| [04-api/api-overview.md](../04-api/api-overview.md) | Understand API structure and API boundaries. |
| [05-backend/backend-overview.md](../05-backend/backend-overview.md) | Understand backend responsibilities. |
| [06-frontend/frontend-overview.md](../06-frontend/frontend-overview.md) | Understand frontend responsibilities. |

Do not read every file in the 2nd Brain unless the user specifically asks.

---

## Templates to Copy for Every New Feature

Every new feature folder must contain only these two files:

```text
07-modules/[module-name]/features/[feature-name]/
├── feature-spec.md
└── feature-history.md
```

Copy these templates:

| Target File | Copy From |
|---|---|
| `feature-spec.md` | [12-templates/feature-spec-template.md](../12-templates/feature-spec-template.md) |
| `feature-history.md` | [12-templates/feature-history-template.md](../12-templates/feature-history-template.md) |

Do not create extra Markdown files inside the feature folder unless the user explicitly asks.

---

## Files to Read for Every New Feature Documentation Task

When creating documentation for a new feature, read only the files related to that feature.

| File Type | Required? | What to Read |
|---|---:|---|
| Feature spec template | Yes | [12-templates/feature-spec-template.md](../12-templates/feature-spec-template.md) |
| Feature history template | Yes | [12-templates/feature-history-template.md](../12-templates/feature-history-template.md) |
| Module entity file | Yes, if data is touched | Read the correct entity file from [03-data/entities/](../03-data/entities/) |
| User-flow file | If workflow is touched | Read the matching flow from [08-user-flows/](../08-user-flows/) |
| Existing feature spec | If updating | `07-modules/[module-name]/features/[feature-name]/feature-spec.md` |
| Existing feature history | If updating | `07-modules/[module-name]/features/[feature-name]/feature-history.md` |

---

## Module Entity File Selection

Choose the correct entity reference file based on the feature module.

| Feature Area | Entity File to Read |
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
| Tax / receipt / audit / configuration | [tax-receipt-audit-configuration-entities.md](../03-data/entities/tax-receipt-audit-configuration-entities.md) |

If one feature touches more than one module, read only the affected entity files.

Example:

```text
Feature: POS Exchange Payment Difference

Read:
- returns-exchanges-entities.md
- payments-entities.md
- pos-sales-entities.md
```

---

## Cashier User Flow File Selection

Read a user-flow file only when the feature changes a user action or screen workflow.

| Feature Type | User Flow to Read |
|---|---|
| POS scan and checkout | [scan-add-pay.md](../08-user-flows/cashier/scan-add-pay.md) |
| Cash payment | [cash-payment.md](../08-user-flows/cashier/cash-payment.md) |
| Card / QR / wallet payment | [non-cash-payment.md](../08-user-flows/cashier/non-cash-payment.md) |
| Split payment | [split-payment.md](../08-user-flows/cashier/split-payment.md) |
| Discount approval | [discount-request.md](../08-user-flows/cashier/discount-request.md) |
| Hold sale | [hold-sale.md](../08-user-flows/cashier/hold-sale.md) |
| Recall sale | [recall-sale.md](../08-user-flows/cashier/recall-sale.md) |
| Return | [return-flow.md](../08-user-flows/cashier/return-flow.md) |
| Exchange | [exchange-flow.md](../08-user-flows/cashier/exchange-flow.md) |
| Start till session | [start-session.md](../08-user-flows/cashier/start-session.md) |
| Close till session | [close-session.md](../08-user-flows/cashier/close-session.md) |

If no related user flow exists, write the feature documentation using the BRD-aligned 2nd Brain documents, template, and module entity file only.

Do not invent a new user-flow file unless the user asks.

---

## Metadata Rule for `feature-spec.md`

Every `feature-spec.md` must start with metadata.

```md
---
title: "[Feature Name] Feature Specification"
folder: "07-modules/[module-name]/features/[feature-name]/"
template_type: "feature-spec"
status: "draft"
owner: "product-engineering"
last_reviewed: "YYYY-MM-DD"
tags:
  - feature-spec
  - [module-name]
  - unified-commerce
  - e-pos
  - ecommerce
  - multi-tenant
---
```

Metadata rules:

- `title` must match the feature name.
- `folder` must match the real feature folder path.
- `status` starts as `draft` for a new feature spec.
- `last_reviewed` must be updated only when content changes.
- Tags must help search and navigation.

---

## Metadata Rule for `feature-history.md`

Every `feature-history.md` must start with metadata.

```md
---
title: "[Feature Name] Feature History"
folder: "07-modules/[module-name]/features/[feature-name]/"
template_type: "feature-history"
status: "active"
owner: "product-engineering"
last_reviewed: "YYYY-MM-DD"
tags:
  - feature-history
  - bugs
  - bug-fixes
  - changelog
  - [module-name]
  - unified-commerce
---
```

Metadata rules:

- This file must stay simple.
- It is only for feature-level bugs, bug fixes, changelog entries, and future notes.
- Do not write implementation design in this file.
- Do not write full QA test cases in this file.
- Do not write release notes in this file.

---

## `feature-spec.md` Writing Rule

The AI IDE must create `feature-spec.md` using [feature-spec-template.md](../12-templates/feature-spec-template.md).

The file must include:

- Purpose
- Related Documents
- Problem Statement
- Scope
- Actors and Permissions
- Business Rules
- User Workflow
- Validation Rules
- Data Model Impact
- API Impact
- Backend Impact
- Frontend Impact
- Offline / Sync Impact
- Audit and Reporting Impact
- Acceptance Checklist
- Open Questions

Length rule:

```text
Each feature-spec Markdown file should be maximum 150–180 lines.
It is okay if the file is shorter than 150 lines.
Do not exceed 180 lines unless absolutely necessary.
```

Writing rules:

- Keep the file clean and readable.
- Use diagrams, numbered flows, tables, checklists, or examples only when they improve understanding.
- Do not add generic software theory.
- Do not invent requirements.
- Do not include unrelated modules.
- Do not add Phase 2 features unless approved by the source documents.
- Each file must guide the reader to related Markdown files using internal Markdown links.
- The content must help both humans and AI IDE assistants understand the feature.

---

## `feature-history.md` Writing Rule

The AI IDE must create `feature-history.md` using [feature-history-template.md](../12-templates/feature-history-template.md).

The file must include only:

- Bug History
- Bug Fix Log
- Change Log
- Notes

For a new feature, keep the tables empty or ready for future updates.

Do not add fake bug entries.

---

## Internal Links to Add Inside Each `feature-spec.md`

The links below are for files created inside:

```text
07-modules/[module-name]/features/[feature-name]/feature-spec.md
```

Because the feature spec is deeper in the folder tree, use `../../../../` to link back to root-level folders.

| Link Type | Link to Add Inside Feature Spec |
|---|---|
| Product scope | [../../../../01-product/project-scope.md](../../../../01-product/project-scope.md) |
| System overview | [../../../../02-architecture/system-overview.md](../../../../02-architecture/system-overview.md) |
| Tenancy model | [../../../../02-architecture/tenancy-model.md](../../../../02-architecture/tenancy-model.md) |
| Role / permission model | [../../../../02-architecture/role-permission-capability-model.md](../../../../02-architecture/role-permission-capability-model.md) |
| Data overview | [../../../../03-data/database-overview.md](../../../../03-data/database-overview.md) |
| Module entity file | `../../../../03-data/entities/[module]-entities.md` |
| API overview | [../../../../04-api/api-overview.md](../../../../04-api/api-overview.md) |
| Backend overview | [../../../../05-backend/backend-overview.md](../../../../05-backend/backend-overview.md) |
| Frontend overview | [../../../../06-frontend/frontend-overview.md](../../../../06-frontend/frontend-overview.md) |
| Related user flow | `../../../../08-user-flows/[actor]/[flow].md` |
| Feature history | [./feature-history.md](./feature-history.md) |

Important:

- Placeholder links such as `[module]`, `[actor]`, and `[flow]` must be replaced with the real file path.
- Do not leave placeholder links in completed feature documentation.

---

## Step-by-Step AI IDE Workflow

When the user asks to create documentation for any feature, follow this workflow:

1. Identify the module name.
2. Identify the feature name.
3. Confirm whether this is a new feature document or an update to an existing feature document.
4. If this is a new session, read the minimum project files.
5. Read the relevant module entity file.
6. Read related user-flow files only if the feature affects a user workflow.
7. Copy [feature-spec-template.md](../12-templates/feature-spec-template.md) to:

```text
07-modules/[module-name]/features/[feature-name]/feature-spec.md
```

8. Copy [feature-history-template.md](../12-templates/feature-history-template.md) to:

```text
07-modules/[module-name]/features/[feature-name]/feature-history.md
```

9. Update metadata in both files.
10. Write the feature-specific `feature-spec.md`.
11. Keep `feature-history.md` simple and empty for future bugs/fixes/changelog unless existing history is known.
12. Add internal Markdown links.
13. Check the file line count.
14. Confirm no unrelated files were created.

---

## Do Not Do This

The AI IDE must not:

- Read every 2nd Brain file for every feature.
- Create extra files inside the feature folder.
- Add unrelated modules.
- Invent business requirements.
- Invent API endpoints not supported by the feature scope.
- Invent schema tables not supported by the uploaded schema design.
- Treat frontend UI hiding as backend authorization.
- Ignore tenant isolation.
- Ignore configurable role and feature access.
- Ignore offline/sync impact for POS-related features.
- Write implementation code inside feature documentation.
- Put bug history inside `feature-spec.md`.
- Put feature implementation design inside `feature-history.md`.

---

## Final Output Format

For a new feature documentation request, the output must be:

```text
07-modules/[module-name]/features/[feature-name]/
├── feature-spec.md
└── feature-history.md
```

No other files should be created unless the user explicitly asks.
