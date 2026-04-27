---
title: "Platform Admin Entities"
owner: "Architecture / Data"
status: "draft"
last_reviewed: "2026-04-25"
project: "Unified E-POS + E-Commerce"
stack: ".NET Web API, Clean Architecture, React TypeScript, Tailwind CSS, TanStack Query, Zustand, PostgreSQL, EF Core"
source_documents:
  - "Updated BRD / Scope Document"
  - "Schema Design Document"
  - "Backend Architecture Document"
  - "Frontend Architecture Document"
tags:
  - "entities"
  - "schema"
  - "data"
---

# Platform Admin Entities

## Purpose

Documents platform-side administrator persistence. Platform users are separate from tenant staff users and are used for tenant creation, support, and internal administration.

## Entities

### `platform_users`

- **Primary key:** `id` uuid
- **Foreign keys:** None
- **Important columns:** email, phone, password_hash, full_name, status, last_login_at, created_at
- **Key constraints/rules:** `email` is unique; status is active/inactive/suspended; never merge with tenant `users`.

## Module rules

- Platform admin identity must stay separate from tenant staff identity.
- Use this table for platform-side tenant setup and emergency support only.
- Do not add tenant staff roles or outlet assignments to this table.

## Related files

- [tenant-outlet-entities.md](tenant-outlet-entities.md)
- [identity-access-entities.md](identity-access-entities.md)
- [../tenant-consistency-rules.md](../tenant-consistency-rules.md)
