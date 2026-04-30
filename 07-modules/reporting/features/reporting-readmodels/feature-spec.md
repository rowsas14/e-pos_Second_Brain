---
title: Reporting Read Models Feature Spec
module: reporting
feature: reporting-readmodels
owner: Backend / Reporting
status: active
last_reviewed: 2026-04-30
tags:
  - reporting
  - read-models
  - daily-summaries
  - feature-spec
source_documents:
  - Unified_Commerce_Database_Design_final_V2.docx (Module 13)
  - Unified_Commerce_Scope_V1.docx (Module 3.17 / 3.18)
---

# Reporting Read Models — Feature Spec

## Purpose

Provide fast, pre-aggregated daily operational summaries for dashboards, manager reviews, and cash reconciliation support.

## Features to Build

- Daily sales summary by outlet and channel
- Daily payment summary by payment method
- Daily inventory movement summary by outlet and variant
- Daily discount, return, and exchange summary
- Background job to rebuild summaries on transaction events
- API endpoints for authorized read access
- Permission-controlled report access
- Date range and outlet filter support

## Key Business Rules

| Rule | Behavior |
|---|---|
| Read models are populated from real transactions. | Never manually adjust; rebuild from source tables if discrepancy found. |
| Summaries are not financial reconciliation sources. | Use raw `sales`, `orders`, `payments` tables for reconciliation. |
| Report access requires permission. | `reporting.view_sales_report`, `reporting.view_payment_report`, etc. |
| Summaries are rebuilt on relevant transaction events. | Not recalculated on every API request; use event triggers or background jobs. |
| Outlet filter is tenant-scoped. | A manager can only see their allowed outlets. |

## Data Model

Tables: `daily_sales_summaries`, `daily_payment_summaries`, `daily_inventory_summaries`, `daily_discount_return_summaries`

See: [../../03-data/entities/reporting-readmodel-entities.md](../../03-data/entities/reporting-readmodel-entities.md)

## Rebuild Triggers

| Event | Affected Summary |
|---|---|
| Sale completed | daily_sales_summaries, daily_payment_summaries |
| Order paid | daily_sales_summaries, daily_payment_summaries |
| Stock movement | daily_inventory_summaries |
| Discount applied | daily_discount_return_summaries |
| Return completed | daily_discount_return_summaries, daily_inventory_summaries |
| Exchange completed | daily_discount_return_summaries |

## Acceptance Criteria

- [ ] Daily sales summary shows transaction count, gross sales, discounts, tax, net sales, refunds per outlet/channel.
- [ ] Daily payment summary shows collected/refunded by payment method.
- [ ] Daily inventory summary shows opening, total in, total out, closing balance per outlet/variant.
- [ ] Daily discount/return summary shows applications, returns, exchanges per outlet/channel.
- [ ] Reports are accessible only to authorized roles.
- [ ] Reports can be filtered by date range and outlet.
- [ ] Rebuild mechanism updates summaries when transactions occur.

## Related Files

- [../../03-data/entities/reporting-readmodel-entities.md](../../03-data/entities/reporting-readmodel-entities.md)
- [../../02-architecture/system-overview.md](../../02-architecture/system-overview.md)
