---
project: Unified E-POS + E-Commerce
folder: 05-backend
stack: .NET Web API, Clean Architecture, PostgreSQL, EF Core
status: draft
source: Uploaded BRD, schema design, backend architecture, frontend architecture
last_reviewed: 2026-04-26
---
title: Exception Handling
tags: [backend, exceptions, error-contract, logging, audit]

# Exception Handling

## Purpose

This file defines backend exception handling rules.

Read with [../04-api/error-contract.md](../04-api/error-contract.md). Controllers must stay clean and must not contain repeated try/catch blocks.

## Goal

Return safe, consistent, actionable API errors while logging enough internal detail for support and audit.

## Global Middleware

Use one global API exception middleware.

```text
Request
  -> middleware
  -> controller
  -> application service
  -> exception
  -> ExceptionMiddleware formats response
```

## Exception Types

| Exception | HTTP | Use case |
|---|---:|---|
| `ValidationException` | 400 | Invalid input or validation failure |
| `UnauthorizedException` | 401 | Missing/invalid authentication |
| `ForbiddenException` | 403 | Authenticated but not allowed |
| `NotFoundException` | 404 | Entity not found in allowed scope |
| `ConflictException` | 409 | Duplicate, concurrency, or state conflict |
| `BusinessRuleException` | 422 | Request shape valid but business rule rejected |
| `ExternalServiceException` | 502 | Payment/SMS/AI provider failure |
| `InfrastructureException` | 500 | Unexpected persistence/infrastructure failure |

## Error Response Shape

Use the API error contract.

```json
{
  "success": false,
  "error": {
    "code": "SALE_TILL_SESSION_CLOSED",
    "message": "The till session is closed.",
    "details": [],
    "traceId": "request-trace-id"
  }
}
```

## Error Code Rules

Use stable module-prefixed codes.

| Module | Example |
|---|---|
| Tenant | `TENANT_NOT_ACTIVE` |
| Auth | `AUTH_INVALID_TOKEN` |
| Feature | `FEATURE_NOT_ENABLED` |
| Sales | `SALE_TILL_SESSION_CLOSED` |
| Inventory | `INVENTORY_INSUFFICIENT_STOCK` |
| Payment | `PAYMENT_OVER_ALLOCATED` |
| Return | `RETURN_SOURCE_INVALID` |
| Sync | `SYNC_CONFLICT_REQUIRES_REVIEW` |

## Safe Message Rules

Do not expose:

- Stack traces.
- SQL queries.
- Provider secrets.
- Password/token values.
- Other tenant information.
- Raw provider payloads.

For tenant isolation failures, return `404` or `403` without saying another tenant owns the record.

## Logging Rules

Internal logs should include:

- Trace ID.
- Tenant ID when available.
- User ID when available.
- Actor type.
- Request path.
- Error code.
- Exception type.
- Stack trace internally.
- Safe external provider reference where available.

Do not log card secrets, passwords, OTP codes, or sensitive provider payloads.

## Audit-Relevant Errors

Audit failed or blocked actions involving:

- Cross-tenant access attempts.
- Platform admin misuse.
- Discount approval misuse.
- Refund/payment allocation rejection.
- Offline sync conflict.
- Feature configuration change failure.
- Stock adjustment rejection.
- AI onboarding merge/deduplication decisions.

## Validation Error Example

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "One or more validation errors occurred.",
    "details": [
      { "field": "items[0].variantId", "message": "Variant is required." }
    ],
    "traceId": "..."
  }
}
```

## Database Exception Translation

| Database condition | Application exception |
|---|---|
| Unique violation | `ConflictException` |
| Foreign key violation | `ValidationException` or `BusinessRuleException` |
| Concurrency conflict | `ConflictException` |
| Connection failure | `InfrastructureException` |

## Controller Rule

Controllers should return successful responses and let middleware handle failures.

Avoid repeated controller-level try/catch blocks.

## Related Files

- [validation-rules.md](validation-rules.md)
- [../04-api/error-contract.md](../04-api/error-contract.md)
- [offline-sync-backend-rules.md](offline-sync-backend-rules.md)
