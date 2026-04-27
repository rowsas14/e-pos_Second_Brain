---
project: Unified E-POS + E-Commerce
folder: 05-backend
stack: .NET Web API, Clean Architecture, PostgreSQL, EF Core
status: draft
source: Uploaded BRD, schema design, backend architecture, frontend architecture
last_reviewed: 2026-04-26
---
title: Offline Sync Backend Rules
tags: [backend, offline-first, sync, pos, idempotency]

# Offline Sync Backend Rules

## Purpose

This file defines backend rules for offline-first POS transaction sync.

Read with [../02-architecture/offline-first-architecture.md](../02-architecture/offline-first-architecture.md), [../03-data/offline-sync-data-model.md](../03-data/offline-sync-data-model.md), and [../04-api/idempotency-rules.md](../04-api/idempotency-rules.md).

## Backend Scope

The backend must accept queued POS transactions, preserve recorded order, enforce idempotency, validate context, apply records, detect conflicts, flag manager review items, and audit sync results.

## Offline Sync Flow

```text
1. POS records transaction offline
2. POS stores transaction in local queue
3. Connectivity returns
4. POS submits queued batch
5. Backend validates context and idempotency
6. Backend processes transactions in recorded order
7. Backend applies valid transactions atomically
8. Backend records conflicts
9. Backend returns per-transaction results
10. Manager resolves critical conflicts
```

## Required Submission Data

| Field | Purpose |
|---|---|
| `clientTransactionId` | Stable local transaction ID |
| `idempotencyKey` | Prevent duplicate application |
| `recordedAt` | Local transaction timestamp |
| `outletId` | POS outlet |
| `tillId` | POS terminal |
| `tillSessionId` | Session context |
| `sourceDeviceId` | Device identity |
| `transactionType` | sale, return, exchange, cash movement |
| `payload` | Transaction details |

Tenant must come from trusted context or controlled device/session binding.

## Idempotency Rule

The same offline transaction must not create duplicate sales, sale lines, payments, allocations, stock movements, or receipts.

Detect duplicates using tenant, source device, client transaction ID, and idempotency key.

## Processing Order

Process transactions in recorded order to protect stock sequence, till totals, receipt traceability, audit review, and conflict resolution.

## Sale Sync Validation

Before applying offline sale, validate tenant, outlet, till, till session, cashier, active variants, price/tax snapshot, offline-safe payment mode, idempotency key, and stock movement rules.

## Payment Rules

Offline mode supports cash and configured offline-safe payment modes.

Backend should reject impossible offline states such as network-only wallet capture while offline.

Validate payment direction, purpose, captured/recorded amount, sale allocation, idempotency key, and provider reference when present.

## Inventory Rules

When applying synced sales:

1. Create `sales`.
2. Create `sale_lines`.
3. Create payments and allocations.
4. Create `stock_movements`.
5. Update `inventory_balances`.
6. Store receipt payload.
7. Write audit/sync result.

Do not update balances without stock movements.

## Conflict Types

| Conflict | Example | Severity |
|---|---|---|
| Duplicate transaction | Same idempotency key already applied | non-critical |
| Product inactive | Variant inactive now | review |
| Stock mismatch | Offline sale exceeds server stock | review/critical |
| Till conflict | Session was closed before sync | review |
| Payment mismatch | Allocation invalid | critical |
| Tenant/outlet mismatch | Data outside tenant boundary | critical |
| Receipt duplicate | Receipt number exists | review |

## Conflict Handling

Non-critical conflicts may follow a defined policy.

Critical conflicts require manager review and should store conflict type, offline payload reference, server state summary, resolution status, resolver, resolved time, and audit record.

## Sync Response Example

```json
{
  "batchId": "sync-batch-id",
  "results": [
    { "clientTransactionId": "POS-001", "status": "applied", "serverDocumentId": "sale-id" },
    { "clientTransactionId": "POS-002", "status": "conflict", "errorCode": "SYNC_CONFLICT_REQUIRES_REVIEW" }
  ]
}
```

## Transaction Boundary

Each offline transaction must be atomic.

Do not create partial sale/payment/inventory/receipt records if validation fails.

## Audit Requirements

Audit batch received, transaction applied, duplicate ignored, conflict detected, manager resolution, manual override, and failed sync validation.

## Related Files

- [validation-rules.md](validation-rules.md)
- [exception-handling.md](exception-handling.md)
- [../04-api/idempotency-rules.md](../04-api/idempotency-rules.md)
