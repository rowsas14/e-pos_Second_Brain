---
title: Offline Frontend Rules
owner: Frontend Team
status: draft
last_reviewed: 2026-04-26
tags:
  - frontend
  - offline-first
  - pos
  - sync
---

# Offline Frontend Rules

## Purpose

This file defines frontend behavior for offline-first POS operation.
It focuses on cashier experience, queue visibility, disabled network-dependent actions, and sync status display.

## Read before this

- [pos-ui-rules.md](pos-ui-rules.md)
- [state-management-rules.md](state-management-rules.md)
- [../05-backend/offline-sync-backend-rules.md](../05-backend/offline-sync-backend-rules.md)

## Read after this

- [scanner-printer-integration.md](scanner-printer-integration.md)
- [api-client-and-query-rules.md](api-client-and-query-rules.md)

## Source architecture folders

Offline-related frontend code belongs in:

```text
core/offline/
├── syncQueue.ts
└── connectivityMonitor.ts

state/
└── offline.store.ts
```

## Frontend offline responsibility

The frontend must keep POS operation understandable during internet loss.
It should not silently pretend every backend action is already finalized.

The frontend must show:

- online/offline state;
- pending queue count;
- sync in progress;
- sync completed;
- sync failed;
- disabled online-only payments;
- manager review or conflict state when backend reports it.

## Connectivity monitor

`connectivityMonitor.ts` should detect browser/network connectivity changes and update frontend state.

It should support:

- online state;
- offline state;
- reconnect event;
- retry/sync trigger handoff;
- cashier-facing status updates.

Do not make every component listen to browser connectivity directly.

## Offline queue visibility

`syncQueue.ts` and `offline.store.ts` should expose enough state for the UI to display:

| State | UI message example |
|---|---|
| pending | `3 transactions waiting to sync` |
| syncing | `Syncing offline sales...` |
| completed | `All offline sales synced` |
| failed | `Some offline sales need review` |
| conflict | `Manager review required` |

Messages should be operational, not technical.

## Offline-safe actions

The BRD requires core POS billing to continue offline where possible.

Offline-safe or conditionally safe:

- item lookup from cached active catalogue/pricing;
- cart management;
- cash payment if configured as offline-safe;
- receipt generation using available local transaction data;
- queueing completed offline sale for sync.

Network-dependent actions must be disabled or clearly marked unavailable.

Examples:

- live card gateway capture;
- live wallet payment;
- online customer account lookup when not cached;
- live stock confirmation beyond local cache;
- AI onboarding processing.

## Offline transaction submission flow

```text
Cashier completes offline-safe sale
  ↓
Frontend records queue item
  ↓
UI shows pending sync count
  ↓
Connectivity returns
  ↓
Frontend submits queued items in recorded order
  ↓
Backend validates idempotency and business rules
  ↓
UI updates item as synced, failed, or conflict
```

## Idempotency rule

Queued offline submissions must carry a stable client-generated idempotency key or offline transaction reference according to backend API rules.
This prevents duplicate sale creation when retrying after network interruption.

## Ordering rule

Queued transactions should be submitted in the order they were recorded.
The backend remains responsible for final acceptance and conflict detection.

## Conflict handling UI

When backend reports a conflict, the UI must not hide it.

Show:

- affected transaction;
- reason category if returned;
- whether cashier action is required;
- whether manager review is required;
- final status after resolution.

Do not allow cashier to manually change stock/payment results to force success.

## Offline payment method rules

| Payment method | Offline behavior |
|---|---|
| Cash | allowed if tenant configuration permits offline cash. |
| Card | disabled if gateway/network is required. |
| QR/wallet | disabled if network is required. |
| Split payment | only allow offline-safe components; otherwise show unavailable. |

## Receipt behavior

Receipts may be generated offline using queued transaction data, but final server receipt number or sync status may need backend confirmation depending on implementation.
The UI should show whether the transaction is synced or pending sync.

## Do not

- Do not hide offline status.
- Do not let network-required payment appear available offline.
- Do not duplicate a sale when retrying sync.
- Do not mark a conflict as resolved locally without backend result.
- Do not expose raw technical errors to the cashier.


## Related files

- [../04-api/idempotency-rules.md](../04-api/idempotency-rules.md)
- [../05-backend/offline-sync-backend-rules.md](../05-backend/offline-sync-backend-rules.md)
- [pos-ui-rules.md](pos-ui-rules.md)
