---
title: [Flow Name] User Flow
owner: Product / UX / Engineering
status: draft
last_reviewed: [YYYY-MM-DD]
tags:
  - unified-commerce
  - [module-name]
  - user-flow
---

# [Flow Name] User Flow

## Purpose

Use this template to document a real user workflow in the Unified E-POS + E-Commerce platform.
A completed flow must show actor, permissions, data changes, success/failure behavior, tenant rules, feature configuration, and offline-first POS behavior where relevant.

## Related Documents

- Start here: `../../00-start-here/README.md`
- Product scope: `../../01-product/project-scope.md`
- Feature spec: `./feature-spec.md`
- Feature history: `./feature-history.md`
- Backend: `../../05-backend/backend-architecture.md`
- Frontend: `../../06-frontend/frontend-architecture.md`

Update links to match the actual module folder.

## Flow Summary

| Field | Value |
|---|---|
| Flow name | [Flow name] |
| Module | [Module name] |
| Primary actor | [Platform Admin / Tenant Admin / Manager / Cashier / Inventory Staff / E-Commerce Staff / Customer] |
| Channel | [POS / E-Commerce / Backoffice / API] |
| Trigger | [What starts the flow] |
| Result | [What successful completion produces] |
| Offline support | [Yes / No / Partial / Not applicable] |

## Preconditions

- [Precondition 1]
- [Precondition 2]
- [Precondition 3]

Project checks:

- [ ] Tenant context is known.
- [ ] Actor identity is valid.
- [ ] Required role or feature permission is available.
- [ ] Required outlet/channel context is known where applicable.
- [ ] POS local data is available if this flow works offline.

## Main Flow

```text
Start → Actor action → Tenant/permission/input validation → Business action → Data/state update → Success → End
```

## Detailed Steps

| Step | Actor / System | Action | Validation / Rule | Result |
|---:|---|---|---|---|
| 1 | [Actor] | [Action] | [Rule] | [Result] |
| 2 | System | [Action] | [Rule] | [Result] |
| 3 | System | [Action] | [Rule] | [Result] |

## Alternate Flows

| Case | Trigger | System Behavior | User Outcome |
|---|---|---|---|
| [Case name] | [Trigger] | [Behavior] | [Outcome] |

Consider permission denied, tenant mismatch, product not found, barcode failure, insufficient stock, payment failure, offline mode, sync conflict, or duplicate import record.

## Error and Recovery Behavior

| Error | Message / Handling | Recovery |
|---|---|---|
| [Error] | [Handling] | [Recovery action] |

Rules:

- Errors must be understandable to non-technical users where this is a cashier or tenant admin flow.
- Tenant isolation errors must not expose another tenant's data.
- Offline errors must show whether the action is queued, blocked, or requires manager review.

## Permissions and Feature Access

| Action | Permission / Feature | Scope |
|---|---|---|
| [Action] | [permission or feature key] | [tenant/outlet/channel/user] |

Access rules:

- Platform admin assigns feature capability into the tenant operating model.
- Tenant configuration controls approved features inside tenant scope.
- Default roles may have default rights, but role permissions must be configurable per tenant.
- Staff users must not operate across tenants.

## Data Impact

| Data Area | Read | Create | Update | Notes |
|---|---:|---:|---:|---|
| [Entity/Table] | [Yes/No] | [Yes/No] | [Yes/No] | [Tenant/variant/payment/inventory notes] |

Schema reminders:

- Pricing, stock, cart, sale, and order flows use `variant_id`.
- Inventory changes use stock movement rules where applicable.
- Payments must respect direction, purpose, status, and allocation rules.
- Returns and exchanges remain separate audited documents.

## Frontend Behavior

| UI Area | Behavior |
|---|---|
| Page / shell | [Page or shell name] |
| Primary action | [Main button or scan action] |
| State owner | [TanStack Query / Zustand / local component state] |
| Loading state | [Behavior] |
| Error state | [Behavior] |
| Success state | [Behavior] |

POS UX checklist:

- [ ] Barcode-first interaction is preserved.
- [ ] Touch targets are large enough for cashier use.
- [ ] Total/payable amount remains visible.
- [ ] Typing is minimized.
- [ ] Offline indicator is visible when disconnected.

## Backend Behavior

| Layer | Responsibility |
|---|---|
| API | [Endpoint, authorization, request/response] |
| Application | [Use case orchestration, validation, transaction] |
| Domain | [Business invariant] |
| Infrastructure | [EF Core persistence, external integration] |

## Offline / Sync Behavior

| Area | Expected Behavior |
|---|---|
| Offline availability | [Available / Blocked / Partial] |
| Local storage | [What must be cached] |
| Queue event | [What is queued] |
| Auto sync | [What syncs when online] |
| Conflict handling | [Auto resolve / manager review / block] |

## Audit and Reporting

- [Audit event]
- [Report impact]
- [Manager visibility]

Sensitive actions such as discounts, refunds, stock adjustments, conflict resolution, feature configuration, and deduplication decisions must be traceable.

## Completion Criteria

- [ ] User can complete the main flow.
- [ ] Permission denial is handled.
- [ ] Tenant boundary is preserved.
- [ ] Validation errors are clear.
- [ ] Data changes match schema rules.
- [ ] Frontend state behavior is clear.
- [ ] Backend transaction behavior is clear.
- [ ] Offline/sync behavior is clear where relevant.
- [ ] Audit/reporting impact is defined.

## Open Questions

| Question | Owner | Status |
|---|---|---|
| [Question] | [Owner] | [Pending / Resolved] |
