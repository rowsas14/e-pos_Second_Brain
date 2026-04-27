---
title: API Error Contract
folder: 04-api
status: draft
owner: backend-architecture
last_reviewed: 2026-04-25
tags: [api, errors, validation, tenant-isolation, frontend]
---

# API Error Contract

## Purpose

This file defines predictable API error responses for the Unified E-POS + E-Commerce platform.
Errors must help frontend screens, POS cashier flows, admin forms, and AI coding assistants understand what failed and what action is safe next.

Read before this file:

- [request-response-standard.md](request-response-standard.md)
- [tenant-context-api-rules.md](tenant-context-api-rules.md)

## Error Envelope

Use a consistent error shape inside the standard response wrapper.

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "One or more fields are invalid.",
    "details": [],
    "fieldErrors": {
      "sku": ["SKU is required."]
    }
  },
  "meta": {
    "requestId": "req_..."
  }
}
```

## Error Categories

| Code | When to use |
|---|---|
| `VALIDATION_FAILED` | Request fields are missing, invalid, or inconsistent. |
| `AUTHENTICATION_REQUIRED` | JWT is missing, invalid, or expired. |
| `AUTHORIZATION_FAILED` | User is authenticated but lacks role/permission. |
| `FEATURE_NOT_ENABLED` | Feature is not assigned/enabled for the tenant/user/outlet/channel. |
| `TENANT_CONTEXT_REQUIRED` | Tenant context cannot be resolved. |
| `TENANT_ACCESS_DENIED` | Resource does not belong to resolved tenant or user cannot access tenant scope. |
| `RESOURCE_NOT_FOUND` | Resource does not exist or is not visible under the current tenant. |
| `CONFLICT_DETECTED` | Update conflicts with current business state. |
| `IDEMPOTENCY_CONFLICT` | Same idempotency key was reused with different request data. |
| `PAYMENT_ERROR` | Payment provider/status/allocation failure. |
| `INVENTORY_CONFLICT` | Stock, reservation, transfer, or stocktake conflict. |
| `OFFLINE_SYNC_CONFLICT` | Offline transaction cannot be safely applied automatically. |
| `IMPORT_REVIEW_REQUIRED` | AI onboarding or customer import has low-confidence/invalid records. |

## HTTP Status Mapping

| HTTP status | Project usage |
|---|---|
| `400` | Validation errors or invalid command shape. |
| `401` | Missing/invalid authentication. |
| `403` | Valid identity but blocked by role, permission, feature access, or tenant boundary. |
| `404` | Resource not visible within current tenant context. |
| `409` | Business conflict, idempotency conflict, stock conflict, sync conflict. |
| `422` | Valid JSON but business rule cannot accept the command. |
| `500` | Unexpected system failure. Do not expose internal details. |

## Tenant Safety Error Rule

When a resource belongs to another tenant, do not reveal that it exists.
Return `404 RESOURCE_NOT_FOUND` or `403 TENANT_ACCESS_DENIED` depending on the endpoint policy.

## POS Error UX Rules

| Scenario | API error behavior |
|---|---|
| Product barcode not found | Return clear not-found result suitable for cashier UI. |
| Network-dependent payment offline | Return payment unavailable error with offline-safe alternatives. |
| Till session missing | Return blocking error requiring till open flow. |
| Manager approval required | Return approval-required state, not generic failure. |
| Offline sync conflict | Return conflict payload suitable for manager review. |

## Payment Error Rules

Payment errors must not lose transaction state.
Payment APIs should return enough status to decide whether to retry, void, refund, or escalate.

Include safe fields only:

- payment id when created
- current payment status
- safe provider reference if available
- retry-safe indicator where applicable
- idempotency result where applicable

Do not expose provider secrets or raw sensitive payloads to normal clients.

## Inventory and Stock Error Rules

Inventory errors must distinguish between:

1. unavailable stock,
2. reservation conflict,
3. transfer state conflict,
4. stocktake already posted,
5. invalid movement reference,
6. offline sync conflict.

Stock movement quantity must not be negative because the schema uses positive quantity with movement type deciding direction.

## AI Onboarding Error Rules

AI onboarding import should not fail silently.
When extraction or deduplication is uncertain, return a review-required state.

Examples:

- low confidence field extraction
- duplicate candidate found
- missing required SKU/name/price/quantity depending on input profile
- image URL cannot be preserved
- user confirmation required before commit

## Error Logging and Audit

Sensitive failures should be traceable:

- authorization failures for protected actions
- discount approval failures
- payment failures
- refund allocation failures
- stock adjustment conflicts
- offline sync conflicts
- import/deduplication decisions
- feature configuration changes

Audit entity rules connect to [../03-data/entities/tax-receipt-audit-configuration-entities.md](../03-data/entities/tax-receipt-audit-configuration-entities.md).

## Checklist

- [ ] Error code is stable and machine-readable.
- [ ] Message is safe for the user's role.
- [ ] Field errors are included for forms.
- [ ] Tenant information is not leaked.
- [ ] POS error can be understood by non-technical cashiers.
- [ ] Sensitive business failures are logged or auditable.
