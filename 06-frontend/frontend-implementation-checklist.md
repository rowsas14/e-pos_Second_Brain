---
title: Frontend Implementation Checklist
owner: Frontend Team
status: draft
last_reviewed: 2026-04-26
tags:
  - frontend
  - checklist
  - implementation
  - qa
---

# Frontend Implementation Checklist

## Purpose

This file provides a practical checklist before implementing or reviewing frontend work.
Use it for POS, E-Commerce, admin, inventory, payment, return, configuration, reporting, and onboarding screens.

## Read before this

- [frontend-overview.md](frontend-overview.md)
- [frontend-folder-structure.md](frontend-folder-structure.md)
- [react-architecture-rules.md](react-architecture-rules.md)

## Checklist: folder placement

- [ ] Page is placed under `pages/`.
- [ ] Feature-specific UI is placed under `features/<feature>/components/`.
- [ ] POS region UI is placed under `shells/` when it is a stable POS screen section.
- [ ] API calls are placed under `features/<feature>/api/` or `core/api/`.
- [ ] Scanner/printer/cash drawer code is placed under `core/peripherals/`.
- [ ] Offline monitor/queue code is placed under `core/offline/`.
- [ ] Shared calculations are placed under `shared-kernel/`.

## Checklist: routing and guards

- [ ] Route uses the correct layout: `AuthLayout`, `POSLayout`, or `AdminLayout`.
- [ ] `AuthGuard` is used for protected pages.
- [ ] `RoleGuard` or permission check is used for restricted pages.
- [ ] Feature access is checked for configurable features.
- [ ] `TillSessionGuard` is used for POS operational pages that require an open till.
- [ ] Direct URL access is blocked for unauthorized users.
- [ ] Platform Admin and Tenant Admin routes are not mixed incorrectly.

## Checklist: API and TanStack Query

- [ ] API call uses the shared HTTP client.
- [ ] Query keys are defined in a feature key file.
- [ ] Server state uses TanStack Query.
- [ ] Mutations invalidate affected queries.
- [ ] Idempotency key is used for payment/order/offline/import/return/exchange flows where required.
- [ ] API errors are mapped to UI-safe messages.
- [ ] Tenant context is included according to API rules.

## Checklist: Zustand state

- [ ] Zustand is used only for client workflow/UI/session/offline state.
- [ ] Product/customer/report/server collections are not stored as primary Zustand state.
- [ ] Cart workflow state is clear and reset safely.
- [ ] Offline queue display state is separate from backend sync authority.
- [ ] Store names follow the approved convention.
- [ ] Orchestration code is not inside visual components.

## Checklist: POS UI

- [ ] Barcode/search workflow is prominent.
- [ ] Cart is visible during product selection.
- [ ] Payable total remains visible during checkout.
- [ ] Payment action is clear and fast.
- [ ] Touch targets are large enough for cashier use.
- [ ] Common cashier actions do not require deep navigation.
- [ ] Offline indicator is visible.
- [ ] Network-dependent payments are disabled when offline.
- [ ] Receipt print/send action is clear.

## Checklist: feature access

- [ ] Access uses permission and feature keys, not hard-coded role names.
- [ ] Default role assumptions are not hard-coded.
- [ ] Disabled feature state is handled.
- [ ] User lacks permission state is handled.
- [ ] Backend authorization is still required for every sensitive mutation.
- [ ] Tenant/outlet/user scope is respected.

## Checklist: forms and validation

- [ ] Required fields show immediate validation.
- [ ] Backend validation errors are displayed clearly.
- [ ] Form state is not lost after validation failure.
- [ ] Product/variant forms respect SKU/barcode/price basics.
- [ ] Payment forms validate amount/split totals before submit.
- [ ] Return/exchange forms validate selected source lines and quantities.
- [ ] Configuration forms respect tenant/outlet/channel/user scope.

## Checklist: offline behavior

- [ ] Online/offline state is shown.
- [ ] Offline-safe POS sale can be queued where supported.
- [ ] Queue count is visible.
- [ ] Sync status is visible.
- [ ] Failed/conflict sync state is visible.
- [ ] Queue submission order is preserved.
- [ ] Duplicate submission protection is considered.
- [ ] Manager review state is shown when backend reports conflict.

## Checklist: peripherals

- [ ] Scanner input is handled through `scannerListener.ts`.
- [ ] Printer action is handled through `printerBridge.ts`.
- [ ] Cash drawer action is handled through `cashDrawer.ts`.
- [ ] Peripheral failures do not crash POS workflow.
- [ ] Cash drawer action is tied to valid workflow and permission.

## Checklist: theme/configuration

- [ ] Tenant theme tokens are applied through `ThemeProvider`.
- [ ] POS critical contrast is preserved.
- [ ] Feature flags affect routes/actions.
- [ ] Tenant settings are scoped correctly.
- [ ] Missing theme/config has safe fallback.

## Final review questions

1. Can a non-technical cashier complete the workflow quickly?
2. Does the screen behave correctly for tenant-scoped users?
3. Does the UI hide disabled features without pretending to be security?
4. Does the backend remain authority for tenant, payment, stock, return, exchange, and audit rules?
5. Does offline behavior clearly tell the cashier what is happening?

## Related files

- [routing-and-guards.md](routing-and-guards.md)
- [pos-ui-rules.md](pos-ui-rules.md)
- [offline-frontend-rules.md](offline-frontend-rules.md)
