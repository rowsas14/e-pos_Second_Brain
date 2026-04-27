---
title: "Identity and Access Entities"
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

# Identity and Access Entities

## Purpose

Documents tenant-bound staff users, tenant/outlet roles, permissions, and role assignment tables.

## Entities

### `users`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id
- **Important columns:** email, normalized_email, phone, normalized_phone, password_hash, full_name, status, last_login_at, created_at
- **Key constraints/rules:** Unique `(tenant_id, normalized_email)` where not null; unique `(tenant_id, normalized_phone)` where not null; no `is_platform_admin`.

### `roles`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id
- **Important columns:** code, name, scope, is_system, created_at
- **Key constraints/rules:** Unique `(tenant_id, code)`; scope tenant/outlet only.

### `permissions`

- **Primary key:** `id` uuid
- **Foreign keys:** None
- **Important columns:** code, name, module, description, is_system, created_at
- **Key constraints/rules:** `code` unique; system-managed permission definitions.

### `role_permissions`

- **Primary key:** `id` uuid
- **Foreign keys:** role_id, permission_id
- **Important columns:** created_at
- **Key constraints/rules:** Unique `(role_id, permission_id)`.

### `tenant_user_roles`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, user_id, role_id, assigned_by
- **Important columns:** assigned_at
- **Key constraints/rules:** Unique `(tenant_id, user_id, role_id)`; assigned role must have scope tenant.

### `outlet_user_roles`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, outlet_id, user_id, role_id
- **Important columns:** employee_code, assigned_at, relieved_at, is_primary_outlet
- **Key constraints/rules:** Unique active `(outlet_id, user_id, role_id)`; assigned role must have scope outlet.

## Module rules

- Staff users are tenant-bound and cannot work across tenants.
- Default role rights are starting templates only; final permissions and feature access are tenant-configurable.
- User, role, outlet, and tenant values must match during assignment.

## Related files

- [../tenant-consistency-rules.md](../tenant-consistency-rules.md)
- [tax-receipt-audit-configuration-entities.md](tax-receipt-audit-configuration-entities.md)
- [../../02-architecture/role-permission-capability-model.md](../../02-architecture/role-permission-capability-model.md)
