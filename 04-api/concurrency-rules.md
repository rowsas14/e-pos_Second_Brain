---
title: API Concurrency Rules
folder: 04-api
status: draft
owner: backend-architecture
last_reviewed: 2026-04-25
tags: [api, concurrency, inventory, payments, offline-sync]
---

# API Concurrency Rules

## Purpose

This file defines API-level safety rules for operations that may be called at the same time by POS terminals, admin users, E-Commerce customers, offline sync, imports, and integrations.
It focuses on project-specific risk areas: stock, payments, returns, exchanges, offline sync, and tenant configuration.

Read before this file:

- [../03-data/database-overview.md](../03-data/database-overview.md)
- [idempotency-rules.md](idempotency-rules.md)

## High-Risk Concurrent Operations

| Area | Risk |
|---|---|
| Inventory | Overselling, wrong available quantity, duplicate movement. |
| Payments | Duplicate capture/refund/allocation. |
| POS sale completion | Same sale completed twice. |
| Online order placement | Duplicate order or reservation. |
| Offline sync | Replayed transaction or conflict with server state. |
| Returns/exchanges | Duplicate refund, over-return, wrong stock movement. |
| AI onboarding/import | Duplicate products or customers. |
| Role/feature configuration | User gains/loses access during active operation. |

## Inventory Rule

Stock movements are the authoritative ledger.
Inventory balances are projection data.

API commands that affect stock must write the correct stock movement and update/read projection consistently inside the Application/Infrastructure transaction boundary.

Do not accept negative stock movement quantity.
Movement type determines direction.

## Payment Rule

Payments must validate:

- payment direction: inbound or outbound
- payment purpose: sale, order, refund, exchange difference
- payment status
- captured amount
- allocation total
- idempotency key where applicable

Do not allow allocation totals to exceed captured amount.

## Sale and Order Rule

POS sale completion and E-Commerce order placement are business document commands, not simple row updates.
They may affect:

- sale/order status
- sale/order lines
- payments
- stock movement/reservation
- receipt
- audit log
- reporting data

Treat completion/placement as a transactional use case.

## Offline Sync Rule

Offline POS sync can submit old transactions after online state has changed.
The API must detect conflicts and categorize them.

| Conflict type | API behavior |
|---|---|
| Duplicate replay | Return original result or idempotent success. |
| Non-critical mismatch | Apply policy and log discrepancy. |
| Critical conflict | Return manager-review state. |
| Payment method invalid offline | Reject or mark for review depending on policy. |

Do not silently overwrite server state.

## Return and Exchange Rule

Returns and exchanges are separate business documents.
Concurrency checks must prevent:

- returning more quantity than sold/ordered
- refunding more than captured payment
- creating more than one exchange for a return where schema says source return is unique
- duplicating exchange payment/refund allocation

## Import and Deduplication Rule

AI onboarding and customer import can create duplicates if a commit is retried or if two users commit similar data.
The API must use validation, deduplication decisions, idempotency, and database unique constraints where defined.

Examples:

- tenant + SKU unique
- tenant + barcode unique where barcode exists
- tenant + normalized customer phone/email unique where present

## Role and Feature Change Rule

Role/permission/feature changes are sensitive.
If a user's permission changes during an active session, server-side authorization remains authoritative on every protected API call.

Frontend cached permissions must not be trusted as final authorization.

## EF Core Transaction Guidance

Use Application services to define transaction boundaries.
Infrastructure should implement EF Core persistence and transaction handling.
Do not place transaction-heavy business workflows directly in controllers.

Read: [../03-data/ef-core-implementation-notes.md](../03-data/ef-core-implementation-notes.md)

## Checklist

- [ ] Does this command affect money, stock, business document status, or access control?
- [ ] Is idempotency required?
- [ ] Are database uniqueness rules used where available?
- [ ] Does Application layer own the transaction boundary?
- [ ] Are same-tenant relationships validated?
- [ ] Are conflict outcomes clear to the frontend?
- [ ] Are sensitive conflicts audited?
