---
title: Documentation Rules
folder: 00-start-here
owner: Product / Architecture
status: active
last_reviewed: 2026-04-25
tags:
  - documentation-rules
  - writing-standards
  - source-of-truth
  - ai-assistant
---

# Documentation Rules

## Purpose

This file defines how Markdown documentation must be written and maintained in this 2nd Brain.
It prevents generic, duplicated, misleading, or implementation-breaking documentation.

## Source of Truth

Documentation must be based on the uploaded Updated BRD / Scope Document, Schema Design Document, Backend Architecture Document, and Frontend Architecture Document.
If a requirement is not present in those sources or an approved later decision, do not document it as fact.

Use `TBD` only when the source clearly leaves a decision open.
Do not invent feature behavior to fill gaps.

## Required Metadata

Every Markdown file should start with metadata:

```yaml
---
title: Clear File Title
folder: folder-name
owner: Product / Architecture / Backend / Frontend / QA
status: draft | active | review | archived
last_reviewed: YYYY-MM-DD
tags:
  - relevant-tag
---
```

Rules: `title` must match the document purpose, `status` must reflect current usefulness, `last_reviewed` changes only when content changes, and tags should help Obsidian/GitHub navigation.

## File Size Rule

Keep each Markdown file around 150–180 lines maximum.
Shorter is better when the topic is simple.

Do not split files unless one file becomes hard to read or mixes unrelated responsibilities.

## Writing Style

Write documentation that helps implementation.
Use short sections, clear tables, simple flows, and practical examples.

Good documentation explains what the feature does, who can use it, what data it touches, what permissions apply, what validation rules apply, what user flow is expected, and what should not be changed.

Avoid marketing language, generic software theory, and vague filler.

## Internal Link Rule

Add links when another file should be read next.
Use relative Markdown links:

```md
Read [tenancy-model.md](../02-architecture/tenancy-model.md) before changing tenant-scoped behavior.
```

Do not add fake links to files that do not exist.
Do not create links only for decoration.

## Folder Scope Rule

| Folder | Belongs here | Does not belong here |
|---|---|---|
| `01-product/` | Business goals, scope, vision | API contracts, EF mappings |
| `02-architecture/` | System-wide architecture rules | Feature-level UI copy |
| `03-data/` | Schema and tenant data rules | React components |
| `04-api/` | Endpoint and contract rules | Database migrations |
| `05-backend/` | Clean Architecture rules | Tailwind layout rules |
| `06-frontend/` | React, POS UI, state, routing | EF Core mappings |
| `07-modules/` | Feature specs and history | Global theory |
| `08-user-flows/` | User journeys | Full table documentation |

## Tenant Isolation Rule

Every document that touches business data must preserve tenant isolation.
Feature specs must explain tenant context when the feature reads or writes tenant-owned data.

Examples: staff users belong to one tenant; customer records are tenant-specific; product, stock, pricing, sales, orders, returns, and settings are tenant-scoped; users, outlets, roles, and feature configuration must not cross tenant boundaries.

## Platform Admin vs Tenant User Rule

Never mix platform admin identity with tenant staff identity.
Platform admin handles tenant creation, activation, subscription oversight, and feature capability assignment.

Tenant users operate inside one customer tenant only.
If a feature can be configured by both platform and tenant sides, document the boundary clearly.

## Role and Permission Rule

Do not treat default roles as fixed global behavior.
Default roles may start with predefined rights, but the system must allow customer-specific role and permission configuration.

Document access like this:

```text
Effective access = platform-admin assigned capability + tenant-specific role/permission configuration + user/outlet/channel context.
```

A feature spec must not say "Cashier always can do X" unless that behavior is controlled by configurable permissions.

## POS Documentation Rule

Cashier-facing POS documentation must prioritize speed and reliability.
Include these expectations where relevant: barcode-first entry, minimal typing, always-visible total, clear payment action, till session awareness, offline indicator, local queueing, automatic sync, and conflict visibility for manager review.

## Data Documentation Rule

Database documentation must reflect the schema design document.
Important model rules: selling happens through variants; inventory balance is a projection; stock movements are the authoritative history; payments are unified but allocated to sales, orders, refunds, or exchanges; returns and exchanges are separate business documents; receipts store frozen render payloads; audit logs capture sensitive business events.

## Backend Documentation Rule

Backend docs must align with .NET Web API and Clean Architecture.

| Layer | Responsibility |
|---|---|
| API | Controllers, requests, responses, middleware, filters |
| Application | Use cases, orchestration, validation, service contracts |
| Domain | Pure business rules and entities |
| Infrastructure | EF Core, repositories, external services, unit of work |

Controllers should stay thin.
Domain must not depend on database, API, or UI details.

## Frontend Documentation Rule

Frontend docs must align with React, TypeScript, Tailwind CSS, TanStack Query, and Zustand.
Use TanStack Query for server state and Zustand for local workflow state.

POS UI documents must avoid website-style browsing assumptions.
The cashier flow is scan, add, pay.

## AI Assistant Rule

When documentation is used by an AI coding assistant, require the assistant to read relevant files before editing.
AI must not create unrelated files, rewrite unrelated modules, or infer undocumented requirements.

## Review Checklist

Before committing a Markdown change, check:

- Is the content supported by source documents or approved decisions?
- Is the file in the correct folder?
- Does it preserve tenant isolation?
- Does it respect platform-admin/tenant-user separation?
- Does it avoid fixed global role assumptions?
- Does it link to related files where useful?
- Is it practical for implementation or QA?

## Next File

Read [folder-structure-guide.md](./folder-structure-guide.md) to understand where each type of documentation belongs.
