---
title: Start Till Session User Flow
owner: Product / UX / Engineering
status: draft
last_reviewed: 2026-04-26
tags:
  - unified-commerce
  - cashier
  - user-flow
  - pos
  - till-session
  - cashier
---

# Start Till Session User Flow

## Purpose

This flow defines how a cashier opens a POS till session before billing. It connects cashier identity, outlet assignment, till availability, opening cash float, and the session context required by later POS sales.

## Related Documents

Read before editing this flow:

- Start guide: `../../00-start-here/README.md`
- Product scope: `../../01-product/project-scope.md`
- Architecture overview: `../../02-architecture/system-overview.md`
- Tenancy model: `../../02-architecture/tenancy-model.md`
- API rules: `../../04-api/api-overview.md`
- Backend rules: `../../05-backend/backend-overview.md`
- Frontend rules: `../../06-frontend/frontend-overview.md`
- User-flow template: `../../12-templates/user-flow-template.md`

Read next when implementing:

- POS UI rules: `../../06-frontend/pos-ui-rules.md`
- Feature access API rules: `../../04-api/feature-access-api-rules.md`
- Tenant context API rules: `../../04-api/tenant-context-api-rules.md`
- Data model: `../../03-data/database-overview.md`


## Flow Summary

| Field | Value |
|---|---|
| Flow name | Start till session |
| Module | POS / Till Session |
| Primary actor | Cashier |
| Channel | POS |
| Trigger | Cashier starts work at a till |
| Result | One open till session is available for the cashier/till |
| Offline support | Partial: active session data must support offline billing; opening a new session needs backend validation |

## Preconditions

- Cashier is authenticated as a tenant-bound staff user.
- Cashier has access to the selected outlet and till through tenant/outlet role assignment.
- Till exists under the same tenant and outlet.
- No open session already exists for the selected till.
- Opening float is entered or confirmed according to tenant configuration.

## Main Flow

```text
Login → Select outlet/till → Enter opening float → Validate tenant/outlet/till → Create till_session(open) → POS ready
```

## Detailed Steps

| Step | Actor / System | Action | Validation / Rule | Result |
|---:|---|---|---|---|
| 1 | Cashier | Opens POS app and selects outlet/till | Cashier must belong to same tenant | Till opening screen shown |
| 2 | System | Checks auth, role, feature access, and outlet assignment | Staff user must be tenant-bound | Allowed or denied |
| 3 | Cashier | Enters opening float | Amount must be valid money value | Float captured |
| 4 | API | Submits open-session request | One open session per till is allowed | Request accepted or rejected |
| 5 | Application | Creates till session | `till_id` cannot already have status `open` | Session created |
| 6 | Frontend | Stores active session context | Session, outlet, till, cashier visible | POS billing unlocked |

## Alternate Flows

| Case | Trigger | System Behavior | User Outcome |
|---|---|---|---|
| Till already open | Another session exists for till | Reject new open request | Cashier must use existing session or manager resolves |
| Cashier not assigned to outlet | Role/outlet mismatch | Deny access | Show safe access message |
| Offline app start | No backend connection | Allow only if a valid active session is already cached | Cashier can continue existing offline session only |

## Error and Recovery Behavior

| Error | Message / Handling | Recovery |
|---|---|---|
| Permission denied | Cashier is not allowed to open this till | Ask manager or tenant admin |
| Invalid opening float | Float must be zero or positive amount | Correct amount and retry |
| Till unavailable | Till inactive, maintenance, or already open | Select another till or manager resolves |


## Permissions and Feature Access

| Action | Permission / Feature | Scope |
|---|---|---|
| Open till session | `pos.till_session.open` | Tenant + outlet |
| Select outlet/till | `pos.till.access` | Tenant + outlet |
| Use POS billing | POS feature enabled for tenant/outlet | Tenant + outlet |


## Data Impact

| Data Area / Entity | Read | Create | Update | Notes |
|---|---:|---:|---:|---|
| `users` | Yes | No | No | Cashier must be tenant-bound |
| `outlet_user_roles` | Yes | No | No | Outlet assignment and role scope |
| `tills` | Yes | No | No | Till belongs to same tenant/outlet |
| `till_sessions` | Yes | Yes | No | New session status `open` with opening float |
| `audit_logs` | No | Yes | No | Session opening may be logged |


## Frontend Behavior

| UI Area | Behavior |
|---|---|
| Page / shell | `TillOpenPage` before `POSPage` |
| Primary action | Large touch button: Open Session |
| State owner | Zustand `session.store.ts` and `till.store.ts` for active session context |
| Server state | TanStack Query for outlets/tills/session lookup |
| Error state | Blocking message; POS billing remains locked |
| Success state | Redirect to POS screen with outlet/till/session visible |


## Backend Behavior

| Layer | Responsibility |
|---|---|
| API | Validate JWT, tenant context, outlet/till access, and open-session request |
| Application | Orchestrate open session and enforce one-open-session-per-till rule |
| Domain | Till session cannot be opened in an invalid state |
| Infrastructure | EF Core transaction persists `till_sessions` and audit entry |


## Offline / Sync Behavior

| Area | Expected Behavior |
|---|---|
| Offline availability | Partial |
| Local storage | Active session context must be available for offline billing |
| Queue event | New session opening is not defined as safe unless tenant policy explicitly supports it |
| Auto sync | Existing active session sales sync under this session |
| Conflict handling | Duplicate/open-session conflict requires manager review or backend rejection |

## Audit and Reporting

- Record session opened timestamp, cashier, till, outlet, and opening float.
- Daily sales and cash tracking depend on correct session context.
- Manager dashboard can use session state to monitor active tills.


## Completion Criteria

- [ ] Cashier can open a valid session.
- [ ] Duplicate open session is prevented.
- [ ] Tenant and outlet boundaries are enforced.
- [ ] POS screen is locked until session is active.
- [ ] Session context is available for offline billing.

