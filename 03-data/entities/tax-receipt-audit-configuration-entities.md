---
title: "Tax, Receipt, Audit, and Configuration Entities"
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

# Tax, Receipt, Audit, and Configuration Entities

## Purpose

Documents tax rates, receipt snapshots, immutable audit logs, tenant feature flags, UI themes, and tenant settings.

## Entities

### `tax_rates`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id
- **Important columns:** code, name, rate, tax_type, applies_to, country_code, starts_at, ends_at, is_active
- **Key constraints/rules:** Unique `(tenant_id, code, starts_at)`; tax_type vat/gst/sales_tax.

### `receipts`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id
- **Important columns:** document_type, document_id, receipt_number, format_type, issued_at, payload
- **Key constraints/rules:** Unique `(tenant_id, receipt_number)`; document_type sale/order/return/exchange; format thermal/pdf/email/a4.

### `audit_logs`

- **Primary key:** `id` bigserial
- **Foreign keys:** tenant_id, actor_user_id
- **Important columns:** actor_type, entity_type, entity_id, action, old_values, new_values, ip, user_agent, created_at
- **Key constraints/rules:** Actor user, when present, must belong to same tenant.

### `feature_flags`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, outlet_id, user_id
- **Important columns:** flag_key, enabled, scope, config
- **Key constraints/rules:** Exactly one scope target according to scope; user target must belong to same tenant.

### `ui_themes`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id
- **Important columns:** name, theme_tokens, is_default, created_at
- **Key constraints/rules:** Unique `(tenant_id, name)`; at most one default theme per tenant.

### `tenant_settings`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, outlet_id
- **Important columns:** setting_key, setting_value, scope, channel
- **Key constraints/rules:** Scope tenant/outlet/channel; exactly one scope target according to scope; unique rules are scope-aware.

## Module rules

- Tax and receipt records are tenant-scoped.
- Receipts store frozen render payloads/snapshots.
- Audit logs are required for sensitive actions and configuration changes.
- Feature flags and tenant settings implement configurable feature behavior inside tenant boundaries.

## Related files

- [identity-access-entities.md](identity-access-entities.md)
- [payments-entities.md](payments-entities.md)
- [returns-exchanges-entities.md](returns-exchanges-entities.md)
- [../tenant-consistency-rules.md](../tenant-consistency-rules.md)
