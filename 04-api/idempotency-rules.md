---
title: Idempotency Rules
folder: 04-api
status: draft
owner: backend-architecture
last_reviewed: 2026-04-25
tags: [api, idempotency, payments, offline-sync, imports]
---

# Idempotency Rules

## Purpose

This file defines duplicate-protection rules for APIs where retrying the same request could create incorrect money, stock, order, return, exchange, or import records.
The schema explicitly includes `payments.idempotency_key`, and the BRD requires reliable POS, online payment, AI onboarding, and offline sync behavior.

Read before this file:

- [endpoint-design.md](endpoint-design.md)
- [concurrency-rules.md](concurrency-rules.md)

## When Idempotency Is Required

| Flow | Why it needs idempotency |
|---|---|
| Payments | Prevent duplicate charge/capture/refund rows. |
| Online order placement | Prevent duplicate orders from checkout retry. |
| POS sale completion | Prevent duplicate sale completion during retry/offline sync. |
| Offline sync batch | Prevent replaying queued transactions. |
| AI product onboarding commit | Prevent duplicate product creation from repeated commit. |
| Bulk customer import commit | Prevent duplicate customer creation from repeated import. |
| Return creation/refund | Prevent duplicate refund or stock return. |
| Exchange completion | Prevent duplicate exchange lines/payment/refund allocation. |

## Idempotency Key Rules

1. Mutating endpoints that can be retried must accept an idempotency key.
2. The server must store the key with request hash/result where replay safety is needed.
3. Reusing the same key with the same request should return the original result.
4. Reusing the same key with different request content must return `IDEMPOTENCY_CONFLICT`.
5. Idempotency must be tenant-aware.
6. Idempotency must not allow cross-tenant result reuse.

## Header Convention

Use a consistent header for client-generated retry-safe operations:

```text
Idempotency-Key: <unique-client-operation-key>
```

For offline POS, the local queue should generate stable operation IDs for each queued transaction or sync item.

## Payments

The schema contains `payments.idempotency_key`.
Payment creation and provider capture/refund flows must use it to prevent duplicate money movement.

Check before creating payment:

- same tenant
- same idempotency key
- same amount/currency/purpose/direction
- compatible payment method/provider
- previous result status

## Offline Sync

Offline sync can replay data after network recovery.
The API must treat each offline transaction as a deterministic operation.

Recommended fields for sync commands:

| Field | Purpose |
|---|---|
| client operation id | Stable local transaction identity. |
| device/source id | Trace POS device origin. |
| till session id | Reconcile POS session. |
| recorded at | Preserve original offline transaction time. |
| payload hash | Detect changed replay. |

Do not silently apply the same sale twice.

## Product and Customer Imports

AI onboarding and bulk customer import must commit only after user confirmation.
Commit endpoints must be idempotent because browser retry or network retry can happen after confirmation.

Duplicate decisions and user corrections must remain audit-visible.

## Returns and Exchanges

Return and exchange APIs affect refund, stock, and payment allocation.
Use idempotency on creation/completion commands.

Return and exchange commands must also validate:

- original source sale/order
- returned quantity limits
- refund allocation limits
- exchange difference direction
- tenant consistency

## Error Behavior

Use [error-contract.md](error-contract.md):

```text
IDEMPOTENCY_CONFLICT
```

Return this when the same key is reused for different request content.

## Checklist

- [ ] Does retrying this endpoint create duplicate money, stock, sale, order, import, return, or exchange data?
- [ ] Is idempotency key tenant-aware?
- [ ] Is request content compared when key is reused?
- [ ] Is the original response reused when the same request is retried?
- [ ] Are payment rules aligned with `payments.idempotency_key`?
- [ ] Does offline sync protect against replay?
