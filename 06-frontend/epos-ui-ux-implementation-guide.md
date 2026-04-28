---
title: "E-POS UI/UX Implementation Guide"
folder: "06-frontend/"
document_type: "frontend-ui-ux-guide"
status: "active"
owner: "frontend-team"
last_reviewed: "2026-04-27"
tags:
  - frontend
  - e-pos
  - ui-ux
  - touchscreen
  - barcode-first
  - cashier
  - theme
  - dummy-api
---

# E-POS UI/UX Implementation Guide

## Purpose

இந்த file E-POS frontend implementation start பண்ணும் போது UI/UX எப்படி build பண்ண வேண்டும் என்று AI IDE / frontend developer-க்கு guide ஆகும்.

இது real backend API இல்லாத dummy API prototype stage-க்கும் பொருந்தும்.

---

## Related Documents

| Document | Why to Read |
|---|---|
| [Frontend Overview](./frontend-overview.md) | Frontend responsibility புரிய. |
| [Frontend Folder Structure](./frontend-folder-structure.md) | UI files எங்கு போக வேண்டும் என்று தெரியும். |
| [POS UI Rules](./pos-ui-rules.md) | Existing POS UI rules. |
| [Theme and Configuration Rules](./theme-and-configuration-rules.md) | Theme token rules. |
| [Frontend Caching Rules](./frontend-caching-rules.md) | TanStack Query / offline cache / Zustand boundary. |
| [State Management Rules](./state-management-rules.md) | Zustand usage rules. |
| [API Client and Query Rules](./api-client-and-query-rules.md) | Dummy API to real API later pattern. |
| [Cashier Scan Add Pay Flow](../08-user-flows/cashier/scan-add-pay.md) | Core cashier flow. |
| [Cash Payment Flow](../08-user-flows/cashier/cash-payment.md) | Cash payment behaviour. |

---

## E-POS UI Goal

E-POS screen must feel like a real retail terminal, not an E-Commerce website.

Main goals:

- Touchscreen-first.
- Barcode-first.
- Fast checkout.
- Minimum typing.
- Always-visible cart total.
- Clear payment action.
- Clear offline/sync status.
- Suitable for non-technical cashiers.

---

## Main Screen Layout

Recommended POS layout:

```text
Header: Store | Outlet | Till | Cashier | Online/Offline
---------------------------------------------------------
Search / Product Area                 | Cart / Payment
Product Grid or Product List          | Items
                                      | Subtotal / Tax
                                      | GRAND TOTAL
                                      | PAY Button
---------------------------------------------------------
Quick Actions: Hold | Recall | Discount | Clear | More
```

Suggested width:

| Area | Width |
|---|---:|
| Product/search area | 60–70% |
| Cart/payment area | 30–40% |

---

## Header / Status Bar

Header should show operational information only.

Include:

- Store name.
- Outlet name.
- Till number.
- Cashier name.
- Online/offline status.
- Pending sync count.

Do not add marketing navigation or unnecessary menu items on cashier screen.

---

## Search / Barcode Scan Bar

Search bar is the main POS input.

Rules:

- Always visible.
- Auto-focused where possible.
- Supports barcode, SKU, and product name.
- Pressing Enter should search or add exact barcode match.
- Large height: around `56px` to `64px`.
- Clear placeholder: `Scan barcode or type product name`.

Do not hide scan/search inside modal.

---

## Product Grid / Product List

Product area should be fast and dense.

Each product/variant card should show:

- Product name.
- Variant name if applicable.
- SKU or barcode.
- Price.
- Available quantity if useful.
- Quick Add button.

Do not use large E-Commerce-style product cards.

Preferred behaviour:

```text
Tap product → add variant to cart
Exact barcode scan → add variant to cart directly
```

---

## Cart Panel

Cart is the heart of the POS screen.

Cart must always show:

- Cart lines.
- Quantity controls.
- Remove action.
- Subtotal.
- Discount.
- Tax.
- Grand total.
- Pay button.

Grand total must be visually strong and always visible.

Cart line must use `variantId`, not only `productId`.

---

## Payment Area

Pay button must be the dominant action.

Payment rules:

- Pay button uses primary theme color.
- Disabled when cart is empty.
- Cash payment can be dummy now.
- Non-cash payment can be disabled or dummy until backend/payment gateway exists.
- Network-dependent payments must show offline-disabled state.

Dummy prototype flow:

```text
Cart total → Cash received → Change → Complete sale → Receipt preview
```

---

## Bottom Quick Actions

Initial quick actions:

- Hold Sale.
- Recall Sale.
- Discount Request.
- Clear Cart.
- More.

Danger actions like Clear Cart should not look like the primary Pay action.

---

## Touchscreen Rules

Use large tap targets.

| UI Element | Minimum Size |
|---|---:|
| Main buttons | 48px height |
| Product quick add | 44px height |
| Quantity buttons | 44px x 44px |
| Payment button | 56px+ height |
| Bottom action buttons | 48px height |

Avoid tiny icon-only buttons for critical actions.

---

## Default Theme Tokens

Do not hard-code Tailwind colors directly in components.

Use theme tokens / CSS variables.

Recommended default tokens:

```text
primary: #2563EB
primaryPressed: #1D4ED8
background: #F3F4F6
surface: #FFFFFF
border: #E5E7EB
textPrimary: #111827
textSecondary: #6B7280
success: #16A34A
error: #DC2626
warning: #F59E0B
disabled: #9CA3AF
```

Correct:

```text
bg-primary
text-textPrimary
border-border
```

Wrong:

```text
bg-blue-600
text-gray-900
border-gray-200
```

---

## Offline / Sync UI States

POS must show offline state clearly.

Show:

- Online.
- Offline.
- Syncing.
- Pending sync count.
- Sync failed indicator.

Offline behaviour:

| State | UI Behaviour |
|---|---|
| Online | Normal POS operation. |
| Offline | Show warning badge. |
| Pending Sync | Show count near header or notification shell. |
| Sync Failed | Show retry/manager review message. |
| Non-cash payment offline | Disable or clearly mark unavailable. |

---

## Empty / Loading / Error States

Every main POS panel needs a useful state.

| Area | Empty / Error State |
|---|---|
| Product grid | `No products found` |
| Cart | `Scan or select a product to start` |
| Till closed | `Open till session to start billing` |
| Offline | `Offline mode active. Some payments are unavailable.` |
| API error | `Unable to load data. Try again.` |

Do not show raw technical error messages to cashier.

---

## Dummy API Prototype Rules

Backend API is not ready, so use dummy API functions.

Rules:

- Components must not import mock data directly.
- Components must call hooks.
- Hooks must call feature API files.
- Feature API files can read from `mocks/` now.
- Later only API files should change when real backend arrives.

Correct flow:

```text
Component
  ↓
useProductsQuery()
  ↓
productsApi.getProducts()
  ↓
mocks/products.mock.ts now
  ↓
real backend API later
```

---

## State Rules

Use correct frontend state boundary.

| State Type | Tool |
|---|---|
| Product list/search | TanStack Query |
| Dummy server data | TanStack Query |
| Cart workflow | Zustand |
| Payment step | Zustand |
| Offline status panel | Zustand |
| Offline transaction queue | IndexedDB / core offline later |
| Theme tokens | ThemeProvider / CSS variables |

Do not store full product list in Zustand.

---

## Do Not Do

- Do not build POS like an E-Commerce product browsing page.
- Do not hide cart total.
- Do not hard-code colors in components.
- Do not import mock data directly into UI components.
- Do not store server data in Zustand.
- Do not use `productId` alone for cart lines.
- Do not make Pay button visually weak.
- Do not hide offline state.
- Do not add E-Commerce pages in this E-POS-only stage.

---

## First UI Implementation Checklist

- [ ] Default theme tokens added.
- [ ] ThemeProvider applies CSS variables.
- [ ] POSLayout created.
- [ ] Header shows outlet, till, cashier, and status.
- [ ] Search/barcode input is always visible.
- [ ] Product grid/list uses dummy API through TanStack Query.
- [ ] CartShell shows items and always-visible total.
- [ ] Pay button is dominant.
- [ ] Cart uses `variantId`.
- [ ] Cash payment dummy flow works.
- [ ] Receipt preview works.
- [ ] Hold/recall sale works.
- [ ] Offline/sync dummy status is visible.
- [ ] Components do not import mock data directly.
- [ ] UI uses theme tokens, not hard-coded colors.
