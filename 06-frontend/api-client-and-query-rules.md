---
title: API Client and TanStack Query Rules
owner: Frontend Team
status: draft
last_reviewed: 2026-04-26
tags:
  - frontend
  - api-client
  - tanstack-query
  - server-state
---

# API Client and TanStack Query Rules

## Purpose

This file defines how the frontend calls the .NET Web API and manages server state using TanStack Query.
Use this before creating feature API files, query keys, mutations, invalidation logic, or error handling.

## Read before this

- [../04-api/api-overview.md](../04-api/api-overview.md)
- [../04-api/request-response-standard.md](../04-api/request-response-standard.md)
- [../04-api/tenant-context-api-rules.md](../04-api/tenant-context-api-rules.md)

## Read after this

- [state-management-rules.md](state-management-rules.md)
- [form-validation-rules.md](form-validation-rules.md)

## Source folder placement

```text
core/api/
├── http.ts
├── endpoints.ts
└── queryClient.ts

features/<feature>/api/
├── <feature>Api.ts
├── <feature>Queries.ts
└── <feature>Keys.ts
```

## API client rules

`core/api/http.ts` should be the single HTTP client wrapper for backend calls.
It should handle:

- base API URL;
- JWT access token attachment;
- request correlation or idempotency header where required;
- safe parsing of API errors;
- tenant context header or route context according to API rules;
- network failure handling for UI feedback.

Do not create multiple unrelated HTTP clients inside features.

## Endpoint constants

`core/api/endpoints.ts` should centralize endpoint paths or route builders.
Feature files may use route builders to avoid string duplication.

Example pattern:

```ts
export const endpoints = {
  products: {
    list: "/api/v1/products",
    byId: (id: string) => `/api/v1/products/${id}`,
  },
};
```

API versioning rules belong to backend API documentation, but frontend route strings must follow the active API version defined there.

## TanStack Query responsibility

Use TanStack Query for server state:

- products and variants;
- prices returned by API;
- customers;
- inventory balances;
- orders;
- sales lookup;
- receipts;
- reports;
- tenant settings;
- feature flags;
- payment status;
- return and exchange records.

Do not store these collections as long-lived Zustand state.

## Query key rules

Query keys must include tenant-sensitive scope where required.

Example shape:

```ts
export const productKeys = {
  all: ["products"] as const,
  list: (filters: ProductFilters) => ["products", "list", filters] as const,
  detail: (id: string) => ["products", "detail", id] as const,
};
```

When outlet or channel affects data, include that scope in the key.

Examples:

- outlet inventory balance;
- POS price list;
- online availability;
- till session current state.

## Mutation rules

Use mutations for commands that change backend state:

| Mutation | Required behavior |
|---|---|
| Create/update product | invalidate product list/detail and related price/image data. |
| Add stock movement | invalidate inventory balance and stock movement history. |
| Complete sale | invalidate sale, inventory, receipt, payment, report summaries. |
| Capture payment | invalidate payment status and related sale/order allocation. |
| Process return/exchange | invalidate original transaction, return/exchange, inventory, payment/refund data. |
| Sync offline queue | invalidate POS sale, inventory, receipts, reports, offline queue result. |

## Idempotency-sensitive actions

For actions that may be retried, include an idempotency key when the API contract requires it.

Relevant flows:

- payment capture;
- order placement;
- sale completion;
- offline sync submission;
- product import confirmation;
- return/refund processing;
- exchange difference payment.

## Tenant context handling

The frontend must not trust user input for tenant selection on tenant-scoped APIs.
Use authenticated session context and API rules.

For Platform Admin screens, clearly separate platform-level API calls from tenant-level calls.

## Error handling

API errors should be normalized into UI-safe messages.

| Error type | UI behavior |
|---|---|
| validation error | show field-level or form-level messages. |
| unauthorized | redirect to login/session recovery. |
| forbidden | show access denied or hide restricted action. |
| feature disabled | show feature unavailable message. |
| conflict | show conflict message and next action. |
| offline/network error | show offline banner and retry/queue options if valid. |


## Do not

- Do not call `fetch` or `axios` directly inside components.
- Do not duplicate API response parsing in every feature.
- Do not put server collections in Zustand.
- Do not fake successful payment or stock update before backend confirmation.
- Do not use optimistic updates for audit-sensitive financial workflows unless explicitly designed and reversible.

## Related files

- [state-management-rules.md](state-management-rules.md)
- [../04-api/idempotency-rules.md](../04-api/idempotency-rules.md)
- [../04-api/error-contract.md](../04-api/error-contract.md)
