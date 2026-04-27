---
title: Offline-First POS Architecture
folder: 02-architecture
status: draft
owner: architecture-team
last_reviewed: 2026-04-25
tags: [offline-first, pos, sync, conflict-handling, local-queue]
source_documents: [updated-brd, schema-design, frontend-architecture]
---

# Offline-First POS Architecture

## Purpose

This file explains how offline-first POS works at architecture level.
Read it before implementing POS billing, local queueing, sync, connectivity monitoring, payment behavior, or conflict handling.

## Core Requirement

POS billing must continue when internet connectivity is unavailable.
The cashier should still be able to look up items, manage cart, accept offline-safe payments, generate receipts, and queue transactions for automatic sync.

## Offline Capability Boundary

| Capability | Offline behavior |
|---|---|
| Product lookup | Use cached active catalog and pricing data. |
| Cart management | Continue locally. |
| Cash payment | Allowed if configured as offline-safe. |
| Pre-configured offline payment modes | Allowed only when tenant configuration permits. |
| Card/wallet/network-dependent payments | Disabled with clear cashier message. |
| Receipt generation | Generate from local transaction payload. |
| Returns/exchanges | Require approved offline policy before enabling. |
| AI onboarding | Requires online processing; not part of offline POS core. |

## Frontend Anchors

The uploaded frontend architecture includes:

```text
src/core/offline/
├── syncQueue.ts
└── connectivityMonitor.ts

src/state/
├── offline.store.ts
├── cart.store.ts
├── till.store.ts
└── cart.orchestrator.ts
```

Use these areas for offline status, connectivity detection, queue state, and cart synchronization behavior.

## High-Level Flow

```text
Online sync cycle
      ↓
Cache active products, variants, prices, tax, settings, feature flags
      ↓
Connectivity lost
      ↓
POS switches to offline mode
      ↓
Cashier completes billing using local cache
      ↓
Transaction is stored in local queue
      ↓
Connectivity restored
      ↓
Queue syncs in recorded order
      ↓
Server validates, persists, updates inventory, and returns result
      ↓
Conflicts are resolved automatically or flagged for manager review
```

## Local Cache Scope

Local POS cache should be scoped to tenant, outlet, till/device, active till session, and cashier/session context where needed.

Suggested cached data: active variants, price list items, tax classes/rates, tenant settings, feature flags, and receipt payload/template.

Do not cache data without tenant/outlet boundary metadata.

## Local Queue Payload

Offline transaction queue items should preserve enough context for server validation and audit.

| Field group | Examples |
|---|---|
| identity | tenant, outlet, till session, cashier, device/source id. |
| transaction | local transaction id, created time, sale lines, totals. |
| pricing snapshot | unit price, discount, tax, final totals. |
| payment snapshot | method, amount, direction, offline-safe marker. |
| sync state | pending, in-progress, completed, failed, conflict. |
| audit context | local timestamps and user attribution. |

Read: [../03-data/offline-sync-data-model.md](../03-data/offline-sync-data-model.md).

## Server-Side Sync Rules

When queued transactions reach the backend:

1. Validate tenant, outlet, till session, cashier, and device context.
2. Validate that the transaction used an allowed offline policy.
3. Recheck variant, price, tax, and inventory rules using server truth.
4. Persist sale, sale lines, payments, stock movements, receipt, and audit records.
5. Update inventory balance projection from movement records.
6. Return success, failure, or conflict status to the POS client.

## Inventory During Offline Mode

Offline POS can create local sales before server inventory state is known.

Conflict examples:

| Conflict | Handling direction |
|---|---|
| Server stock already depleted | Flag for manager review or configured policy. |
| Price changed while offline | Use frozen pricing snapshot; log discrepancy if required. |
| Product disabled while offline | Flag sync conflict. |
| Duplicate local transaction | Use local id/idempotency strategy. |

Inventory still follows the main model: stock movements are authoritative; inventory balances are projection data.

## Payment Restrictions

Network-dependent payments should be disabled while offline unless a specific offline provider mode is approved.
The BRD allows cash and pre-configured offline-safe payment modes offline.

Do not silently accept card/wallet/online gateway payments without network confirmation.

## Conflict Handling

```text
Sync attempt fails validation
      ↓
Classify conflict: non-critical or critical
      ↓
Apply policy if non-critical
      ↓
Flag for manager if critical
      ↓
Record decision in audit log
```

Audit events include offline transaction acceptance after conflict, stock discrepancy, manager resolution, and duplicate rejection.

## Frontend UX Requirements

POS screen must show persistent offline indicator, sync queue status, disabled network payment methods, clear cashier guidance, and consistent cart/payment experience where possible.

The cashier should not need technical knowledge to understand offline state.

## Implementation Checklist

- [ ] Cache only tenant/outlet-scoped operational data.
- [ ] Encrypt local data at rest.
- [ ] Queue offline transactions with full context and pricing snapshot.
- [ ] Disable network-dependent payments while offline.
- [ ] Sync queued items in recorded order.
- [ ] Use idempotency/local identifiers to avoid duplicate posting.
- [ ] Create stock movements on successful server sync.
- [ ] Update balance projection after movement persistence.
- [ ] Audit conflict resolution decisions.

## Related Files

- [system-overview.md](system-overview.md)
- [frontend-architecture.md](frontend-architecture.md)
- [../03-data/offline-sync-data-model.md](../03-data/offline-sync-data-model.md)
- [../03-data/entities/pos-sales-entities.md](../03-data/entities/pos-sales-entities.md)
- [../08-user-flows/cashier/scan-add-pay.md](../08-user-flows/cashier/scan-add-pay.md)
