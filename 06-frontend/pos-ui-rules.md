---
title: POS UI Rules
owner: Frontend Team
status: draft
last_reviewed: 2026-04-26
tags:
  - frontend
  - pos
  - cashier-ui
  - touchscreen
---

# POS UI Rules

## Purpose

This file defines UI rules for the E-POS cashier experience.
It is focused on speed, barcode-first billing, touchscreen usability, visible totals, offline clarity, and non-technical cashier operation.

## Read before this

- [frontend-overview.md](frontend-overview.md)
- [frontend-folder-structure.md](frontend-folder-structure.md)

## Read after this

- [scanner-printer-integration.md](scanner-printer-integration.md)
- [offline-frontend-rules.md](offline-frontend-rules.md)
- [state-management-rules.md](state-management-rules.md)

## Core POS principle

The POS screen is a retail terminal, not a normal E-Commerce catalogue page.
The fastest path must be:

```text
Scan or search product
  ↓
Add to cart
  ↓
Confirm total
  ↓
Take payment
  ↓
Issue receipt
```

## Required POS layout regions

Use shell components for stable POS regions:

| Shell | Purpose |
|---|---|
| `POSHeaderShell` | cashier, outlet, till, session, online/offline status. |
| `ProductGridShell` | product lookup/search/grid/list. |
| `CartShell` | current cart, quantities, discounts, totals. |
| `PaymentShell` | payment method and split payment workflow. |
| `CustomerShell` | optional customer lookup/capture. |
| `DiscountShell` | allowed discount actions and approval status. |
| `ReturnShell` | return/exchange context. |
| `TillSessionShell` | open/close till state. |
| `NotificationShell` | operational warnings and sync status. |
| `ReceiptShell` | print/send receipt actions. |

## Barcode-first behavior

The scan/search input must:

- be prominent;
- accept barcode scanner input;
- allow product name/SKU fallback search;
- add exact barcode match quickly;
- show clear feedback when no product/variant is found;
- avoid forcing mouse use after every scan.

## Cart panel rules

Cart must always show:

- items added;
- quantity controls;
- line price/discount/tax where required;
- subtotal;
- discount total;
- tax total;
- grand total or amount payable;
- payment action.

The total/payable amount must remain visible during checkout.

## Touchscreen rules

| Area | Rule |
|---|---|
| Main actions | Large tap target and readable label. |
| Payment | visually dominant and protected from accidental double action. |
| Quantity changes | clear plus/minus or direct quantity flow. |
| Remove item | visible but not easy to mis-tap. |
| Discounts/returns | available by permission and feature access. |
| Offline warning | persistent and readable. |

## Minimal typing rules

Prefer:

- barcode scanning;
- product quick buttons;
- preset quantities;
- payment amount shortcuts;
- customer phone lookup;
- selectable reason codes;
- guided return/exchange line selection.

Avoid requiring long manual entry during cashier flow.

## Payment UI rules

Payment screen must support:

- cash;
- card;
- QR/digital method where enabled;
- split payment where enabled;
- change calculation for cash;
- clear disabled state for network-dependent payments when offline.

Payment result must come from backend or offline queue handling, not only local UI state.

## Return/exchange UI rules

Return and exchange UI must make the original transaction context clear.

Show:

- original sale/order number;
- returnable lines;
- quantity being returned;
- refund estimate;
- restock action where allowed;
- exchange difference: collect, refund, or none.

## Offline indicator rules

When offline:

- show persistent offline indicator;
- show queue count/status;
- identify disabled online-only payments;
- keep offline-safe billing available;
- avoid scary technical messages;
- show manager review state when conflict is later detected.

## Feature access UI rules

POS buttons must respect role and feature configuration.

Examples:

| Action | Access requirement |
|---|---|
| Apply manual discount | discount permission and feature enabled. |
| Process return | return permission and return feature enabled. |
| Exchange item | exchange permission and feature enabled. |
| Cash movement | till/cash permission. |
| Split payment | split payment feature enabled. |

Backend authorization remains final.

## Do not

- Do not make cashier navigate through admin menus to bill a sale.
- Do not hide total during payment.
- Do not design POS as image-heavy online shopping UI.
- Do not require typing when scan/tap can solve the task.
- Do not show technical sync exceptions to cashiers.

## Related files

- [offline-frontend-rules.md](offline-frontend-rules.md)
- [feature-access-ui-rules.md](feature-access-ui-rules.md)
