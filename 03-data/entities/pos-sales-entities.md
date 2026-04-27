---
title: "POS Sales Entities"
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

# POS Sales Entities

## Purpose

Documents tills, till sessions, POS sales, sale lines, and non-sale cash movements.

## Entities

### `tills`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, outlet_id
- **Important columns:** code, name, status
- **Key constraints/rules:** Unique `(outlet_id, code)`; status active/inactive/maintenance.

### `till_sessions`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, outlet_id, till_id, opened_by, closed_by
- **Important columns:** opening_float, expected_cash, counted_cash, variance, status, opened_at, closed_at
- **Key constraints/rules:** Only one open session per till; status open/closed.

### `sales`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, outlet_id, till_session_id, customer_id
- **Important columns:** sale_number, status, currency, subtotal, discount_total, tax_total, grand_total, paid_total, change_total, source_device_id, completed_at, created_at
- **Key constraints/rules:** Unique `(tenant_id, sale_number)`; POS sale statuses open/completed/voided/suspended.

### `sale_lines`

- **Primary key:** `id` uuid
- **Foreign keys:** sale_id, variant_id, vat_rate_id
- **Important columns:** line_no, description, qty, unit_price, discount_total, tax_total, line_total, pricing_snapshot
- **Key constraints/rules:** Unique `(sale_id, line_no)`; item details and pricing are frozen.

### `cash_movement_types`

- **Primary key:** `id` smallint
- **Foreign keys:** None
- **Important columns:** code, name
- **Key constraints/rules:** Reference codes cash_in/cash_out/safe_drop/float_add.

### `cash_movements`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, till_session_id, cash_movement_type_id, performed_by
- **Important columns:** amount, reason, created_at
- **Key constraints/rules:** Records non-sale cash events inside a till session.

## Module rules

- POS sales are sale-only documents.
- Returns and exchanges must use separate return/exchange entities.
- POS UX is barcode-first, touchscreen-first, and optimized for non-technical cashiers.
- Offline sales must sync into normal sale/payment/stock/receipt records.

## Related files

- [payments-entities.md](payments-entities.md)
- [returns-exchanges-entities.md](returns-exchanges-entities.md)
- [inventory-entities.md](inventory-entities.md)
- [../offline-sync-data-model.md](../offline-sync-data-model.md)
