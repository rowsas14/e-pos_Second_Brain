---
title: "Tenant / Outlet Context Feature Specification"
folder: "07-modules/identity-access/features/tenant-outlet-context/"
template_type: "feature-spec"
status: "active"
owner: "product-engineering"
last_reviewed: "2026-04-27"
tags: [feature-spec, unified-commerce, identity-access, tenancy, multi-tenant]
---
# Tenant / Outlet Context Feature Specification

## 1. Purpose
Define the frontend mechanism for managing tenant and outlet context. This ensures that every operation in the UI is scoped to the correct tenant and location, enforcing strict multi-tenant isolation and operational accuracy.

## 2. Related Documents
- [Tenancy Model](../../../../02-architecture/tenancy-model.md)
- [Routing and Guards](../../../../06-frontend/routing-and-guards.md)
- [Frontend Overview](../../../../06-frontend/frontend-overview.md)
- [State Management Rules](../../../../06-frontend/state-management-rules.md)
- [Feature History](./feature-history.md)

## 3. Problem Statement
1. Without a clear tenant context, data leakage across customers is possible.
2. POS operations require an outlet context (store/warehouse) to track sales, inventory, and till sessions accurately.
3. Users need a simple way to select their active outlet when logging in if they have access to multiple locations.

## 4. Scope
### In Scope
- [x] Session store for tenant, outlet, user, and role details.
- [x] Dummy data for tenants and outlets.
- [x] Outlet Selection Page for choosing the active location.
- [x] Outlet Guard to prevent POS access without a selected outlet.
- [x] Persistent storage of selected context (session-based).

### Out of Scope
- [ ] Real OAuth2/JWT authentication flow.
- [ ] Backend outlet access verification API.
- [ ] Platform Admin global tenant switching.

## 5. Actors and Permissions
| Actor / Role | Access Needed | Notes |
|---|---|---|
| Tenant Staff | Read | Access to their assigned tenant and selected outlet. |
| Platform Admin | Read/Write | Access to any tenant for support (not in initial scope). |

Rules:
- Required permission codes: `identity.view_outlets`
- Backend authorization required: `Yes`

## 6. Business Rules
1. **Tenant Binding**: A staff user belongs to exactly one tenant and cannot see other tenants' data.
2. **Outlet Requirement**: POS, Inventory, and Return operations MUST have an active outlet context.
3. **Session Persistence**: The selected outlet context should persist during the session but can be changed if the user has permissions for multiple outlets.
4. **Platform Separation**: Platform Admin routes and Tenant Staff routes must remain strictly separated.

## 7. User Workflow
1. User logs in (Dummy Login for now).
2. System identifies the tenant context.
3. If the user has access to multiple outlets, they are redirected to the `OutletSelectPage`.
4. User selects an outlet.
5. `OutletGuard` verifies the selection and allows access to the POS.

## 8. Validation Rules
| Validation | Layer | Failure Behaviour |
|---|---|---|
| Tenant ID presence | Frontend + Backend | Redirect to Login. |
| Outlet ID presence | Frontend | Redirect to Outlet Selection. |
| User-Outlet mapping | Backend | Reject access to unauthorized outlets. |

## 9. Data Model Impact
| Entity / Table | C | R | U | D | Notes |
|---|---:|---:|---:|---:|---|
| tenants | | R | | | Load tenant metadata. |
| outlets | | R | | | List available outlets for the user. |

## 10. API Impact
| API Area | Endpoint / Action | Notes |
|---|---|---|
| List | GET /api/v1/identity/my-outlets | Retrieve outlets assigned to the current user. |

## 11. Backend Impact
N/A (Frontend foundation stage).

## 12. Frontend Impact
| Frontend Area | Impact |
|---|---|
| `src/state/` | `session.store.ts` update to hold context. |
| `src/bootstrap/router/` | `OutletGuard.tsx` implementation. |
| `src/pages/` | `OutletSelectPage.tsx` implementation. |

## 13. Offline / Sync Impact
```text
Offline impact: Yes
```
Active tenant and outlet IDs must be available offline to scope local transactions.

## 14. Audit and Reporting Impact
Every transaction record must include `tenantId` and `outletId`.

## 15. Acceptance Checklist
- [x] Session store holds tenant/outlet IDs.
- [x] `OutletSelectPage` works with dummy data.
- [x] `OutletGuard` protects POS routes.
- [x] No cross-tenant hardcoding.

## 16. Open Questions
- Should we allow switching outlets without logging out? (Yes, if user has multiple assigned).
