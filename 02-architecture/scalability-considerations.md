---
title: Scalability Considerations
folder: 02-architecture
status: draft
owner: architecture-team
last_reviewed: 2026-04-25
tags: [scalability, performance, risks, growth]
source_documents: [updated-brd, schema-design, backend-architecture, frontend-architecture]
---

# Scalability Considerations

## Purpose

This file identifies architecture risks and scalability controls for the Unified E-POS + E-Commerce platform.
It is not a generic scaling checklist; it is focused on this project's tenant, POS, E-Commerce, inventory, onboarding, and reporting model.

## Growth Dimensions

The platform must support growth in:

- tenants
- outlets
- staff users
- customers
- product variants
- POS transactions
- online orders
- stock movements
- payment/refund records
- offline sync queue volume
- AI onboarding sessions and extracted records
- reports and audit logs

## Highest-Risk Areas

| Area | Why it can scale poorly |
|---|---|
| Tenant isolation | Missing filters can leak data or overload queries. |
| Product search/scan | POS lookup must be fast during counter usage. |
| Inventory ledger | Stock movements can grow quickly. |
| Reporting | Aggregating sales/payments/stock across many records can be expensive. |
| Offline sync | Burst sync after outage can create conflicts and write spikes. |
| AI onboarding | Extracted records, validation, and deduplication can become heavy. |
| Audit logs | Sensitive action history grows continuously. |

## Data Model Scaling Rules

The schema already supports several scalable patterns:

| Pattern | Use |
|---|---|
| Tenant-scoped tables | Limits operational queries by tenant. |
| Variant-level selling | Keeps stock, price, sale, order, and delivery logic consistent. |
| Inventory ledger + projection | Allows historical traceability and fast current stock reads. |
| Payment allocations | Supports split payments, refunds, and exchange differences without overloading sale/order tables. |
| Receipt payload snapshot | Avoids re-rendering historical receipts from changed master data. |

Do not remove these patterns to reduce table count.
The table count is not the real performance issue; unbounded queries and missing indexes are.

## Query and Index Priorities

Read: [../03-data/indexing-strategy.md](../03-data/indexing-strategy.md).

Priority indexes should support:

- tenant-scoped lookup
- SKU/barcode lookup by tenant
- outlet + variant inventory lookup
- sale/order number lookup by tenant
- active till session by till
- payment idempotency key
- order and sale reporting by tenant/date
- stock movements by tenant/outlet/variant/date
- audit logs by tenant/entity/date

## POS Performance Controls

POS performance is a product requirement, not only a technical preference.

Controls:

- Cache active product/variant/price/tax data locally for POS.
- Keep scan lookup optimized by barcode and SKU.
- Keep cart calculations local and deterministic.
- Use backend transactions for final persistence.
- Avoid heavy reporting queries in POS checkout flow.
- Keep payment and receipt workflows direct and observable.

Read: [offline-first-architecture.md](offline-first-architecture.md) and [frontend-architecture.md](frontend-architecture.md).

## Inventory Scaling Controls

Inventory must preserve correctness before optimization.

Rules:

- Write stock movement records as the source of truth.
- Update inventory balance projection inside the same controlled workflow where possible.
- Avoid calculating current stock from the full ledger during normal POS/cart reads.
- Use reporting/read models later if historical stock reporting becomes heavy.
- Keep movement quantity positive and direction controlled by movement type.

## Reporting Scaling Controls

Base reporting includes daily sales, stock reports, revenue summary, payment breakdowns, returns, discounts, offline sync, and import errors.

Controls:

- Filter by tenant first.
- Filter by date range early.
- Use outlet/channel filters where available.
- Keep operational tables optimized for operational writes first.
- Introduce read models or summary tables only when actual reporting load requires it.

## Offline Sync Scaling Controls

Offline sync can create bursts after network restoration.

Controls:

- Sync queued transactions in recorded order.
- Use idempotency/local identifiers to avoid duplicate posting.
- Validate tenant/outlet/till/device context on every item.
- Classify conflicts and avoid blocking the entire queue for one problematic item when policy allows.
- Log sync failures and conflict decisions for manager visibility.

## AI Onboarding Scaling Controls

AI onboarding reduces manual entry but introduces extraction and deduplication workload.

Controls:

- Keep extraction results reviewable before committing product records.
- Store confidence and validation state for audit visibility.
- Do not create product records automatically without user confirmation.
- Use deduplication decisions to avoid repeated prompts for known matches.
- Keep imported product creation aligned with catalog schema and variant rules.

## Integration Scaling Risks

| Integration | Risk | Control |
|---|---|---|
| Payment gateway | Provider latency/failure | Payment abstraction, idempotency, transaction logs. |
| SMS/WhatsApp | Delayed delivery | Notification queue or retry strategy when implemented. |
| Barcode scanner | Input reliability | Frontend scanner listener and fallback search. |
| Receipt printer | Hardware failure | Receipt payload persistence and reprint support. |
| AI/OCR | Extraction errors | Confidence score, review UI, audit trail. |

## Architecture Risk Checklist

Before implementation is accepted:

- [ ] Tenant filters exist on tenant-scoped data reads.
- [ ] Same-tenant validation exists before writes with multiple references.
- [ ] POS scan/search path avoids unnecessary joins.
- [ ] Inventory writes produce stock movement records.
- [ ] Payment allocations cannot exceed captured amounts.
- [ ] Offline sync has idempotency and conflict handling.
- [ ] Reports cannot aggregate across tenants accidentally.
- [ ] Sensitive actions write audit records.

## Related Files

- [system-overview.md](system-overview.md)
- [tenancy-architecture.md](tenancy-architecture.md)
- [offline-first-architecture.md](offline-first-architecture.md)
- [../03-data/indexing-strategy.md](../03-data/indexing-strategy.md)
- [../03-data/database-overview.md](../03-data/database-overview.md)
