---
title: "AI IDE Frontend Feature Implementation Guide"
folder: "16-ai-ide/"
document_type: "ai-ide-implementation-guide"
status: "active"
owner: "product-engineering"
last_reviewed: "2026-04-26"
tags:
  - ai-ide
  - frontend
  - implementation
  - react
  - typescript
  - tanstack-query
  - zustand
  - tailwind-css
  - unified-commerce
---

# AI IDE Frontend Feature Implementation Guide

## Purpose

Use this file when a feature documentation folder already exists and the next task is to implement the frontend part of that feature.

This guide tells the AI IDE which 2nd Brain files to read before frontend implementation and how to apply the frontend architecture rules.

Do not use this file to create feature documentation. For feature documentation, use [AI IDE New Feature Documentation Rules](./ai-ide-new-feature-documentation-rules-with-links.md).

---

## Frontend Stack

| Area | Stack / Rule |
|---|---|
| Framework | React |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Server state | TanStack Query |
| Client/workflow state | Zustand |
| Architecture | Feature-based frontend architecture |
| POS UI | Touchscreen-first and barcode-first |
| API source | .NET Web API backend |
| Backend authorization | Final authority |

---

## Non-Negotiable Frontend Rules

- POS UI must be touchscreen-first.
- POS workflow must be barcode-first and fast.
- Cashier workflow must minimize typing.
- Cart total and payable amount must remain visible during checkout.
- Use TanStack Query for server state.
- Use Zustand for client-side workflow state only.
- Do not store server state in Zustand.
- Do not put API calls directly inside UI components.
- Do not duplicate backend authorization logic.
- Frontend may hide unavailable actions, but backend remains final authority.
- Tenant theme and configuration must affect UI where applicable.
- Offline indicator, sync status, and queued transaction visibility must be clear for POS flows.
- Scanner, printer, and cash drawer access must stay behind frontend architecture boundaries.

---

## Files to Read Once Per Frontend Implementation Session

If this is a new AI IDE session, read these files first.

| File | Why to Read |
|---|---|
| [00-start-here/README.md](../00-start-here/README.md) | Understand the 2nd Brain entry point. |
| [00-start-here/documentation-rules.md](../00-start-here/documentation-rules.md) | Follow documentation rules if updating docs. |
| [01-product/project-scope.md](../01-product/project-scope.md) | Confirm the feature is inside approved scope. |
| [02-architecture/system-overview.md](../02-architecture/system-overview.md) | Understand the whole platform. |
| [02-architecture/frontend-architecture.md](../02-architecture/frontend-architecture.md) | Understand high-level frontend architecture. |
| [06-frontend/frontend-overview.md](../06-frontend/frontend-overview.md) | Understand frontend purpose and boundaries. |
| [06-frontend/frontend-folder-structure.md](../06-frontend/frontend-folder-structure.md) | Understand where frontend files belong. |
| [06-frontend/react-architecture-rules.md](../06-frontend/react-architecture-rules.md) | Understand React structure rules. |

If these files were already read in the same session, do not read them again unless the task is unclear.

---

## Files to Read for Every Feature Frontend Implementation

For any frontend feature implementation, read these files.

| File | Required? | Why to Read |
|---|---:|---|
| `07-modules/[module]/features/[feature]/feature-spec.md` | Yes | Main feature behaviour and implementation scope. |
| `07-modules/[module]/features/[feature]/feature-history.md` | Yes | Check known changes, bugs, and notes. |
| [04-api/api-overview.md](../04-api/api-overview.md) | Yes | Understand API boundaries. |
| [04-api/request-response-standard.md](../04-api/request-response-standard.md) | Yes | Understand backend response format. |
| [04-api/error-contract.md](../04-api/error-contract.md) | Yes | Handle errors consistently. |
| [04-api/auth-and-authorization.md](../04-api/auth-and-authorization.md) | Yes | Understand auth and RBAC expectations. |
| [04-api/tenant-context-api-rules.md](../04-api/tenant-context-api-rules.md) | Yes | Understand tenant context handling. |
| [04-api/feature-access-api-rules.md](../04-api/feature-access-api-rules.md) | Yes | Understand feature access behaviour. |
| [06-frontend/api-client-and-query-rules.md](../06-frontend/api-client-and-query-rules.md) | Yes | Implement API calls and TanStack Query correctly. |
| [06-frontend/state-management-rules.md](../06-frontend/state-management-rules.md) | Yes | Use Zustand only where appropriate. |
| [06-frontend/component-design-rules.md](../06-frontend/component-design-rules.md) | Yes | Structure components correctly. |
| [06-frontend/form-validation-rules.md](../06-frontend/form-validation-rules.md) | Yes | Apply frontend validation rules. |
| [06-frontend/frontend-naming-conventions.md](../06-frontend/frontend-naming-conventions.md) | Yes | Name files consistently. |
| [06-frontend/frontend-implementation-checklist.md](../06-frontend/frontend-implementation-checklist.md) | Yes | Final implementation checklist. |

---

## Conditional Frontend Files to Read

Read these only when the feature touches that area.

| Feature Impact | File to Read |
|---|---|
| Route or page access | [routing-and-guards.md](../06-frontend/routing-and-guards.md) |
| POS screen / cashier flow | [pos-ui-rules.md](../06-frontend/pos-ui-rules.md) |
| Offline POS behaviour | [offline-frontend-rules.md](../06-frontend/offline-frontend-rules.md) |
| Scanner / printer / cash drawer | [scanner-printer-integration.md](../06-frontend/scanner-printer-integration.md) |
| Tenant theme or config | [theme-and-configuration-rules.md](../06-frontend/theme-and-configuration-rules.md) |
| Feature visibility / role UI | [feature-access-ui-rules.md](../06-frontend/feature-access-ui-rules.md) |
| API pagination/search/filtering | [pagination-filtering-sorting.md](../04-api/pagination-filtering-sorting.md) |
| API idempotency behaviour | [idempotency-rules.md](../04-api/idempotency-rules.md) |
| API concurrency behaviour | [concurrency-rules.md](../04-api/concurrency-rules.md) |

---

## User Flow Files to Read by Frontend Feature Type

Read user-flow files only if the frontend feature affects a user workflow.

| Feature Type | User Flow |
|---|---|
| POS scan and checkout | [scan-add-pay.md](../08-user-flows/cashier/scan-add-pay.md) |
| Cash payment | [cash-payment.md](../08-user-flows/cashier/cash-payment.md) |
| Non-cash payment | [non-cash-payment.md](../08-user-flows/cashier/non-cash-payment.md) |
| Split payment | [split-payment.md](../08-user-flows/cashier/split-payment.md) |
| Discount request | [discount-request.md](../08-user-flows/cashier/discount-request.md) |
| Hold sale | [hold-sale.md](../08-user-flows/cashier/hold-sale.md) |
| Recall sale | [recall-sale.md](../08-user-flows/cashier/recall-sale.md) |
| Return | [return-flow.md](../08-user-flows/cashier/return-flow.md) |
| Exchange | [exchange-flow.md](../08-user-flows/cashier/exchange-flow.md) |
| Start till session | [start-session.md](../08-user-flows/cashier/start-session.md) |
| Close till session | [close-session.md](../08-user-flows/cashier/close-session.md) |

---

## Frontend Folder Placement

Use the uploaded frontend architecture structure.

| Concern | Correct Location |
|---|---|
| App startup | `src/bootstrap/` |
| Router and guards | `src/bootstrap/router/` |
| Layouts | `src/bootstrap/layouts/` |
| API client | `src/core/api/` |
| Auth/session helpers | `src/core/auth/` |
| Offline queue/connectivity | `src/core/offline/` |
| Scanner/printer/cash drawer bridges | `src/core/peripherals/` |
| Feature API calls | `src/features/[feature]/api/` |
| Feature components | `src/features/[feature]/components/` |
| Feature hooks | `src/features/[feature]/hooks/` |
| Feature services | `src/features/[feature]/services/` |
| Feature types | `src/features/[feature]/types/` |
| POS screen composition shells | `src/shells/` |
| Route pages | `src/pages/` |
| Zustand stores | `src/state/` |
| Shared money/tax/pricing/receipt logic | `src/shared-kernel/` |

---

## Frontend Implementation Flow

Follow this order.

1. Read the feature spec.
2. Read the feature history.
3. Read related API docs.
4. Read frontend docs relevant to the feature.
5. Read related user-flow docs if the feature affects a user workflow.
6. Identify affected pages, shells, features, state, and shared-kernel areas.
7. Create or update feature API functions.
8. Create or update TanStack Query hooks.
9. Create or update feature types.
10. Create or update feature components.
11. Use Zustand only if local workflow state is required.
12. Add route/guard changes only if the feature needs a route.
13. Add feature access UI checks for visibility.
14. Add frontend validation.
15. Add offline UI behaviour if the feature affects POS offline flow.
16. Add scanner/printer/cash drawer integration only through `core/peripherals/`.
17. Apply tenant theme/config where required.
18. Verify POS usability rules if the feature touches cashier UI.

---

## TanStack Query Rules

Use TanStack Query for:

- Fetching server data.
- Mutations.
- Cache invalidation.
- Refetching after create/update/delete.
- Server error handling.
- Pagination/search/filtering server state.

Do not use Zustand for server-owned data.

Expected files:

```text
src/features/[feature]/api/[feature]Api.ts
src/features/[feature]/api/[feature]Queries.ts
src/features/[feature]/api/[feature]Keys.ts
```

---

## Zustand Rules

Use Zustand only for client workflow state such as:

- Current cart UI state.
- Till session local UI state.
- Payment step state.
- Offline sync panel state.
- Modal/open/close UI state.
- Temporary form wizard state.
- POS workflow orchestration state.

Do not put backend-owned lists or records into Zustand when TanStack Query should own them.

---

## POS UI Rules

If the feature touches POS:

- Keep scan/search input easy to access.
- Keep cart total visible.
- Keep payable amount visible.
- Use large touch targets.
- Minimize typing.
- Show offline indicator clearly.
- Disable or label network-dependent actions while offline.
- Keep critical actions clear: Pay, Hold, Recall, Discount, Return, Exchange.
- Do not design POS like a marketing website.

---

## Feature Access UI Rules

Frontend must:

- Hide unavailable features based on tenant feature configuration.
- Hide actions the current user role cannot use.
- Prevent obvious invalid clicks.
- Show clear unavailable/disabled states where needed.

But:

```text
Frontend feature hiding is not security.
Backend authorization and feature checks remain mandatory.
```

---

## Frontend Do Not Do

Do not:

- Put API calls directly inside UI components.
- Store server state in Zustand.
- Duplicate backend business rules as final authority.
- Trust frontend-only permission checks.
- Hide tenant boundary issues in UI.
- Add unrelated screens or modules.
- Create new feature folders not required by the feature spec.
- Mix scanner/printer hardware logic inside components.
- Break POS speed with unnecessary screens.
- Add decorative UI that slows cashier workflow.
- Ignore offline state for POS features.

---

## Frontend Completion Checklist

Before marking frontend implementation ready:

- [ ] Feature spec was read.
- [ ] Feature history was checked.
- [ ] Relevant frontend docs were read.
- [ ] Related user-flow file was read if workflow is affected.
- [ ] API client uses core HTTP rules.
- [ ] TanStack Query handles server state.
- [ ] Zustand is used only for local workflow state.
- [ ] Components are placed in the correct feature folder.
- [ ] Pages and routes are added only if required.
- [ ] Guards are applied where needed.
- [ ] Feature access UI visibility is handled.
- [ ] Backend authorization is not duplicated as final authority.
- [ ] Frontend validation is helpful but backend validation remains final.
- [ ] POS UI remains fast and touch-friendly where applicable.
- [ ] Offline indicator and sync behaviour are shown where applicable.
- [ ] Scanner/printer/cash drawer integration stays behind `core/peripherals/`.
- [ ] Tenant theme/config is applied where required.
- [ ] Naming conventions are followed.
