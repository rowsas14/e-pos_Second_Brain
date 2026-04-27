---
title: Pagination Filtering and Sorting
folder: 04-api
status: draft
owner: backend-architecture
last_reviewed: 2026-04-25
tags: [api, pagination, filtering, sorting, list-endpoints]
---

# Pagination, Filtering, and Sorting

## Purpose

This file defines list endpoint rules for catalog, customers, inventory, sales, orders, payments, returns, exchanges, reports, and audit views.
The goal is predictable API behavior for React feature pages and safe backend query design with tenant isolation.

Read before this file:

- [request-response-standard.md](request-response-standard.md)
- [../03-data/indexing-strategy.md](../03-data/indexing-strategy.md)

## List Response Shape

Use collection data with pagination metadata.

```json
{
  "success": true,
  "data": [],
  "error": null,
  "meta": {
    "page": 1,
    "pageSize": 25,
    "totalCount": 100,
    "hasNextPage": true
  }
}
```

For very large or time-ordered datasets, cursor pagination may be introduced during detailed design.
Do not mix pagination styles within the same endpoint without a clear reason.

## Standard Query Parameters

| Parameter | Purpose |
|---|---|
| `page` | Page number for page-based lists. |
| `pageSize` | Number of records per page. |
| `sortBy` | Allowed sort field. |
| `sortDirection` | `asc` or `desc`. |
| `search` | Text search where supported. |
| `status` | Filter by business status. |
| `from` / `to` | Date/time range filter where relevant. |
| `outletId` | Outlet-scoped filter where relevant. |
| `channel` | POS/E-Commerce/channel filter where relevant. |

## Tenant Filter Rule

Every tenant-scoped list query must apply tenant filtering before applying business filters.
The client must not be able to remove the tenant filter.

## Module Filter Examples

| Endpoint type | Useful filters |
|---|---|
| Products | search, category, brand, status, channel, sellable flags. |
| Variants | product, SKU, barcode, status. |
| Inventory balances | outlet, variant, low-stock state. |
| Stock movements | outlet, variant, movement type, reference type, date range. |
| Sales | outlet, till session, status, date range, customer. |
| Orders | status, payment status, fulfillment status, date range, customer. |
| Payments | purpose, direction, status, method, date range. |
| Returns | status, source sale/order, outlet, date range. |
| Exchanges | status, outlet, date range, difference direction. |
| Audit logs | actor type, entity type, action, date range. |

## Sorting Rules

1. Allow sorting only on indexed or safe fields.
2. Default newest business documents by created/placed/completed time where relevant.
3. Do not allow arbitrary SQL column names from client input.
4. Map public sort keys to server-side columns.

Example sort key mapping:

| Public key | Server concept |
|---|---|
| `createdAt` | `created_at` |
| `name` | `name` |
| `status` | `status` |
| `saleNumber` | `sale_number` |
| `orderNumber` | `order_number` |

## Search Rules

Search must be tenant-scoped.
Catalog search may support product name, SKU, barcode, category, or brand depending on endpoint.
POS scan/search must be optimized for barcode-first lookup and cashier speed.

Do not run broad unbounded search across tenants.

## Reporting Lists

Reports must be filtered by tenant and usually by date range.
Outlet and channel filters are important because the BRD requires outlet-wise and channel-wise reporting.

Report APIs should clearly state whether values are based on:

- sales
- orders
- payments
- returns
- stock movements
- offline sync outcomes
- import results

## Frontend Integration

TanStack Query cache keys should include all filters and pagination parameters.
Zustand state may store selected outlet, current till session, UI filters, or POS offline state.

Do not make frontend infer missing pagination metadata.

## Checklist

- [ ] Tenant filter is mandatory and server-side.
- [ ] Page size has a safe maximum.
- [ ] Sort fields are allow-listed.
- [ ] Filters match real schema fields.
- [ ] POS scan/search endpoints are optimized separately from admin browse lists.
- [ ] Report queries use date/outlet/channel filters where relevant.
- [ ] Index strategy supports the endpoint.
