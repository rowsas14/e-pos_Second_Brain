---
title: Authentication and Authorization
folder: 04-api
status: draft
owner: security-architecture
last_reviewed: 2026-04-25
tags: [api, jwt, rbac, permissions, feature-access]
---

# Authentication and Authorization

## Purpose

This file defines how API authentication and authorization must work for the Unified E-POS + E-Commerce platform.
The BRD requires JWT authentication, RBAC, tenant isolation, and configurable feature access.

Read before this file:

- [../02-architecture/role-permission-capability-model.md](../02-architecture/role-permission-capability-model.md)
- [tenant-context-api-rules.md](tenant-context-api-rules.md)

Read after this file:

- [feature-access-api-rules.md](feature-access-api-rules.md)
- [error-contract.md](error-contract.md)

## Identity Types

| Identity type | Source model | API boundary |
|---|---|---|
| Platform Admin | `platform_users` | Platform-only APIs. |
| Tenant Staff | `users` | Tenant, POS, backoffice APIs inside one tenant. |
| E-Commerce Customer | `customers` + customer auth account/identity | Storefront/customer APIs inside one tenant. |
| System/API/device actor | System/device context | Sync, integrations, audit, background actions where approved. |

Platform admin and tenant staff identities must remain separate.
Do not implement `is_platform_admin` on tenant staff users.

## JWT Authentication Rules

JWT must identify the authenticated actor and actor type.
For tenant staff and customers, the token must be usable to resolve a tenant context.

Minimum token/context needs:

| Context | Needed for |
|---|---|
| Actor id | User/customer/platform admin identification. |
| Actor type | Separate platform, staff, customer, system/device behavior. |
| Tenant context | Tenant-scoped authorization and data filtering. |
| Role/permission context | RBAC decision for tenant staff. |
| Outlet/till context where applicable | POS terminal workflows. |

Do not trust role, permission, or tenant values sent in request body as authorization proof.

## RBAC Rules

The schema supports roles, permissions, role permissions, tenant user roles, and outlet user roles.
APIs must enforce both permission and scope.

| Scope | Example usage |
|---|---|
| Tenant-level role | Tenant admin actions, catalog setup, configuration, reports. |
| Outlet-level role | Cashier/manager operations for a specific outlet. |
| Permission | Action-level control such as product create, discount approve, refund process. |
| Feature access | Whether the tenant/user/outlet/channel is allowed to use a feature. |

## Authorization Decision Order

1. Authenticate JWT.
2. Resolve actor type.
3. Resolve tenant context.
4. Validate actor belongs to the tenant context.
5. Validate route/resource belongs to the same tenant.
6. Validate role/permission requirement.
7. Validate feature access and tenant configuration.
8. Execute Application use case.
9. Audit sensitive actions.

## Platform Admin Rules

Platform Admin may manage tenants and feature capability assignment.
Platform Admin should not be treated as normal tenant staff.

Allowed platform concerns:

- create/activate/suspend tenant
- assign feature capabilities into tenant-facing model
- manage subscription-related availability
- support/emergency controls where approved

Platform actions that affect tenant configuration must be auditable.

## Tenant Staff Rules

A staff user belongs to exactly one tenant.
A staff user assigned to Tenant A must not operate inside Tenant B.

Tenant staff authorization must check:

- user status is active
- tenant status permits operation
- assigned tenant role or outlet role
- required permission
- feature availability for that tenant context
- outlet/till/session where POS operation requires it

## E-Commerce Customer Rules

Customer records are tenant-specific.
The same email may exist in multiple tenants as separate customer accounts.

Customer APIs must check:

- customer belongs to resolved tenant
- customer auth account belongs to same tenant
- order/cart/address/membership belongs to same tenant
- public storefront data is filtered by tenant and channel availability

## Feature Access Is Not Optional

RBAC alone is not enough because the project requires platform-admin assigned and tenant-configurable feature access.
Read [feature-access-api-rules.md](feature-access-api-rules.md) before implementing authorization policies.

## Sensitive Actions Requiring Strong Checks

- discount approval
- refund creation
- exchange difference collection/refund
- stock adjustment
- stocktake posting
- role/permission change
- feature configuration change
- offline conflict resolution
- AI onboarding commit/merge/skip decision

## Checklist

- [ ] Does the endpoint identify actor type correctly?
- [ ] Does platform admin stay separate from tenant staff?
- [ ] Does tenant staff belong to the resolved tenant?
- [ ] Does customer account belong to the resolved tenant?
- [ ] Are RBAC permissions checked?
- [ ] Is feature access checked?
- [ ] Are sensitive actions audited?
