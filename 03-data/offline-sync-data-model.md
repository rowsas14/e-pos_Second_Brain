---
title: "Offline Sync Data Model"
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
  - "offline-first"
  - "pos"
  - "sync"
---

# Offline Sync Data Model

## Purpose

This file explains how data should be treated for offline-first POS based on the uploaded BRD and frontend architecture.
The uploaded schema does not define dedicated server tables for offline queues, so this file describes the required data ownership and sync behavior without inventing central tables.

## Offline POS requirement

POS must continue billing when internet connectivity is unavailable.
The cashier must still be able to perform item lookup, cart management, offline-safe payment handling, receipt generation, and local queueing.

## Local POS data categories

| Local data | Purpose |
|---|---|
| Active catalog cache | Product, variant, barcode/SKU, price, tax, and availability data required for checkout. |
| Till/session state | Current outlet, till, cashier, and open till session context. |
| Pending transaction queue | Completed offline sales waiting to sync. |
| Receipt payloads | Local receipt data needed for print/reprint while offline. |
| Sync status | Pending, in-progress, completed, failed, conflict states. |
| Conflict context | Data needed for manager review when automatic resolution is not safe. |

## Server-side authoritative records after sync

Offline transactions must eventually create normal server-side records:

- `sales`
- `sale_lines`
- `payments`
- `sale_payment_allocations`
- `stock_movements`
- `receipts`
- `audit_logs` where required

Do not create a separate permanent offline sale type unless the schema is updated.
Offline sales become normal POS sales after successful sync.

## Sync flow

```text
cashier completes offline sale
    ↓
local transaction is stored in secure queue
    ↓
connectivity monitor detects network restored
    ↓
transactions upload in recorded order
    ↓
server validates tenant, outlet, till, variant, price, payment, and stock rules
    ↓
server creates normal sale/payment/stock/receipt records
    ↓
sync status becomes completed or conflict
```

## Conflict handling

| Conflict type | Handling direction |
|---|---|
| Product still valid | Sync automatically. |
| Price changed after offline sale | Use policy-defined behavior and audit difference. |
| Insufficient stock after sync | Flag for manager review if policy cannot resolve safely. |
| Till session mismatch | Flag as critical conflict. |
| Duplicate offline transaction | Use idempotency key/client transaction key pattern before applying. |

## Required backend safeguards

- Tenant validation is still mandatory during sync.
- Sync apply must be idempotent.
- Stock movement quantities remain positive.
- Payments must be compatible with offline-safe payment modes.
- Conflicts and resolutions must be audit-visible.

## Frontend architecture alignment

The frontend architecture already includes:

- `core/offline/syncQueue.ts`
- `core/offline/connectivityMonitor.ts`
- `state/offline.store.ts`
- POS session and cart stores

Use those areas for local queue and sync state management.

## Related files

- [entities/pos-sales-entities.md](entities/pos-sales-entities.md)
- [entities/inventory-entities.md](entities/inventory-entities.md)
- [entities/payments-entities.md](entities/payments-entities.md)
- [entities/tax-receipt-audit-configuration-entities.md](entities/tax-receipt-audit-configuration-entities.md)
- [../06-frontend/zustand-state-rules.md](../06-frontend/zustand-state-rules.md)
