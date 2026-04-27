---
title: Close Till Session User Flow
owner: Product / UX / Engineering
status: draft
last_reviewed: 2026-04-26
tags:
  - unified-commerce
  - cashier
  - user-flow
  - pos
  - till-session
  - closing
---

# Close Till Session User Flow

## Purpose

This flow defines how a cashier closes a till session, counts cash, records expected/counted values, identifies variance, and makes the session unavailable for further billing. Closing supports daily sales and cash reconciliation.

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
| Flow name | Close till session |
| Module | POS / Till Session |
| Primary actor | Cashier |
| Channel | POS |
| Trigger | Cashier ends shift or till operation |
| Result | Till session is closed with cash summary and variance where applicable |
| Offline support | Partial: local close can be queued, but central reports finalize after sync |

## Preconditions

- Cashier has an open till session.
- Cashier has permission to close the session.
- No active payment flow is in progress.
- Pending held/active cart state is resolved according to tenant policy.
- Cash count is entered for cash-enabled tills.


## Main Flow

```text
Open close screen → Review session summary → Count cash → Submit close → Calculate variance → Close session → Sync/report
```

## Detailed Steps

| Step | Actor / System | Action | Validation / Rule | Result |
|---:|---|---|---|---|
| 1 | Cashier | Opens Till Close screen | Active till session required | Summary displayed |
| 2 | System | Shows sales/payment/cash summary | Data scoped to session/tenant/outlet | Cashier reviews |
| 3 | Cashier | Enters counted cash | Numeric money value required | Count captured |
| 4 | Application | Calculates expected cash and variance | Cash payments/cash movements considered | Variance known |
| 5 | Cashier | Confirms close | Permission and session status checked | Close submitted |
| 6 | Application | Updates `till_sessions` to closed | Closed session cannot accept new sales | Till closed |
| 7 | System | Shows closure result | Pending sync if offline | Cashier sees status |

## Alternate Flows

| Case | Trigger | System Behavior | User Outcome |
|---|---|---|---|
| Cash variance | Count differs from expected | Show variance; manager may review | Session can close based on policy |
| Pending offline sales | Unsynced sales exist | Show pending sync warning | Central report finalizes after sync |
| Active held sale | Held sale remains | Show warning or require manager policy | Cashier resolves before close if required |

## Error and Recovery Behavior

| Error | Message / Handling | Recovery |
|---|---|---|
| No open session | Close requested with no open session | Return to session selection |
| Invalid cash count | Counted amount missing/negative | Correct value |
| Close failed | Backend/session conflict | Keep session open and retry after refresh |


## Permissions and Feature Access

| Action | Permission / Feature | Scope |
|---|---|---|
| Close till session | `pos.till_session.close` | Tenant + outlet + till |
| View session summary | `pos.till_session.view` | Tenant + outlet + till |
| Review variance | Manager permission if configured | Tenant + outlet |


## Data Impact

| Data Area / Entity | Read | Create | Update | Notes |
|---|---:|---:|---:|---|
| `till_sessions` | Yes | No | Yes | Expected cash, counted cash, variance, status closed |
| `payments` | Yes | No | No | Session payment summary |
| `cash_movements` | Yes | No | No | Non-sale cash events |
| `sales` | Yes | No | No | Completed sales for session |
| `audit_logs` | No | Yes | No | Session closure and variance trace |


## Frontend Behavior

| UI Area | Behavior |
|---|---|
| Page / shell | `TillClosePage`, `TillSessionShell` |
| Primary action | Close Session button after cash count |
| State owner | TanStack Query for summary; Zustand `session.store.ts` after close |
| Offline state | Show pending sync/queued close status |
| Error state | Do not mark session closed locally unless close/queue succeeds |
| Success state | POS billing locked and session closed shown |


## Backend Behavior

| Layer | Responsibility |
|---|---|
| API | Close session endpoint validates tenant/outlet/till and active status |
| Application | Calculate cash summary, variance, and close transaction |
| Domain | Closed session cannot accept new sales |
| Infrastructure | Persist session update and audit through EF Core transaction |


## Offline / Sync Behavior

| Area | Expected Behavior |
|---|---|
| Offline availability | Partial |
| Local storage | Local sales/payments/cash movements and session close request |
| Queue event | Close-session event may be queued if local policy allows |
| Auto sync | Upload pending sales before or with session close according to sync order |
| Conflict handling | Server/session mismatch or missing sales requires manager review |

## Audit and Reporting

- Session close affects daily closing, cash variance, cashier performance, and sales summaries.
- Cash variance and offline pending sync are manager-visible.
- Closure must be auditable with cashier, outlet, till, and timestamps.


## Completion Criteria

- [ ] Session can close only when active.
- [ ] Counted cash and variance are captured.
- [ ] Closed session blocks new sales.
- [ ] Pending sync is visible.
- [ ] Audit/reporting impact is clear.

