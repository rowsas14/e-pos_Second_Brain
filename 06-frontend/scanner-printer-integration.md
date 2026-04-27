---
title: Scanner and Printer Integration
owner: Frontend Team
status: draft
last_reviewed: 2026-04-26
tags:
  - frontend
  - peripherals
  - scanner
  - printer
  - pos
---

# Scanner and Printer Integration

## Purpose

This file defines frontend boundaries for barcode scanner, receipt printer, and cash drawer integration.
It keeps hardware interaction out of random UI components and aligned with the uploaded frontend architecture.

## Read before this

- [pos-ui-rules.md](pos-ui-rules.md)
- [frontend-folder-structure.md](frontend-folder-structure.md)

## Read after this

- [offline-frontend-rules.md](offline-frontend-rules.md)
- [component-design-rules.md](component-design-rules.md)

## Source folder

Peripheral code belongs in:

```text
core/peripherals/
├── printerBridge.ts
├── scannerListener.ts
└── cashDrawer.ts
```

Feature components should consume peripheral events through hooks/services, not direct hardware/browser code.

## Barcode scanner boundary

`scannerListener.ts` should provide a clean frontend boundary for barcode scanner input.

Expected responsibility:

- listen for scanner-like input;
- normalize scanned value;
- ignore empty/invalid scan events;
- expose scan event to POS workflow;
- avoid coupling scanner behavior to one component.

## Scanner-to-cart flow

```text
Scanner input
  ↓
scannerListener.ts
  ↓
cart.orchestrator.ts
  ↓
variant lookup by barcode/SKU
  ↓
cart.store update
  ↓
CartShell and NotificationShell update
```

## Scanner UI feedback

After scan:

| Result | UI behavior |
|---|---|
| exact match | add/update cart line and show success feedback. |
| no match | show product not found and allow manual search. |
| inactive variant | show unavailable message. |
| feature/permission blocked | show action unavailable. |
| offline lookup unavailable | show clear offline limitation. |

## Receipt printer boundary

`printerBridge.ts` should abstract receipt printing.

Expected responsibility:

- receive receipt payload or printable content from receipt feature;
- send it to the configured print bridge/browser/device path;
- return success/failure status;
- keep UI informed about print failure without crashing the POS flow.

Receipt content should come from receipt/invoice rules, not be hard-coded inside printer bridge.

## Receipt print flow

```text
Sale/payment completed or queued
  ↓
receipt data available
  ↓
ReceiptShell action
  ↓
printerBridge.ts
  ↓
print result
  ↓
NotificationShell feedback
```

## Cash drawer boundary

`cashDrawer.ts` should represent the frontend boundary for opening or signaling the cash drawer where supported.

Use only when:

- cash payment is accepted;
- cash movement is recorded;
- till/session rules permit drawer action;
- the user has required permission.

Backend remains responsible for recording cash movement and audit-sensitive actions.

## Offline behavior

Offline mode may still allow cash payment and receipt printing if configured and technically available.
Network-dependent printer/cloud gateways must show clear unavailable state.

## Permissions and feature access

Peripheral UI actions must respect:

- POS feature access;
- till session state;
- cashier role permissions;
- tenant device/settings configuration;
- offline availability rules.

Backend authorization remains final for transaction completion and audit logging.

## Do not

- Do not put scanner event parsing inside `POSPage.tsx`.
- Do not put printer implementation inside receipt button components.
- Do not hard-code one printer type across all tenants.
- Do not open the cash drawer without a valid workflow reason.
- Do not assume all browsers/devices support the same hardware path.

## Implementation checklist

- [ ] Scanner input is centralized in `core/peripherals/scannerListener.ts`.
- [ ] Scan result is routed through cart workflow, not direct component mutation.
- [ ] Printer bridge is isolated in `core/peripherals/printerBridge.ts`.
- [ ] Receipt payload comes from receipt feature or receipt engine.
- [ ] Cash drawer action is permission and workflow controlled.
- [ ] Offline limitations are shown clearly.
- [ ] Errors are cashier-readable.

## Related files

- [pos-ui-rules.md](pos-ui-rules.md)
- [state-management-rules.md](state-management-rules.md)
- [feature-access-ui-rules.md](feature-access-ui-rules.md)
