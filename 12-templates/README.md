---
title: Templates Folder Guide
owner: Documentation / Architecture
status: ready
last_reviewed: 2026-04-25
tags:
  - templates
  - documentation-rules
  - unified-commerce
---

# Templates Folder Guide

## Purpose

This folder stores the reusable Markdown templates used across the Unified E-POS + E-Commerce 2nd Brain.
Use these templates when creating module, feature, flow, and history documents so the documentation stays consistent, practical, and aligned with the BRD, schema, backend architecture, and frontend architecture.

These templates are intentionally small.
They are not generic software templates; they are written for this multi-tenant SaaS platform.

## Files in This Folder

| File | Use For |
|---|---|
| [`metadata-template.md`](./metadata-template.md) | Standard metadata block for all Markdown files. |
| [`feature-spec-template.md`](./feature-spec-template.md) | Practical feature documentation for module features. |
| [`feature-history-template.md`](./feature-history-template.md) | Change history, implementation notes, and decision trace for a feature. |
| [`user-flow-template.md`](./user-flow-template.md) | User-facing operational flows such as POS billing, return, exchange, onboarding, or checkout. |

## When to Use These Templates

Use a template when adding or updating repeated documentation such as:

- module feature specs
- user flow documents
- implementation history
- feature change logs
- AI coding assistant instructions
- lightweight documentation stubs that will later become implementation references

Do not use these templates to invent new scope.
New scope must come from the approved BRD, schema design, backend architecture, frontend architecture, or approved decisions.

## Source of Truth Order

When writing documentation from these templates, follow this order:

1. Updated BRD / Scope Document
2. Schema Design Document
3. Backend Architecture Document
4. Frontend Architecture Document
5. Approved existing 2nd Brain documents
6. Confirmed implementation decisions

If documents conflict, do not silently choose one.
Record the conflict in the relevant feature history file and ask for a decision before implementation.

## Project Rules Every Template Must Respect

| Rule | Required Treatment |
|---|---|
| Tenant isolation | Every operational record and feature behavior must remain tenant-scoped where required. |
| Platform admin separation | Platform admin identity must not be mixed with tenant staff users. |
| Tenant-bound staff | Staff users belong to one tenant only. |
| Tenant-specific customers | Customer records and memberships are tenant-specific, not global. |
| Configurable access | Default roles may exist, but role permissions and feature access must be configurable per tenant. |
| POS offline-first | POS billing must support local data, offline queueing, auto sync, and conflict handling. |
| POS usability | POS workflows must be touchscreen-first, barcode-first, fast, and suitable for non-technical cashiers. |
| Variant-level selling | Pricing, stock, cart, sale, and order flows operate on product variants. |
| Auditability | Sensitive actions must be traceable. |

## Recommended Writing Workflow

```text
Read source docs
  ↓
Choose correct template
  ↓
Fill only project-relevant sections
  ↓
Add internal links to related docs
  ↓
Check tenant, permission, offline, schema, backend, and frontend rules
  ↓
Update feature history when the feature changes
```

## Internal Link Rules

Every completed document should link to related documents when useful.
Use relative Markdown links.

Examples:

- `../../00-start-here/README.md`
- `../../01-product/project-scope.md`
- `../../02-architecture/tenancy-model.md`
- `../../03-data/database-overview.md`
- `../../05-backend/backend-architecture.md`
- `../../06-frontend/frontend-architecture.md`

Do not add fake links to files that do not exist in the 2nd Brain structure.

## What These Templates Must Not Do

Do not use templates to:

- add unrelated modules
- create decorative documentation
- document generic software theory
- hide unresolved scope questions
- bypass tenant isolation rules
- treat role permissions as fixed forever
- ignore offline-first POS requirements
- create implementation instructions without checking schema and architecture docs

## How AI Coding Assistants Should Use This Folder

Before implementing a feature, an AI coding assistant should read:

1. [`feature-spec-template.md`](./feature-spec-template.md) to understand the expected feature document structure.
2. The actual feature spec inside the module folder.
3. [`user-flow-template.md`](./user-flow-template.md) if the feature changes user workflow.
4. [`feature-history-template.md`](./feature-history-template.md) to understand previous changes and known decisions.
5. Relevant architecture, data, backend, frontend, and security documents.

AI assistants must not implement from a template alone.
The template only defines structure; the feature-specific document defines the work.

## Maintenance Rule

Update templates only when the documentation standard changes for the whole project.
Do not modify templates for one feature-specific exception; document that exception inside the feature spec or feature history file.
